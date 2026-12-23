# This Device

These are the settings that belong to the device itself.  They are three pages of [Settings](Settings), under **VPinFE**: **This Device**, **Logging** and **Backups**.

| You want to | Go to |
|---|---|
| Turn on a part of VPinFE this install does not show yet | [Features](#features) |
| Rename the device so it is easy to pick out from another device | [Identity](#identity) |
| See which version is running, or be offered beta releases | [Version](#version) |
| Choose what opens when VPinFE starts | [Startup](#startup) |
| Run the first-run questions again | [Setup](#setup) |
| Change how much VPinFE writes down | [Logging](#logging) |
| Change where backups go | [Backups](#backups) |

![Settings > VPinFE > This Device with Identity, Features and Setup](images/settings-this-device.png)

## How these pages save

A change is saved as you make it.  There is no Save button.  A text field is written when you leave it or press Enter, a choice when you pick it, and a switch when you flip it.

A setting that cannot take effect at once says so.  After you change one, a **Restart needed** or **Frontend restart needed** chip appears beside it, and the Manager also keeps a line over the page with a button to do it.  The chip goes when the change takes effect, or when you change the setting back.  [The Manager](The-Manager) covers that line.

## This Device

The page has five headings: **Identity**, **Version**, **Features**, **Startup** and **Setup**.

### Identity

**Name** is what this device is called where one is listed.  Until you type something, it shows the device's own host name, which is what other devices see when you leave it empty.  A device renamed in the operating system is renamed here too until you type a name of your own.  The name is saved when you leave the field, and clearing the field reverts to the host name.

Give each device a name of its own if you have more than one.  The name shows on [Devices](Devices), in the **Identity** group of this device's own panel, and wherever another install lists this one.  A device is renamed on that device, not from another.

**Language** is **Auto**, which follows the operating system, or **English**.  Picking one saves it at once and shows **Restart needed**, because the language is read when VPinFE starts.  Your library's own words, such as table names, are never translated, so "Medieval Madness" stays as it is in every language.

### Version

**Version** shows the VPinFE this device runs.  When a newer release is out, a warning beside it names the release and the button **Update To {latest}** offers it.  **Last checked** says when VPinFE last asked GitHub, and **Check Now** asks again instead of waiting for the next automatic check.  [Devices](Devices) explains the update itself, which is the same one it offers for any device.

**Channel** decides which releases are offered.  **Stable** is for everyday use.  **Beta** also offers the beta releases, which come out often and may be unstable, and gets updates first.  A change is saved at once.

On a beta release, the last page of [Setup](Setup) and of **What's New** offers the same choice as a **Tell Me About New Beta Releases** switch, switched on.  It is the same setting, so the switch and **Channel** always agree.  Turn it off there, or here, to go back to Stable.

### Features

This is what the device is for.  Each switch you turn on adds its pages to the Manager.  Turning a switch on or off adds or removes them in the left menu and in Settings at once, and the page you are on stays where it is.

| Switch | What it is for | What it adds |
|---|---|---|
| **Library** | Curating the game library on this device. | The library places in the left menu: [Games](Games), [Tables](Tables), **Media & Assets** ([Media](Media), [Assets](Assets) and [Pictures](Pictures)) and **Collections & Tags** ([Collections](Collections) and [Tags](Tags)).  In Settings, the **Library** group's **Media**, **Assets**, **Checks**, **Automatic** and **Discovery** pages. |
| **Frontend** | Launching games on this device. | [Players](Players), [Launchers](Launchers) and [Themes](Themes) in the left menu.  In Settings, the **Hardware** group (**Displays**, **Input**, **Output** and **Recording**) and the **Frontend** group (**Presentation**, **Behaviors**, **Themes**, **Table Commands** and **Browser**). |
| **Device Management** | Managing the other devices on your network. | [Devices](Devices) under System, and other installs recorded as they announce themselves. |
| **Overview** | Seeing what needs you and what has been happening on this device. | The [Overview](Overview) page at the top of the left menu.  It is also the page the Manager opens on when it has no page of yours to go back to. |

**Folders** under the **Library** group appears when either **Library** or **Frontend** is on, because both need to know where the tables are.

An extension that works on one of these, such as Library Importer on **Library**, does not run while that feature is off.  Its page under **System > Extensions** says which feature it needs and has a button that opens this page.  [Extensions](Extensions) covers it.

A device that plays games usually has **Frontend** on.  A device used to manage the library has **Library** on.  One device that does both has both on.  An install that has not chosen its own features has all four on.  One that has chosen keeps exactly what it chose, so it shows **Overview** only once you switch it on here.  [Setup](Setup) does not ask about features.

All four can be off.  This Device, Network and the other core pages stay, so the switches stay reachable.  With every switch off the left menu shows **System** alone.

### Startup

**When VPinFE Starts** decides what you see when VPinFE starts on this device.  It is read the next time VPinFE starts.

- **Open the Frontend** shows your theme on this device's screens.  It is the default.
- **Open the Manager** opens the Manager in this device's web browser.
- **Run in the Background** opens nothing.  The Manager still works from any device on your network.

A device is only offered what it can do.  **Open the Frontend** is missing while the **Frontend** switch above is off, and **Open the Manager** is missing on a device that has no web browser to open it in.  A device that was set to **Open the Frontend** and has since turned that switch off opens the Manager instead, or nothing if it cannot.  A start with [Setup](Setup) still to do always opens the frontend, because that is where Setup is.  VPinOS shows no choice, because it always opens the frontend.  Starting with `--headless` opens nothing whatever is chosen here.

What happens when the frontend is closed is on [Frontend Settings](Settings-Frontend#exit), as **When the Frontend Quits**.

A device that plays games and holds no library of its own reads it from another install.  If **Frontend** is on and **Library** is off with nothing chosen on [Network](Settings-Network), the **Library** field there is marked and says "No library chosen, and this device holds none of its own".  To make a device that only holds the library, leave **Library** on and turn **Frontend** off.  [Several Devices](Several-Devices) covers both.

### Setup

**Open** reruns [Setup](Setup) over this page.  Answers you leave alone stay as they are, and leaving Setup returns you here.

## Logging

Logging decides how much VPinFE writes down.  Both settings take effect after VPinFE restarts.  [Logs](Logs) reads the file this writes.

| Setting | What it does |
|---|---|
| **Log Verbosity** | How much is written: **Debug**, **Info**, **Warning** or **Error**. |
| **Log to Terminal** | On, the records are also printed to the terminal VPinFE was started from. |

**Debug** writes the most, and each choice after it writes less: **Info**, then **Warning**, then **Error**, which keeps only the failures.  The level applies to the file and the terminal alike.  A fresh install starts on **Debug**, and **Log to Terminal** starts on.

The file is always written.  It is one file, `vpinfe.log`, which rolls over at 2 MB and keeps three older copies, so a higher level holds more time in the same space.  **Log to Terminal** only adds the terminal on top.  Turning it off silences the terminal and leaves the file.

To get more detail for a bug report, set **Log Verbosity** back to **Debug** if you changed it from Debug, restart, repeat what went wrong, then read [Logs](Logs).

## Backups

The page holds one setting, **Backups Folder**, which is where **Back Up Now** keeps its backups.  Changing it asks whether to move the backups already made.

The field is a path with two buttons beside it, one that copies the path and one that opens the folder picker.  When it is empty, the field shows VPinFE's own folder in quiet text, with the hover "VPinFE's default".  A path you have changed carries a dot, and **Reset** returns the folder to VPinFE's.  To put backups on a bigger disk, set the folder there and choose **Move**.

The path is saved when you leave the field or press Enter.  A check mark or a cross follows, and the cross says why:

| It says | It means |
|---|---|
| "Nothing is at that path" | There is no folder there. |
| "Its share is not mounted on this device" | The path is on a network share this device has not mounted. |
| "That is a file, and this wants a folder" | The path points at a file. |
| "No answer in time. Check that the server or drive holding it is on." | The drive or server did not reply. |

The path is kept either way.  The cross only tells you what is wrong with it.

A folder that is missing, not connected, not a folder or read-only cannot take a backup, so **Settings** in the left menu and **Backups** in the list of Settings pages carry a red mark until it is fixed.  A folder you have not changed counts as fine before it exists, because the first backup makes it.

### Moving the copies

Changing the folder asks what to do with the copies already made, unless the old folder holds none.  A backup named like one already in the new folder is skipped and stays put.

The buttons are **Move**, **Leave them** and **Cancel**.

- **Move** starts a job you can follow under [Jobs](Jobs), and a notice says how many moved.  When some share a name with ones in the new folder, or could not be moved, a line beneath says how many stayed in the old folder.  If the job never started or ended in failure, the line gives the reason.
- **Leave them** changes the folder and leaves the old copies where they are.  They stop being listed.  Change the folder back and they are listed again.
- **Cancel** changes nothing, and the field reverts to the folder it had.

If the new folder cannot hold them, the question says so and offers only **Leave them** and **Cancel**.  [Backups](Backups) shows the folder in use in its "Kept in" line, and puts **Change** beside it only when the folder has a problem, which comes back to this page.

## When something looks wrong

- A place is missing from the left menu.  Its feature is off.  Look under **Features**.
- A change to the log level did nothing.  It takes effect after VPinFE restarts, and **Restart needed** is still showing until it has.
- The terminal is silent but the file has records.  **Log to Terminal** is off.
- The name shows the host name.  **Name** is empty.  Type one.
- The backups are missing after changing the folder.  You chose **Leave them**.  Change **Backups Folder** back and they are listed again.
- A red mark on **Settings** or **Backups**.  The backups folder cannot be written to.  The cross beside **Backups Folder** says why.
- The folder will not take the path.  The cross beside it says why, and [Backups](Backups) shows the folder in use.
