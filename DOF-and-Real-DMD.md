# DOF and Real DMD

You have feedback hardware on the cabinet (solenoids, a shaker, lights on a LedWiz, a Pinscape or a similar board), or an LED panel such as a ZeDMD for the DMD, and you want VPinFE to drive it.  If you have neither, skip this page.  Both are off until you switch them on.

![Settings > Hardware > Output with a key entered and a test event ready](images/dof-output.png)

_DOF_ (the Direct Output Framework) turns what a table does, such as a flipper firing or the ball hitting a bumper, into solenoid pulses, shaker motion and light patterns, using a config that describes your cabinet.  A _real DMD_ is the LED panel that shows the game's DMD picture.  The settings are on **Settings > Hardware > Output** for DOF and in the **Real DMD** section of **Settings > Hardware > Displays** for the panel.  [Settings](Settings) says how those pages work.

## What you need for DOF

- A board that DOF drives, plugged in by USB.  LedWiz, Pinscape, Pinscape Pico, DudesCab and the PacLed boards are recognized.
- A DOF config for your cabinet, made on the DOF Config Tool's website.  You sign in there, describe the cabinet, and copy its API key from the Cabinets page.
- DOF itself.  Release builds of VPinFE include it, and a copy run from source needs it fetched first.

VPinFE only uses DOF for one thing of its own.  While you scroll the wheel, it turns on an event for the game you are on so the cabinet's lights answer the selection.  Everything the table does while it plays is Visual Pinball's work, through the same config.

## The first time

1. Open **Settings > Hardware > Output** and switch on **Enable DOF**.
2. Paste the key into **DOF Config Tool API Key**.  The **DOF Config Tool** link beside it opens the site.  The key saves as you leave the field, and VPinFE never shows it back.
3. Press **Check Now** beside **Last checked**.  It cannot be pressed until a key is entered.  When it finishes you get a notice that the DOF config was updated.
4. In **Test Event**, enter an event such as E905 and press **Test**.  The button becomes **Stop**.  Watch the cabinet answer, then press **Stop**.

A first test that worked looks like this: **Stop** is showing, nothing says "No boards connected", and something on the cabinet lights or moves.

If **Test** cannot be pressed, the reason is under it:

- **Enable DOF** is off.
- A table is playing, because Visual Pinball holds the boards.
- The config has not been downloaded yet.  Press **Check Now**.
- DOF is installed but would not load on this computer.  [Logs](Logs) has the reason.

If **Stop** shows and the page says "No boards connected", DOF started and found no board to drive.  Check the cable and that the board is the one the config names.  On the game's own **Test** the message comes with a **DOF Setup** link back to this page.  On Linux the likely cause is that the account VPinFE runs as is not allowed to open the USB device.  [Device Permissions](Device-Permissions) has the rule to add and where it goes.

## The Output page, control by control

**Enable DOF** is off by default.  On, VPinFE starts DOF at once and again each time a table has exited.  Off, it stops DOF.  Nothing needs a restart.

**Download Config** is how often VPinFE asks the DOF Config Tool for newer config.  The choices are **Never**, **Daily**, **Weekly** and **Monthly**, and **Weekly** is the default.  It only fetches files when the tool has a newer version, and a check that fails is written to [Logs](Logs) and tried again later.  Most people leave it alone.  Pasting a different key makes a check due on the next round.

**Last checked** shows when the tool was last asked, or "Never".  Hover it for the exact time.  **Check Now** is different from the schedule.  It always downloads and shows in [Jobs](Jobs) as a **DOF config** job.  It ends one of two ways:

- "DOF config updated", when a file is different afterwards.  A running DOF starts over to read the new files, unless a table is playing, in which case Visual Pinball reads them at its next start.
- "Already up to date", the usual answer when nothing changed.

If VPinFE cannot read when the config was last downloaded, the row says so, with the reason under it.

**Test Event** takes a letter and a number such as E905, starting at E900.  Case does not matter and leading zeros are dropped.  **Test** turns the event on and leaves it on until you press **Stop**, as the wheel does for a game.  Change the field and the button reads **Test** again, and pressing it switches to the new event.  Anything that is not a letter and a number shows "Use a letter and a number, like E905" and **Test** cannot be pressed.  Testing does not need a game selected and changes nothing on any game.

## A game's DOF event

Each game can name the event that fires when the frontend is on it.  Open the game in [Games](Games) and find **DOF event** under **Frontend**.  Its line gives the range, E900 to E990, from your DOF config.

Empty, the field reads "Random", and the game gets a fresh event from that range each time it is selected, so the cabinet shows a different pattern each time.  Type an event and that one is used every time.  Clear the field and it is random again.  It saves when you leave the field or press Enter, and Escape puts back what it held.  A **Test** beside the field works as it does on the Output page.

An event only does something if your DOF config has it.

## What happens when a table starts

Visual Pinball uses the same boards DOF drives, and the real DMD panel too, so VPinFE lets them go before a table opens and takes them back after.  A video on the panel stops with the picture left as it was.  When the table exits, DOF starts again if **Enable DOF** is on and the last game's art returns to the panel.  A setting changed while a table plays takes effect after the table exits, which is also why **Test** cannot be pressed then.

## Real DMD

A real DMD panel shows a picture or video for the selected game, and a VPinFE logo for a game with none.  It is separate from the **Score View**, the screen that shows the DMD on a monitor, which [Screens](Screens) covers.

