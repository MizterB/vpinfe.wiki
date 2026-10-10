# DOF and Real DMD

Two kinds of hardware on a cabinet answer to the game: feedback devices such as solenoids, shakers and lights, which are driven through _DOF_ (the Direct Output Framework), and an LED panel that shows the game's DMD picture, called a _real DMD_.  VPinFE can drive both.  None of this matters on a computer without that hardware, and nothing here needs doing until it is there.  Both are off until you switch them on.

You come here when you have feedback devices or a real DMD and want VPinFE to drive them.  The settings are on **Settings > Hardware > Output** for DOF and in the **Real DMD** section of **Settings > Hardware > Displays** for the panel, and [Settings](Settings) says how those pages work.  This page covers what each control does, what VPinFE does with the hardware around a game, and what it says when something does not answer.

<!-- SCREENSHOT dof-output.png | Settings > Hardware > Output with a key entered and a test event ready -->

## What DOF is

Visual Pinball's DOF plugin drives the feedback devices while a table plays.  A table says "a flipper fired" or "the ball hit a bumper", and DOF turns that into solenoid pulses, shaker motion and light patterns on whatever your cabinet has, using a config that describes the cabinet.

VPinFE uses DOF for one more thing.  While you scroll the wheel, the frontend turns on an event for the game you are on, so the cabinet's lights answer the selection.  Each game can name its own event, and one without a name gets a random one, as the section on a game's DOF event below sets out.  That is the whole of VPinFE's own use of DOF.  The table's effects during play are Visual Pinball's.

## Where the config lives

Both Visual Pinball's plugin and VPinFE read the same folder, `directoutputconfig`, inside Visual Pinball's preferences folder.  VPinFE uses the newest version folder there is, such as 10.8, and 10.8 where Visual Pinball has never run.

| System | The folder |
|---|---|
| Windows | `%APPDATA%\VPinballX\<version>\directoutputconfig` |
| macOS | `~/Library/Application Support/VPinballX/<version>/directoutputconfig` |
| Linux | `$XDG_DATA_HOME/VPinballX/<version>/directoutputconfig`, or `~/.local/share/VPinballX/<version>/directoutputconfig` when that is not set |

**Download Config** and **Check Now** below write into this folder, so the files you fetch are the ones the table reads.

## What happens when a table starts

Visual Pinball holds the same boards DOF drives, and a real DMD panel too, so VPinFE gives them up before a table opens and takes them back afterwards.

- When a table starts, VPinFE stops its own DOF and lets go of the panel.  A video playing on the panel stops, and the picture on it stays as it was.
- When the table exits, VPinFE starts DOF again if **Enable DOF** is on, and puts the last game's art back on the panel.
- While a table plays, changing **Enable DOF** or a panel setting does not restart anything.  The new setting is used when the table has exited.

This is also why **Test Event** is dimmed while a table plays.

## The Output page

The page is titled "Output", and the line under the title says it is for solenoids, shakers and lights driven by what the table is doing.  Its one group is **DOF**.  The controls are in this order.

### Enable DOF

A switch, off by default.  On, VPinFE starts DOF in a process of its own right away, and again each time the table it was waiting for has exited.  Off, it stops DOF.  Nothing needs a restart.

DOF has to be installed with VPinFE.  Release builds include it, and a copy run from source needs it fetched first.  Where it is missing, a test says "DOF is not installed here".

### DOF Config Tool API Key

The key that lets VPinFE download your cabinet's config.  The line under it reads "Downloads your DOF config. Sign in to the tool and copy the key from Cabinets", and the **DOF Config Tool** link beside it opens the tool's site.

To get a key, sign in to the DOF Config Tool, open "Cabinets" and copy the key shown there into this field.  It is saved as you leave the field.  VPinFE keeps the key and never shows it back, not even to the API.

Pasting a different key makes a download due, and the next hourly check fetches the config with it, as long as **Download Config** is not **Never**.  **Check Now** does not wait for that.

### Download Config

How often VPinFE asks the DOF Config Tool for newer config.  The line under it reads "How often to ask the DOF Config Tool for newer config".  The choices are **Never**, **Daily**, **Weekly** and **Monthly**, and **Weekly** is the default.  Daily is every day, Weekly every 7 days and Monthly every 30.

VPinFE wakes once an hour while it runs and asks whether a check is due.  It is due when it has never been done, when the key is not the one last tried, or when the time since the last one is up.  With no key, or with **Never**, a check is never due.

