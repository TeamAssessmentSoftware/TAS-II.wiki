## The everyday run

```
./gradlew test
```

This runs every module's unit tests and the ArchUnit rules in `ArchitectureTest`. It needs no display and no native library, and it is what CI runs on Linux, Windows and macOS for every push and pull request. Run it before you push.

To run one class or one test:

```
./gradlew :core:test --tests sa.core.geo.RhumbTest
./gradlew :core:test --tests 'sa.core.geo.RhumbTest.matchesRhumbSolve'
```

Failures print the full stack trace. Reports are in each module's `build/reports/tests/test/index.html`.

## Reference test data

The most important rule in the test suite: **expected values come from an independent implementation, never from hand calculation and never from TAS II itself.**

A test that compares the code with numbers its author worked out proves only that the author made the same mistake twice. So for anything with a right answer someone else has already computed (coordinate conversions, geodesy, file formats, protocol frames), we generate test data with a well known tool and commit it:

| Generator | Reference |
| --- | --- |
| `make_core_vectors.py` | Coordinate conversions from independent libraries. |
| `make_convergence_vectors.py` | Grid convergence from PROJ through pyproj. |
| `make_rhumb_vectors.sh` | Rhumb lines from GeographicLib's `RhumbSolve`. |
| `make_kml_vectors.sh`, `make_import_vectors.py` | KML, GPX, CSV and NMEA as GDAL and pynmea2 read them. |
| `make_dted_vectors.py`, `make_imagery_vectors.py` | DTED, GeoTIFF, MBTiles and GeoPackage written and read by GDAL. |
| `make_tilecover_vectors.py`, `make_mapset_vectors.py` | Map tile coverage from shapely, pyproj and mercantile. |
| `make_homography_vectors.py`, `make_overlay_vectors.py` | Image corner transforms from OpenCV and `gdaltransform`. |
| `make_model_vectors.py` | Model placement from PROJ. |
| `make_nmea_vectors.py`, `make_mavlink_vectors.py` | NMEA from pynmea2 and MAVLink frames from pymavlink. |

The generators are in `tools/vectors` and write into `src/test/resources` of the module they test. `sa.core.Vectors.load("name.json")` reads them in core tests. Each generator says at the top which tool it needs. Run them in a Python virtual environment:

```
python3 -m venv ~/.venvs/tas-vectors
~/.venvs/tas-vectors/bin/pip install pyproj pynmea2 mercantile shapely opencv-python-headless pymavlink
~/.venvs/tas-vectors/bin/python tools/vectors/make_convergence_vectors.py
```

GDAL and GeographicLib come from your system packages (`gdal-bin`, `python3-gdal` and `geographiclib-tools` on Debian and Ubuntu).

Commit the generator, its output and any sample files together. A reviewer should be able to run the generator and get the same file. Use fixed random seeds when a generator makes random cases.

When there is no independent reference, as with layout or behavior that only TAS II has, write ordinary tests, but keep the expected values to things you can explain from the requirement.

## The architecture rules

`app/src/test/java/sa/app/ArchitectureTest.java` checks which packages may use which. See [Architecture](Architecture#the-rules-the-build-enforces). If one fails, the message names the class and the dependency that broke the rule. Fix the dependency; do not weaken the rule.

## The render test

```
./gradlew :engine:test -Dsa.it=true
```

This renders real tiles through the whole stack, Cesium Native included, and checks colors at known places: the Sahara must be sand and the Atlantic must be water wherever the camera puts them. It caught every Cesium mistake listed in [Architecture](Architecture#things-in-cesium-native-that-cost-time), all of which passed the unit tests. It needs the native library and a network connection, and writes its frames to `engine/build/it` so you can look at them.

Run it after any change to `engine/`, `native/` or the tile shader.

## The keychain test

`KeychainTest` stores, reads and deletes a secret in the real system keychain. It only runs with `SA_TEST_KEYCHAIN=1`. On Linux run it against a throwaway keyring, never your own, the way CI does:

```
SA_TEST_KEYCHAIN=1 dbus-run-session -- sh -c \
  'printf test | gnome-keyring-daemon --unlock --components=secrets >/dev/null && ./gradlew :app:test --tests sa.app.keychain.KeychainTest'
```

## Screenshots without a display

UI work is not finished until someone has looked at it. The app can take its own screenshot and exit, which works under Xvfb, so you can check a change without a window opening on your desktop:

```
Xvfb :99 -screen 0 1920x1080x24 -nolisten tcp &
DISPLAY=:99 ./gradlew :app:run -Dsa.data=/tmp/tas-shot \
  --args="--shot /tmp/tas.png --size 1600x900 --at 38.8895,-77.0353,3000 --tab Maps --wait 20"
```

`-Dsa.data` keeps the run away from your own settings. `--wait` gives tiles time to load. To click through the UI first, start the app without `--shot`, drive it with `xdotool` on the same display and capture with ImageMagick's `import -window root`.

Stop the Xvfb server when you are done.

## Packages on many distributions

```
./gradlew :app:packageLinux
packaging/linux/test-distros.sh
```

This installs each package in clean containers (Ubuntu, Debian, Mint, Fedora, Rocky, AlmaLinux 8, Mageia, openSUSE Leap and Tumbleweed, Arch, Manjaro, Void and the AppImage), starts TAS II under Xvfb in each and saves a screenshot to `app/build/distro-test`. It fails a distribution when the app exits with an error or the screenshot has fewer than 20,000 colors, which means the globe did not draw. Open the screenshots anyway; a map can have plenty of colors and still be wrong.

## Testing with other TAK clients

See [CoT and Networking](CoT-and-Networking#testing-against-other-clients). Interop has to be checked against real ATAK or WinTAK, because their behavior is the specification.

## What CI does

The `ci` workflow runs `./gradlew test` on Ubuntu, Windows and macOS with the keychain test on. The `dependencies` workflow sends the Gradle dependency graph to GitHub for Dependabot. CodeQL scans the Java, C++, Python and workflow code. A pull request needs all of them green.
