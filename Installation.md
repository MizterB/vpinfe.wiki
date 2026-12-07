# Installation

VPinFE is the center of your virtual pinball experience: it lists your tables and starts the one you pick, and it comes with the Manager, its library and settings pages in your browser, for looking after everything behind them.  It runs on Linux (Intel and ARM), Windows and macOS (Apple silicon).  You download it, unpack it and start it.  There is no installer to run.  Removing it means deleting its folder, plus the folders that hold what you set, which [File Locations](File-Locations) lists.

## What you need

- Visual Pinball 10.8.0, a recent 10.8.1 prerelease, or Visual Pinball 10.9.  Builds called 10.8.1 are nightlies, so take a current one.  VPinFE starts the Visual Pinball you already have to play a table and [Setup](Setup) asks where it is, but it does not install Visual Pinball for you.
  - Get Visual Pinball to start a table on its own first, because a table that will not start from Visual Pinball will not start from VPinFE either.
- Google Chrome, if you take the slim build below.  A Mac does not need it for the frontend, which is drawn by the WebKit that comes with macOS.
- On Windows, a Visual Pinball install that uses the standalone directory structure.
- Your games on the device you install VPinFE on, or on a share it can reach.  Setup asks for the folder.

## Choose a build

Each release comes in two builds for every platform.  The file name says which: `vpinfe-` and the version, then `linux-x64`, `linux-arm64`, `win-x64` or `macos-arm64`, with `-slim` added for the slim build.

| Build | What it is |
|---|---|
| Slim | The smaller download.  Uses the Google Chrome already on your device.  Recommended. |
| Full | The larger download.  Carries a Chromium of its own, for a device with no Chrome on it. |

