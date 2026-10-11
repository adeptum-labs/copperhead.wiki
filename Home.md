# Copperhead

![The Copperhead studio](images/studio.png)

Copperhead is an Amiga demo and game studio for Linux. The idea is simple: everything you need to make something
for an A500 or an A1200, in one window. Write your 68000 assembly, paint sprites, shape the palette and the copper
list, step through the debugger, lay the parts of your demo out on a timeline, and press a button to get a disk
that boots.

It's early days, so here's where things stand. Projects, the source editor and building disks are real and work
well: vasm assembles your code, Shrinkler crunches it, and out comes a bootable 880K trackloader disk. The sprite
editor, the palette, the debugger, the emulator and the timeline are there so you can see where it's going, but
they still run on sample data, and the disk isn't booted in the built-in emulator yet.

## Using Copperhead

- [Installing](Installing): the DEB, the RPM and the portable folder.
- [Getting started](Getting-started): your first project and your first disk.
- [The studio](The-studio): a tour of the window, the tools and the keyboard shortcuts.
- [Projects](Projects): what's in a project folder and the project file.
- [Building a disk](Building-a-disk): what a build does and how the disk boots.
- [The toolchain](The-toolchain): how vasm and Shrinkler are fetched, built and trusted.
- [Preferences and folders](Preferences-and-folders): where Copperhead keeps its things.

## Working on Copperhead

- [Building from source](Building-from-source): Maven, the profiles and the editor bundle.
- [Architecture](Architecture): the modules and how the interface works.
- [Testing and CI](Testing-and-CI): the test layers and the GitHub Actions workflows.

## Licence

Copperhead is © 2026 Adam Waldenberg and Adeptum AB, and licensed under the GNU General Public License, version 3.
