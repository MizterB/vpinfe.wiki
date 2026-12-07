# Browser

The frontend is a web page, and VPinFE shows it in a web browser it opens for you, one window per screen.  **Browser** is where you choose that browser, check that it plays your tables' videos, and change the flags it starts with.  On a Mac it is also where you choose the engine that draws the windows.  It is a page of [Settings](Settings), under **Frontend**.

| If | Go to |
|---|---|
| On a Mac, you want Chrome instead of WebKit, or WebKit back | [Engine](#engine) |
| The frontend's videos are black | [Do the videos play](#do-the-videos-play) |
| On Linux, function keys do nothing, focus is odd or full screen will not let go | [Leave Out](#leave-out) |
| You want to see exactly how the windows are started | [Effective Options](#effective-options) |

![Settings > Frontend > Browser with the Video and Audio rows and Effective Options in Breakdown view](images/settings-browser.png)

Most installs never touch it.  A change takes effect when the windows reopen, and nothing here applies to a window that is already open, so close the frontend and open it again, or restart VPinFE.

## Engine

**Engine** is on a Mac only.  Every other system draws the frontend with Chrome and has no choice to make, so there is no **Engine** row and the rest of this page is all there is.

![Settings > Frontend > Browser on a Mac, with the Engine row set to WebKit](images/settings-browser-engine.png)

On a Mac you have two choices.

| **Engine** | What it is |
|---|---|
| **WebKit** | The web engine that comes with macOS.  It is the default and the one VPinFE recommends.  Chrome does not need to be installed. |
| **Chrome** | The browser the other systems use.  Choose it if you want Chrome's options below, or something about your setup works better there. |

While **Engine** reads **WebKit**, it is the only section on the page.  Choose **Chrome** and the **Chrome** section comes up under it with the rest of this page: the video and audio chips, **Browser Program** and the options.  Choose **WebKit** again and it goes away.  The page redraws as soon as you change the engine, and the windows take it up when they reopen.

Where VPinFE names the browser in use, as it does on [Devices](Devices), WebKit reads "WebKit, macOS" and the version of macOS.  There is no program to point at and nothing to install, so the page offers no **Use Google Chrome** button for it.

If you have set your own game pad buttons on [Controls](Controls), changing the engine asks first.  The question is **Change the engine?** and it says your game pad buttons may do something else under the engine you picked, because the two engines can number a pad's buttons differently.  The choices are:

- **Switch anyway** changes the engine and leaves your buttons as they are.
- **Switch and open Input** changes the engine and takes you to the Input page to check them.
- Cancel leaves it as it was, and the dialog says which engine that is.

The question is only asked when you have buttons of your own.  A player who is still on the defaults switches without being asked.

Everything below is the **Chrome** section.  It shows on every system except a Mac that is using WebKit.

## Do the videos play

The **Video** and **Audio** rows say what the frontend's browser can play, with one chip for each format.  The browser reports this itself when the frontend opens, so until a frontend has opened with the browser now chosen, the chips are gray and a line under **Video** says "Not checked yet, filled in when the frontend next opens".  Open the frontend once and come back.

Nearly every shared table video is H.264.  That is the chip to look at first.

| A chip is | It means |
|---|---|
| Green | The browser plays that format. |
| Amber, dashed | The browser does not play it. |
| Red | The browser plays no video at all, and this is one of the two formats it needed, H.264 or VP9. |
| Gray, dashed | No frontend has opened with this browser yet. |

**Video** lists H.264, HEVC, VP9 and AV1.  **Audio** lists AAC, MP3, Vorbis and Opus.  Hover a chip for the browser and how long ago it was checked.  A report belongs to one browser, so choosing another sends the chips back to gray.

When the browser cannot play your videos, a line at the top of the page says so and what to do.  There are three:

| The line says | It means |
|---|---|
| "Most shared videos won't play in this browser" | It plays VP9 but not H.264. |
| "This browser can't play video" | It plays neither. |
| "VPinFE found no browser" | There is no browser to start. |

On [Devices](Devices), each device's row carries the same warning as a chip: "No H.264", "Can't play video" or "No browser".

### If the line says most shared videos won't play

Google Chrome is the fix.  If Chrome is installed on this device and is not the one in use, a button **Use Google Chrome** appears beside the problem.  Press it, then reopen the frontend.  A notice with **Undo** on it for eight seconds says it is done, and **Undo** restores what **Browser Program** held before.  If saving fails, you get the reason.

If Chrome is not installed, the line says how to get it.

- On macOS, install Google Chrome in Applications, and VPinFE uses it from then on.  This applies when **Engine** is **Chrome**; under **WebKit** the frontend does not use it.
- On Linux, where VPinFE has a browser of its own, install Google Chrome and VPinFE uses it from then on.
- Anywhere else, install Google Chrome, then set **Browser Program** to it.

The other fix is to record this device's media as VP9, which the browser does play.  A link to Recording appears under the problem for that.  Use it when you would rather keep the browser you have.

### If the line says the browser can't play video, or finds no browser

"This browser can't play video" means the frontend cannot play any video with this browser.  The fix is a different browser, and Google Chrome is the one the page offers.  "VPinFE found no browser" says to install Google Chrome, or set **Browser Program** to the browser you want.

## Browser Program

**Browser Program** is the browser the frontend's windows open in.  Press the folder button to browse for a program, or type a full path.

Until you set one, the field shows the browser VPinFE would use, in a quieter ink than a path you typed.  Hover it and the second line says whose it is: "Bundled with VPinFE" for the browser that comes with VPinFE, or "Found on this device" for one it found installed.  Nothing is saved while the field shows it, and VPinFE chooses again each time the windows open.

A path of your own shows in the full ink, with a dot before it and a button after it that resets the choice.  Hover the path and its second line reads "Changed from" and the browser VPinFE would use.  Pressing that button, or typing that browser's path, clears the setting, so VPinFE keeps choosing for you.

What VPinFE chooses when you have not set one, in the order it tries:

| System | Order |
|---|---|
| **Windows** | The browser that comes with VPinFE, Google Chrome (from Program Files, or the user's own programs folder), then Chromium.  Microsoft Edge is not used. |
| **macOS** | Google Chrome, then Chromium, in Applications; the same two in your own Applications folder; then the browser that comes with VPinFE. |
| **Linux** | `chromium`, `chromium-browser`, `google-chrome` and `google-chrome-stable` from the search path, in that order, then the browser that comes with VPinFE. |

A path you type is used as written.  `~` works, and on macOS a `.app` is taken to be the program inside it.  Clear the field to go back to the automatic choice.

## Chrome options

Chrome is started with a list of flags, each written `--name` or `--name=value`.  The frontend has a list of its own.  You can leave some out and add some of your own, and **Effective Options** at the foot shows what comes of it.  If you have never needed a flag, you do not need this section.

### Default Options

On by default.  These flags make the frontend a full-screen display with autoplay and no Chrome prompts, instead of a browser window.

| Flag | What it does |
|---|---|
| `--kiosk` | Kiosk mode: full screen, with no address bar or window frame.  See Leave Out below for its cost on Linux. |
| `--start-maximized` | The window fills its screen when it opens. |
| `--no-first-run` | Skips Chrome's first-run welcome. |
| `--noerrdialogs` | Hides Chrome's error dialogs. |
| `--disable-infobars` | Hides the information bars across the top of a page. |
| `--disable-session-crashed-bubble` | Hides the restore bubble Chrome shows after a crash. |
| `--disable-restore-session-state` | Does not reopen what was open last time. |
| `--disable-background-networking`, `--disable-component-update`, `--disable-default-apps` | Together they stop Chrome starting its own updater. |
| `--log-level=3` | Quiets Chrome's own log. |
| `--disable-background-timer-throttling`, `--disable-backgrounding-occluded-windows`, `--disable-renderer-backgrounding`, `--disable-background-media-suspend` | Stop Chrome slowing or freezing the frontend when another program's window takes focus and covers it. |
| `--disable-features=CalculateNativeWindowOcclusion,PreloadMediaEngagementData,MediaEngagementBypassAutoplayPolicies` | Turns off Chrome's check for a covered window, and two features that can block a page's audio. |
| `--disable-hang-monitor` | Turns off Chrome's hang monitor, the one that offers to kill a page that stops answering. |
| `--disable-ipc-flooding-protection` | Turns off the limit on how fast the page may send messages to the rest of Chrome, which a busy frontend can hit. |
| `--disable-gpu-process-crash-limit` | Removes Chrome's limit on graphics process crashes. |
| `--ignore-gpu-blocklist` | Lets Chrome use hardware graphics (GL) for the frontend even on a card it distrusts. |
| `--no-sandbox`, `--disable-gpu-sandbox` | Run without Chrome's security sandbox.  Set so a gamepad keeps its connection to the page (the Gamepad API) after focus moves to another window on Linux. |
| `--autoplay-policy=no-user-gesture-required` | Video and sound start without anyone pressing anything. |
| `--test-type` | Hides the warning bar Chrome shows when started with an unsupported flag. |
| `--password-store=basic` | On Linux only: stops Chrome asking GNOME's keyring for a password.  A device that signs in by itself has no one to answer it. |

Turn **Default Options** off to hand the whole list to **Additional Options**.  Only the flags that position each window remain, so every window still opens in the right place, but the frontend is an ordinary windowed page.

### Always present

Whether defaults are on or off, each window is started with the flags that put it where it belongs.  They are not on the list above and cannot be left out.

- `--app=` with the address of the page, so the window has no tabs.
- `--window-name=` and `--class=`, each `vpinfe-` followed by the window's name.
- `--window-position=` and `--window-size=`, for the screen the window is for.
- `--user-data-dir=`, a fresh temporary profile each launch, so nothing from an earlier run carries over.
- `--lang=`, the language the frontend is in.
- `--mute-audio` on every window except the controller, so only one window makes sound.

### Leave Out

**Skip** drops built-in flags you do not want.  Pick a flag in the list and VPinFE stops using it.  The placeholder reads "Nothing left out".  You can only use it while **Default Options** is on, since otherwise there is nothing to leave out.

When would you use it?  Mostly for one reason on Linux: `--kiosk`.  Kiosk mode makes the windows full screen with nothing around them, and the desktop then decides how such a window takes focus and handles keys.  The result can be function keys that Chrome will not take, Alt+Tab or clicks on another program acting oddly, or full screen and focus that misbehave when something else overrides them.

Leave out `--kiosk` and the windows behave more like ordinary program windows, so the desktop treats them in the usual way.  Reopen the windows and try the keys again.  If that is not the cause, remove `--kiosk` from the list so it is used again.

The other reason is a flag that does not suit your hardware, such as `--ignore-gpu-blocklist` on a card that misbehaves with it.  Leave out the one you suspect and leave everything else alone.

A flag is left out by its name, the part before `=`.  Leave Out cannot remove the always-present flags above.

### Additional Options

Flags added after the defaults.  A wrong option can stop the browser starting.  Where one sets the same option, yours is used.  For example, `--ozone-platform=x11` makes Chrome use X11 on a Linux desktop that runs Wayland, which lets VPinFE place the windows on GNOME and KDE Plasma.  The **Use XWayland** button on [Screens](Screens) adds it for you.

Type flags separated by spaces or on separate lines.  A value with a space in it goes in quotes: `--user-agent="Cabinet Frontend"`.  A `#` is part of the text, not a comment, and a line break counts as a space.

What you add goes after the defaults.  Where an option has the same name as one before it, Chrome is given both and uses the later one, so yours wins.

### Effective Options

**Effective Options** is what Chrome is started with, as it will be on the next start.  It is the main window's list.  The others differ in position, size, name and the muting, and the values that differ show as placeholders such as `<url>` and `<x>,<y>`.

Choose **Result** or **Breakdown**.  The choice is remembered.

- **Result** is the list of flags.
- **Breakdown** is the same list with a mark on the lines that are not a plain default.

| Mark | Meaning |
|---|---|
| "Set for each window" | A flag that positions or names the window, or `--lang`, which VPinFE sets itself. |
| "Yours" | You added it.  Inside the `--disable-features` line it marks the features you added. |
| "Replaced by yours" | A default, or a window flag, that an option of yours with the same name follows.  Chrome still receives it, and yours comes later and wins. |

**Copy** puts the options on the clipboard.  Use it to paste the list into a bug report or to compare with another device.

## When a flag goes wrong

The page checks the quoting and the window flags.  Chrome decides the rest, and it does not tell the page when it ignores a flag.

- A flag that changes how Chrome shows graphics, such as a graphics or platform option, can leave a window blank, black or not shown.
- A window that cannot be launched logs "Could not launch the" and the window's name.  The other windows still open.
- A path that does not exist is logged as "Chromium binary not found:", and the page says "VPinFE found no browser".

When a window will not come up, return the page to a known state: clear **Additional Options**, turn **Default Options** on and clear **Skip**.  Close and reopen the frontend.  Then add your changes one at a time.  The frontend logs "Frontend browser:" once per browser and state, with a warning when there is a problem.  See [Logs](Logs).

## When something looks wrong

- The frontend does not start after you changed anything here.  Read **Effective Options** for a flag you added, and remove it.  Then check **Browser Program** points at a program that is there.
- The chips stay gray for a long time.  The frontend has not opened since the browser changed, or it opened and could not report.  Open the frontend.
- The page says "Most shared videos won't play in this browser".  The videos on your tables cannot play.  Use Chrome, or record in VP9.
- A flag you added does nothing.  Look for "Replaced by yours" and "Yours" in the breakdown.  If yours is `--disable-features`, it is folded into the VPinFE line.  If Chrome ignores it, the page cannot see that.
- A flag you left out is still there.  **Skip** removes defaults by name and does not touch the always-present flags or flags you added.
- **Skip** will not take a choice.  **Default Options** is off.
- A window opens on the wrong screen or at the wrong size.  Look for "Replaces what positions each window" and remove the option it names.
- Function keys or focus act strangely on Linux.  See **Skip** above, and [Troubleshooting](Troubleshooting).

## Less common cases

- On **Video** and **Audio**: if the page says "Could not read what the browser plays", the Manager could not get the report from VPinFE.  Look in [Logs](Logs).
- On **Browser Program**:
  - On Linux, a Chromium that came from your distribution is picked before Chrome, so installing Chrome changes nothing while that Chromium is there.  Set **Browser Program** to the Chrome you want.
  - When VPinFE finds no browser, the field reads "Not found".  Hover it for what to do.  A slim build has no browser of its own.
  - If a path you type has nothing there, VPinFE does not look elsewhere: the page says "VPinFE found no browser" and the log says the path was not found.
- On **Skip**:
  - Leaving out `--disable-features` removes the whole long line, not one of the three features in it.  To drop one feature, leave the line out and add your own with the features you want.
  - If the saved list holds a flag VPinFE does not have, the picker keeps it labeled "{option} (not a VPinFE option)", so you can see it and remove it.
- On **Additional Options**:
  - An added `--disable-features` is handled differently from the rest.  Chrome keeps only the last of them, so an added one would wipe out the defaults' list.
    - VPinFE adds your features to its own line instead, and marks them "Yours" in the breakdown.
    - If **Default Options** is off, or `--disable-features` is left out, your line is used as written.
    - An added `--enable-features` is a plain added option.
  - An added option with the same name as a flag that positions a window replaces it, and the page says so: "Replaces what positions each window: {options}".  A window in a place of your choosing instead of the one set up in Displays can break the layout, so treat that line as a prompt to check.
  - A quote that is never closed makes none of the added options usable.  The page says "Unmatched quote - none of these are used".  The defaults are unaffected, and the frontend starts anyway.  The message in the log names which setting the bad value came from, **Additional Options** or **Skip**.