The two differ only in the browser the frontend's windows open in.  Everything else is the same.  On a Mac the frontend's windows are drawn by WebKit, which macOS already has, so the choice matters only if you switch **Engine** to Chrome on [Browser](Settings-Browser#engine).

Most shared table videos use the H.264 format, and both Chrome and the Chromium inside the full build play it.  HEVC video does not play in either.  A device with Chrome installed can take the slim build, the smaller download.  Take the full build for a device that has no Chrome and will not get one.

What the full build does depends on the system:

- On Linux, and on a Mac set to Chrome, it uses a Chrome or Chromium it finds installed, ahead of its own.
- On Windows it uses its own Chromium until you set **Browser Program** to Chrome.

**Browser Program**, on **Settings > Frontend > Browser**, shows the browser VPinFE would use until you set one.  [Browser](Settings-Browser) covers the page.

On Ubuntu, a Chromium installed from the Snap store is sandboxed, which stops it opening VPinFE's windows.  Chrome from Google is the way round it.  [Troubleshooting](Troubleshooting) has the details.

## Download

Take the release for your platform from [Releases](https://github.com/vpinfe/vpinfe/releases) and unpack the zip anywhere you can write to.  The folder you unpack is the program, so put it somewhere it can stay.

On Arch Linux and its relatives, VPinFE is in the AUR as [vpinfe](https://aur.archlinux.org/packages/vpinfe).  That package adds the desktop entries, so it starts from your application menu and updates with the system.

## Start it

| System | How |
|---|---|
| Linux | Unpack the release, open a terminal in the folder and run `./vpinfe`. |
| Windows | Unpack the release and double-click `vpinfe.bat`.  From a terminal, run `vpinfe.bat` in the folder.  Always use the batch file.  Starting it any other way causes window focus problems. |
| macOS | The zip holds a disk image.  Open it and drag VPinFE to Applications, then read [On a Mac](#on-a-mac) below.  A community [written guide](https://www.majorfrenchy.com/blog/2026/03/05/vpinfe-macos/) and a [video](https://www.youtube.com/watch?v=YD4eZIqHypw) walk through it too. |

### On a Mac

VPinFE for Mac is signed and notarized, so it opens like any other app.  Drag it to Applications, open it from there and it starts.  Open it from Applications rather than from the disk image, because that is the copy it can update.

If another VPinFE is already running, close it first.  A second copy quietly exits, so it can look as if nothing happened.  If it still does not start, [Getting Help](Getting-Help) covers what to send.

On Linux, if the shell says permission denied, the unzip dropped the executable bit.  Run `chmod +x vpinfe` in the folder and start it again.

To run VPinFE without the frontend's windows, start it with `--headless`.  It runs the Manager and its services only, which suits a device that looks after the library or one you reach from another device.  The **Power** menu in the Manager offers **Open the Frontend** while the windows are closed, and **Close the Frontend** and **Restart the Frontend** while they are open, so the windows can still be opened when you want them.  To have a device start this way every time, choose **Open the Manager** or **Run in the Background** for **When VPinFE Starts** on [This Device](Settings-This-Device#startup).  [Shutdown and Reboot](Shutdown-and-Reboot) covers the menu and [Command Line Options](Command-Line-Options) the option.

VPinFE has no start-at-boot switch of its own.  A device that should start when the power comes on starts it from the system's startup applications, pointing at `vpinfe` on Linux or `vpinfe.bat` on Windows.

## The Manager

The first time VPinFE starts, it opens the Manager on [Setup](Setup).  Setup asks how you play, how the Manager should look, which screen is which on a cabinet, your controls, which Visual Pinball to run and where your games are.  It takes a few minutes, and you can change every answer later under [Settings](Settings).

After that you reach the Manager from a browser.  The terminal prints the address as VPinFE starts:

```
VPinFE ready to go on http://localhost:8001, and http://192.168.1.50:8001
```

Open that address on the VPinFE device (`http://localhost:8001` by default), or on any other device on your network.  [The Manager](The-Manager) is the tour.

## Reaching it from another device

Port 8001 is the one a browser on another device needs.  If a device on your network cannot open it, the firewall on the VPinFE device is the usual reason.  Allow port 8001 there.

VPinFE listens on two ports:

- Port 8001 is the Manager, the Remote, the API, and the themes and table media the frontend windows load, on every interface, so you can run VPinFE from another device.
- Port 8002 is how the frontend windows talk to VPinFE.  It stays on the VPinFE device.

Another device signs in to the Manager once, with a code that shows on the VPinFE device, so keep it on a network you trust.  To make it answer the VPinFE device alone, set **Reachable From** to This Device Only under **Settings > VPinFE > Network**.  [Signing In](Signing-In) explains the code, and [Security](Security) covers the rest.

If VPinFE will not start, a copy that never closed may still be holding port 8001.  Close that one first.

## Keeping your settings somewhere else

By default VPinFE keeps what you set in the folder your operating system gives that kind of file.  To keep everything in one folder of your choice, such as a portable copy or a separate profile, set the `VPINFE_CONFIG_DIR` environment variable or start VPinFE with `--configdir` and the folder.  If you set both, the environment variable wins.  [Command Line Options](Command-Line-Options) lists the rest.

That is also the way to try VPinFE without touching your real settings: start it with `--configdir` and a new folder, and delete the folder afterward.

## If videos will not play

Open **Settings > Frontend > Browser** to see what the browser VPinFE uses can play.  **Browser Program** on that page names the browser.  A Mac drawing the frontend with WebKit, the default, has no **Browser Program**: that section is there only when **Engine** is **Chrome**.  If it cannot play H.264, install Google Chrome and press **Use Google Chrome**, or set **Browser Program** to the browser you want.  [Troubleshooting](Troubleshooting) has the other fixes.

![Settings > Frontend > Browser showing Plays and Doesn't play](images/installation-browser-page.png)

## Moving and updating

To move to a new device, unpack the release there, then bring your settings across as [Backing Up and Moving](Backing-Up-and-Moving) describes.  To update to a new release, read [Upgrading](Upgrading) first.  VPinFE can also update itself from [Devices](Devices) on Windows, Linux and macOS.  On a Mac it must be in Applications to do that.

## When something looks wrong

- The Manager is not at the address you expected.  Read the line the terminal printed when VPinFE started.
- Another device cannot open the Manager.  Check the firewall on the VPinFE device for port 8001, and that **Reachable From** under **Settings > VPinFE > Network** is not This Device Only.
- On Windows the frontend's windows lose focus.  Start it from `vpinfe.bat`, not from the program directly.
- macOS refuses to open it.  The app is signed and notarized, so it opens without a prompt.  Open it from Applications and not from the disk image, and close any other VPinFE that is running, as [On a Mac](#on-a-mac) describes.
- The frontend opens with no picture or no video.  See "If videos will not play" above.
