# Troubleshooting

You are here because something is not doing what you expected.  It is one of three:

- The Manager, VPinFE's library and settings pages, which you open in a browser
- The frontend, the part you play on
- A part of the hardware you have connected

Find the heading that matches what you see, and check the causes in the order given.  Each entry names the page that covers the thing in full, and most of those pages end with a "When something looks wrong" list that goes further than the summary here.

| Section | What it covers |
|---|---|
| [Three checks first](#three-checks-first) | Do these before anything else |
| [Starting VPinFE](#starting-vpinfe) | The Manager does not open, an old copy is running, a port is refused, Setup reopens |
| [Signing in and access](#signing-in-and-access) | A code does not show or is refused, a script or program is refused |
| [The library and games](#the-library-and-games) | A game is missing, an import finds nothing, a table is Blocked, scores are not kept |
| [Media](#media) | A game has no pictures or videos, a wrong picture, a video that will not play, Record is gray |
| [The frontend and its windows](#the-frontend-and-its-windows) | A blank window, no video or sound, a theme that did not change |
| [Screens and input](#screens-and-input) | Windows on the wrong screen, a screen on its side, a key does nothing |
| [Feedback devices and DOF](#feedback-devices-and-dof) | Test is gray, no boards, the Real DMD panel is dark |
| [Several devices](#several-devices) | A device is missing, does not answer, or does not follow a change |
| [Backups and moving](#backups-and-moving) | A restore does not go through, VPinFE reads the wrong folder |
| [Tools and downloads](#tools-and-downloads) | A tool is Not found, a download fails, a job is stuck |
| [Reading the logs](#reading-the-logs) | Where the log is and what to look for |
| [Before you ask for help](#before-you-ask-for-help) | What to have ready |

![the About page with the Copy, What's New and Refresh buttons and the Locations group showing the Log file path](images/troubleshooting-about-copy.png)

## Three checks first

1. _Look for a tag beside the setting._  A change that waits shows **Restart needed** or **Frontend restart needed**, and a line over the page reads "Changes will be applied after VPinFE restarts" or "Changes will be applied after the Frontend restarts" when something is queued.
   - The change has not happened yet.
   - Restart VPinFE, or press **Restart Frontend**, and look again.  [Settings](Settings) explains each wait.
2. _Read the log._  Open **Logs** under **System** in the left menu of the Manager, choose **Warning** or **Error** under **All levels**, and read from the top.  Most failures name themselves there.  [Reading the logs](#reading-the-logs) below shows how.
3. _Check which VPinFE you are looking at._  Open **About** under **System**.  It names the version, the folder VPinFE reads its settings from, and the log file it writes.  A lot of what looks like a bug is VPinFE reading a different folder than the one you edited.

## Starting VPinFE

### The Manager is not at the address you expected

1. Read the line the terminal printed when VPinFE started.  It reads like "VPinFE ready to go on http://localhost:8001" and lists every address the Manager answers on.
2. If you changed **Port** or **Reachable From** under **Settings > VPinFE > Network**, the Manager moved with them, and any bookmark or open tab needs the new address.
3. If nothing prints an address, VPinFE did not finish starting.  Read the terminal for the last thing it said, and then read the log.

[Installation](Installation) and [Network](Settings-Network) cover the ports.

### Another device cannot open the Manager

1. On the VPinFE device, allow port 8001 through its firewall.  It is the only port another device needs, a browser or an install that reads its library from this one.  Port 8002 stays on the VPinFE device.
2. Check that **Reachable From** under **Settings > VPinFE > Network** is not This Device Only.  That value makes the Manager answer the VPinFE device and nothing else.
3. Use the VPinFE device's own address, not `localhost`, on the other device.  To reach it from another network, see [From Another Network](From-Another-Network).

### The Manager says "Could not load the Manager"

The page loaded but VPinFE did not answer its first question.  The reason sits under the title.  "VPinFE took too long to answer" means VPinFE is busy or restarting.

1. Press **Try Again**.
2. If it fails again, check that VPinFE is still running in its terminal.  A VPinFE that is starting up, restoring a backup or reading a very large library can be slow to answer for a while.
3. If it keeps failing, read the log for the lines near the time you pressed it.

[The Manager](The-Manager) covers the Manager.

### VPinFE will not start because an old copy is still running

The terminal ends with an error such as "Address already in use", or the Manager never comes up.  A copy of VPinFE that was closed badly, or started twice, can still hold port 8001, and a new copy cannot take it.  VPinFE says which setting to change, for example "Port is set to 8001, and another program is using it."

1. If the old copy's Manager still answers on port 8001, open it.  Use the power icon at the foot of the left menu, choose **Quit VPinFE**, and start VPinFE again.
2. If nothing answers, find the leftover VPinFE process in Task Manager, Activity Monitor or `ps` and end it.
3. If a different program holds the port, give VPinFE another one under **Settings > VPinFE > Network**.  [Installation](Installation) and [Network](Settings-Network) list the two ports.

Starting VPinFE twice by mistake is the usual cause, and quitting from the Manager is the clean way out.

### A port is refused, or the Manager does not open after a restart

**Port** and **Window Port** must each be free, and different from each other.

- A port that says it is in use is held by another program, or by an old copy of VPinFE that is still running.  Pick another number, or close the other program.
- A port that says another setting already uses it names the setting.  Choose a different number for one of them.
- If you changed **Port** or **Reachable From**, the Manager is at the new address now.

[Network](Settings-Network) has the port settings.

### On Windows, the frontend's windows lose focus

Start VPinFE from `vpinfe.bat` and not from the program directly.  Starting it any other way causes window focus problems.  [Installation](Installation) has the details.

### On macOS, VPinFE will not open

VPinFE for Mac is signed and notarized, so macOS opens it without a prompt.  If it does not start, open it from Applications and not from the disk image, and close any other VPinFE that is running, since a second copy quietly exits.  [Getting Help](Getting-Help) covers what to send if it still does not start.

### On macOS, a "Game Mode: On" banner shows when a table starts

When a table plays full screen, macOS turns on Game Mode and shows this banner at the top right for a few seconds, usually once after you sign in.  VPinFE does not show it, and Game Mode helps the table run smoothly, so there is nothing to fix.  To stop the banner, open System Settings > Notifications, choose Game Mode, and turn Allow Notifications off.

### On macOS, the screen switches Spaces when a table starts

VPinFE draws its windows with WebKit on a Mac by default, so a table's full screen takes no Space of its own and sits above the menu bar, over the frontend's windows.  With **Engine** set to **Chrome** on [Browser](Settings-Browser#engine), the full screen is a Space of its own.

### Setup reopens

- Setup resumes at the first step you have not pressed Next on, so a step you thought you finished can open again.
- A step missing from the row does not apply to your answers.  **Screens** and the playfield page appear only on a cabinet.

You can also run it whenever you like from the Setup section of **Settings > VPinFE > This Device**.  [Setup](Setup) walks through each step.

### A change did nothing

Look for **Restart needed** or **Frontend restart needed** beside the setting, and for the "Changes will be applied after VPinFE restarts" or "Changes will be applied after the Frontend restarts" line over the page.  **Undo Changes** there returns the waiting settings to what VPinFE is running with.  Restart VPinFE from that line, or press **Restart Frontend** when only the windows wait.

## Signing in and access

Another device signs in with a six-digit code that VPinFE shows on the VPinFE device.  The VPinFE device itself never asks.  [Signing In](Signing-In) explains the code, and [Security](Security) explains the rest.

### A browser asks for a code and none shows on the VPinFE device

1. A table may be running there.  The code does not show while one plays.  Exit the table, or open the Manager on the VPinFE device or look in the terminal VPinFE started from.
2. Choose **Show** when the window on the VPinFE device's screen or in its Manager says a browser wants to sign in.  No code appears until you do.  With neither up, the terminal prints the code at once and there is no **Show**.  If you chose **Ignore**, VPinFE stops showing requests from that browser's address until it restarts.
3. If **Show Sign-In Codes on Game Room's Screen** is off, only an authenticator app signs a browser in.

### The code is refused, or the page asks you to wait

- A code works for 10 minutes, and five wrong tries use it up.  Choose **Request a Code** again.
- Codes can be asked for every 30 seconds, and the wait doubles once three in a row have been used up by wrong tries.  Wait, then ask once.
- A browser signed in under one name or number is not signed in under another.  Use the same address each time.

### The authenticator app is lost or its digits are refused

At the VPinFE device nothing asks for a code.  Open the Manager there, then switch the codes on the screen back on or choose **Remove** under **Authenticator**, and set the app up again on the new mobile device.  Browsers that are already signed in keep working.  Wrong digits make VPinFE wait longer each time, up to an hour.  [Signing In](Signing-In) has the steps.

### A change asks for a second code, or does not

[Confirming a Change](Confirming-a-Change) lists the changes that ask.  A Confirm lasts 30 minutes from the last change you made, so it asks again after a break.  It never asks on the VPinFE device itself, or from a network you listed under **Trusted Networks**.

### A script or program is refused

- A refusal on a call that changes the library means the program has a **Play** token.  Create a **Full Control** one.
- A refusal on a call that runs something, or that makes a token, means neither kind can.  Let the program ask first, or do it at the Manager.
- A program that stopped working may have had its token revoked.  Look under **Tokens**.

[Scripts and Other Programs](Scripts-and-Other-Programs) covers tokens.  [HTTPS](HTTPS) covers a certificate or proxy that will not work.

## The library and games

### A game is missing from the list

Check in this order.

1. Clear the search and the filters.  The count above the grid says how many games there are.
2. Press **Reload** on [Games](Games).  A game you copied in yourself is not seen until the library is read again.
3. Check the library folders under **Settings > Library > Folders**.  A folder that shows **Not connected** or **Not answering** is a drive or a share that dropped, and its games return when it does.  A folder that shows **No permission** is one macOS has not let VPinFE read.  The line over the page has **Open Privacy & Security**, and **Try Again** checks the folders once you have allowed it.
4. A game folder whose name begins with a dot is not read.  Rename it.
5. If a folder you meant to add is not in the folder picker, check **Show hidden**.  A folder whose name begins with a dot is left out until you do, and the picker never shows folders that hold passwords, keys or browser profiles.  It says so beside the check box.

### The wheel is empty and says "Waiting for your tables"

The library folders are on a drive or a share that is not connected.  The wheel, the frontend's list of games, fills when they appear.  Mount the share, or plug the drive in, and check the folder's chip under **Settings > Library > Folders**.

### Adding a table does not work

- "There is nowhere to put a new game" means no library folder can take one.  Press **Add a Folder** under **Settings > Library > Folders**.
- "This game already has a file by that name" means the game has a table with that filename.  Rename the file you are adding, or leave it out of the plan.
- A rar will not open.  The Manager names the tool it needs and the setting that points at one.  A zip or 7z needs nothing.  The setting is on [Tools](Settings-Tools).
- A file sits under "Not imported".  Its reason is beside it.
- The dialog asks **Where should this game go?** every time.  Check **Always use this one, do not ask again**.

[Adding Tables](Adding-Tables) covers each way in.

### Importing a library finds nothing

- **Import a Library** is missing.  The Library Importer extension is not running, or the install has no Library feature.  [Extensions](Extensions) says how to turn it on.
- "Nothing this build can read is in that folder" means the folder is not one a supported frontend uses.  Pick the one that holds your frontend's own database.
- Tables were imported with no media.  The folder for media on the second page is empty or wrong.
- "Needs {size}, but only {free} is free on {where}".  Choose a **Library Folder** with room.
- A table was imported without its ROM.  The report lists it under **Need a ROM**, and **Add the ROM** opens where to put it.

[Importing a Library](Importing-a-Library) has the wizard step by step.

### The year or maker is blank, or games stay unmatched

1. The game is probably unmatched.  Open it and use **Match to VPS…** to search by name.
2. The picker saying "VPS has not been downloaded yet" means there is nothing to match against until the spreadsheet is downloaded.  Press **Check Now** under **Settings > Library**, and if it says "Could not check", the spreadsheet host cannot be reached from this device.
3. **Auto-Match** saying games were skipped means their folders cannot be written to, so VPinFE could not record a match there.  Fix the folder's permissions.

### A table is Blocked, or Select does nothing

- **Blocked** with a ROM named means the ROM is not installed.  Use **Add** beside it, or open **Assets**, and it becomes **Ready** once the file is there.
- **Unknown** on **ROM State** means VPinFE cannot look for ROMs.  Choose a Visual Pinball X under [Setup](Setup).
- **Program Missing** on a launcher means the file is not at that path.  Change **Program** to where it is now.  [Launchers](Launchers) covers the rest.

### A table starts and misbehaves, or does not start

1. Check which launcher the table names on [Tables](Tables), and which **Settings File** that launcher has.  A table can also override a setting for itself.  On Visual Pinball X 10.9, a launcher with a **Profile Name** reads the table's profile file in place of its shared one, so check **Profile** and **File** on the table's settings to see which file a change went to.
2. Open **Logs**, pick **Visual Pinball**, and read the end of the file.  What the program said about a missing font or a script error is there and not in the VPinFE log.
3. If a message says a command did not work, **A Failure Stops the Launch** is on and a start command failed.  The log line "A command before the table failed, so it will not start:" names it.  The commands are on [Commands](Settings-Commands).

### Scores or table settings are not kept

The game's folder is **Read-only**.  Mount it writable.  Two devices playing two copies of one game keep two histories.  [Several Devices](Several-Devices) explains why.

### A collection, tag or table list looks wrong

- A game is missing from a smart collection.  Every rule must match, and a game you removed manually stays out.
- A tag rename or delete says "Could not do that" with "Nothing was changed".  A game it would touch is in a folder that cannot be written to.  Fix the folder's permissions, or reconnect the drive, and try again.
- **Make Default** is not offered.  The table is hidden or its file is missing, and the panel says which.

## Media

### A game has no pictures or videos

1. Check the game folder's name first.  VPinFE matches a game to the Virtual Pinball Spreadsheet from it, in the form Name (Maker Year), and the online sources need that match.
   - A game that shows **Unmatched** has nothing to look up, so match it on [Games](Games).
   - [Adding Tables](Adding-Tables) and [Tables](Tables) cover how a folder gets its name and its match.
2. If you copied your own pictures in, check their names.  A file is found by its exact name, capitals aside, in the game's `medias` folder and then in the game folder itself.  A file named for a table that is no longer there shows as **Orphan** on [Media](Media).  [Your Game Library](Your-Game-Library) shows the pattern.
3. Check the kind is on, under **Settings > Library > Media**.  A kind that is off is neither downloaded nor counted.
4. Check **Match New Games** if the game is new.  A game with no match and no backglass file has nothing to look up.
5. Press **Download Missing Media…**.  "No media found" means the sources have nothing for these games, and the **Online** tab with **Change Match** can point the game at the right entry.
6. A source that "could not be reached" means the device may be offline.  The fill reports it and fills the rest.

[Filling Media](Filling-Media) covers the routes in full.

### A file is there and the table shows another picture

A file named for a table beats the game's own.  On [Media](Media), look for a row with **Scope** **Table** for the same kind.  The one that loses reads **Unused**, with a **Used by** of 0.  A file you copied in yourself does not appear until you press the refresh button.

### A video does not play

This is nearly always the browser the frontend runs in.  See [Videos do not play in the frontend](#videos-do-not-play-in-the-frontend) below.  If the video plays in the frontend and is wrong in the Manager's workbench, a chip "Won't play on {device} (H.264)" on [Media](Media) names the device whose browser cannot play it.

### Recording fails, or Record is gray

- Hover **Record** for the reason.  Usually FFmpeg is missing, or a table is running.
- A message under "Couldn't record" names the reason.  [Filling Media](Filling-Media) lists each one.
- "FFmpeg here can't write" with a format means this FFmpeg has no encoder for it.  Choose another **Video Format**, or point **FFmpeg Path** at another FFmpeg.
- Run **Test** on the Recording page to check the commands.
- Turning a video does nothing when FFmpeg is not available, and the Manager says so.  FFmpeg is set on [Tools](Settings-Tools).

## The frontend and its windows

### The frontend does not start, or a window is blank

1. If you changed **Settings > Frontend > Browser** just before, change it back.  Clear **Additional Options**, turn **Default Options** on and clear **Skip**.  Close and reopen the frontend, then add your changes back one at a time.
2. Read **Effective Options** for a flag you added.  A quote in **Additional Options** that never closes shows "Unmatched quote - none of these are used", and the options are ignored.  A flag that changes how Chrome renders can leave a window blank, black or not shown.
3. Check **Browser Program** points at a program that is there.  A path that does not exist shows "VPinFE found no browser" at the top of the page, and VPinFE does not look elsewhere.  Press the button after the path, or clear the field, to go back to the automatic choice, which the field then shows.
4. A window that cannot be launched logs "Could not launch the" and the window's name.  The other windows still open.
5. On Linux with Wayland, see [Windows go to the wrong screen on Wayland](#windows-go-to-the-wrong-screen-on-wayland).

[Browser](Settings-Browser) describes every option on that page.

### Full screen, focus or function keys behave oddly on Linux

The frontend's windows open in kiosk mode, full screen with no address bar or frame, so they behave like a display and not like a browser window.  On Linux the desktop decides how such a window takes focus and handles keys, so a function key, Alt+Tab or a click on another program can act differently from what you are used to.

1. Press **Restart Frontend** after any change on the Browser page, since the windows only pick it up then.
2. Read **Effective Options** to see the flags the windows start with.
3. [Browser](Settings-Browser) lists each flag, including the one that makes the windows full screen, and how to leave a flag out with **Skip** or switch **Default Options** off.
4. On Wayland, windows that go to the wrong screen have a section of their own below.

### A table starts but does not get focus on Wayland

VPinFE hands each table the keyboard when it starts, on every system, with nothing to turn on.  It works on X11 desktops, Sway, Hyprland, KDE Plasma and GNOME.

1. On KDE Plasma, Sway and Hyprland there is nothing to set up.
2. On GNOME under Wayland, GNOME has to allow it once.  Until it does, the Overview shows **GNOME Is Not Letting VPinFE Bring the Table Forward**.  Press **Allow in GNOME**, then sign out of GNOME and back in.  The line goes away once it works.  GNOME's Extensions app lists what VPinFE added as **VPinFE Table Focus**.
3. If the GNOME line comes back later, press **Turn On** when it offers it.  A line saying VPinFE doesn't work with your version of GNOME yet, or that GNOME says the add-on has a problem, means the table does not get focus until that is fixed.
4. Whatever the desktop, the "Table focus" lines in the log say what VPinFE saw and asked for.

### Videos do not play in the frontend

Most shared videos are H.264, and a browser without it cannot play them.  The **Browser** page says which case you have.

1. Open **Settings > Frontend > Browser** and open the frontend once.  "Not checked yet" means the frontend has not opened since the browser changed.
2. If the page says "Most shared videos won't play in this browser", Google Chrome is the fix.  If the page offers it, press **Use Google Chrome**, and reopen the windows.  "Using Google Chrome" appears with **Undo** for eight seconds.
3. If Chrome is not installed, install it, and check that VPinFE will pick it.
   - On macOS, Chrome in Applications is used before VPinFE's own browser.  This applies only when **Engine** on **Settings > Frontend > Browser** is **Chrome**.  Under **WebKit**, the default on a Mac, the frontend does not use Chrome and this page has no video warnings.
   - On Windows, a slim build finds Chrome in its usual folders, and a full build uses its own Chromium until you set **Browser Program** to Chrome.
   - On Linux, a Chromium from your distribution is picked before Chrome, so installing Chrome changes nothing while that Chromium is there.
   - In that case, and anywhere else the wrong browser keeps opening, set **Browser Program** to the Chrome you want.
4. The other fix is to record this device's media as VP9, which the browser plays.  The page links to Recording.
5. "This browser can't play video" means the browser plays neither H.264 nor VP9.  Use a different browser.
6. "VPinFE found no browser" means there is nothing to start.  Install Google Chrome, or set **Browser Program** to the browser you want.  A start with no browser does not quit: VPinFE keeps running without its windows, the log says no browser was found and what to do, and on a first run it gives the address to finish [Setup](Setup) at from another device.
7. "Could not read what the browser plays" means the Manager could not get the report.  Read the log.

A slim build has no browser of its own and needs Google Chrome installed.  A full build carries a Chromium that plays H.264 and not HEVC.  **Devices** shows the same state in its **Browser** column for each device.  [Installation](Installation) explains the two builds.

### Ubuntu's Chromium is a snap and things break

On Ubuntu, the Chromium you get from the software store is a snap, and a snap is sandboxed.  VPinFE looks for a Chromium before it looks for Chrome, so that snap is the browser it finds, and the sandbox blocks the frontend's windows.  Linux Mint does not ship Chromium as a snap, so it does not have this trouble.

1. Install Google Chrome from Google's own download, not from the store.
2. On **Settings > Frontend > Browser**, press **Use Google Chrome** if it is offered, or set **Browser Program** to Chrome.  Reopen the windows.
3. The slim build uses Chrome without any of this, which is why it is the one to take unless the device has no Chrome.  [Installation](Installation) compares the builds.

### The frontend opens on the wrong collection, or the wrong game

- It opens on **All Games**.  The collection was deleted.  Choose another under **Open On**.
- The wheel opens on the first game, not the last one played.  **Select the Last Table Played** may be off, or that table is not in the collection the wheel opens on.
- **Open On** takes effect when VPinFE restarts.

### A screen shows a picture and not a video

Its media priority is **Image**, or the game has no video, or that kind of media is off under **Media** in [Library Settings](Settings-Library).

### A theme did not change, or broke something

- A new theme did nothing.  **Make Active** applies from the next time the frontend starts.
- The theme is installed and the frontend plays the default one.  Its **Trust** reads **Not Trusted**, because it is not from the official VPinFE Theme List.  Choose **Trust** beside its **Status** on [Themes](Themes), and read the window before you agree.
- **Uninstall** is missing.  The theme is active.
- An update broke something.  Restore the earlier version from the panel's **Backups**.
- The list is empty.  There are no sources, or none answered.  Press **Add the VPinFE Theme List**.  [Themes](Themes) covers each action.

### There is no sound from the backglass, or the Main Menu has no Quit

Only the main window makes sound.  If that window is silent too, **Mute Frontend Audio** under **Settings > Frontend > Behaviors** is on.  It silences the frontend and takes effect at once.  **Quit** is hidden when **Hide Quit from the Main Menu** is on, and **Shutdown** is still there.  [Shutdown and Reboot](Shutdown-and-Reboot) lists each way to close VPinFE.

## Screens and input

### Windows go to the wrong screen

1. Open **Settings > Hardware > Displays** and press **Identify Screens**.  The numbers are the device's order, and a screen can take another number when the cabling changes.
2. A part that says **Not connected** names a screen the device does not report now.  VPinFE follows a screen being plugged in, switched off or docked within a few seconds, so the numbers can change while it runs.  The playfield still opens, on the main screen, when its own screen is gone.
3. A change to the backglass takes effect after VPinFE restarts.
4. If Visual Pinball shows its windows elsewhere, open its launcher's **Displays**.  **Different from VPinFE** and **Match VPinFE** appear when they disagree.
5. Look at **Browser** for "Replaces what positions each window".  An option you added can do that.  Remove the option it names.  [Screens](Screens) covers assigning each window.

### The playfield is on its side or upside down

Open **Settings > Hardware > Displays** and press **Show Test Card** under **Is the Playfield Rotated Correctly?**.  Press **Turn Left**, **Turn Around** or **Turn Right** until **TOP** is toward the backglass, then **Looks Right**.  The question shows only with a screen on the playfield.  [Screens](Screens) has the steps.

### Windows go to the wrong screen on Wayland

A Wayland desktop decides where windows go, not the application.  Under **Window Placement** on the Displays page, what you can do depends on the desktop.

- Sway and Hyprland: VPinFE writes a rules file, shown as **Rules file**.  **Your config** names the file it belongs in.  Press **Add It** to put the one line it needs in your config and reload the desktop, or **I'll Add It Myself** to see the line.  "None found" means there is no config to add to.
- GNOME and KDE Plasma: the desktop does not let VPinFE place windows.  Press **Use XWayland**, which adds an option to **Additional Options** so the frontend runs through XWayland.  Reopen the windows.  To undo it, remove that option from **Browser** under Frontend in Settings.

### A key or button does nothing

1. Check the row it is on with "Press anything", and check the windows have reopened since you changed it.
2. A press that does two things is on two rows.  Hover the chip to see which.
3. The wheel moving one game at a time means a key is bound to **Previous** or **Next** on one row and set as a hold on another.
4. A controller button is missing.  The face buttons read as **Button 0** to **Button 3**, not A and B.
5. **Take Picture** does nothing in play.  Read the note under its row.
6. Nothing saves, and the page says "Read-only on this device".  The file cannot be written.

For buttons wired to the VPinFE device, open the Manager on that device and try them there.  [Controls](Controls) lists every key.

## Feedback devices and DOF

### Test is gray on the Output page

The reason is beside it.

| It says | Do this |
|---|---|
| "Turn on Enable DOF first" | Switch on **Enable DOF**. |
| "A table is playing" | Exit the table.  Visual Pinball holds the boards. |
| "Download the DOF config first" | Press **Check Now** on the Output page. |
| "DOF is installed but would not load here" | DOF is present and did not load on this device.  The log has the reason. |

### Test says "No boards connected"

You pressed **Test**, the button turned into **Stop**, and the page says "No boards connected".  DOF started and found no board to drive.  On a game's own **Test**, the notice carries a **DOF Setup** link back to **Settings > Hardware > Output**.

1. Check the board is plugged in and powered, and that the cable is the one the config names.
2. Open the Output page and check **Enable DOF** is on.  [DOF and Real DMD](DOF-and-Real-DMD) covers the boards.
3. A device whose only boards are a PinOne, a serial port, a Wemos or an Art-Net controller can see this notice while the lights work, since those boards give VPinFE nothing to count.

![the DOF Test panel with an event running and the No boards connected notice under the stop button](images/dof-test-no-boards.png)

### A notice says "Could not turn the event on"

- With "DOF is not installed here" under it, this copy of VPinFE has no DOF.  Release builds include it.  A copy run from source needs it downloaded.
- With "DOF did not answer", turn **Enable DOF** off and on, and read the log.
- With a sentence after it, DOF was asked and said why.  The words after the full stop are DOF's own.
- "Use a letter and a number, like E905" means the event is not a letter followed by digits.

### Check Now says "Could not check"

| It says | Do this |
|---|---|
| "The DOF Config Tool did not accept your API key" | The key is wrong or was changed.  Copy it again from "Cabinets" in the tool. |
| "Could not reach the DOF Config Tool" | There is no network, or it did not answer within two minutes.  Press again. |
| "Could not write to the DOF config folder" | The folder is read-only, full or not allowed. |
| "Could not download the DOF config" | A line of detail follows. |
| "The DOF config is being downloaded already" | A download is running.  See [Jobs](Jobs). |

**Check Now** is gray when there is no key.  Enter one in **DOF Config Tool API Key**.

### The config came down and the lights do not change

"DOF config updated" restarts DOF so it reads the files, but not while a table plays.  Turn **Enable DOF** off and on, or let the next table start.  If a scheduled check seems not to run, look at "Last Checked".  If it never moves, the key is empty or **Download Config** is **Never**.

### The Real DMD panel stays dark or shows the logo

- Dark: **Enable Real DMD** is off, or the panel software could not start.  VPinFE says nothing on a page when that happens, so read the log.
- The VPinFE logo for every game: the games have no files of the four kinds, or the panel's software does not see the media.  Check the game's media folder.
- A video does not play and the picture shows.  Read the log.
- Visual Pinball shows nothing on the panel.  Choose the panel again under **Which panel** and open the launcher's Plugins page.  On Windows VPinFE does not write this.

[DOF and Real DMD](DOF-and-Real-DMD) has the full setup.

## Several devices

### A device is missing from Devices

1. Press the refresh button once the device is on and running VPinFE.
2. A device with **Device Management** off does not record others.
3. A network that blocks multicast hides it, so add it by address.  A mobile device is always added manually.

### A device is Not answering, or Cannot be asked

- **Not answering** means its VPinFE is stopped, the device is asleep or off, or a firewall blocks its web port.  Its row stays.  **Try Again** on its panel asks once more, and **Forget** removes it.
- **Cannot Be Asked** means the entry was made before the device said which port it uses.  It becomes reachable once it appears on the network again.

### A device shows no games, or games without pictures

- The device's **Library** list is empty.  No install with **Library** on has been heard from.  Type its address.
- No pictures: this device is not signed in to the install that holds the library, or that install's **Reachable From** is This Device Only.  Leave **Reachable From** at Your Network there, and sign this device in to it once with the code that shows on its screen.  [Signing In](Signing-In) covers the code.
- "No library chosen, and this device holds none of its own".  Choose a library, or turn **Library** on and add folders.
- One game will not start, with "This game is not in any of this device's library folders".  The game is not on the device's disk.  Add the folder that holds it, mount the share, or copy the game.

### A device does not follow a change made on another

Settings, launchers and players are per install.  A change reaches another device only as a copy you make, or by changing that device's own Manager.  [Several Devices](Several-Devices) explains what travels and what does not.

### Sending to a mobile device fails

"Could not send to" a device means it slept or left the network.  Wake it and send again.  On weak wifi, lower **Chunk Size**.  [Playing on a Mobile Device](Playing-on-a-Mobile-Device) covers sending.

## Backups and moving

If you are moving up from an earlier release, [Upgrading](Upgrading) has what to expect.

### A restore or backup does not go through

- No copies: the page says VPinFE keeps one when it upgrades, restores or resets something, and **Back Up Now…** keeps one on request.
- **Restore…** is gray when the original is missing, or a table is playing.
- A restore that asks to restart includes VPinFE's records, and restores them as VPinFE closes.
- "There is nothing to put in a backup" means the choice held nothing, such as a launcher with no settings file yet.  "Could not back up" gives its reason under it.
- Backups are missing after you changed the folder.  You chose **Leave them**.  Change **Backups Folder** back to see them again.

[Backups](Backups) and [Backing Up and Moving](Backing-Up-and-Moving) cover each case.

### VPinFE is reading the wrong folder

Compare the folder with **Configuration** on **About**.  A copy started with a configuration folder of its own uses that folder and none of the system ones.  [File Locations](File-Locations) lists where each folder is.

### A copied setup shows things as Not found

Paths on the old device do not exist on the new one.  Point each library folder at its place with **Change Folder…**.  Launchers show **Program Missing** until you do the same.  If you also copied the install's state, the copy is the same install twice.  [File Locations](File-Locations) says which folder that is and how to give the copy an identity of its own.

## Tools and downloads

### A tool says Not found

A row says "Not found" for a program you installed when it is not in a place VPinFE looks, or it did not run when VPinFE tried.  Type its full path.  `which` or `where` in a terminal gives it.  A warning mark saying "Doesn't work - using {path} instead" means the path you typed is not working.  Fix it, or clear the field.

### Download FFmpeg fails

"The download wasn't the FFmpeg VPinFE expects" means something between you and the download changed it, or the connection was cut.  Nothing was kept.  Try again later, or install FFmpeg yourself and name it in **FFmpeg Path**.  The dialog and block are macOS and Windows only.

### A start or exit command does nothing

Open the log and look for "Command failed and was allowed to:" or "Ignoring a command that could not be read:".  The second means the whole box was skipped.  Look for a quote that opens and never closes, or a name in braces that is misspelled.

- Exit commands run only when at least one start command did.
- A pipe or redirect is passed as text.  Put the pipeline in a script.
- A backslash path on Windows: use forward slashes or put it in double quotes.
- "still running after" means it ran longer than **Give Each Command** allows.
- A command that works in a terminal and not here may not be on the path VPinFE has.  Write the full path.

### A job is stuck

Open **Jobs** and read its detail.  A send to a mobile device or a download from the network waits on the other side, so check the device is awake and the network is up.  **Stop** beside it ends it if it can be stopped.  "That is already running" means the same kind of work is in progress.  [Jobs](Jobs) lists them all.

### Readings are missing

On the Metrics page, "Could not read this device" means VPinFE could not ask the device for its figures.  An NVIDIA card needs nvidia-smi.

## Reading the logs

**Logs** under **System** holds one file for each run, and the current one is called **VPinFE**.  A run that writes 2 MB sets its file aside and starts another, and VPinFE keeps the current file and the three before it.

1. Pick **VPinFE**, and choose **Digest** with **Warning** or **Error** under **All levels**.  The worst and most frequent problems are at the top.
2. Switch to **Stream** and type part of a row's first line into **Search this log** to see the whole record with its traceback.
3. If the problem happened before the last restart, pick **VPinFE previous**.
4. If the page is empty or an error is missing, check **Log Verbosity** under **Settings > VPinFE > Logging**.  A higher level writes fewer records, and the page shows only the last 512 KB, so **Download** the file.
5. For a table that did not start, pick **Visual Pinball** and read the end of the file.

[Logs](Logs) covers the page in full.

## Before you ask for help

Collect these, so the answer does not start with questions.

1. _The version._  Open **About** and press **Copy**.  It puts everything a bug report asks for on the clipboard in one block: the version, the build, the operating system, the windowing system, the graphics, the browser and the folders.  It holds your host name and folder paths, which can carry your account name, so read it before you post it.
2. _The log._  On **Logs**, pick **VPinFE**, open the menu with the tooltip **More**, and choose **Download**.  If the problem happened before the last restart, download **VPinFE previous** too.  To get a run in more detail, set **Log Verbosity** back to Debug, restart VPinFE, repeat what went wrong and download the new file.
3. _What you did._  What you pressed, what you expected, and what happened, including the exact words on the screen.
4. _A table's log._  For a table that did not start, download the **Visual Pinball** log as well.

Ask on the [VPC Discord](https://discord.gg/SFBfA6Te2A) in the `vpinfe` channel, or open an [issue](https://github.com/vpinfe/vpinfe/issues).
