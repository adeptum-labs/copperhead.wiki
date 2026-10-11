# Preferences and folders

Copperhead tries hard to keep its files where a Linux desktop expects them. Nothing ends up scattered in your
home folder, and if you've set the XDG variables, it follows them.

## Where things live

| What | Where |
|---|---|
| Preferences | `~/.config/copperhead/preferences.json` |
| vasm and Shrinkler, once built | `~/.local/share/copperhead/tools/` |
| Temporary build folders | below `~/.cache/copperhead/` |
| The browser engine's profile | `~/.cache/copperhead/cef` |
| The browser engine itself, when run from the build tree | `~/.copperhead/jcef` |

`XDG_CONFIG_HOME`, `XDG_DATA_HOME` and `XDG_CACHE_HOME` take the place of `~/.config`, `~/.local/share` and
`~/.cache` whenever they name absolute paths. A relative path in one of them is ignored, which is what the XDG
specification asks for anyway.

## The preferences file

Most of what goes into `preferences.json` you set without thinking about it: dragging a splitter, switching the
theme, opening a project. It looks something like this:

```json
{
	"theme": "dark",
	"split": 56,
	"bottom": 250,
	"tools": { "vasm": "/usr/local/bin/vasmm68k_mot" },
	"trustedVasm": "…",
	"recent": ["/home/you/amiga/demo/demo.chp"]
}
```

- **`theme`** is `dark` or `light`.
- **`split`** is the share of the window's width, in percent, that goes to the tool pane; the emulator gets the
  rest.
- **`bottom`** is the height of the timeline in pixels.
- **`tools`** holds programs you've picked yourself in Edit → Preferences…. A program named here is used as is,
  without any checks, so this is the place to point Copperhead at your own vasm build.
- **`trustedVasm`** is the hash of a vasm archive you accepted after it changed upstream. See
  [The toolchain](The-toolchain) for why that happens.
- **`recent`** lists the projects you've opened lately, the newest first. The welcome screen reads it.

You can edit the file by hand while Copperhead isn't running. It's ordinary JSON.

## It won't eat your settings

The file is written whole to a temporary file and then moved into place, so a crash or a full disk can't leave
it half written. If it ever does turn out unreadable (a stray edit, say), Copperhead moves it aside to
`preferences.json.bak`, starts from the defaults and tells you so on the status bar. Your old settings are still
there in the backup if you want to fish something out.
