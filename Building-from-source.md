# Building from source

Copperhead is a plain Maven project, so if you have JDK 25 and Maven on your machine you're most of the way
there. Clone the repository and:

```bash
mvn install                 # build everything and run the tests
mvn -pl shell exec:java     # start the studio straight from the build tree
```

That's the everyday loop. The default build doesn't need Docker and doesn't reach out to the network for anything
beyond Maven's own downloads, so it works fine on a train.

## The optional profiles

A few profiles switch on the heavier stuff. You won't need them every day, but they're there when you do:

| Command | What it adds |
|---|---|
| `mvn -Pbrowser install` | Drives the interface in a real browser through Playwright |
| `mvn -Pinstaller install` | Builds the DEB and RPM packages and the portable folder |
| `mvn -Ptoolchain verify -pl toolchain -am` | Fetches and compiles the real vasm and Shrinkler and builds both templates into disks |

The installer profile needs the platform's packaging tools. On Debian and friends that means `fakeroot` and `rpm`
(yes, `rpm` on Debian, to build the RPM).

### Playwright on Debian derivatives

Playwright is picky about which distributions it believes in, and it refuses hosts it doesn't recognise, LMDE
being one of them. Tell it to pretend it's on plain Debian 12 and it's happy:

```bash
PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=debian12-x64 mvn -Pbrowser install
```

## The source editor bundle

The Code tool's editor is CodeMirror 6 with a mode for Motorola 68000 assembly. Rather than making every Maven
build depend on Node, the editor is bundled once into `ui/src/main/resources/static/js/editor.bundle.js` and
committed together with a provenance file that records what went into it.

So you only need Node and npm if you touch `ui/frontend/` or bump one of its pinned versions. When you do, rebuild
the bundle with:

```bash
ui/frontend/build.sh
```

It runs `npm ci`, the tokenizer and editor tests, esbuild, and finally writes the provenance file. CI uses Node 24
and rebuilds the bundle on every push, failing if the result differs from what's committed, so don't forget to
commit the new bundle along with your change.

## Where to go next

- [Architecture](Architecture) explains how the modules fit together.
- [Testing and CI](Testing-and-CI) covers the test suites and what GitHub Actions checks.
