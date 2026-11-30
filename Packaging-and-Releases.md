Every package bundles its own Java runtime made with `jpackage`, the native globe library and the bundled plugins, so users do not need Java installed. Packages are built on the system they are for: Linux packages on Linux, the Windows zip on Windows, the macOS app on a Mac.

## Linux

```
native/build-portable.sh
./gradlew :app:packageLinux
```

`packageLinux` runs `packaging/linux/build.sh` after `installDist`. It writes into `app/build/package`:

- a `.deb`, an `.rpm` and a pacman package, made with nfpm,
- an AppImage, made with appimagetool,
- a `.tar.gz` for everything else,
- `install.sh`, `install.ps1`, `tas-ii.desktop` and `SHA256SUMS`.

nfpm and appimagetool are downloaded once into a tools cache and checked against SHA-256 hashes pinned in the script. To update one, change its URL and hash together.

The script refuses a native library that needs a glibc newer than 2.28, which is why releases use the portable library. The packages install into `/opt/tas-ii`, add a desktop entry, and add UFW and firewalld rules for the mesh and direct ports.

`packaging/linux/test-distros.sh` installs each package in clean containers and screenshots the app; see [Testing](Testing#packages-on-many-distributions).

### Arch

nfpm's pacman package works, but the release ships one built by makepkg, which is what Arch users expect. On an Arch system, or in an `archlinux` container as a normal user:

```
packaging/arch/build.sh
namcap app/build/package/tas-ii-*-x86_64.pkg.tar.zst
```

It builds from the Linux `.tar.gz` and `tas-ii.desktop` in `app/build/package` and replaces the nfpm package there. namcap will warn about unstripped files in the bundled runtime and about dependencies that are loaded at run time (Mesa, libglvnd, fontconfig, CA certificates); those are expected. Anything else needs a look.

## Windows

On Windows, after `native\build.ps1`:

```
.\gradlew.bat :app:installDist
packaging\windows\build.ps1 -Mesa C:\path\to\mesa\x64
```

It writes `tas-ii-<version>-windows-x64.zip` holding `tas-ii\tas-ii.exe`. The `-Mesa` folder must hold Mesa's `opengl32.dll` and `libgallium_wgl.dll` for 64-bit Windows. They ship in the zip so computers without OpenGL 4.1, such as virtual machines and some remote desktops, can still draw the globe in software. TAS II checks the system's OpenGL first with a small probe process and only uses Mesa when it has to.

`install.ps1` installs for the current user into `%LOCALAPPDATA%\Programs\TAS II`, with a Start menu shortcut and an uninstall entry in Settings, Apps.

## macOS

On a Mac, after `native/build.sh`:

```
./gradlew :app:installDist
packaging/macos/build.sh
```

It writes `TAS II.app` and a `.tar.gz` of it. The build targets macOS 13.3 or later for the architecture of the Mac that built it. Release builds are made on Intel, and run on Apple silicon through Rosetta 2.

## Cutting a release

1. **Gate.** No open reported bugs. `VERSION` bumped. A `CHANGELOG.md` section for the version. `./gradlew test` passes, and CI is green on the commit you will tag, with no open code scanning, Dependabot or secret scanning alerts.
2. **Linux.** Build the portable library, check it carries the dependency versions you expect, then run `packageLinux`, the Arch build and `test-distros.sh`. Look at the screenshots.
3. **Windows and macOS.** Build both from the same commit. Run each once with `--shot` to check the globe draws.
4. **Checksums.** Put every file in one folder and write `SHA256SUMS` over all of them, since `install.sh` and `install.ps1` check downloads against it.
5. **Installer test.** Serve the folder locally and run the piped installer against it, as a user would:

   ```
   python3 -m http.server 8799 --bind 127.0.0.1 --directory app/build/package &
   TAS_II_BASE_URL=http://127.0.0.1:8799 sh -c 'curl -fsSL "$TAS_II_BASE_URL/install.sh" | sh'
   ```

   It should fetch only `SHA256SUMS`, one package and `install.sh`. Test it in a clean container for at least one deb, one rpm and one Arch system.
6. **Tag.** `git tag -a vX.Y.Z -m "TAS II X.Y.Z" <commit>` and push the tag.
7. **Publish.** Create the GitHub release from the tag with the changelog section as notes, and attach every file. Do not mark it as a pre-release: the README's install commands use `releases/latest/download`, which skips pre-releases. Large uploads sometimes time out; creating a draft, uploading files one at a time and then publishing works around that.
8. **Mirror.** Copy the release and its files to the GitLab mirror.
9. **Check what users get.** Compare the digests GitHub reports for each asset with `SHA256SUMS`, then install the release on a real machine with the README command and start it.

## Version numbers

`VERSION` holds the version, and Gradle stamps it into every jar's manifest, where the About box, the position beacon and `Host.version()` read it. A build from a checkout without a jar reports `dev`.
