# Browser

The frontend is a web page, and it is shown in a web browser that VPinFE opens for you, one window per screen.  **Browser** is where you choose which browser that is, see whether it can play the videos your tables use, and change the flags it is started with.  It is on Settings under Frontend.  Back to [Settings](Settings).

Most devices never need this page.  You come here for one of three reasons: the page tells you the browser cannot play your videos, the frontend's windows misbehave and you want to see exactly how they are started, or you need one extra flag for your graphics setup.

<!-- SCREENSHOT settings-browser.png | Settings > Frontend > Browser with the status block and Effective Options in Breakdown view -->

The note at the top reads "The frontend's browser and its starting flags. Wrong flags stop it starting. Changes take effect when the windows reopen."  Nothing on this page applies to a window that is already open.  Close the frontend and open it again, or restart VPinFE.

## The status block

The first thing on the page is the **Browser** row.  It says what the frontend's browser is and what it can play.  The browser reports this itself, from inside the controller window, when the frontend opens.  Until a frontend has opened with the browser now chosen, there is nothing to report.

| What the row shows | Meaning |
|---|---|
| A chip "Not checked yet" | No frontend has opened with this browser.  Hover: "Checked when its frontend next opens". |
| The browser's name | It played H.264 video, which is what nearly every shared table video uses.  Three more rows follow. |
| A chip "No H.264" | It cannot play H.264 but can play VP9.  Hover: "Most shared videos won't play in this browser". |
| A chip "Can't play video" | It plays neither.  Hover: "This browser can't play video". |
| A chip "No browser" | VPinFE found no browser to start.  Hover: "VPinFE found no browser". |

Once the browser has reported, three more rows appear under the name.

- **Plays** lists the formats it plays, out of H.264, HEVC, VP9, AV1, AAC, MP3, Vorbis and Opus, or "None".
- **Doesn't play** lists the ones it does not, when there are any.
- **Checked** says how long ago it looked, such as "5 minutes ago".  Hover for the exact time.

A report belongs to one browser.  If you choose another browser the old report is set aside and the row goes back to "Not checked yet" until the frontend opens again.

### When there is a problem

A chip other than "Not checked yet" is followed by what is wrong and what to do.

**No H.264**.  The line says what is missing.  If Google Chrome is installed on this device and is not the one in use, the next line reads "Google Chrome is installed on this device, and plays them" and a button, **Use Google Chrome**, sits beside it.  Hover: "Uses Chrome the next time the frontend windows open. You can undo this after."  Pressing it sets **Browser Program** to Chrome and shows a toast, "Using Google Chrome", with **Undo** on it for eight seconds.  Undo puts back what **Browser Program** held before, blank or a path.  The change applies when the windows next open.  Chrome is then the browser in use, so the problem line and the button go, and the row reads "Not checked yet" until the frontend opens with it.  If saving fails, a message reads "Could not change the browser" with the reason beneath it.

If Chrome is not installed, the line says how to get it.

- On macOS: "Install Google Chrome in Applications, and VPinFE uses it from then on"
- On Linux, where VPinFE has a browser of its own: "Install Google Chrome, and VPinFE uses it from then on"
- Anywhere else: "Install Google Chrome, then set Browser Program to it"

Under any of these, a No H.264 browser also gets the line "Or record this device's media as VP9, which it plays", with a link to Recording.  That is the other fix: record the media again in a format the browser can play, instead of changing the browser.

**Can't play video**.  This browser plays neither H.264 nor VP9, so the frontend cannot play video.  The fix is a different browser, and Google Chrome is the one the page offers.

**No browser**.  "Install Google Chrome, or set Browser Program to the browser you want".

**Could not read what the browser plays**.  The Console could not get the report from VPinFE.  Look in [Logs](Logs).

The same chips are shown for each device on [Devices](Devices).

## Program

### Browser Program

"The browser the frontend's windows open in".  Press the folder button to browse for a program, or type a full path.

Until you set one, the field shows the browser VPinFE would use, in a quieter ink than a path you typed.  Hover it and the second line says whose it is: "Bundled with VPinFE" for the browser that comes with VPinFE, or "Found on this device" for one it found installed.  Nothing is saved while the field shows it, and VPinFE chooses again each time the windows open.  How it chooses is below.

A path of your own shows in the full ink, with a dot before it and a button after it that puts the choice back.  Hover the path and its second line reads "Changed from" and the browser VPinFE would use, with whose it is.  Hover the button for "Back to" and the same.  Typing that browser's path, or pressing the button, clears the setting rather than saving the path, so VPinFE goes on choosing for you.

When VPinFE finds no browser, the field is empty and reads "Not found".  Hover it for what to do, which is the same line the status block gives, or "A slim build, with no browser of its own" on a slim build.

What VPinFE chooses when you have not set one:

