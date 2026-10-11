# Projects

A Copperhead project is just a folder. There's no database and no hidden workspace, so you can keep it in git,
edit its sources in any editor you like, and copy it to another machine as it is.

## What's in the folder

```
nightfall/
├── nightfall.chp      the project file
├── src/
│   └── main.s         your sources: *.s, and *.i for includes
├── gfx/               graphics (empty for now)
└── build/             everything a build writes
    ├── nightfall.adf  the disk
    ├── main.bin       the assembled program
    ├── main.shr       the program crunched with Shrinkler
    ├── main.lst       vasm's listing, with Debug symbols on
    ├── boot.bin       the assembled boot loader
    └── boot/          the boot loader's sources, copied in for the build
```

Everything under `build/` can be thrown away; the next build makes it all again. If you keep the project in git,
`build/` is a good candidate for `.gitignore`.

Source names start with a letter, digit, `-` or `_` and end in `.s` or `.i`. Anything else in `src/` is left
alone and doesn't show up as a tab. Symbolic links are skipped too, as are links pointing `build/` somewhere else:
a build refuses to run then, so it can't write outside the project.

## The project file

`<name>.chp` is a small JSON file, and its name has to match the `name` inside it. A new demo's looks like this:

```json
{
	"format": 1,
	"name": "nightfall",
	"kind": "DEMO",
	"target": "OCS",
	"loadAddress": "$20000",
	"entry": "src/main.s",
	"build": { "crunch": true, "symbols": false },
	"breakpoints": [ { "file": "main.s", "line": 38 } ]
}
```

| Key | What it means |
|---|---|
| `format` | The version of the file format, `1` so far. A newer Copperhead may write a higher one; an older Copperhead refuses to open that instead of guessing. |
| `name` | The project's name: a letter or digit first, then letters, digits, `-` and `_`, 64 at most. |
| `kind` | `DEMO` or `GAME`, fixed when the project is made. A demo plays its parts once from start to end; a game loops its levels until an exit fires. |
| `target` | `OCS` for an A500 or `AGA` for an A1200. |
| `loadAddress` | Where in memory the program goes and starts. Defaults to `$20000`. |
| `entry` | The source vasm assembles, `src/main.s` unless you pick another. |
| `build.crunch` | Crunch the program with Shrinkler. |
| `build.symbols` | Have vasm write a listing with symbols to `build/main.lst`. |
| `breakpoints` | The breakpoints you've set in the Code tool, by file and line. |

Copperhead keeps any keys it doesn't know about when it saves, so a tool of your own can put its notes in there
without them getting lost.

## Project settings

File → Project settings… changes the name, the machine, the load address and the entry file:

- **Renaming** writes a new `<name>.chp` and removes the old one. The folder keeps its name, so rename that
  yourself if you want them to match.
- **The load address** takes `$20000`, `0x20000` or plain decimal. It has to be a multiple of four between `$400`
  (below that sit the 68000's exception vectors) and `$FFFFFC` (where the 24-bit address bus ends). Your program
  gets it as the symbol `LOAD`, which is why the templates start with `org LOAD`.
- **The entry file** is picked from the `.s` files in `src/`.

## OCS or AGA

The target decides three things when you build:

| | A500 · OCS | A1200 · AGA |
|---|---|---|
| vasm's CPU | `-m68000` | `-m68020` |
| Chip RAM to fit in | 512K | 2M |
| Colours | 32 out of 4,096 | 256 out of 16.7 million |

So on AGA you can use the 68020's instructions and addressing modes, and your program can be a lot bigger.

## Opening and switching

File → Open project… (`Ctrl+O`) browses your home folder for `.chp` files, and File → Open recent has the last
eight you've had open. Copperhead also reopens the last project by itself when it starts.

If you switch projects with unsaved changes, it asks first: *Save all*, *Discard* or *Cancel*. While a build is
running you'll have to let it finish (or cancel it) before switching.
