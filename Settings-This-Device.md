# This Device

This is where you say what this computer is called, what language VPinFE speaks on it, and what it is for.  It also holds the way back into Setup, and the two pages that decide how much VPinFE writes down and where its backups go.  The page belongs to [Settings](Settings), under **VPinFE**.

Most people come here for one of three things: to turn on a part of VPinFE this install does not show yet, to rename the device so it is easy to pick out on another computer, or to run the first-run questions again.  Each is answered below.

<!-- SCREENSHOT settings-this-device.png | Settings > VPinFE > This Device with Identity, Features and Setup -->

This page covers three pages of Settings that sit together in the rail: **This Device**, **Logging** and **Backups**.  The records the logging page produces are on [Logs](Logs), and the copies the backups page keeps are on [Backups](Backups).  Neither is repeated here.

## How these pages save

A change is saved as you make it.  There is no Save button.  A text field is written when you leave it or press Enter, a choice when you pick it, and a switch when you flip it.

A setting that does not take effect at once says so.  Its page head carries a line, such as "Changes take effect after VPinFE restarts.", when every setting on the page waits for the same thing.  After you change one, a chip reading "Restart needed" or "Reopen needed" appears beside it, and the Console also keeps a line over the page with a button to do it.  The chip goes when the change takes effect, or when you put the setting back.  [The-Console](The-Console) covers that line.

## This Device

The title is "This Device".  The page has three headings: **Identity**, **Features** and **Setup**.

### Identity

| Setting | What it does |
|---|---|
| **Name** | What this device is called where one is listed.  The line under it reads "What this device is called where one is listed". |
| **Language** | What language VPinFE speaks.  The choices are **Auto** and **English**. |

**Name** is a text field.  Until you type something, it shows the computer's own host name, which is what other devices see when you leave it empty.  VPinFE does not write the host name down for you, so a computer renamed in the operating system is renamed here too until you type a name of your own.  The name is saved when you leave the field.  Clear the field to go back to the host name.

The name shows on [Devices](Devices), in the **Identity** group of this device's own panel, and wherever another install lists this one.  Another device's name cannot be changed from here or from there: a machine is named in its own settings.

**Language** reads "What language VPinFE speaks.  Your library's own words - table names and the rest - are never translated. - Takes effect after VPinFE restarts".  **Auto** follows the operating system.  Picking one reloads the page.  Your library's own words stay as they are in every language, so a table called "Medieval Madness" is not changed.

### Features

The intro reads "What this device is for.  Each one you turn on adds its pages to the Console."  There are four switches.

| Switch | Its line | What it adds |
|---|---|---|
| **Library** | "Curate the game library on this device." | The library places in the rail: [Games](Games), [Tables](Tables), [Media](Media), [Assets](Assets), [Collections](Collections) and Tags.  In Settings, the **Library** group's **Media**, **Assets**, **Audit** and **Automatic** pages. |
| **Frontend** | "Launch games on this device." | [Players](Players), [Launchers](Launchers) and [Themes](Themes) in the rail.  In Settings, the **Hardware** group (**Displays**, **Input**, **Output** and **Recording**) and the **Frontend** group (**Presentation**, **Behaviors**, **Themes**, **Commands** and **Browser**). |
| **Device Management** | "Manage the other devices on your network." | [Devices](Devices) under System, and other installs being recorded as they announce themselves. |
| **Overview** | "See what needs you and what has been happening on this device." | The [Overview](Overview) page at the top of the rail.  It is also the page the Console opens on when it has no page of yours to go back to. |

**Folders** under the **Library** group of Settings appears when either **Library** or **Frontend** is on, because both need to know where the tables are.

A feature also decides what the API serves from this install and which extensions are offered.  Switching one reloads the page, because the rail and the API are built from the features.

An install that has not chosen its own features has all four on.  One that has chosen keeps exactly what it chose, so it shows **Overview** only once you switch it on here.  With every switch off, the rail shows **System** alone.  [Setup](Setup) does not ask about features.

All four can be off.  This Device, Network and the other core pages stay, so the switches stay reachable.

A device that plays games and holds no library of its own reads it from another install.  If **Frontend** is on and **Library** is off with nothing chosen on [Settings-Network](Settings-Network), the **Library** field there is marked as required and says "No library chosen, and this device holds none of its own".

### Setup

The row reads "Go through the first-run questions again.  Only answers you change are saved."  **Open** opens [Setup](Setup) over this page, and its hover says "Opens Setup over this page".  Leaving Setup returns you here, and an answer you did not change is left as it was.