A scheduled check asks the tool which version it holds and fetches the files only when it is newer.  If it fails, nothing is shown on a page, VPinFE writes the reason in [Logs](Logs) and tries again at the next hour.  A check is counted when it is made, answered or not, so a tool that cannot be reached is asked again when the schedule comes round, not every hour.  A scheduled check does not appear in [Jobs](Jobs).

### Last Checked

A row showing when the tool was last asked, in plain terms such as how long ago, or "Never" before the first time.  Hover it for the exact time.  Beside it is **Check Now**, with the hint "Reads it again now, instead of waiting for the next automatic check".

A press is a different thing from a scheduled check.  It always downloads, whatever version the tool is at, and it appears in [Jobs](Jobs) as a **DOF config** job.  While it runs a notice says "Downloading the DOF config".  It ends one of two ways.

- "DOF config updated", when a file in the config folder is different afterwards.  If DOF is running, it is started over so it reads the new files.  This is not done while a table plays, and Visual Pinball reads the files when its next table starts.
- "Already up to date", when the download left the folder as it was.  This is the usual outcome, since the folder is compared with what it held before, and not with the tool's word for it.

A failure says "Could not check" with the reason under it.  The reasons are in the last section of this page.

**Check Now** is dimmed while no key is entered, and its hint then reads "Enter your API key first".

If VPinFE cannot read when the config was last downloaded, the row is replaced by "Could not read when the DOF config was last downloaded", with the reason under it.

### Test Event

Fires one DOF event so you can see the cabinet answer.  The field takes an event as a letter and a number, such as E905.  It starts at E900.  The case does not matter, so e905 is E905, and leading zeros are dropped.  What you last typed is kept until VPinFE restarts.

The line under the field reads "Turns the event on until you stop it, as the wheel does for a game".  The button beside it is **Test**, with the hint "Turn this event on until you press Stop".

- Press **Test** and the event turns on and stays on.  The button then reads **Stop**, with the hint "Turn the event off".  Press **Stop** and it turns off.
- Change the field to another event and the button reads **Test** again.  Pressing it turns that event on in place of the first.
- Something that is not a letter and a number shows "Use a letter and a number, like E905" under the field, and **Test** is dimmed.  An empty field dims it too, since an empty one means a random event only for a game, and there is no random test.

**Test** is also dimmed, with the reason under it, in four cases.

- "Turn on Enable DOF first", while **Enable DOF** is off.
- "A table is playing", while a table is open.
- "Download the DOF config first", until the config has been downloaded once.
- "DOF is installed but would not load here", when DOF is present but cannot start on this computer.

If a press is refused anyway, a notice says "Could not turn the event on" with the reason under it, and **Stop** that fails says "Could not stop the event".  Testing does not need a game selected, and it does not change a game's own event.

## A game's DOF event

Each game can name the event that fires when the frontend is on it.  Open the game in [Games](Games) and find the row "DOF Event" under **Frontend**.  Its line reads "E900 to E990, from your DOF config".

Empty, the field shows "Random" as its placeholder.  A random game gets a fresh event from E900 to E990 each time it is selected, so the cabinet shows a different pattern every time.  Type an event and that one is used every time.  Clear the field and it is random again.

The field saves when you leave it or press Enter, and Escape puts back what it held.  It takes a letter and a number as on the Output page, and writes it in capitals.  Anything else is refused, with a notice reading "Could not save" and "Use a letter and a number, like E905" under it.

Where this device runs a frontend, a **Test** sits beside the field and works as it does on the Output page, using whatever the field holds.  It is dimmed with the same reasons, and when the field is empty or not a letter and a number.

An event only does something if your DOF config has it, which is why the hint says "from your DOF config".

## For integrators

The Output page is a face on routes that other tools can call.  `GET /api/v1/dof/event` says which event is on and why one could not be turned on, `POST /api/v1/dof/event` turns one on, `DELETE /api/v1/dof/event` turns it off, `GET /api/v1/dof/config` says when the config was last downloaded and whether a key is stored, and `POST /api/v1/dof/config` starts the download as a job.  They act on the device they are sent to.  Scopes and replies are in [For-Integrators](For-Integrators).  The API is marked unstable, so these routes may change.

## Real DMD

