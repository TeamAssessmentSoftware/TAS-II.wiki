TAS II is a desktop TAK client for Windows, Linux and macOS. It is written in Java with a Swing user interface, and draws its globe with Cesium Native through a small C++ shim. It talks to ATAK, iTAK, WinTAK, TAKX and TAK Server over the mesh, direct TCP links and TAK Server streams.

This wiki is for people who want to build TAS II, change it, or extend it. If you only want to install and use it, the [README](https://github.com/TeamAssessmentSoftware/TAS-II#install) has the install commands.

## Start here

1. [Getting Started](Getting-Started) gets you from a fresh clone to a running build.
2. [Repository Layout](Repository-Layout) tells you where things live.
3. [Architecture](Architecture) explains how the modules, threads and the native layer fit together. Read it before you change anything in `engine/` or `native/`.

## Extending TAS II

Most new features should be plugins. A plugin is a jar you drop into a folder; it needs no changes to TAS II itself and can be turned off by the user.

- [Writing a Plugin](Writing-a-Plugin) walks through a complete plugin, from an empty folder to a button on the ribbon.
- [Plugin API](Plugin-API) describes every method a plugin can call and how plugins are loaded, turned off and removed.

When a feature belongs in TAS II itself:

- [Panes, Ribbon and Settings](Panes-Ribbon-and-Settings): adding a docked pane, a ribbon button, an icon or a preference.
- [Map Sources](Map-Sources): adding imagery, terrain or 3D layers to the Maps pane.
- [File Formats](File-Formats): adding an import or export format.
- [CoT and Networking](CoT-and-Networking): the CoT model, the transports and how messages are routed.

## Working on the code

- [Building on Each Platform](Building-on-Each-Platform) covers the native build on Linux, Windows and macOS, the portable Linux build and the dependency cache.
- [Testing](Testing) covers unit tests, the architecture rules, reference test data, the render test and screenshots without a display.
- [Coding Conventions](Coding-Conventions) lists the house style and the rules reviewers check.
- [Packaging and Releases](Packaging-and-Releases) explains how the packages and installers are made and how a release is cut.
- [Troubleshooting](Troubleshooting) lists problems people have hit and what fixed them.

TAS II is licensed under the GPL-3.0. See [LEGAL.md](https://github.com/TeamAssessmentSoftware/TAS-II/blob/main/LEGAL.md) for the notices that go with it, and [CONTRIBUTING.md](https://github.com/TeamAssessmentSoftware/TAS-II/blob/main/CONTRIBUTING.md) before you open a pull request.