## Logging

The page note reads "How much VPinFE writes down.  The records themselves are under Logs."  The page head adds "Changes take effect after VPinFE restarts."

| Setting | What it does |
|---|---|
| **Log Verbosity** | How much is written.  The choices are **Debug**, **Info**, **Warning** and **Error**. |
| **Log to Terminal** | A switch.  On, the records are also printed to the terminal VPinFE was started from. |

**Debug** writes the most, and each choice after it writes less: **Info**, then **Warning**, then **Error**, which writes only the failures.  The level applies to the file and to the terminal alike.  A fresh install starts on **Debug**, and **Log to Terminal** starts on.

The file is always written.  It is one file, `vpinfe.log`, which rolls over at 2 MB and keeps three older copies, so a higher level holds more time in the same space.  **Log to Terminal** only adds the terminal on top of it.  Turning it off silences the terminal and leaves the file.

Both settings take effect after VPinFE restarts.  The chip reads "Restart needed" until it has.  [Logs](Logs) reads the file this writes.

## Backups

The page holds one setting, **Backups Folder**.  Its line reads "Where Back up now keeps its backups.  Changing it asks whether to move the backups already taken."

The field is a path with two buttons beside it, one that copies the path and one that opens the folder picker.  When it is empty, the field shows VPinFE's own folder in quiet text, with the hover "VPinFE's default".  A path you have changed carries a dot, and **Reset** follows it.  **Reset** puts the folder back to VPinFE's.

The path is saved when you leave the field or press Enter.  A tick or a cross follows, and the cross says why:

| It says | It means |
|---|---|
| "Nothing is at that path" | There is no folder there. |
| "Its share is not mounted on this device" | The path is on a network share this device has not mounted. |
| "That is a file, and this wants a folder" | The path points at a file. |
| "No answer in time. Check that the server or drive holding it is on." | The drive or server did not reply. |

The path is kept either way.  The cross only tells you what is wrong with it.

### Moving the copies

Changing the folder asks about the copies already taken, unless the old folder holds none.  The question is "Move your backup to the new folder?", or "Move your {count} backups to the new folder?" with the number.  It adds:

- "The new folder already holds {count} backups." when it does.
- "A backup named like one in the new folder is skipped and stays put."
- "Backups you leave stay in {folder}, and Backups stops listing them."

The buttons are **Move**, **Leave them** and **Cancel**.  **Move** starts a job and says "Moving backups.  Follow it under Logs, Jobs."  [Jobs](Jobs) shows it, and the notice reads "Moved {count} backups", with a line beneath it when some stayed: "{count} backups share a name with ones in the new folder and stay in the old one" or "{count} backups could not be moved and are still in {folder}".  "The backups could not be moved" means the job never started, and "Moving the backups failed" means the job ended in failure; the line beneath gives the reason.

**Leave them** changes the folder and leaves the old copies where they are.  They stop being listed.  **Cancel** changes nothing, and the field goes back to the folder it had.

If the new folder cannot hold them, the question is "The new folder cannot hold your backup yet", or "The new folder cannot hold your {count} backups yet", and offers only **Leave them** and **Cancel**.

[Backups](Backups) shows the folder in use in its "Kept in" line, with **Change** beside it, which comes back to this page.

## Jobs people do here

To turn on a part of VPinFE this device does not show, flip its switch under **Features**.  The page reloads and the places appear in the rail.

To make a device that only holds the library, leave **Library** on and turn **Frontend** off.  The frontend's pages leave the rail.  [Several-Machines](Several-Machines) covers it.

To tell two devices apart, type a **Name** on each.  [Devices](Devices) lists them by it.

To get more detail for a bug report, set **Log Verbosity** back to **Debug** if it was lowered, restart, repeat what went wrong, then read [Logs](Logs).

To quiet the terminal, turn **Log to Terminal** off.  The file keeps everything.

To put backups on a bigger disk, set **Backups Folder** to a folder there and choose **Move**.

To run the first-run questions again, press **Open** under **Setup**.

## When something looks wrong

- A place is missing from the rail.  Its feature is off.  Look under **Features**.
- A change to the log level did nothing.  It takes effect after VPinFE restarts, and the "Restart needed" chip is still showing until it has.
- The terminal is silent but the file has records.  **Log to Terminal** is off.
- The name shows the host name.  **Name** is empty.  Type one.
- The backups are missing after changing the folder.  You chose **Leave them**.  Change **Backups Folder** back and they are listed again.
- The folder will not take the path.  The cross beside it says why, and [Backups](Backups) shows the folder in use.
