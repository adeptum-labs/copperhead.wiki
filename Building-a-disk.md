# Building a disk

Press **Build ADF** and a second later there's a bootable floppy in `build/<name>.adf`. This page is about what
happens in that second, and what ends up on the disk.

## The short version

1. Unsaved sources are saved.
2. vasm assembles your entry source into a raw binary.
3. Shrinkler crunches it (unless you've switched that off).
4. vasm assembles a tiny boot loader that knows where everything goes.
5. The loader and your program are written to an 880K disk image.

You can follow all of it in the Build tool's log. A build of the demo template looks like this:

```
vasm -quiet -m68000 -Fbin -DLOAD=$20000 -o build/.job-…/main.bin src/main.s
Shrinkler -d -9 -p build/main.bin build/main.shr
crunched 484 bytes
vasm -quiet -nocompdir -m68000 -Fbin -DLOAD=$20000 -DSTAGE=$20974 -DCRUNCHED=1 -DPAYLOAD_LEN=512 -o … bootblock.s
adf nightfall.adf  880K · 484 bytes · bootblock checksum ok
```

## Assembling

vasm runs in the project folder, so `include "sprite.i"` and friends work relative to it. Its options:

- `-m68000`, or `-m68020` when the target is an A1200.
- `-Fbin`: a plain binary, no AmigaDOS hunks. The program is loaded to one fixed address and jumped to, so there's
  nothing to relocate.
- `-DLOAD=$20000`: the load address from your project settings, as the symbol `LOAD`. Start your source with
  `org LOAD` and every absolute address in it comes out right.
- `-L build/main.lst` when *Debug symbols* is on.

vasm writes into a fresh private folder under `build/` (named `.job-` and something random) and the results are
moved into `build/` from there. That keeps a stray output directive in a source from writing over something it
shouldn't. These job folders are removed when the build ends, and any left behind by a crash are swept up once
they're a day old.

Every error and warning vasm prints is picked up with its file and line, so you can click through to it from the
status bar and see it underlined in the editor. An error inside a macro points at the line in the macro where it
went wrong.

## Crunching

With *Shrinkler -9* on, the binary goes through Shrinkler at its strongest setting. Shrinkler is slow to crunch
but squeezes hard, and its decruncher is small enough to live in a boot block. The demo template goes from 2,420
bytes to 484.

Turn crunching off and the binary goes onto the disk as it is. That's handy when you want to look at the disk with
a hex editor, and the boot loader is smaller without the decruncher.

## Fitting it in

Before anything is written, Copperhead checks that the program fits in chip RAM: 512K on an A500, 2M on an A1200.
A crunched program needs a little more, since it's unpacked from a staging area just above where it'll end up,
with a 4K stack of its own for the decruncher. If it doesn't fit, the build tells you by how much.

The disk itself holds 900,096 bytes after the boot block, so that's the upper limit for the (crunched) program.

## The boot block and how it loads

An Amiga floppy boots from its first two sectors, the boot block. Kickstart reads them, checks that they start with
`DOS` and that their checksum is right, and calls the code inside. Copperhead's boot loader fits in there with room
to spare, even with Shrinkler's decruncher on board. It:

1. Asks the trackdisk device, which Kickstart has kindly left open, to read your program from sector 2 onwards
   into memory: straight to the load address, or to the staging area if it's crunched.
2. Turns the drive motor off.
3. Unpacks the program to the load address, if it's crunched.
4. Clears the CPU caches on Kickstart 2.0 and later, which matters on an A1200 with its 68020.
5. Jumps to the load address.

From there it's all yours. Kickstart is still running when your program starts, so you can use it, or do what the
templates do and switch everything off and take the machine over.

If the read fails, the loader tells Kickstart the disk didn't boot, and you're back at the insert-disk screen.

The loader's source is `bootblock.s` in the `toolchain` module. It's copied into `build/boot/` together with
Shrinkler's decruncher for every build and assembled there. Copperhead then pads the result to 1,024 bytes and
works out the checksum the way Kickstart does.

## The disk

The ADF is a raw 880K image, 901,120 bytes: 80 cylinders, 2 heads, 11 sectors of 512 bytes. There's no file
system on it, just the boot block followed by your program, and zeros for the rest. That's a trackloader disk,
the way most demos and games were made: it boots fast and puts every byte of memory at your disposal.

The disk is written whole to a temporary file and then moved into place, so if a build fails the previous disk is
still there, untouched.

## Build & run

**Build & run** (`Ctrl+Shift+B`) does the same build and then sets the emulator running. It doesn't boot your disk
in it yet; for now, take the ADF to FS-UAE or WinUAE yourself:

```bash
fs-uae --amiga_model=A500 --floppy_drive_0=build/nightfall.adf
```

## When things go wrong

| You see | What it means |
|---|---|
| `make, cc not found; run sudo apt install build-essential` | The compilers for vasm and Shrinkler are missing. See [The toolchain](The-toolchain). |
| *Unexpected vasm source* | vasm's archive changed upstream. See [The toolchain](The-toolchain#when-vasm-changes-upstream). |
| `vasm stopped with exit code 1` | Your source has an error. Click *Build failed* in the status bar to go there. |
| `build/main.bin is … bytes, more than the … bytes of chip RAM the A500 has` | The program is too big for the target. |
| `program needs … bytes of chip RAM, A500 has …` | It's the crunched program plus its staging area that doesn't fit. Try a lower load address, or switch crunching off. |
| `payload … bytes exceeds disk capacity …` | The program is bigger than a floppy. |
| `build folder is a link` | `build/` points outside the project, which Copperhead won't write through. |
| `build cancelled` | You pressed *Cancel*. The previous disk is still there. |

Each step that runs a program gives up after two minutes (five for compiling a tool), so a stuck build never
hangs around forever.
