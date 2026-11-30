## The rules the build enforces

`app/src/test/java/sa/app/ArchitectureTest.java` uses ArchUnit to check these on every `./gradlew test`. A pull request that breaks one fails CI.

- `sa.core` uses nothing from Swing, AWT, the foreign function API, LWJGL or any other TAS II module.
- `sa.net` uses nothing from Swing, AWT, `sa.engine` or `sa.app`.
- `sa.api` uses nothing from any other TAS II module.
- Only `sa.engine.cesium` and `sa.app.keychain` use `java.lang.foreign`.
- Only `sa.engine.gl` uses LWJGL.
- Only `sa.app.globe.CameraController` calls `GlobeView.setCamera`.

The last one matters more than it looks. Follow mode, Go To, the mouse, the keyboard and the compass all want to move the camera. With one writer per globe they queue through the controller instead of fighting each other.

If you need something that breaks a rule, the rule is usually telling you the code belongs somewhere else. Move the pure logic into `core`, or put the UI part in `app`, rather than loosening the test.

## Threads

There are three kinds of thread to keep in mind.

**The Swing event thread (EDT).** All Swing state lives here, and so does `MapItemStore`, the single store of map items. Panes read the store and listen for changes on the EDT.

**Transport threads.** Each connection in `net` reads on its own thread and hands decoded events to a `CotSink`. `Comms` receives them and posts the store update to the EDT with `SwingUtilities.invokeLater`. Never touch the store or a Swing component directly from a transport thread.

**The render thread, `sa-render`.** It owns the OpenGL context and makes every Cesium Native call. Calls from Swing into the engine are queued onto it. Nothing else may call into the native library.

`AppContext.notify` is safe from any thread. Plugin `Host` methods are meant to be called from the EDT.

## How a frame is drawn

For each globe that needs a frame, the render thread:

1. Runs Cesium's main-thread tasks (`sa_runtime_tick`).
2. Updates the globe's view with its camera and starts any tile loads.
3. Drains the event queue: tile meshes and images to upload to the GPU, overlays to attach or detach, resources to free.
4. Draws the selected tiles into the globe's own framebuffer.
5. Reads the pixels back into a spare image, swaps it in together with the camera it was drawn with, and asks Swing to repaint.

Frames are drawn on demand. A globe redraws while its camera moves, while tiles it shows are loading, and for a few frames after. An idle globe costs nothing.

Map items such as contacts, points, shapes and labels are not drawn by OpenGL. Swing paints them over the frame, projected with the camera stored in that frame, so they stay locked to the imagery under them even while the next frame is being drawn.

Where no imagery has loaded, ground tiles show NASA's Blue Marble image, so a computer with no network still sees continents rather than black.

## The native boundary

`native/include/sa_cesium.h` is the whole contract between Java and C++. It is a plain C API, and `sa.engine.cesium.CesiumNative` binds it with `java.lang.foreign`.

- Java to native: camera vectors, viewport size, layer addresses and keys.
- Native to Java: events that point at vertex, index and pixel arrays. A pointer stays valid until the next `sa_next_event` call, so Java copies the data into GL buffers before asking for the next event.
- Every coordinate that crosses is ECEF meters in double precision. Each tile carries its own model matrix, and the renderer multiplies view and model in double before converting to float, which keeps the globe steady at street level.

The header defines `SA_ABI_VERSION`, and `CesiumNative.ABI_VERSION` must match it. Bump both whenever you change a struct, a function signature or the meaning of an event. A mismatch stops the app at start with a clear message rather than corrupting memory.

## Map service keys

Settings whose names start with `keys.` never go into `settings.properties`. `Settings.key()` and `Settings.setKey()` read and write them through `sa.app.keychain`: Secret Service through libsecret on Linux, the login keychain on macOS and Credential Manager on Windows. Where there is no keychain, or when `-Dsa.data` is set, they go into `keys.json` beside the settings, readable only by the owner.

## Camera math

`CameraMath` does every move on the camera's eye, view and up vectors, then converts back to heading and pitch in the eye's own local frame. Heading and pitch mean different things at different places on the globe, so setting them as measured somewhere else drifts the view. Pan is a rotation of the globe that keeps height, which is why it crosses the poles cleanly. `CameraMath` has no GPU dependency, so it is covered by plain unit tests.

## Things in Cesium Native that cost time

Each of these drew a wrong globe while every unit test passed. The render test now checks that the Sahara is sand and the Atlantic is water wherever the camera puts them, so they cannot come back unseen. Read this list before touching `native/src` or the tile shader.

- **`{y}` in a Cesium URL template counts from the south.** Cesium's quadtree starts in the south-west, so its `{y}` is a TMS row and `{reverseY}` is the XYZ row web maps use. `CesiumNative.toCesiumTemplate` maps our XYZ `{y}` to `{reverseY}` and our `{-y}` to `{y}`.
- **The pointer given to `attachRasterInMainThread` is the raster's resources, not the tile's.** The tile's come from `tile.getContent().getRenderContent()->getRenderResources()`.
- **The glTF up axis is in the load result.** Use `TileLoadResult::glTFUpAxis` with `Transforms::getUpAxisTransform`, not the model's extras.
- **Raster rows run north first while overlay texture coordinates grow northward.** The tile shader samples at `1 - v`.
- **The view's load queues leave out tiles already downloading.** The queue lengths can read zero while every tile the view needs is in flight. An engine that idles then never runs the main-thread work that finishes them, and the globe stays blank until the camera moves. `sa_view_update` also counts the view's load progress, and the engine only stops drawing after 20 seconds with nothing arriving and nothing starting.
- **Cesium's disk cache keys on the full address.** The local terrain server listens on a random loopback port, so its tiles would never hit the cache and would pile up as duplicates. Loopback requests skip the cache.
- **ArcGIS servers answer a missing tile with a "Map data not yet available" picture and status 200.** Cesium only falls back to the parent tile on an error. The shim asks ArcGIS for a 404 instead, and turns Bing's and Esri's placeholder tiles into 404s below the cache.
- **A coarse terrain tile standing in for loading children shows up as a slab with walls**, because Cesium hangs skirts sized to the level's error. The shim preloads sibling tiles, which removes most of it for about one and a half times the data.
