# Getting started

This page takes you from a fresh start to a bootable Amiga disk. It takes about two minutes, most of which is
reading.

## Make a project

The first time you start Copperhead there's no project open, so the Code tool greets you with a welcome pane:
*Start a demo or a game*. Click **New project…** (or press `Ctrl+N` any time) and fill in:

- **Name**: a letter or digit first, then letters, digits, `-` and `_`, up to 64 of them. It names both the
  folder and the disk.
- **Kind**: *Demo · copper bars until reset* or *Game · a sprite the joystick moves*. This picks the starter
  source you get, more on those below.
- **Machine**: *A500 · OCS* or *A1200 · AGA*. You can change it whenever you like.
- **Folder**: where the project folder goes. The little folder browser above helps you get there. Projects live
  somewhere in your home folder.

Hit **Create** and you get a folder with a `src/`, a `gfx/` and a `build/` in it, a project file, and a first
source that assembles and boots as it is. The project opens straight away in the Code tool. See
[Projects](Projects) for what's in the folder.

## Build a disk

Press `Ctrl+B`, or click **Build ADF** at the top of the window. The very first build fetches and compiles vasm
and Shrinkler (see [The toolchain](The-toolchain)), so give it a few seconds. Every build after that is done in
about a second.

When it's finished, the status bar says something like `last build 484 bytes · 0.6s` and your disk is waiting in
`build/<name>.adf`. That's a real 880K floppy image: put it in an emulator such as FS-UAE or WinUAE, or write it to
a floppy for real hardware, and it boots.

If the build goes wrong, the status bar shows `Build failed · 1 error`. Click it and you land on the line vasm
complained about, with the message underlined right there in the editor. Warnings work the same way. The whole
story of a build is in [Building a disk](Building-a-disk).

## The starter sources

### The demo: copper bars

The demo template is the classic: six colour bars rolling up the screen, done with nothing but the copper. It
switches every bitplane off and changes colour 0 on each of 192 lines, so it's a nice small program to read
through and poke at. It takes over the machine and runs until you reset it.

Good first experiments: change `BARS` or `STEPS`, or edit the hues in the `ramp` table at the bottom.

### The game: a ship on a joystick

The game template puts a 16×16 hardware sprite, a little ship, on a dark blue screen and lets you steer it with a
joystick in port 2. It reads `JOY1DAT` every frame, moves the ship two pixels at a time and keeps it on screen.
The sprite's pixels sit in `src/sprite.i`, which `main.s` includes at the end.

It also sets the AGA registers (the colour bank, the sprite colours, the fetch mode) back to what an A500 would
have, which the older chipsets just ignore. That way the same source looks the same on an A1200 as on an A500.

Neither template has a way out. Both run until you reset the machine, which is how a lot of demos and games did
it back in the day, too.

## Where to go from here

- [The studio](The-studio) walks through every part of the window and every shortcut.
- [Building a disk](Building-a-disk) explains what actually ends up on the floppy and how it boots.