### Choosing the panel

[Setup](Setup) asks on its Screens step.  Turn on **DMD panel**, described as an LED panel of its own, rather than a screen.  **Which panel** then offers **PIN2DMD**, **Pixelcade** and **ZeDMD**.  It writes the settings below and tells Visual Pinball's launchers which kind to look for.  [Launchers](Launchers) covers that page.  On Windows VPinFE does not write that part, so set the launcher's DMDUtil plugin yourself.

If FFmpeg is not found, Setup warns that videos need it.  FFmpeg is on [Settings-Tools](Settings-Tools).

### The settings

These are on **Settings > Hardware > Displays**, in the **Real DMD** section.  A change takes effect at once unless a table is playing.

| Setting | What it does |
|---|---|
| **Enable Real DMD** | The switch.  Off, VPinFE never opens the panel.  Off by default |
| **ZeDMD Serial Port** | The port a ZeDMD is plugged into.  Fill it for a ZeDMD on a cable |
| **ZeDMD Wi-Fi Address** | The address of a ZeDMD on the network.  Fill it for a ZeDMD over Wi-Fi |
| **Enable PIN2DMD** | Says the panel is a PIN2DMD.  Setup writes it |
| **Pixelcade Serial Port** | Not used by VPinFE.  Leave it empty |

If both ZeDMD settings are filled, the serial port wins.  If both are empty, VPinFE leaves the panel software to look for a device itself, which is how most people start.

### Which picture or video plays

A game can carry up to four files for the panel in its `medias` folder.  [Media](Media) lists the kinds and [Filling-Media](Filling-Media) can fetch the two pictures.  The videos are only ever files you add.

| Kind | File |
|---|---|
| **Real DMD** | `realdmd.png` |
| **Real DMD Color** | `realdmd-color.png` |
| **Real DMD Video** | `realdmd.mp4` |
| **Real DMD Color Video** | `realdmd-color.mp4` |

A video beats a picture.  Between a color and a standard one, **Real DMD Media Priority** on **Settings > Frontend > Presentation** decides, and **Color** is the default.  It chooses within the videos and within the pictures, and a standard video still plays ahead of a color picture.  A picture shows where a video cannot play, and a game with nothing shows the VPinFE logo.  A video plays from the first frame and starts over until another game is selected or a table starts.

Playing a video needs FFmpeg.  Without it every game falls back to its picture.  A video that cannot play is not an error on screen.  The picture shows and [Logs](Logs) gets one line for that file saying why, once per run.

## Fixes and common jobs

To get the config after changing the cabinet in the DOF Config Tool, open **Output** and press **Check Now**.  A scheduled check finds it too, but the next one may be days away.

To find out why one toy does not answer, test an event that should reach it with **Test Event**.  If it answers, the config has the event wired and the problem is the table or its own event.  If nothing happens, read the notice and the list below, then the config in the tool.

To give a game its own lights, enter an event in **DOF event** on the game, such as E905, and press **Test** beside it.

To point the frontend at a ZeDMD over Wi-Fi, open **Settings > Hardware > Displays**, switch on **Enable Real DMD**, empty **ZeDMD Serial Port** and enter the panel's address in **ZeDMD Wi-Fi Address**.  Then choose **ZeDMD** in Setup under **Which panel**, so Visual Pinball knows the kind.

To see a game's own picture on the panel, put `realdmd.png` or `realdmd-color.png` in its `medias` folder, or fetch it with [Filling-Media](Filling-Media).

## When it does not answer

- **Test** cannot be pressed.  The reason is under it, and the first section lists them.
- A notice says "Could not turn the event on" with "DOF is not installed here" under it.  This copy of VPinFE has no DOF.  Release builds include it.
- The same notice with "DOF did not answer".  Turn **Enable DOF** off and on, and read [Logs](Logs).
- The same notice with a sentence after it.  DOF was asked and said why it could not, and the words are its own.
- **Check Now** cannot be pressed.  There is no key.
- **Check Now** says "Could not check" and gives a reason.
  - The DOF Config Tool did not accept your API key.  Copy it again from the Cabinets page in the tool.
  - It could not reach the tool.  There is no network, or it did not answer within two minutes.  Press again.
  - It could not write to the DOF config folder.  The folder is read-only, full or not allowed.
  - The DOF config is being downloaded already.  See [Jobs](Jobs).
  - The downloader that comes with release builds is missing.
- The config came down but the lights do not change.  DOF reads the new files when it starts, and it is not restarted while a table plays.  Turn **Enable DOF** off and on, or let the next table start.
- A scheduled check seems not to run.  Look at **Last checked**.  If it never moves, the key is empty or **Download Config** is **Never**.
- The panel stays dark.  **Enable Real DMD** is off, or the panel software could not start.  Nothing is said on a page, and [Logs](Logs) has the reason.
- The panel shows the VPinFE logo for every game.  The games have no files of the four kinds, or the panel's software does not see the art.  Check the game's `medias` folder.
- The wrong one of color and standard plays.  Change **Real DMD Media Priority**.  A video beats a picture whatever it is set to.
- Visual Pinball shows nothing on the panel.  Setup has not told its launcher the kind, or the system is Windows.  Choose the panel again under **Which panel** and open the launcher's Plugins page.

Programs that want to fire an event or fetch the config themselves will find the routes in [For-Integrators](For-Integrators#dof).
