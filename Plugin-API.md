The plugin API is the `api` module: the `sa.api` package with `Plugin`, `Host` and `MapPoint`. It has no dependencies, and ArchUnit checks on every build that it never gains one on the rest of TAS II. If you are new to plugins, start with [Writing a Plugin](Writing-a-Plugin).

## Plugin

Your class implements this. It needs a public no-argument constructor, because `ServiceLoader` creates it.

| Method | Required | What it is for |
| --- | --- | --- |
| `String name()` | yes | The name in the Plugins pane and the prefix on your System Messages. A blank name falls back to the jar's file name. |
| `String version()` | no, default `"1.0"` | Shown in the Plugins pane. |
| `String description()` | no, default `""` | One sentence, shown as the tooltip in the Plugins pane. |
| `void start(Host host)` | yes | Called once on the Swing event thread after the main window exists. Keep the `Host`; it is the only way back into TAS II. |
| `void stop()` | no | Called on the event thread when TAS II closes. Release ports, threads and files here. |
| `JComponent preferences()` | no, default `null` | A settings page shown under **Plugin Preferences** in the application menu. Built on the event thread. |

## Host

TAS II hands every plugin its own `Host`. Call it from the Swing event thread.

| Method | What it does |
| --- | --- |
| `String version()` | TAS II's version, such as `0.1.2`, or `dev` when run from a checkout. |
| `void addButton(String tab, String label, String tooltip, Runnable action)` | Adds a button to a ribbon tab, creating the tab if it does not exist. The button uses the plugin icon. If `action` throws, TAS II logs it and shows a notification naming your plugin. |
| `void showPane(String id, String title, JComponent content, boolean right)` | Opens a docked pane on the right or left. The `id` only has to be unique within your plugin. Calling it again with the same `id` reopens that pane; build your component once and pass the same one each time. |
| `void notify(String message)` | Shows a notification, prefixed with your plugin's name. |
| `MapPoint self()` | Our own position, or `null` before we have one. |
| `String selfUid()` | The uid our own position reports carry. Start the uids of things you send with it. |
| `List<MapPoint> items()` | Every item on the map that has a position, from every source. |
| `void putPoint(MapPoint point)` | Adds a point, or moves it if the uid exists. It becomes one of the user's own points: it is saved with the project, stays until deleted, and the user can share or delete it like any point they dropped. It is not sent anywhere until they do. |
| `void putCot(String xml)` | Adds or updates an item from a CoT event, on our map only. It is marked as coming from a plugin, is never saved in the project and is removed once stale, like items received from the network. Use this for live things such as tracked vehicles, and keep sending updates before the stale time. |
| `void sendCot(String xml)` | Sends a CoT event to the mesh and every connected TAK Server. It does not put it on our own map; call `putCot` too if you want that. |
| `void remove(String uid)` | Removes an item from the map. |
| `void onItemsChanged(Runnable listener)` | Calls back on the event thread whenever an item is added, changed or removed. Do the minimum in it, since it fires often on a busy network. |
| `void goTo(String uid)` | Flies the active workspace to an item. |

`putCot` and `sendCot` parse the XML with the same parser as network input, which refuses DTDs and external entities. Malformed XML throws.

## MapPoint

```java
public record MapPoint(String uid, String title, String type, double latitude, double longitude) { }
```

`type` is the CoT type, for example `a-h-G` for a hostile ground unit or `a-f-A` for a friendly aircraft. Latitude and longitude are WGS 84 degrees.

## How plugins are found and loaded

When the main window is up, TAS II:

1. Deletes any jars a previous **Remove** could not delete because they were still open.
2. Lists `*.jar` in the user's `plugins` folder, sorted by name.
3. Adds the jars from the `lib/plugins` folder of the installed app, which is where bundled plugins such as UAS live. A user jar with the same file name replaces the bundled one.
4. Skips the jars the user turned off.
5. Opens each remaining jar in its own class loader, whose parent is TAS II's, and asks `ServiceLoader` for every `sa.api.Plugin` it lists.
6. Calls `start` on each plugin. A plugin that throws from `start` is shown as **Failed to start** with the error, and the others carry on.

The Plugins pane shows each jar's state: Running, Turned off, Could not load, No plugin in this jar, or Failed to start.

**Install** copies the jar into the user's `plugins` folder and starts it at once. **Turn Off**, **Turn On** and **Remove** take effect the next time TAS II starts, because a running plugin cannot be unloaded safely. A bundled plugin can be turned off but not deleted.

## What a plugin can and cannot do

A plugin runs inside TAS II with the same rights as TAS II itself. The API is the supported surface, but nothing stops plugin code from opening sockets or files. That is why the Plugins pane warns users to install only plugins they trust. As a plugin author:

- Use only `sa.api` from TAS II. Classes in `sa.app`, `sa.core` and the rest are reachable through the class loader, but they are internal and change without notice.
- Do not block the event thread. Do network and file work on your own threads.
- Keep your settings in your own storage, not in TAS II's settings file.
- Never put passwords or keys in CoT you send, or in log messages.

## Changing the API

If you work on TAS II and need to add something to `Host`:

- Add methods; do not change or remove existing ones. Plugins compiled against an older API must keep working.
- Give new `Plugin` methods a default, so existing plugins still compile.
- Implement the method in `Plugins.PluginHost` in `sa.app.plugins`, catch failures there and report them under the plugin's name.
- Keep `sa.api` free of other TAS II types. Pass plain values, records defined in `sa.api` or Swing components.
- Update this page and the README's Plugins section in the same change.