A real DMD is an LED panel on the cabinet that shows a picture or video for the game you have selected.  VPinFE sends each selected game's own art to it, and a logo of its own when the game has none.  It is separate from the **Score View**, the screen that shows the DMD on a monitor, which [Screens](Screens) covers.

### The settings

All five are on **Settings > Hardware > Displays**, in the **Real DMD** section.  None has a hint or a restart tag.  A change takes effect at once, by connecting to the panel again, unless a table is playing.

| Setting | What it does |
|---|---|
| **Enable Real DMD** | The switch.  Off, VPinFE never opens the panel.  Off by default |
| **ZeDMD Serial Port** | The port a ZeDMD is plugged into.  Fill it for a ZeDMD on a cable |
| **ZeDMD Wi-Fi Address** | The address of a ZeDMD on the network.  Fill it for a ZeDMD over Wi-Fi |
| **Enable PIN2DMD** | Says the panel is a PIN2DMD.  Setup writes it |
| **Pixelcade Serial Port** | Kept for the panel's software.  VPinFE does not read it |

If both ZeDMD settings are filled, the serial port is used and the address is ignored.  If both are empty, VPinFE leaves the panel software to look for a device on its own.  VPinFE itself reads only the two ZeDMD fields.  **Enable PIN2DMD** is read by Setup, which uses it to show which panel is chosen.

### Choosing the panel in Setup

[Setup](Setup) asks it on its Screens step.  **DMD panel** is a switch, described as "An LED panel of its own, rather than a screen".  Turn it on and **Which panel** appears, with **PIN2DMD**, **Pixelcade** and **ZeDMD**.

Setup writes the switch to **Enable Real DMD**, and the choice to **Enable PIN2DMD**, which is on for PIN2DMD and off for the other two.  Turning the switch off writes only **Enable Real DMD**.

When **DMD panel** is on and FFmpeg is not found, Setup warns "Videos need FFmpeg, which was not found".  FFmpeg is on [Settings-Tools](Settings-Tools).

### The four media kinds

A game can carry up to four files for the panel, kept in its `medias` folder.  The kinds are listed in [Media](Media), and each can be switched off under **Settings > Library > Media**.

| Kind | File |
|---|---|
| **Real DMD** | `realdmd.png` |
| **Real DMD Color** | `realdmd-color.png` |
| **Real DMD Video** | `realdmd.mp4` |
| **Real DMD Color Video** | `realdmd-color.mp4` |

[Filling-Media](Filling-Media) can fetch the two pictures from the online sources.  The videos are only ever files you add yourself.

### Which one plays

When you select a game, VPinFE picks one thing for the panel.

1. A video beats a picture.  If the game has one, it plays.
2. Between a color and a standard one, **Real DMD Media Priority** decides.  It is on **Settings > Frontend > Presentation**, with the choices **Color** and **Standard**, and **Color** is the default.  It chooses within the videos and within the pictures, and the other one is used when the first is missing.  A standard video still plays ahead of a color picture.
3. A picture shows where the video cannot play.
4. A game with nothing for the panel shows a logo that comes with VPinFE.

A video plays from the first frame and starts over each time it ends, until another game is selected, a table starts, or you turn the panel off.

### Videos

Playing a video needs FFmpeg, which VPinFE runs to turn the video into frames the panel's size.  Without it every game falls back to its picture.  Get FFmpeg from [Settings-Tools](Settings-Tools).

A video that cannot play is not an error on screen.  The picture shows, and VPinFE writes one line in [Logs](Logs) for that file, in the form "Real DMD video {file} is not played, so the picture shows: {reason}".  It says so once for a file for as long as VPinFE runs.  The reasons it gives are:

- "FFmpeg was not found".
- "The video has no picture to play", when FFmpeg gave no frame.  If FFmpeg said why, its own last line is given in place.
- "The panel's size is not known", when the panel did not report one.
- "It was stopped", when the video was ended while it was opening, for example by a table starting or another game being selected.

### How the choice reaches Visual Pinball

Visual Pinball shows nothing on a panel until its DMDUtil plugin is on and told which kind to look for.  When you choose a panel in Setup, VPinFE turns on **DMDUtil** and the kind you picked on each Visual Pinball launcher's Plugins page.  [Launchers](Launchers) covers that page.  A launcher that already has a kind set keeps it when Setup is filling a new launcher in, and a choice made in Setup afterwards is written to all of them.

