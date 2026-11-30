Problems people have hit while working on TAS II, and what fixed them. If you solve something that is not here, add it.

## The globe is empty or shows "globe unavailable"

TAS II could not load the native library. The log says where it looked. It looks in the folder named by `-Dsa.native.dir`, then in the app's own `lib` folder, then on `java.library.path`.

- From a checkout, start the app with `./gradlew :app:run`, which sets `sa.native.dir` to `native/build/out`. The launch scripts from `installDist` do not set it, so the globe stays empty when you run those directly.
- If `native/build/out` is empty, run `native/build.sh`.
- **"sa_cesium ABI N, expected M"** means the library and the Java code are from different versions. Rebuild the native library.

## The globe draws, but imagery never loads

- Check System Messages (the bottom of the window). Tile errors from map servers show there.
- Maps marked "needs key" need a key in Tool Preferences, Map Service Keys.
- A proxy or firewall that blocks the map servers looks the same as a broken map. Try a second map from a different provider.
- If only some tiles stay blank and they fill in when you move the camera, that is a loading bug in the engine; see the Cesium notes in [Architecture](Architecture#things-in-cesium-native-that-cost-time) and report it with the log.

## The app crashes on start or exit with NVIDIA drivers on Linux

TAS II picks the EGL device platform first because NVIDIA's default EGL display crashed on some systems, and it releases the GL context in a shutdown hook because NVIDIA's EGL crashed on exit without it. If you see a crash in `libEGL_nvidia`, run with the log at debug level and include it in the report, along with the driver version.

## Windows virtual machines and remote desktops

They usually have no OpenGL 4.1. TAS II detects that and draws with the Mesa software renderer it ships, which works but is slow. If the globe is black in a VM with a package you built yourself, check that the Mesa DLLs made it into the zip.

## The mesh hears nothing

- Firewalls often drop inbound multicast. The Linux packages add UFW or firewalld rules; a build from a checkout does not. Open UDP 6969 and 17012, or test on loopback with `-Dsa.mesh.interfaces=lo`.
- On a computer with several network interfaces, the mesh may join the group on the wrong one. Network Preferences shows the addresses it uses; set `sa.mesh.interfaces` to choose.
- Some Wi-Fi networks, guest networks in particular, block multicast between clients. A TAK Server or direct links work there.

## A TAK Server connection fails

- **Certificate errors with a private CA.** Add the CA's trust store to the connection, or turn on **Also trust the system certificate authorities** in Network Preferences if the CA is installed in the system.
- **The name does not match.** The server's certificate must name the host you connect to. Connect by the name in the certificate.
- **It connects but nothing arrives.** Check that the port is the streaming port (8089 for TLS and 8087 for plain TCP on most servers), not the web port.

## Plugins

- **"No plugin in this jar".** `META-INF/services/sa.api.Plugin` is missing, misnamed, or lists a class that is not in the jar.
- **"Could not load".** Usually a missing class. The plugin needs a library that is neither in TAS II nor bundled in its jar.
- **"Failed to start".** `start` threw. The message after it is the exception.
- **Changes to the jar do not show.** TAS II keeps plugin jars open while it runs. Restart it after replacing a jar.

See [Plugin API](Plugin-API#how-plugins-are-found-and-loaded).

## The native build fails or links old libraries

See [Building on Each Platform](Building-on-Each-Platform#when-the-native-build-fails).

## Tests fail only on one system

CI runs on Linux, Windows and macOS. The usual causes are path separators, line endings (the repository stores text with LF), file locks on Windows when a stream is left open, and case-sensitive file names on Linux. Download the test results artifact from the failed run; it has the XML reports for that system.

## Where the logs are

TAS II logs to standard error. Run it from a terminal to see everything, including `tas-ii.exe` on Windows, or open System Messages in the app for warnings and errors.