- **Windows**: the browser that comes with VPinFE, then Google Chrome (from Program Files, or the user's own programs folder), then Chromium.  Microsoft Edge is not used.
- **macOS**: Google Chrome and then Chromium in Applications, then the same two in your own Applications folder, then the browser that comes with VPinFE.
- **Linux**: `chromium`, `chromium-browser`, `google-chrome` and `google-chrome-stable`, in that order, from the search path, then the browser that comes with VPinFE.

A path you type is used as written, with `~` expanded and, on macOS, a `.app` bundle taken to be the program inside it.  If nothing is there, VPinFE does not look elsewhere: the status block shows "No browser", and the log says "Chromium binary not found:" with the path.  Press the button after the path, or clear the field, to go back to the automatic choice.

## Chrome options

Chrome is started with a list of flags, written `--name` or `--name=value`.  The frontend has a list of its own, and you can leave some out and add some of your own.  **Effective Options** at the foot shows what comes of it.

### Default Options

On by default.  "Full screen, autoplay, no Chrome prompts. Off leaves only what places a window."  These are the flags that make the frontend a full-screen display instead of a browser window.

| Flag | What it does |
|---|---|
| `--kiosk` | Full screen, with no address bar or window frame |
| `--start-maximized` | The window fills its screen when it opens |
| `--no-first-run` | Skips the first-run welcome |
| `--noerrdialogs` | Hides Chrome's error dialogs |
| `--disable-infobars` | Hides the information bars across the top of a page |
| `--disable-session-crashed-bubble` | Hides the restore bubble Chrome shows after a crash |
| `--disable-restore-session-state` | Does not reopen what was open last time |
| `--disable-background-networking` | Set so Chrome does not start its own updater |
| `--disable-component-update` | Set with the one above, for the same reason |
| `--disable-default-apps` | Set with the two above, for the same reason |
| `--log-level=3` | Quietens Chrome's own log |
| `--disable-background-timer-throttling` | Stops Chrome throttling or freezing the frontend when its window is not focused |
| `--disable-backgrounding-occluded-windows` | Same, for a covered window |
| `--disable-renderer-backgrounding` | Same |
| `--disable-background-media-suspend` | Set with the covered-window flags above |
| `--disable-features=CalculateNativeWindowOcclusion,PreloadMediaEngagementData,MediaEngagementBypassAutoplayPolicies` | Turns off window occlusion detection, and the two Media Engagement features that can block a page's audio |
| `--disable-hang-monitor` | Turns off Chrome's hang monitor |
| `--disable-ipc-flooding-protection` | Turns off Chrome's IPC flooding protection |
| `--disable-gpu-process-crash-limit` | Removes Chrome's limit on graphics process crashes |
| `--ignore-gpu-blocklist` | Set so GL is enabled for the frontend's windows |
| `--no-sandbox` | Runs without Chrome's sandbox.  Set so the Gamepad API keeps its connection to the input devices after focus moves to another window on Linux |
| `--disable-gpu-sandbox` | Same, for the graphics process |
| `--autoplay-policy=no-user-gesture-required` | Video and sound start without anyone pressing anything |
| `--test-type` | Hides the warning bar Chrome shows when started with an unsupported flag |

On Linux the list ends with one more, `--password-store=basic`, which stops Chrome asking GNOME's keyring for a password.  A cabinet that signs in by itself has no one to answer it.

The first three covered-window flags are set so the frontend is not throttled or frozen when another program's window takes focus and covers it.

With **Default Options** off, none of the above is used.  What remains is the placement list below, so each window still opens in the right place, and the frontend is an ordinary windowed page.  Choose that to hand the whole list to **Additional Options**.

### Always present

Whether defaults are on or off, each window is started with the flags that place it.  They are not on the list above and cannot be left out.

- `--app=` with the address of the page, so the window has no tabs
- `--window-name=` and `--class=`, each `vpinfe-` followed by the window's name
- `--window-position=` and `--window-size=`, for the screen the window is for
- `--user-data-dir=` a fresh temporary profile each launch, so nothing from an earlier run carries over
- `--lang=` the language the frontend is in
- `--mute-audio` on every window except the controller, so only one window makes sound

### Leave Out

"Built-in options to drop, named without their value".  It is a multi-select list of the defaults above.  Pick a flag to stop it being used.  The placeholder reads "Nothing left out".  It is dimmed while **Default Options** is off, because there is nothing to leave out.

A flag is left out by its name, the part before `=`.  Leaving out `--disable-features` removes the whole long line, not one of the three features in it.  To drop one feature, leave the line out and add your own with the features you want.

Leave Out cannot remove the placement flags.

If the saved list holds a flag VPinFE does not have, the picker keeps it, labeled "{option} (not a VPinFE option)", so you can see it and remove it.

### Additional Options

"Added after the defaults. Where one sets the same option, yours is used. For example, --ozone-platform=x11."

Type flags separated by spaces or on separate lines.  They are read the way a shell reads them, so a value with a space in it goes in quotes: `--user-agent="Cabinet Frontend"`.  A `#` is part of the text, not the start of a comment, and a line break counts as a space.

What happens to what you add:

- It goes after the defaults.  Where an option has the same name as one before it, Chrome is given both and the later one is used, so yours wins.
- `--disable-features` is the exception.  Chrome keeps only the last of them, so an added one would wipe out the defaults' list.  VPinFE instead adds your features to its own line, and marks them "Yours" in the breakdown.  If **Default Options** is off, or `--disable-features` is left out, your line is used as you wrote it.  An added `--enable-features` is a plain added option.
- An added option that has the same name as a placement flag replaces it, and the page says so: "Replaces what places each window: {options}".  A window with a position or size of your choosing instead of the one in the setup is a way to break the layout, so this line is a prompt to check.
- A quote that is never closed makes none of the added options usable.  The page says "Unmatched quote - none of these are used".  The defaults are unaffected, and the frontend logs a warning that reads "Ignoring invalid chromium.options value: No closing quotation", and starts anyway.  The warning names the setting the value came from, `chromium.options` for **Additional Options** and `chromium.options_exclude` for **Leave Out**.

### Effective Options

What Chrome is started with, as it will be on the next start.  The help reads "What the main window starts with. The others also mute their sound."  It is the controller window's list, and the other windows differ in position, size, name and the muting.  The values that differ for each window show as placeholders, such as `<url>` and `<x>,<y>`.

Choose **Result** or **Breakdown**.  The choice is remembered.

- **Result** is the list of flags.
- **Breakdown** is the same list with a mark on the lines that are not a plain default.

The marks:

| Mark | Meaning |
|---|---|
| "Set for each window" | A placement flag or `--lang`, which VPinFE sets for each window itself.  Hover repeats it. |
| "Yours" | You added it.  Inside the `--disable-features` line it marks the features you added. |
| "Replaced by yours" | A default, or a placement flag, that an option of yours with the same name follows.  Chrome still receives it; yours comes later and wins.  Hover repeats it. |

The marks are explained again at the foot of the Breakdown.

**Copy** puts the options on the clipboard.  Hover: "Put the options on the clipboard".  Use it to paste the list into a bug report or to compare with another device.

## What wrong flags do

A flag Chrome does not recognize is not the page's problem to catch: the page checks the quoting and the placement, and Chrome decides the rest.  The consequences are the ones the note warns about.

- A flag that changes how Chrome draws, such as a graphics or platform option, can leave a window blank, black or not shown.
- A window that cannot be launched logs "Could not launch the" and the window's name.  The other windows still open.
- A path that does not exist is logged as "Chromium binary not found:" and the status block shows "No browser".

When a window will not come up, put the page back to a known state: clear **Additional Options**, turn **Default Options** on and clear **Leave Out**.  Close and reopen the frontend.  Then add your changes one at a time.

The frontend logs "Frontend browser:" at info level once per browser and state, and a warning as well when there is a problem.  See [Logs](Logs).

## Jobs people do here

### Make sure the videos play

Look at the **Browser** row after the frontend has opened.  If it names a browser and **Plays** lists H.264, you are done.  If it shows "No H.264", press **Use Google Chrome** when it is offered.  If you do not like the result, press **Undo** on the toast within eight seconds, or put **Browser Program** back later with the button after it.  Restart the frontend.

### Use a browser of your own

Press the folder button on **Browser Program**, pick the program, save, and reopen the frontend.  The status block reports on the new browser the first time it opens.

### Choose the display server on Linux

Put `--ozone-platform=x11` in **Additional Options**.  Read **Effective Options** afterwards to see that it is there and spelled right.

### See exactly how a window is started

Open **Effective Options**, choose **Breakdown**, and press **Copy**.  The list is what the main window receives, and the other windows differ in position, size, name and the muting.

### Try the browser without VPinFE's defaults

Turn **Default Options** off, reopen the frontend, and see what changes.  Turn it back on to return.  Individual flags can be dropped with **Leave Out** instead, which is more useful when one flag is the suspect.

## When something looks wrong

- The frontend does not start after you changed anything here.  Read **Effective Options** for a flag you added or the "Unmatched quote" line, and remove it.  Then check **Browser Program** points at a program that is there.
- The status block says "Not checked yet" for a long time.  The frontend has not opened since the browser changed, or it opened and could not report.  Open the frontend.
- The row says "No H.264".  The videos on your tables cannot play.  Use Chrome, or record in VP9.
- A flag you added does nothing.  Check for "Replaced by yours" and "Yours" in the breakdown.  If yours is `--disable-features`, it is folded into the VPinFE line.  If Chrome ignores it, that is Chrome's decision and the page cannot see it.
- A flag you left out is still there.  **Leave Out** removes defaults by name and does not touch the placement flags or flags you added.
- **Leave Out** is dimmed.  **Default Options** is off.
- The window opens on the wrong screen or at the wrong size.  Look for "Replaces what places each window".  Remove the option it names.
