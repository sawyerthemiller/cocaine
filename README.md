<h1 align="center">cocaine</h1>

Runs old Mac programs on Apple Silicon Macs - PowerPC apps - the kind Rosetta 1
used to run - and 32 bit Intel apps (the kind macOS dropped in Catalina)

IT IS NOT a virtual machine, and there's no old system to boot... Cocaine loads
the program into an ordinary Mac process, translates its old CPU's code to
ARM64 as it goes, runs Apple's own Mac OS X 10.5 Leopard libraries and system
daemons alongside it, and answers their requests to the old kernel itself.
The guest system's screen appears in a window on your Mac.

![Marble Blast Gold running under cocaine](docs/first-marbleblast.png)

## What works

- **Apps with windows, on both CPUs -** Calculator, VLC 0.9.10, Transmission 1.54 and others run
  on Leopard's own window server, with the mouse, keyboard and scroll wheel.
- **Games -** Marble Blast Gold (both halves of the universal build) plays at
  60 frames a second with music and sound. GL Golf, Postal 2, Snes9x, Leopard's
  Chess, Halo Demo and Ghost Recon Demo run too - graphics and sound go to your
  Mac's own.
- **Sound -** VLC plays MP3s through your Mac's speakers.
- **Open and save -** apps use your Mac's own file picker.
- **Copy and paste -** text, pictures and files, both ways, while the cocaine
  window is open.
- **Disk images -** mount one on your Mac and old apps see it too, including
  installers that ask for a CD.
- **Internet -** apps use your Mac's connection.
- **Command line tools, shells and scripting languages -** from Leopard -
  `ls`, `bash`, `zsh`, Python 2.5, Perl, Ruby and the rest.
