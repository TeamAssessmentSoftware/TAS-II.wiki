This page is for changes inside TAS II itself. If you are adding a new tool rather than changing a TAKX one, a [plugin](Writing-a-Plugin) is usually the better home for it.

TAS II follows TAKX's layout: a ribbon of tabs along the top, panes docked on the left, right and bottom, and one or two globe workspaces in the middle. New controls should sit where a TAKX user would look for them.

## The shared context

Every pane, dialog and tool gets an `AppContext`. It holds the parts of the app you will need:

| Field | What it is |
| --- | --- |
| `settings` | The user's settings. See below. |
| `self` | Our own identity and position. |
| `store` | `MapItemStore`, the single store of everything on the map. Use it on the event thread only. |
| `comms` | Connections. `comms.publish(event)` sends CoT to the mesh, servers and user-added outputs. |
| `engine`, `layers`, `workspace` | The globe engine, the map layers on each globe and the workspace holding one or two globes. `activeGlobe()` is the one the user last used. |
| `docks` | The dock manager, for opening, closing and registering panes. |
| `drawings`, `files`, `multi`, `projects`, `plugins` | Shapes, imported files, the MultiSelector selection, project files and plugins. |

`app.notify(text)` shows a notification and works from any thread.

## Adding a pane

A pane is a class in `sa.app.panes` with a static factory that builds its Swing component:

```java
package sa.app.panes;

import javax.swing.JComponent;
import javax.swing.JLabel;
import sa.app.AppContext;
import sa.app.ui.PaneKit;

/** Shows how many items are on the map. */
public final class CountPane {

    private CountPane() {
    }

    public static JComponent create(AppContext app) {
        JLabel count = new JLabel();
        Runnable update = () -> count.setText(app.store.all().size() + " items on the map");
        update.run();
        app.store.addListener((item, removed) -> javax.swing.SwingUtilities.invokeLater(update));
        return PaneKit.pane(null, count);
    }
}
```

Register it in `MainFrame.registerPanes()`:

```java
reg("count", "Item Count", "add_location", Pane.Side.RIGHT, false, () -> CountPane.create(app));
```

The arguments are the pane's id, its title, its icon, the dock it opens in, whether it gets a flap on the edge of the dock when closed, and a supplier for its content. The content is only built the first time the user opens the pane, so a pane nobody opens costs nothing. Users can pin a pane open, enlarge it or disconnect it into a window of its own, so do not assume a fixed size.

Open or close it from code with `app.docks.toggle("count")` or `app.docks.setOpen("count", true)`.

`PaneKit` in `sa.app.ui` has the pieces most panes are made of, so new panes look like the rest: `pane(top, center)` for a toolbar over content, `tool(...)` and `toolbar(...)` for pane toolbar buttons, `table(columns...)`, `row(...)` and `column(...)` for layout, `Section` for the collapsible headings TAKX uses, `hint(text)` for the small gray explanation lines, and `teamColor(name)` for team colors.

Show text that comes from the network or from files with plain labels. `PlainLabelUI` stops a received callsign such as `<html>...` from rendering as HTML.

## Adding a ribbon button

Ribbon tabs and buttons are built in `MainFrame.buildRibbon()`:

```java
ribbon.tab("View")
    .button("count", "Item Count", "add_location", "Show how many items are on the map",
        () -> app.docks.toggle("count"));
```

`Ribbon.Tab` also has `toggle` for an on and off button, `split` for a button with a drop-down part, `menu` for a button that only opens a menu, and `separator` and `glue` for spacing. Every control has an id, which you can use later with `ribbon.setLit(id, on)`, `setEnabled(id, on)` and `setIcon(id, icon)`.

Keep tooltips short and in the imperative, like the ones already there: "Turn north up", not "This button turns the map so north is up".

## Icons

Icons are SVG files in `app/src/main/resources/sa/app/icons`, loaded by name with `Icons.get("name", size)` and tinted to the theme. Most are Material Symbols from Google, which are Apache 2.0; download the outlined 24 px SVG from the Material Symbols site and save it under the symbol's name. If you draw an icon yourself, draw it on a 24 by 24 grid with a single color, since the theme recolors it.

Do not copy icons from TAKX, WinTAK, ATAK or any other TAK product. See LEGAL.md.

## Adding a setting

Settings are plain strings in `settings.properties` in the user's data folder. `Settings` saves on every `set`.

1. Add a constant to `Settings` with a dotted name that says where it belongs, such as `ui.`, `net.`, `map.`, `tracks.` or `control.`:

   ```java
   public static final String COUNT_HIDDEN = "ui.countHidden";
   ```

2. Read it with a fallback, so a fresh install works: `settings.getBool(Settings.COUNT_HIDDEN, false)`. There are also `get` and `getLong`.
3. Write it from the control that changes it: `settings.set(Settings.COUNT_HIDDEN, Boolean.toString(on))`. An empty value removes the setting.
4. Put the control on the right page in `SettingsPane`. The pages follow TAKX's preference pages: My, Display, Network, Tool, Control, File & Directory, Track and Device Track.
5. If the setting changes how a running part of the app behaves, add or extend an `apply...` method in `SettingsPane` and call it both when the control changes and from `MainFrame` at startup, where the existing `applyUnits`, `applyNetwork` and the others are called.

Never store a password, token or map service key with `set`. Keys go through `settings.setKey` and `settings.key`, which use the system keychain; `set` refuses any name that starts with `keys.`. TAK Server passwords are not saved at all, and web server logins keep their passwords in the keychain through `HttpLogins`.

## Dialogs

Dialogs live in `sa.app.dialogs`. Make them modal to the main window, give every one a Cancel, and put the explanation for a choice next to the choice rather than in a separate help page. `LocationInput` gives you a position field that accepts MGRS, UTM and degrees and shows the parsed result under it.

## Before you call it done

A UI change is not finished until you have looked at it in the running app. Take a screenshot under Xvfb as described in [Testing](Testing#screenshots-without-a-display), in both workspaces if your change touches the globe, and compare it with TAKX if you are matching a TAKX control.
