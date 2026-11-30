These are the things reviewers check. Most come from mistakes we made once and do not want to make again. Read [CONTRIBUTING.md](https://github.com/TeamAssessmentSoftware/TAS-II/blob/main/CONTRIBUTING.md) too.

## Scope

TAS II aims to work and look like TAKX. Before adding a control, check whether TAKX or WinTAK has it and where. If neither does, it most likely belongs in a [plugin](Writing-a-Plugin), not in the app.

TAKX, WinTAK, ATAK and the original TAS are references for layout and behavior only. Do not copy their code, icons, images, map data or text. LEGAL.md lists the few assets that came over and why.

## Java

- Java 25. Use records for plain data, sealed types and switch expressions where they make the code clearer, and `var` where the type is obvious from the right-hand side.
- The build compiles with `-Xlint:all -Werror`. Fix warnings instead of suppressing them.
- Keep each module inside its rules (see [Architecture](Architecture)). Pure logic goes in `core`, where it can be tested without a display.
- Swing code runs on the event thread. Code that runs elsewhere posts back with `SwingUtilities.invokeLater`.
- Log through SLF4J, not `java.util.logging` or `System.out`. Log at `warn` for things the user should know about, since warnings and errors show up in System Messages.
- Prefer the JDK over a new dependency. When you do need a library, pick one that is maintained, add it to `gradle/libs.versions.toml`, and say in the pull request why.
- Never catch and ignore an exception without a comment saying why that is safe.

## Comments

One plain sentence on each class and on each method whose purpose is not obvious from its name, saying what it is or does:

```java
/** Builds the Maps pane toolbar. */
```

Not paragraphs, not history ("changed in 0.1.1"), not plans ("TODO later"), not references to issues or other files, no lists and no colons. If a piece of code needs more explanation than one sentence, the code usually needs to be simpler. Something surprising about an outside system, such as a quirk in Cesium Native or a TAK server, belongs on this wiki or in the architecture notes, with a one-line comment at the spot that points the reader to the behavior.

## Names and text

- US English everywhere: code, comments, UI text, commit messages.
- UI text follows TAKX's words for TAKX's features. Labels are in Title Case like TAKX's, tooltips are short and start with a verb.
- Error messages say what went wrong and what the user can do, in words a user knows: "Could not open UDP port 4349: it is in use by another program", not "BindException".

## Security

- Treat everything from the network, from files and from plugins as hostile. Cap sizes, depths and counts. Refuse DTDs and external entities in XML. Check zip entry names before writing files.
- Never store passwords. Map service keys go in the system keychain through `Settings.setKey`.
- Never turn off TLS certificate or hostname checks, not even behind an option.
- Start outside programs through `SystemTools` with full paths, never through a shell and never by a bare name a file in the working folder could shadow.
- Show received text with plain labels, so a callsign cannot inject HTML.

## Tests

Every change to behavior comes with a test. Expected values come from an independent reference where one exists; see [Testing](Testing#reference-test-data). Every UI change comes with a look at the running app.

## Commits and pull requests

- Work in small commits that each build and pass the tests.
- Write the subject line in the imperative, under about 70 characters, and say what changed: "Read only manifest and CoT entries from data packages". Add a body only when the reason is not obvious.
- One pull request per change. Say what it does, how you tested it and what you looked at, with a screenshot for UI changes.
- CI must be green: tests on all three systems, CodeQL, and no new Dependabot or secret scanning alerts.

## Dependencies and toolchains

Keep them current. Dependabot opens pull requests for Gradle and GitHub Actions updates; review and merge them promptly. Actions in workflows are pinned to a commit hash with the version in a comment. When a newer JDK, Gradle or Cesium Native release breaks something, fix the breakage rather than pinning the old version, and if a pin is unavoidable, write down what it waits for.
