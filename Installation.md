# Installation

VPinFE runs on Linux (Intel and ARM), Windows and macOS (Apple silicon).  You download it, unpack it and start it.  There is no installer to run.  Removing it is deleting its folder, plus the folders that hold what you set, which [File-Locations](File-Locations) lists.

## What you need

- Visual Pinball 10.8.0, or a recent 10.8.1 prerelease.  Builds called 10.8.1 are nightlies, so take a current one.  VPinFE starts Visual Pinball to play a table, and [Setup](Setup) asks where it is.  It does not install Visual Pinball for you.
- Google Chrome, if you take the slim build below.
- On Windows, a Visual Pinball install in the standalone folder layout.
- Your games on this computer or on a share it can reach.  Setup asks for the folder.

## Choose a build

Each release comes in two builds for every platform, and the file name says which: `vpinfe-` and the version, then `linux-x64`, `linux-arm64`, `win-x64` or `macos-arm64`, with `-slim` added for the slim build.

| Build | What it is |
|---|---|
| Slim | Smaller.  Uses the Google Chrome already on your computer.  Recommended. |
| Full | Larger.  Carries a Chromium of its own, so it needs no browser installed. |

The difference is only the browser the frontend's windows open in.  Everything else is the same.  A full build uses its own Chromium unless you point **Browser Program** elsewhere, as [Settings](Settings) describes.  That field, on **Settings > Frontend > Browser**, shows the browser VPinFE would use until you set one.  Pick slim if Chrome is on the computer already, because Chrome plays the H.264 video that most shared media is made of.  Pick full if the computer is a cabinet you would rather not install anything else on.

## Download

Take the release for your platform from [Releases](https://github.com/superhac/vpinfe/releases).  Unpack the zip anywhere you can write to.  The folder you unpack is the program, so put it somewhere it can stay.

On Arch Linux and its relatives, VPinFE is in the AUR as [vpinfe](https://aur.archlinux.org/packages/vpinfe).  That package adds the desktop entries, so it starts from your application menu and updates with the system.

## Start it

| System | How |
|---|---|
| Linux | Unpack the release, open a terminal in the folder and run `./vpinfe`. |
| Windows | Unpack the release and double-click `vpinfe.bat`.  From a terminal, run `vpinfe.bat` in the folder.  Always use the batch file; starting it any other way causes window focus problems. |
| macOS | The zip holds a disk image.  Open it and drag VPinFE to Applications.  Apple has not notarized the app, so macOS asks you to allow it before it will open.  A community [written guide](https://www.majorfrenchy.com/blog/2026/03/05/vpinfe-macos/) and a [video](https://www.youtube.com/watch?v=YD4eZIqHypw) walk through it. |

<!-- SCREENSHOT installation-mac-allow.png | the macOS prompt that asks to allow the unsigned app -->

## The Console

The first time VPinFE starts, it opens the Console on [Setup](Setup).  Setup asks how you play, how the Console should look, which screen is which on a cabinet, your controls, which Visual Pinball to run and where your games are.  It takes a few minutes, and everything it sets can be changed later under [Settings](Settings).

Afterwards, you reach the Console from a browser.  The terminal prints the address as it starts:

```
NiceGUI ready to go on http://localhost:8001, and http://192.168.1.228:8001
```

Open that address on this computer, where `http://localhost:8001` is the default, or on any other computer or mobile device on your network.  [The-Console](The-Console) explains what is there.

## Reaching it from another computer

VPinFE starts three listeners.

| What | Address | Why |
|---|---|---|
| Console, remote and API | Every interface, port 8001 | So you can run a cabinet from a computer or a mobile device |
| Theme server | This computer only unless you change **Theme Server Address**, port 8000 | Serves themes and table media to the frontend windows |
| WebSocket bridge | This computer only, port 8002 | How the frontend windows talk to VPinFE |

Port 8001 is the one a browser on another computer needs.  If a computer on your network cannot open it, the firewall on the computer running VPinFE is the usual reason, so allow port 8001 there.  A cabinet that reads its library from this computer also needs the theme server, which means setting **Theme Server Address** to 0.0.0.0 and allowing port 8000.  [Several-Machines](Several-Machines) explains it.  The WebSocket bridge stays on this computer.  The Console has no sign-in, so keep it on a network you trust.  To make it answer this computer alone, set **HTTP Address** to 127.0.0.1 under **Settings > VPinFE > Network**.

## Keeping your settings somewhere else

By default VPinFE keeps what you set in the folder the operating system gives that kind of file.  To keep everything in one folder of your choice, such as a portable copy or a separate profile, set the `VPINFE_CONFIG_DIR` environment variable or start VPinFE with `--configdir` and the folder.  If you set both, the environment variable wins.  [Command-Line-Options](Command-Line-Options) lists the rest of the options.

## If videos will not play

Most shared videos are H.264, and a Chromium without it cannot play them.  Open **Settings > Frontend > Browser** to see what the browser VPinFE uses can play.  **Browser Program** on that page shows which browser it is.  If it cannot play H.264, install Google Chrome and press **Use Google Chrome**, or set **Browser Program** to the one you want.  [Troubleshooting](Troubleshooting) has the other fixes.

<!-- SCREENSHOT installation-browser-page.png | Settings > Frontend > Browser showing Plays and Doesn't play -->

## Jobs people do here

To try VPinFE without touching your real settings, start it with `--configdir` and a new folder.  Delete the folder afterward.

To move to a new computer, unpack the release there, then bring your settings across as [Backing-Up-and-Moving](Backing-Up-and-Moving) describes.

To update to a new release, read [Upgrading](Upgrading) first.

## When something looks wrong

- The Console is not at the address you expected.  Read the line the terminal printed when VPinFE started.
- Another computer cannot open the Console.  Check the firewall on the computer running VPinFE for port 8001, and that **HTTP Address** under **Settings > VPinFE > Network** is not 127.0.0.1.
- On Windows the frontend's windows lose focus.  Start it from `vpinfe.bat`, not from the program directly.
- macOS refuses to open it.  The app is not notarized, so follow the written guide above to allow it.
- The frontend opens with no picture or no video.  See "If videos will not play" above.
