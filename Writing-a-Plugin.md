This page builds a small plugin from nothing. It adds a **Hostiles** button to the Plugins tab, and the button opens a pane that lists hostile items on the map, nearest first. The whole thing is one Java class and one text file.

Before you start, consider whether your feature should be a plugin at all. Anything that adds a tool, a data source or a device integration usually should: users can turn it off, it cannot break the core app, and it does not have to follow TAKX's layout. Features that change how existing TAKX tools behave belong in the app. See [Panes, Ribbon and Settings](Panes-Ribbon-and-Settings) for those.

## 1. Get the API jar

Build it from a TAS II checkout:

```
./gradlew :api:jar
```

That writes `api/build/libs/api-<version>.jar`. It has no dependencies, so it is the only thing your plugin compiles against. Build against the same version of TAS II you will run, since a plugin built against a newer API may call a method an older TAS II does not have.

## 2. Lay out the project

```
hostiles/
├── settings.gradle.kts
├── build.gradle.kts
├── libs/
│   └── api-0.1.2.jar
└── src/main/
    ├── java/com/example/hostiles/HostilesPlugin.java
    └── resources/META-INF/services/sa.api.Plugin
```

`settings.gradle.kts` names the project, which also names the jar:

```kotlin
rootProject.name = "hostiles"
```

`build.gradle.kts`:

```kotlin
plugins {
    java
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}

dependencies {
    compileOnly(files("libs/api-0.1.2.jar"))
}
```

Use `compileOnly`. TAS II already has the API classes at run time, so a copy in your jar would only add weight.

TAS II loads each plugin jar with its own class loader, and that loader asks TAS II's class loader first. Two things follow from that:

- If your plugin needs a third-party library, it has to be inside your jar, since TAS II reads nothing else from your plugin's folder. The Shadow Gradle plugin builds such a jar.
- If you bundle a library TAS II also ships (Gson, FlatLaf, SLF4J, jSerialComm or the SQLite driver), TAS II's copy is the one your code gets. When you need a different version, relocate its packages with Shadow so the names no longer collide. Plugins cannot see each other's classes, so two plugins bundling different versions of the same library is fine.

You can compile against a library TAS II ships with `compileOnly`, as the UAS plugin does with jSerialComm, but those libraries are not part of the plugin API and may change version between releases.

## 3. Write the plugin class

```java
package com.example.hostiles;

import java.util.Comparator;
import javax.swing.DefaultListModel;
import javax.swing.JList;
import javax.swing.JScrollPane;
import sa.api.Host;
import sa.api.MapPoint;
import sa.api.Plugin;

/** Lists hostile items on the map, nearest first. */
public final class HostilesPlugin implements Plugin {

    private Host host;
    private final DefaultListModel<String> rows = new DefaultListModel<>();
    private JScrollPane pane;

    @Override
    public String name() {
        return "Hostiles";
    }

    @Override
    public String version() {
        return "1.0.0";
    }

    @Override
    public String description() {
        return "Lists hostile items on the map, nearest first.";
    }

    @Override
    public void start(Host host) {
        this.host = host;
        pane = new JScrollPane(new JList<>(rows));
        host.addButton("Plugins", "Hostiles", "Show hostile items, nearest first", this::open);
        host.onItemsChanged(this::refresh);
    }

    private void open() {
        refresh();
        host.showPane("list", "Hostiles", pane, true);
    }

    private void refresh() {
        MapPoint me = host.self();
        rows.clear();
        host.items().stream()
            .filter(p -> p.type().startsWith("a-h-"))
            .sorted(Comparator.comparingDouble(p -> me == null ? 0 : km(me, p)))
            .forEach(p -> rows.addElement(me == null ? p.title()
                : String.format("%s  %.1f km", p.title(), km(me, p))));
    }

    // Great-circle distance on a sphere, close enough for sorting a list.
    private static double km(MapPoint a, MapPoint b) {
        double la1 = Math.toRadians(a.latitude());
        double la2 = Math.toRadians(b.latitude());
        double dLa = la2 - la1;
        double dLo = Math.toRadians(b.longitude() - a.longitude());
        double h = Math.pow(Math.sin(dLa / 2), 2) + Math.cos(la1) * Math.cos(la2) * Math.pow(Math.sin(dLo / 2), 2);
        return 2 * 6371.0 * Math.asin(Math.sqrt(h));
    }
}
```