This is done on Linux and macOS.  On Windows VPinFE writes nothing to the launcher's DMDUtil.

## Jobs people do here

To turn on DOF for the first time, open **Settings > Hardware > Output**, switch on **Enable DOF**, paste your key into **DOF Config Tool API Key** and press **Check Now**.  When it reads "DOF config updated", enter E900 in **Test Event** and press **Test**.  Press **Stop** when you have seen it.

To get the config after changing the cabinet in the tool, open **Output** and press **Check Now**.  A scheduled check also finds it, but the next one may be days away.

To find out why one toy does not answer, test an event that should reach it with **Test Event**.  If it answers, the config has the event wired and the problem is with the table or its own event.  If nothing happens, read the notice and the cases below, then the config in the tool.

To give a game its own lights, enter an event in "DOF Event" on its game, such as E905, and press **Test** beside it.

To point the frontend at a ZeDMD over Wi-Fi, open **Settings > Hardware > Displays**, switch on **Enable Real DMD**, empty **ZeDMD Serial Port** and enter the panel's address in **ZeDMD Wi-Fi Address**.  Then choose **ZeDMD** in Setup under **Which panel**, so that Visual Pinball knows the kind.

To see a game's own picture on the panel, put `realdmd.png` or `realdmd-color.png` in its `medias` folder, or fetch it with [Filling-Media](Filling-Media).

## When something looks wrong

- **Test** is dimmed and says "Turn on Enable DOF first".  Switch on **Enable DOF**.
- **Test** is dimmed and says "A table is playing".  Visual Pinball holds the boards.  Exit the table.
- **Test** is dimmed, or a notice appears, saying "Download the DOF config first".  There is no config in the folder yet.  Press **Check Now** on the Output page.
- **Test** is dimmed, or a notice appears, saying "DOF is installed but would not load here".  DOF is present but did not load on this computer.  [Logs](Logs) has the reason.
- A notice says "Could not turn the event on" with "DOF is not installed here" under it.  This copy of VPinFE has no DOF.  Release builds include it, and a copy run from source needs it fetched.
- The same notice with "DOF did not answer".  DOF did not reply in time, or its process is not running.  Turn **Enable DOF** off and on, and read [Logs](Logs).
- The same notice with a sentence after it, "Could not turn the event on. {detail}".  DOF was asked and said why it could not.  The words after the full stop are DOF's own.
- "Use a letter and a number, like E905".  The event is not a letter followed by digits.  Enter one such as E905.
- **Check Now** is dimmed.  There is no key.  Enter one in **DOF Config Tool API Key**.
- **Check Now** says "Could not check" and gives one of these.
  - "The DOF Config Tool did not accept your API key".  The key is wrong or has been changed in the tool.  Copy it again from "Cabinets" in the tool.
  - "Could not reach the DOF Config Tool".  There is no network, or it did not answer within two minutes.  Press again.
  - "Could not write to the DOF config folder".  The folder is read-only, full or not allowed.  It is the folder named in the table above.
  - "Could not download the DOF config".  Something else went wrong.  A line of detail follows it.
  - "Enter your API key first", when the key was removed after the page was drawn.
  - "This device has no DOF config downloader".  The downloader that comes with release builds is missing.
  - "This computer has no folder for the DOF config".  The system names no Visual Pinball preferences folder.
  - "The DOF config is being downloaded already".  A download is running.  See [Jobs](Jobs).
- The config came down but the lights do not change.  "DOF config updated" restarts DOF so it reads the files, but not while a table plays.  Turn **Enable DOF** off and on, or let the next table start.
- A scheduled check seems not to run.  Look at "Last Checked".  If it never moves, the key is empty or **Download Config** is **Never**.
- The panel stays dark.  **Enable Real DMD** is off, or the panel software could not start.  VPinFE says nothing on a page when that happens.  [Logs](Logs) has the reason.
- The panel shows the VPinFE logo for every game.  The games have no files of the four kinds, or the panel's software does not see the art.  Check the game's `medias` folder.
- A video does not play and the picture shows.  See the reasons above, and the line in [Logs](Logs).
- The wrong one of color and standard plays.  Change **Real DMD Media Priority**.  A video beats a picture whatever it is set to.
- Visual Pinball shows nothing on the panel.  Setup has not told its launcher the kind, or the system is Windows, where VPinFE does not write it.  Choose the panel again under **Which panel** and open the launcher's Plugins page.
