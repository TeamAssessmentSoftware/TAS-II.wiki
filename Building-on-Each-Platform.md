The Java side builds the same everywhere with `./gradlew`. The native globe library is where the platforms differ. This page covers both, and what to do when the native build goes wrong.

## The Java build

```
./gradlew build          # compile and test every module
./gradlew :app:run       # run from the checkout
./gradlew :app:installDist   # jars and launch scripts in app/build/install/app
```

Every module uses the convention plugin in `buildSrc`, which sets the Java 25 toolchain, compiles with `-Xlint:all -Werror`, and runs JUnit 6 with AssertJ. A new warning is a build failure, so fix it rather than suppressing it. Dependency versions live in one place, `gradle/libs.versions.toml`.

If Gradle cannot find a JDK 25, install one (Temurin, or your distribution's `openjdk-25`) and either put it on `PATH` or set `JAVA_HOME`. Gradle's toolchain support will also use any JDK 25 it finds in the usual places.

## The native library

`native/build.sh` does two things.

1. **Cesium Native, once.** It clones Cesium Native at the version in `CESIUM_VERSION`, points its vcpkg setup at the snapshot in `VCPKG_COMMIT`, builds Cesium Native and its dependencies (curl, OpenSSL, SQLite, libjpeg-turbo, draco, s2geometry, KTX and others) as static libraries, and installs them into the dependency folder. This is the slow part.
2. **The shim, every time.** It configures and builds `native/CMakeLists.txt` against that install and writes the library to `native/build/out`.

Cesium Native's source and install go in `~/.cache/tas2-deps` unless `TAS2_DEPS` says otherwise, in a subfolder for each combination of Cesium version and vcpkg snapshot. vcpkg itself, with the libraries it builds, goes in `~/.ezvcpkg/<snapshot>`. Changing either version starts a clean build in new folders and leaves the old ones until you delete them. `JOBS` sets the number of parallel compile jobs; it defaults to the number of CPUs.

### Linux

Install a C++20 compiler, CMake 3.24 or newer, Ninja, Git, `curl`, `zip`, `unzip`, `tar`, `pkg-config` and Perl, then run `native/build.sh`. On Debian and Ubuntu:

```
sudo apt install build-essential cmake ninja-build git curl zip unzip tar pkg-config perl
```

### Windows

Install Visual Studio 2022 or newer, or the Build Tools, with the "Desktop development with C++" workload, plus Git for Windows and CMake. Then, in PowerShell:

```
native\build.ps1
```

It finds Visual Studio with `vswhere`, loads its x64 environment and runs `build.sh` through Git Bash. Keep the checkout and `TAS2_DEPS` on short paths, such as `C:\src\tas-ii` and `C:\tas2-deps`, because vcpkg's build trees can pass Windows' 260 character path limit.

### macOS

Install the Xcode Command Line Tools, CMake and Ninja, then run `native/build.sh`. The library and every dependency are built for macOS 13.3 or later; set `TAS2_MACOS_MIN` to change that. The build is for the Mac you build on, Intel or Apple silicon.

## The portable Linux library

The library from `native/build.sh` needs the glibc of the machine that built it, so a library built on a new distribution will not load on an older one. Release packages use `native/build-portable.sh` instead, which runs the same build inside an AlmaLinux 8 container with podman, so the result only needs glibc 2.28. It keeps its own dependency and vcpkg folders in `~/.cache/tas2-deps-el8` and writes to `native/build/portable/out`. The Linux packaging refuses any library that needs a newer glibc.

## Updating Cesium Native or its dependencies

1. Change `CESIUM_VERSION`, or `VCPKG_COMMIT` for newer dependency ports, in `native/build.sh`.
2. Build on every platform. A new vcpkg snapshot can change which optional features a port builds by default. When that happens, ask for the feature in `build.sh` next to the other changes it makes to Cesium Native's CMake files. libjpeg-turbo's `turbojpeg` feature is the current example. `build.sh` runs on macOS too, so write those edits for both GNU and BSD `sed`: give `-i` a backup suffix (`sed -i.bak`) and delete the backup, and prefer basic regular expressions.
3. Check that the library really contains the new versions. For example, on Linux:

   ```
   strings native/build/portable/out/libsa_cesium.so | grep -E 'CLIENT libcurl|OpenSSL [0-9]'
   ```

4. Run the render test (see [Testing](Testing#the-render-test)) and look at the globe.

## When the native build fails

- **"could not set the vcpkg commit" or "could not request turbojpeg".** Cesium Native's CMake file has changed shape in a new version, and the edit in `build.sh` no longer matches. Read the new `CMakeLists.txt` and update the `sed` lines.
- **"If you are sure you want to rebuild the above packages, run the command with the --recurse option."** vcpkg will not add a feature to a package that is already installed. Remove that package from the vcpkg tree with `./vcpkg remove <port>:<triplet> --recurse`, run inside `~/.ezvcpkg/<snapshot>` (or `~/.cache/tas2-deps-el8/home/.ezvcpkg/<snapshot>` for the portable build), then build again.
- **A target "was not found" while configuring Cesium Native.** Usually a dependency stopped building a library by default. See step 2 above.
- **Linking fails with missing symbols after an update.** Delete `native/build` and build again. The shim is always configured fresh, but an old object file can still be left behind after a switch of compiler.
- **Running out of memory.** Set `JOBS=2`. Some dependencies, s2geometry and abseil in particular, need a lot of memory per compile job.
