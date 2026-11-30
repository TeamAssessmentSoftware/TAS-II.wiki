TAS II is a Gradle build with six Java modules, a native library and some packaging and tool scripts.

```
api/          the plugin interface, with no dependencies of its own
core/         coordinates, geodesy, CoT and TAK Protocol, GNSS, DTED, and CSV, GPX, KML and shapefiles
net/          mesh, direct and TAK Server connections
engine/       the globe: OpenGL renderer and Cesium Native bindings
native/       the C++ shim over Cesium Native, with its build scripts
app/          the Swing application: workspaces, ribbon, panes, map tools, comms and GPS
plugins/uas/  the UAS plugin for MAVLink drones, which ships with TAS II
packaging/    Linux, macOS and Windows packages and the install scripts
tools/        test data generators, the map catalog importer, interop helpers and a MAVLink simulator
buildSrc/     shared Gradle settings for every module
gradle/       the Gradle wrapper and the dependency version catalog
```

## How the modules depend on each other

```
app  ──▶ engine ──▶ core
 │   ──▶ net    ──▶ core
 │   ──▶ core
 └───▶ api

plugins/uas ──▶ api   (compile only)
```

`core` depends on nothing but the JDK. `api` depends on nothing at all, so a plugin built against it never pulls in TAS II's internals. These rules are tested on every build; see [Architecture](Architecture).

## api

Three types: `Plugin`, which a plugin implements; `Host`, which TAS II hands to it; and `MapPoint`, a point on the map. See [Plugin API](Plugin-API).

## core

Pure Java with no user interface and no native code, so it is the easiest place to write tests.

| Package | What is in it |
| --- | --- |
| `sa.core.coord` | MGRS, UTM and UPS conversion, and parsing and formatting typed positions. |
| `sa.core.geo` | WGS 84 geodesy (Vincenty range and bearing, rhumb lines, ECEF), the World Magnetic Model, grid convergence, units, map tile coverage, terrain analysis for viewsheds and contours. |
| `sa.core.cot` | The CoT event model and XML codec, TAK Protocol versions 0 and 1, GeoChat, routes, range fans, data packages, the 2525 symbol catalog and the builders for the messages we send. |
| `sa.core.gnss` | NMEA 0183 parsing, turning sentences into fixes, and NMEA logs. |
| `sa.core.dted`, `gpx`, `kml`, `csv`, `shp` | Readers and writers for those file formats. |

## net

Transports that move CoT. `MeshTransport` is UDP multicast on the local network, `DirectLink` is point-to-point TCP, `TakServerConnection` streams to a TAK Server over TCP or TLS, and `CotPorts` holds the extra inputs and outputs a user adds in Network Preferences. Each one hands decoded events to a `CotSink`. See [CoT and Networking](CoT-and-Networking).

## engine

The globe. `sa.engine` is the public face (`GlobeEngine`, `GlobeView`, `CameraState`, `ImagerySource`, `TilesetSource`). `sa.engine.gl` is the OpenGL 4.1 renderer, which draws off screen through EGL on Linux, CGL on macOS and WGL on Windows, then hands the pixels to Swing. `sa.engine.cesium` binds the native shim through Java's foreign function API.

## native

One C++ file, `src/sa_cesium.cpp`, behind one C header, `include/sa_cesium.h`. It wraps Cesium Native 0.66.0 so that Java never sees a C++ type. `build.sh` builds it on Linux and macOS, `build.ps1` on Windows, and `build-portable.sh` builds the Linux release copy in an AlmaLinux 8 container. See [Building on Each Platform](Building-on-Each-Platform).

## app

The application itself.

| Package | What is in it |
| --- | --- |
| `sa.app` | `Main`, `MainFrame`, `AppContext` (the shared parts every pane gets), `Settings`, `Product` (name and folders) and project files. |
| `sa.app.panes` | One class per docked pane: Overlays, Contacts, Chats, Routes, Tracks, Settings and the rest. |
| `sa.app.globe` | One globe on screen: camera control, drawing map items over the frame, shapes, symbols and the radial menu. |
| `sa.app.maps` | The map catalog, layers, local tile and terrain servers, file import and export, map sets for offline use, elevation. |
| `sa.app.model` | The map item store, our own identity, drawings, tracks, playback and projects. |
| `sa.app.comms` | `Comms`, which owns the connections and routes CoT into the store, plus chat, the Marti mission API and firewall setup. |
| `sa.app.gps` | Position sources: serial, gpsd, network NMEA and Windows location services. |
| `sa.app.keychain` | Map service keys in the system keychain, with an owner-only file where there is none. |
| `sa.app.plugins` | Loading, turning off and removing plugins, and the Plugins pane. |
| `sa.app.ui` | Theme, icons, the ribbon, the dock manager, toasts, the status bar and shared pane building blocks in `PaneKit`. |

Resources are in `app/src/main/resources/sa/app`: `icons/` holds the SVG and PNG icons, `maps/catalog.json` lists every map the Maps pane offers, and `logo/` holds the TAS logo.

## plugins/uas

The UAS plugin listens for MAVLink on UDP 14550, or connects over TCP or a USB telemetry radio, and shows each drone on the map. It is built like any third-party plugin, against `api` only, and is a good example to read. Its jar is copied into `lib/plugins` in every package.

## packaging

| Folder | What it builds |
| --- | --- |
| `packaging/linux` | deb, rpm, pacman, AppImage and tar.gz through `build.sh`, plus `install.sh`, the firewall files and `test-distros.sh`. |
| `packaging/arch` | The Arch package through makepkg. |
| `packaging/windows` | The Windows zip and `install.ps1`. |
| `packaging/macos` | The macOS app and its tar.gz. |

See [Packaging and Releases](Packaging-and-Releases).

## tools

| Folder | What it is for |
| --- | --- |
| `tools/vectors` | Scripts that write test data from independent reference implementations, such as GeographicLib, PROJ and GDAL. See [Testing](Testing). |
| `tools/interop` | A fake ATAK peer on the mesh, a CoT capture tool and a replayer, for checking against other TAK clients. |
| `tools/uas` | `mav_sim.py`, a MAVLink drone simulator for trying the UAS plugin without hardware. |
| `tools/catalog` | The script that imported the regional map lists. |