- **Classic Mac apps -** experimental - see [below](#classic-mac-apps).

### The window

- **Size -** the View menu has Actual Size, Integer Scale (sharp, whole pixels)
  and Fit - or press Command-1, 2 or 3.
- **Mouse -** press Command-Option-M to lock the mouse to a game, and again to
  let it go.
- **Low Latency -** also in the View menu - makes some games feel quicker. You
  can switch it while playing.

Closing the window ends the run

## The cocaine app

[Cocaine.app](https://github.com/sawyerthemiller/cocaine/releases) does the
setting up and running for you, in three tabs

- **Install -** downloads cocaine from GitHub and builds it, checks for
  updates and rebuilds, and imports Leopard from your install DVD image.
- **Keys -** takes the two SMC keys for Intel apps and keeps them in the
  system root, readable only by you.
- **Run -** pick an old app or drop one on it, choose Auto, PowerPC or
  Intel, and run it. Closing its window, or pressing stop, ends it. Kill All
  ends every cocaine process on your Mac.

The Run tab can also **integrate windows with macOS** - each of the app's windows
becomes a real Mac window, with its menus in your Mac's menu bar and its icon in
the Dock. It's experimental and off by default - turn it off again if an app
looks wrong.

When it opens it checks GitHub for a newer version of itself and asks before updating

It isn't signed by a registered developer, so the first time, control-click it and choose open (or run `xattr -dr com.apple.quarantine Cocaine.app`) 

It still needs the build tools below. You can build it yourself with `gui/build.sh`.

## What you need

- An Apple Silicon Mac with Xcode's command line tools, CMake and Ninja.
- A **Mac OS X 10.5 Leopard** retail install DVD image. It is universal, so it
  covers PowerPC and Intel at once.
- For **Intel apps with windows**, the two keys from an Intel Mac's SMC
  chip. Apple shipped a few of the Intel system's own programs encrypted,
  and the old kernel decrypted them with keys read from the hardware. Put the
  64 characters (`OSK0` then `OSK1`) in `sysroots/10.5/.cocaine/osk`, or in
  the `COCAINE_OSK` variable. They aren't in this repository and must stay
  out of it. Both keys must be correct: incorrect keys can make Leopard's
  login window and font server crash, leaving a blank screen. PowerPC apps
  need none of this, and a universal app runs its
  PowerPC half unless you ask for `--arch i386`.
- The programs to run. None come with this repository.

## Classic Mac apps

Experimental - cocaine can also try apps from before Mac OS X, both the 68k and
the PowerPC kind, with no Mac OS 9 needed. Some start, and a few games get as far
as playing, but expect missing pieces and don't count on any one app working.

They need a second build, which the launcher doesn't make for you. In your
cocaine folder (the Install tab shows where it is), run

```bash
cmake -S . -B build/classix -G Ninja -DCOCAINE_CLASSIX_EXPERIMENT=ON
cmake --build build/classix
```

Then pick the app in the Run tab as usual. 68k apps get a few settings of their
own there, saved for each app

- **Integrate windows and menus with macOS -** real Mac windows instead of the
  cocaine window. Some apps need this on for their dialogs to work.
- **Guest resolution -** the screen size the app thinks it has.
- **View size and scaling -** make it bigger without the app knowing - 1x to 5x,
  or Fit to fill your screen.
- **Interpolation -** how it's smoothed when it's bigger. Nearest Neighbor keeps
  the pixels sharp.

With integrate on, most of these are in the game's own menu too, while it runs.
macOS may ask for the microphone if an app records sound.

What works, what doesn't and which apps have been tried is in
[known gaps](.claude/skills/cocaine/known-gaps.md#classic)

## Building and running

<details>
<summary>Build and import Leopard</summary>

```bash
cmake -S . -B build -G Ninja
cmake --build build
sh tools/import-sysroot.sh /path/to/leopard-install-dvd.iso
```

</details>

The importer unpacks Leopard into `sysroots/10.5`

Then -

<details>
<summary>Run a program</summary>

```bash
export COCAINE_SYSROOT=$PWD/sysroots/10.5
./build/cocaine sysroots/10.5/Applications/Calculator.app
./build/cocaine "/path/to/Marble Blast Gold.app"
./build/cocaine --arch i386 /path/to/VLC.app
./build/cocaine sysroots/10.5/bin/ls -la /
```

</details>

A window titled "cocaine: Mac OS X 10.5" opens after a few seconds, once
Leopard's window server and login window have started. For an installer that
asks for a CD, mount its disk image on your Mac before you run it.

<details>
<summary>Environment variables</summary>

A few settings, as environment variables:

| Variable | What it does |
|---|---|
| `COCAINE_DISPLAY=1280x1024` | the guest's screen size (picked to fit your Mac's screen by default) |
| `COCAINE_UI_SCALE=2` | have Leopard draw everything bigger (1 by default - it was never finished, and can break apps) |
| `COCAINE_VIEWER_SCALE=fit` | how the window is sized - `actual` (default), `integer` or `fit` |
| `COCAINE_INTEGRATED=1` | integrate windows with macOS, as in the Run tab (experimental) |
| `COCAINE_GL_FPS=60` | the most frames a second games get (120 by default, 0 for no limit) - lower saves power |
| `COCAINE_GL_LOW_LATENCY=1` | start with Low Latency on |
| `COCAINE_WALLPAPER=/path/to/picture.jpg` | the desktop picture, a JPEG or PNG (`images/linen.jpeg` by default - `none` for Leopard's plain grey) |
| `COCAINE_MENU_LOGO=apple` | keep Apple's logo in the menu bar instead of cocaine's |
| `COCAINE_NO_VIEWER=1` | run without the window |

</details>

`cocaine --help` lists the command line options. The rest of the variables are in
[debugging](.claude/skills/cocaine/debugging.md#environment-variables)

## Tests

<details>
<summary>Run the tests</summary>

```bash
ctest --test-dir build --output-on-failure
```

</details>

Each test program runs translated and interpreted, and must match a
reference bit for bit, with a system root imported, real Leopard programs
and apps are tested on both CPUs too.

## Not yet

- Video in VLC, and QuickTime in Classic apps.
- File dialogs in Carbon apps - they answer cancel. iCloud Drive can't be picked from.
- The Dock and Finder - apps can't yet start other apps.
- Copy and paste of anything beyond text, pictures and files.
- Some networking - a few VPN and DNS setups don't work, and old browsers may not
  open modern secure sites.
- The tools `ps` and `top`.
- A Mac window for each guest window is still experimental - the usual way is one
  window for the whole guest screen.

<details>
<summary>Under the hood</summary>

The design, the history, every debugging switch and the full list of gaps are in [.claude/skills/cocaine/](.claude/skills/cocaine/SKILL.md)

```
src/cpu/          the PowerPC and Intel translators and interpreters
src/kernel/       the stand-in kernel: system calls, Mach messages, IOKit, signals, paths
src/session/      the stand-in for launchd, which starts Leopard's daemons
src/viewer/       the window showing the guest's screen
src/gl/ src/al/   src/audio/   OpenGL, OpenAL and Core Audio, done by your Mac's own
tools/            the system root importer, and tools for reading Apple's code
gui/              cocaine.app, the launcher (SwiftUI - gui/build.sh)
tests/            test programs and the suite
```

</details>

## License

GPL 3.0 or later - see [LICENSE](LICENSE)

Apple's Leopard files and the apps you run are not part of cocaine - you bring your own
