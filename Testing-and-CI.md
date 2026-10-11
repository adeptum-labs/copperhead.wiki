# Testing and CI

Copperhead is tested in layers, from plain unit tests that run in milliseconds to installing the real packages on
five Linux releases and reading the window back with OCR. The fast layers run with every `mvn install`; the slow
ones are behind profiles and run in GitHub Actions.

## What `mvn install` runs

Unit tests in every module, written with JUnit 5 and jqwik (so you'll find `@Example` and `@Property` alongside
each other).

- **`core`** and **`toolchain`** test the model and the build machinery: the boot block checksum, the disk
  layout, the project file, vasm's messages, the tool store, unpacking archives safely and so on. Tool runs are
  stubbed.
- **`web`** serves real requests through Jetty and checks the guard, the routes and the action framework.
- **`ui`** drives whole flows through `WorkbenchRig`, which serves the studio the same way the shell does, with a
  temporary home folder and stub tools. `LayersTest` holds the ArchUnit rules that keep the modules apart.
- **`shell`** tests the pieces around the window that can be tested without one: options, folders, window sizes.

Tests never touch your real folders: Surefire and Failsafe point `XDG_CONFIG_HOME`, `XDG_DATA_HOME` and
`XDG_CACHE_HOME` at `target/xdg/`.

Checkstyle runs on every module and fails the build on a violation: tabs, 125 columns at most, no star imports,
tidy whitespace. PMD and JaCoCo produce reports but never fail anything.

## The profiles

**`-Pbrowser`** adds the `e2e` module, which drives the studio in headless Chromium through Playwright. The tests
fail on any console error, page error, failed request or HTTP error, so a broken script or a missing file can't
slip through quietly. On Debian derivatives such as LMDE, set
`PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=debian12-x64`.

**`-Ptoolchain`** turns on the live tests: `LiveToolchainIT` fetches and compiles the real vasm and Shrinkler and
builds both templates into disks under `toolchain/target/disks/`, and `LiveBuildIT` builds a disk through the
studio's own build service. They need the network and a C compiler. If one starts failing out of the blue, vasm
has probably had a new release and its pinned hash needs a look.

```bash
mvn -Ptoolchain verify -pl toolchain -am
```

**`-Pinstaller`** builds the packages and runs `PackagedRuntimeIT`, which checks that the bundled Java runtime has
every module it needs and actually serves the studio's files.

None of these use Docker. Anything that needs a container or a real desktop is left to CI.

## GitHub Actions

Two workflows, both on Temurin 25.

### `build.yml`

Runs on pushes to `master` and on pull requests.

- **build**: `mvn -B install -Pbrowser`. Then it rebuilds the editor bundle with Node 24 and fails if the result
  differs from the committed one, so the bundle can never drift from its sources.
- **toolchain**: `mvn -B verify -Ptoolchain -pl toolchain -am`, and keeps the two template disks.
- **boot**: boots those disks in FS-UAE on its built-in AROS ROM under Xvfb, takes screenshots and counts the
  colours in a strip down the middle of the screen. Sixteen or more means the copper bars are up and the disk
  really boots. It checks a crunched disk and an uncrunched one. The script is
  `.github/scripts/boot-smoke.sh`.

### `installers.yml`

Runs on pushes to `master`, on `v*` tags and when started by hand.

- **package**: builds the DEB, the RPM and the portable folder.
- **install**: installs each of them in a fresh container and runs `desktop/src/test/ci/installed-check.sh`:

  | System | Package | Desktop |
  |---|---|---|
  | Debian 12, Debian 13 | DEB | X11 |
  | Ubuntu 22.04 | DEB | X11 |
  | Ubuntu 24.04 | DEB | X11 and Wayland |
  | Fedora 42 | RPM | X11 and Wayland |
  | Debian 12 | portable folder, in a path with a space | X11 |

  The check starts Copperhead as a regular user and goes through the menu entry, the window, a request without
  the token (it has to be refused), the bundled browser engine (no second copy may be downloaded), the welcome
  pane read back with OCR, the window class, closing the window, a clean log, a reinstall and finally the
  removal. On Wayland it runs on a headless Weston with Xwayland and makes sure the page is drawn inside
  Copperhead's own window.

  The script refuses to run outside a CI container, since it adds users and installs packages.
