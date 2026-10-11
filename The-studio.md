# The studio

![The studio in its light theme](images/studio-light.png)

Copperhead is one window with everything in it. Here's a tour from top to bottom.

A word of warning before we start: Copperhead is young. The Code tool, the Build tool and everything around your
project are real. The Sprites, Palette & copper and Debugger tools, the emulator and the timeline are there to
show where things are heading, and for now they run on a built-in sample demo (*Nightfall*) or sample game
(*Blitzball*), whatever your project holds. They're marked as such below, so you won't be surprised.

## The title bar

Copperhead draws its own title bar. Drag it to move the window, double-click it to maximise, and grab the left,
right or bottom edge to resize. From left to right you'll find:

- **The project file** that's open, like `nightfall.chp`.
- **The menus**: File, Edit, View, Build, Debug and Help. Click one to open it, then just hover to move between
  them. `Esc` closes it.
- **OCS / AGA**, the target machine. Switching it is saved in the project straight away.
- **Run / Pause** for the emulator.
- **Build ADF**, which builds the disk.
- **Light / Dark** to flip the theme. It's labelled with the theme you'd switch *to*.
- Minimise, maximise and close.

## The tool rail and the tools

The thin column on the left switches between the five tools. `Ctrl+1` to `Ctrl+5` do the same.

### Code (`Ctrl+1`)

Your sources, one tab per file in the project's `src/` folder: the entry file first, then the rest in
alphabetical order. The editor understands Motorola-syntax 68000 assembly the way vasm reads it, so labels,
instructions, directives, registers, numbers and comments each get their colour. A few things worth knowing:

- **Tabs are tabs**, eight columns wide, the way most Amiga sources are written. `Shift+Tab` dedents.
- **A dot on a tab** means that file has changes you haven't saved. `Ctrl+S` saves the file you're in,
  `Ctrl+Shift+S` saves all of them. Building saves everything first anyway.
- **Find** with `Ctrl+F` (replace is in the same panel), **go to a line** with `Ctrl+G`.
- **Breakpoints**: click a line number, or press `F9` on the line you're on. They're saved in the project file at
  once and follow their line as you edit above them.
- **Build errors** are underlined on their line with the message on hover, and marked in the gutter.
- **Changed on disk?** If you edit a file in another editor, Copperhead notices when you come back. A file with
  no unsaved changes is simply reloaded (and `Ctrl+Z` brings the old text back). If you've changed it too, you get
  to choose: *Reload* or *Keep mine*.
- Line endings are kept as they are, so a CRLF file stays CRLF.

There's no file tree and no way to add, rename or delete files from inside the studio yet. Do that in your file
manager or terminal; new `.s` and `.i` files in `src/` show up as tabs on their own.

### Sprites (`Ctrl+2`) — sample

A 16×16 hardware sprite editor with a pencil, three colours plus transparent, and 1× and 2× previews. You can
paint on it and clear it, but it edits a sample ball sprite in memory only. Nothing is saved to `gfx/` yet.

### Palette & copper (`Ctrl+3`) — sample

A 32-colour palette with each colour's 12-bit (OCS) or 24-bit (AGA) value and its red, green and blue levels. For
now it shows a fixed sample palette and can't be edited.

### Debugger (`Ctrl+4`) — mostly sample

Registers, a copper list, chip memory and your breakpoints, with Step (`F8`), Step over (`F10`) and Run/Pause
(`F5`). The breakpoint list is real, it's read from your project. The registers, the memory and the program
counter come from a canned trace of the sample, though.

### Build & export (`Ctrl+5`)

![The Build tool after a build](images/build-tool.png)

Everything about turning your project into a disk:

- **Target**: A500 · OCS with 512K chip and 512K slow RAM, or A1200 · AGA with 2M chip RAM.
- **Options**: *Shrinkler -9* crunches the program (on by default), *Debug symbols* has vasm write a listing to
  `build/main.lst` (off by default). Both are saved in the project.
- **Toolchain**: where vasm and Shrinkler were found, or *will fetch* when they're yet to be built.
  **Fetch now** gets them ready without building anything.
- **The build log**, which fills in as the build runs, with warnings and errors in their own colours.
- **Build ADF**, **Build & run**, and **Cancel** while a build is running.

[Building a disk](Building-a-disk) has the details of what happens when you press the button.

## The emulator — sample

The pane on the right is where your disk will run. For now it plays the sample's copper bars, and *Insert ADF* is
still greyed out. Its meters for raster time, chip RAM and the blitter show sample figures too, apart from the
frame counter. Drag the splitter between the tool and the emulator to give either one more room.

## The timeline — sample

Along the bottom runs the timeline: a demo's parts one after another, or a game's levels with the exits between
them (*Game over → Title*), along with the music, the copper and events. Its transport works (play, pause, back to
the start, click the ruler or a part to jump there), but the parts are the sample's. Drag the splitter above it to
make it taller, or hide it with `Ctrl+J`.

## The status bar

Along the very bottom, from left to right: the vasm version, the error and warning counts from the last build,
how the last build went (`484 bytes · 0.6s`), and a short note on what just happened, like *Saved main.s*. Click
the error or warning count to jump to the first one in the code. On the right sits the target machine.

## Keyboard shortcuts

`Ctrl+/` shows these inside the studio, too.

| Keys | What it does |
|---|---|
| `Ctrl+N` / `Ctrl+O` | New project / open project |
| `Ctrl+S` / `Ctrl+Shift+S` | Save / save all |
| `Ctrl+Z` / `Ctrl+Shift+Z` | Undo / redo |
| `Ctrl+F` / `Ctrl+G` | Find / go to line |
| `F9` | Toggle a breakpoint on the current line |
| `Ctrl+B` / `Ctrl+Shift+B` | Build ADF / build & run |
| `Ctrl+Shift+E` | Export ADF (the same as Build ADF) |
| `Ctrl+1` … `Ctrl+5` | Code, Sprites, Palette & copper, Debugger, Build & export |
| `Ctrl+J` | Show or hide the timeline |
| `Ctrl+Shift+L` | Light or dark theme |
| `Ctrl+,` | Preferences |
| `F5` / `Shift+F5` | Run or pause / reset the machine |
| `F8` / `F10` | Step / step over |
| `Ctrl+/` | Keyboard shortcuts |
| `Esc` | Close a menu or dialog |

While you're typing in the editor, it gets first say over the keyboard. Only saving, building, switching tools,
the preferences and the function keys reach the studio from there.

`Ctrl+R` and `F5` never reload the page, by the way; `F5` runs or pauses instead. Your unsaved text lives in the
page, and losing it to a stray key would be no fun.

## Closing

Close the window with unsaved changes and Copperhead asks what to do: *Save all and close*, *Close without saving*
or *Cancel*. If a file can't be saved, the window stays open so you can sort it out.
