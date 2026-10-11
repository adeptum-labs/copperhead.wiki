# Architecture

Copperhead is a Java 25 program that draws its interface as a web page. Under the hood it's a tiny web server and
an embedded Chromium in a Swing window, but none of that shows: there's no browser chrome, no address bar, and
nothing listens anywhere but on your own machine.

Why a web page? HTML and CSS are a very comfortable way to build a dense, good-looking tool UI, and
[htmx](https://htmx.org) means almost all of the logic stays in Java. The page asks the server to do something,
and the server answers with the bits of HTML that changed.

## The modules

| Module | What it does | Uses |
|---|---|---|
| `core` | The Amiga side of things: projects, targets, palettes, copper lists, sprites, the disk image and boot block, the sample projects. Pure Java, no files, no network, no processes. | |
| `toolchain` | Everything that touches the world: fetching and compiling vasm and Shrinkler, projects on disk, templates, the build itself, the XDG folders. | `core` |
| `web` | The web server, the session guard, the template engine and the small action framework. Knows nothing about Amigas. | |
| `ui` | The studio: controllers, views, the session state, the HTML templates, CSS and JavaScript. | `core`, `web`, `toolchain` |
| `shell` | The window and the `main` method. Starts the CDI container, the server and the browser engine. | `ui`, `toolchain` |
| `desktop` | The installers: the app image, DEB and RPM. Only built with `-Pinstaller`. | `shell` |
| `e2e` | Browser tests with Playwright. Only built with `-Pbrowser`. | `ui` |

These boundaries are checked by ArchUnit tests, not just good intentions. `core` may not touch files, the network
or processes; `toolchain` may not know about the UI; the views in `ui` may not reach into `core`, Jetty or the
toolchain.

The main libraries are Weld SE (CDI), Jetty 12, Thymeleaf, htmx, JCEF through jcefmaven, picocli and Logback.
The source editor is CodeMirror 6.

## Starting up

`org.copperhead.shell.Copperhead` does this, in order:

1. Parses the command line. There's only `--window-system` (and `--help`).
2. Starts Weld, which finds every `@Action` method on the way.
3. Makes a random session token.
4. Starts Jetty on `127.0.0.1` on a random port.
5. Opens the window and points the browser engine at `http://127.0.0.1:<port>/?t=<token>`.

If another Copperhead is already running, the browser engine notices that its profile is taken; the running window
is brought to the front and the new one quietly exits. If the engine can't start at all, you get a dialog saying
so rather than nothing.

## Keeping the server private

The server runs builds and writes files, so it shouldn't do that for just anyone. It listens on the loopback
address only, on a port nobody can guess, and every request has to carry the session token.

The first request brings the token in its address; the guard answers with an `HttpOnly`, `SameSite=Strict`
cookie and a redirect to the same page without the token in it. After that the cookie does the talking. A
request without a valid cookie or token, or one sent from a different origin, gets a 403. Everything that changes
something is `POST` only.

## The window

The window is an undecorated Swing `JFrame` with the browser engine embedded in it, so the page draws the title
bar, the menus and the buttons. When you drag the title bar or an edge, the page tells the shell through
`/window/move/start` or `/window/resize/start/<edge>`, and the shell follows the mouse until the matching `end`.
Minimise, maximise and close go the same way.

On Linux the frame is always an X11 window, through Xwayland on a Wayland desktop, because that's the only way
the engine can draw inside it. That's what `--window-system x11`, the default, means. `wayland` and `auto` hand
the choice to Chromium, which then opens a window of its own.

The browser engine keeps its profile in `~/.cache/copperhead/cef`. In the packages the engine itself sits next to
the program; run from the build tree, jcefmaven downloads it once to `~/.copperhead/jcef`.

## From click to HTML

Here's what happens when you, say, click a tab in the Code tool:

1. The tab has `hx-post="/action/file-open"`. htmx sends the form values along.
2. The request passes the guard and lands in `ActionHandler`, which looks up `file-open` among the actions it
   collected at startup. An unknown action is a 404.
3. The body is parsed into a `Form`, and the bound method is called:

   ```java
   @Action("file-open")
   public Regions onClickTab(final Form form) { … }
   ```

   Controllers are ordinary `@ApplicationScoped` CDI beans. An action takes nothing or a `Form` and returns a
   `View`, or nothing for a plain `204`.
4. The view is a record that names its Thymeleaf template and fragment. Thymeleaf renders it.
5. An answer for several parts of the window is a `Regions` view. Each region carries its `id` and
   `hx-swap-oob="true"`, so htmx drops every one of them into its place on the page. The status bar always comes
   along.

The page sends its requests one after another, never side by side, so the server never has to sort out two
actions racing each other.

## Builds

A build runs on its own thread as a `BuildJob`, which reports each log line as it's written and finishes with
exactly one `BuildReport`. The page polls for progress twice a second while a build runs. External programs run
with no input, their output merged, and are killed along with their children if they run over time or the build
is cancelled. [Building a disk](Building-a-disk) has the full sequence.

## The editor bundle

The editor is CodeMirror 6 with Copperhead's own pieces around it: a 68000 tokenizer in `ui/frontend/m68k.js`,
and breakpoints, build diagnostics, the on-disk conflict bar and line-ending handling in `ui/frontend/kit.js`.
esbuild bundles it all into one file, which is committed, so Maven never needs Node. See
[Building from source](Building-from-source#the-source-editor-bundle).

Third-party code that's committed rather than fetched, the editor bundle, htmx, the fonts and Shrinkler's
decruncher, each comes with a `.provenance` file next to it saying exactly where it came from, with hashes.
