# The toolchain

Copperhead leans on two well-loved tools from the Amiga scene to turn your sources into a disk:

- **[vasm](http://sun.hasenbraten.de/vasm/)**, Volker Barthelmann's portable assembler, built for the 68k with
  Motorola syntax.
- **[Shrinkler](https://github.com/askeksa/Shrinkler)**, Aske Simon Christensen's cruncher, which squeezes the
  assembled program so more of it fits on the disk and it loads faster.

Neither one is bundled. Instead, the first time you build a disk Copperhead fetches their sources, checks them,
compiles them with your system's C compilers and keeps the results for every build after that. It sounds like a lot,
but both are small C programs: on an ordinary desktop the whole first build, fetching and compiling included, is
done in well under half a minute. After that a build takes about a second.

## What gets fetched

| Tool | Version | Source | sha-256 |
|---|---|---|---|
| vasm | 2.0f | `http://sun.hasenbraten.de/vasm/release/vasm.tar.gz` | `c84b2de1…878f49` |
| Shrinkler | 4.7 | `https://codeload.github.com/askeksa/Shrinkler/tar.gz/refs/tags/v4.7` | `513ac061…0bd3a4` |

Each archive is checked against its pinned SHA-256 hash before a single file is unpacked. vasm is compiled with
`make CPU=m68k SYNTAX=mot`, Shrinkler with a plain `make`, in a scratch folder below `~/.cache/copperhead` that's
removed again afterwards. The finished programs go into the tool store:

```
~/.local/share/copperhead/tools/vasm/<sha256>/vasmm68k_mot
~/.local/share/copperhead/tools/shrinkler/<sha256>/Shrinkler
```

Keying the folder by the archive's hash means different versions can sit side by side without stepping on each
other.

The unpacking is careful, too, since it's code from the internet. Links, device files and anything that tries to
climb out of its folder are refused, downloads are capped at 64 MB and archives at 20,000 entries.

## Before the first build

The compile step needs `make`, `cc` and `c++`. If any of them is missing the build stops and tells you what to
install for your distribution:

```bash
sudo apt install build-essential              # Debian, Ubuntu and friends
sudo dnf install gcc gcc-c++ make             # Fedora, RHEL and friends
```

Copperhead never runs `sudo` itself. That's your call to make.

## Which program gets used

When a build needs vasm or Shrinkler, Copperhead looks in this order and takes the first one it finds:

1. A program you picked yourself in Edit → Preferences…, as long as it's still there and runnable. Its hash isn't
   checked; you picked it, after all.
2. The one in the tool store with the pinned hash.
3. For vasm only, the one in the tool store with a hash you've accepted (more on that below).
4. `vasmm68k_mot` or `Shrinkler` on your `PATH`.

If none of those turns up anything, it fetches and builds the tool as described above.

The Build tool's **Toolchain** card shows where each tool was found, and can fetch both of them on request if you'd
rather get it over with before your first build.

## When vasm changes upstream

Here's a small wrinkle. vasm's release archive at `vasm.tar.gz` is replaced in place whenever a new version comes
out, so one day the hash won't match the pinned one any more. That's almost always a perfectly innocent new
release, but Copperhead can't know that for sure, so it asks you.

The build pauses, unpacks the archive into a quarantine folder without building anything, reads the version out of
the source and shows you the version and its hash. Accept, and Copperhead builds that vasm, remembers the hash as
trusted in your [preferences](Preferences-and-folders) and won't ask again. Refuse, and the build stops.

Shrinkler is a different story. It's fetched from a tagged GitHub release, and a tagged release never changes, so
a different hash there is refused outright. If that ever happens, something is fishy.

## Bringing your own

Already have a vasm you like, built with your own patches? Point Copperhead at it in Edit → Preferences…, or just
put `vasmm68k_mot` on your `PATH` and remove the store copy. The same goes for Shrinkler.
