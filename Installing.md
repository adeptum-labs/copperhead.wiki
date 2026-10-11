# Installing

Copperhead runs on 64-bit Linux (x86_64) with a desktop, X11 or Wayland. It comes in three shapes: a DEB, an RPM
and a portable folder. All three carry their own Java runtime and their own copy of the browser engine the
interface is drawn with, so there's no Java to install and nothing to download when it starts.

There aren't any published releases yet, so for now you build the packages yourself. It's one command, see
[Building from source](Building-from-source):

```bash
mvn -Pinstaller install
```

The packages land in `desktop/target/dist/`:

| File | For |
|---|---|
| `copperhead_0.1.0_amd64.deb` | Debian 12 and 13, Ubuntu 22.04 and 24.04, and their relatives |
| `copperhead-0.1.0-1.x86_64.rpm` | Fedora 42 and its relatives |
| `Copperhead/` | Any of the above, without a package manager |

Those are also the systems CI installs Copperhead on and checks after every push, see
[Testing and CI](Testing-and-CI).

## DEB and RPM

Install the file with your package manager, which pulls in the libraries the browser engine needs (GTK 3, NSS,
ALSA, a handful of X libraries):

```bash
sudo apt install ./copperhead_0.1.0_amd64.deb      # Debian and Ubuntu
sudo dnf install ./copperhead-0.1.0-1.x86_64.rpm   # Fedora
```

Copperhead goes into `/opt/copperhead` and puts itself in the Development section of your desktop's menu. You can
also start it from a terminal with `/opt/copperhead/bin/Copperhead`, which is handy if you want to see what it
logs. On a system without a desktop menu the install still succeeds; it just tells you there's no menu entry.

Removing it is the usual `sudo apt remove copperhead` or `sudo dnf remove copperhead`. Your preferences, the tools
it built and your projects stay where they are; see [Preferences and folders](Preferences-and-folders) if you
want those gone too.

## The portable folder

`desktop/target/dist/Copperhead` is the whole studio in one folder. Copy it wherever you like (a path with spaces
in it is fine) and run `Copperhead/bin/Copperhead`. It doesn't pull in anything by itself, so your system needs
the browser engine's libraries already. If Chrome or Chromium runs on your machine, they're there.

## For the first disk build

To build a disk, Copperhead compiles vasm and Shrinkler from source the first time, so it wants `make`, `cc` and
`c++`:

```bash
sudo apt install build-essential          # Debian and Ubuntu
sudo dnf install gcc gcc-c++ make         # Fedora
```

If they're missing you'll be told when you first build, so there's no need to do this up front. More in
[The toolchain](The-toolchain).

## Wayland

On a Wayland desktop Copperhead runs through Xwayland, which keeps the interface drawn inside its own window. If
you're curious, `--window-system wayland` (or `auto`) lets the browser engine talk Wayland itself, but then it
opens a separate window of its own, so the default is the better choice for now.

## Only one at a time

Starting Copperhead while it's already running brings the running window to the front instead of opening a second
one.