A few things to notice:

- `start` runs on the Swing event thread once TAS II's window is up. Keep it quick. If you need to open a port or read a big file, start your own thread and come back to the event thread with `SwingUtilities.invokeLater` before you touch Swing or call `Host`.
- `onItemsChanged` calls back on the event thread, so `refresh` can update the list model directly.
- CoT types say what an item is. `a-h-` is any hostile atom, `a-f-` friendly, `a-n-` neutral and `a-u-` unknown. `host.items()` returns everything on the map that has a position, including items other TAK clients sent.

## 4. Register it

Put the class's full name in `src/main/resources/META-INF/services/sa.api.Plugin`:

```
com.example.hostiles.HostilesPlugin
```

TAS II finds plugins with Java's `ServiceLoader`, so this file is what makes your class visible. One jar can list several plugin classes, one per line.

## 5. Build and install

```
gradle jar
```

Use a Gradle release that supports Java 25 toolchains, such as the wrapper from a TAS II checkout (`../TAS-II/gradlew jar`). The jar lands in `build/libs/hostiles.jar`. Then either:

- In TAS II, open the **Plugins** tab, click **Plugins**, then **Install**, and pick the jar. It starts right away.
- Or copy the jar into the `plugins` folder inside the settings folder (see [Getting Started](Getting-Started#where-things-are-kept)) and restart TAS II.

Open the Plugins tab again and the **Hostiles** button is there. The Plugins pane lists the plugin with its version and status, and shows the description as a tooltip.

## 6. Try it without touching your real settings

Run TAS II from a checkout with a scratch data folder, so your test plugin and test points never land in your own setup:

```
mkdir -p /tmp/tas-dev/plugins
cp build/libs/hostiles.jar /tmp/tas-dev/plugins/
./gradlew run -Dsa.data=/tmp/tas-dev --args="--location 38.8895,-77.0353 --drop 38.90,-77.02 --mesh off"
```

`--drop` puts a hostile point on the map, so the list has something in it. The log shows a line like `plugin Hostiles 1.0.0 started from hostiles.jar` when it loads, or the reason it did not.

## Settings for your plugin

Return a Swing component from `preferences()` and it appears under **Plugin Preferences** in the application menu. Store the values yourself, for example with `java.util.prefs.Preferences` or a file in a folder of your own. Do not write into TAS II's settings file.

```java
@Override
public javax.swing.JComponent preferences() {
    javax.swing.JPanel page = new javax.swing.JPanel();
    page.add(new javax.swing.JLabel("Nothing to set yet."));
    return page;
}
```

## Cleaning up

`stop()` runs when TAS II closes. Close sockets and serial ports, stop your threads and remove any points you put on the map that should not outlive the plugin. Turning a plugin off or removing it takes effect the next time TAS II starts, so you do not have to handle being unloaded halfway through a session.

## Sending to other TAK clients

`putPoint` and `putCot` only change your own map. To share something with the mesh and connected TAK Servers, build the CoT event as XML and call `sendCot`. The UAS plugin in `plugins/uas` does both: it shows each drone with `putCot` and, when sharing is on, sends the same event with `sendCot`. Give items you send a uid that starts with `host.selfUid()`, so other clients can tell which device they came from.

## A larger example

`plugins/uas` in the repository is a full plugin: a pane with its own table, background threads reading MAVLink from UDP, TCP and serial ports, a preferences page, CoT built for each drone and tests that check its MAVLink decoding against frames written by pymavlink. It is built against `api` only, the same way yours is.

Next: [Plugin API](Plugin-API) for every method and the exact loading rules.
