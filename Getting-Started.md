## What you need

- JDK 25. The Gradle build asks for a Java 25 toolchain and compiles with `--release 25`.
- Git.
- CMake 3.24 or newer, Ninja and a C++20 compiler, for the native globe library.
  - Linux: GCC or Clang from your distribution.
  - Windows: Visual Studio or the Build Tools with the "Desktop development with C++" workload, plus Git for Windows (the build runs its Bash script).
  - macOS: the Xcode Command Line Tools.
- About 5 GB of free disk for the native dependencies and their build trees.

You do not need to install Gradle. Use the wrapper (`./gradlew`, or `gradlew.bat` on Windows).

## First build

```
git clone https://github.com/TeamAssessmentSoftware/TAS-II.git
cd TAS-II
native/build.sh
./gradlew run
```

`native/build.sh` builds Cesium Native and its dependencies through vcpkg, then the `sa_cesium` shim that Java calls. The first run takes about an hour. The dependencies are cached in `~/.cache/tas2-deps` (set `TAS2_DEPS` to put them elsewhere), so later runs only rebuild the shim, which takes a minute or two. On Windows run `native\build.ps1` from PowerShell instead; it finds Visual Studio and runs the same script inside its x64 environment.

The shim ends up in `native/build/out`. `./gradlew run` points the app at that folder, so the globe draws. If you start the app some other way and the globe stays empty, see [Troubleshooting](Troubleshooting).

You can work on most of the Java code without the native build. Everything outside `engine/` compiles and tests without it; the app starts and shows a message where the globe would be.

## Running the tests

```
./gradlew test
```

This runs the unit tests in every module and the architecture rules. It does not need a display or the native library. See [Testing](Testing) for the render test and for screenshots under Xvfb.

## Command line options

Options go after `--args` when you use Gradle:

```
./gradlew run --args="--at 38.8895,-77.0353,3000 --tab Maps"
```

| Option | What it does |
| --- | --- |
| `--at LAT,LON[,HEIGHT[,HEADING,PITCH]]` | Starts the camera here. Height is in meters. |
| `--location POSITION` | Sets our own position by hand. Takes MGRS, UTM, decimal degrees, DDM or DMS. |
| `--drop POSITION` | Drops a hostile point at a position. Handy for testing. |
| `--import FILE` | Imports a KML, KMZ, GPX, CSV, NMEA or shapefile at start. |
| `--gps SOURCE` | Reads our position from one source for this run: `udp:4349`, `tcp:HOST:PORT`, `serial:/dev/ttyACM0@9600`, `gpsd:127.0.0.1:2947`, `system` or `off`. |
| `--mesh on` or `--mesh off` | Turns the multicast mesh on or off for this run. |
| `--server HOST:PORT` | Connects to a TAK Server over plain TCP. |
| `--tab NAME` | Opens a ribbon tab, such as `Maps` or `Plugins`. |
| `--size WIDTHxHEIGHT` | Sets the window size. |
| `--shot FILE.png` | Saves a screenshot and exits. |
| `--wait SECONDS` | With `--shot`, how long to let tiles load first. The default is 8. |

A screenshot run leaves GPS and the mesh off unless you name them, so it does not depend on the network around it.

## System properties

Pass these to Gradle with `-D`; `./gradlew run` hands every `sa.*` property on to the app.

| Property | What it does |
| --- | --- |
| `sa.data` | Uses this folder for settings, plugins and the cache instead of the per-user folders. Use it to keep test runs away from your real settings. |
| `sa.native.dir` | Folder that holds `libsa_cesium.so`, `sa_cesium.dll` or `libsa_cesium.dylib`. |
| `sa.mesh.interfaces` | Comma-separated network interfaces the mesh uses, such as `lo` for tests on one machine. |
| `sa.imagery.sse` | Imagery detail. `1.0` is sharp, `2.0` uses about half the data. |
| `sa.it` | Set to `true` to run the render test. |

## Where things are kept

| | Linux | Windows | macOS |
| --- | --- | --- | --- |
| Settings, projects, plugins | `~/.config/tas2` | `%APPDATA%\Team Assessment Software\TAS II` | `~/Library/Application Support/TAS II` |
| Map and elevation cache | `~/.cache/tas2` | `%LOCALAPPDATA%\Team Assessment Software\TAS II\cache` | `~/Library/Caches/TAS II` |

Both folders are made owner-only at start, because the tile cache keeps tile addresses, and some of those carry map service keys. The keys themselves go in the system keychain, not the settings file.

User plugins go in the `plugins` folder inside the settings folder.

## Next

Read [Repository Layout](Repository-Layout) and [Architecture](Architecture), then pick the page for what you want to change from the [Home](Home) page.
