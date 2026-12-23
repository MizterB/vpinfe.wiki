# Launchers

A _launcher_ is the program that plays a table, together with the settings it starts with.  **Launchers** lists the ones this install has, how many tables each plays and which one is the default.  Most installs have one, for Visual Pinball X.  It is under **Frontend** in the left menu of the [Manager](The-Manager).

Open it when you want some tables to play differently from the rest: a build of Visual Pinball that handles one set of tables better, a second settings file for a 4K display, or a different program altogether.  Make a second launcher, point it at what you want, and then tell the tables that need it to use it on [Tables](Tables).  Every other table carries on with the default.

![the Launchers page with a launcher open on its Details section](images/launchers-page.png)

## How a table finds its launcher

Each table can name a launcher.  A table that names none uses the default launcher for its program, so a Visual Pinball X table uses the default Visual Pinball X launcher.

- Making a launcher the default changes what every unnamed table runs with, all at once.  Tables that name a launcher are not touched.
- A launcher that is switched off cannot play anything.  Its tables go to the default instead, and the page tells you so before it happens.
- A launcher with no program cannot be the default, because nothing would start.

A launcher belongs to the install it was made on.  [Several Devices](Several-Devices) covers keeping more than one in step.

## The grid

One row per launcher.  The first view, **Everything**, shows its **Name**, the number of **Tables** it plays, its **State** and whether it is the **Default**.  The column picker can add **Runs**, which is the app the launcher starts tables with, and **Program**, which is the path.  **Search launchers** filters as you type, and the count says how many launchers there are, or "N of M selected" while you have picked some.

**State** is blank while all is well.  Otherwise it says why the launcher cannot play its tables, and when more than one thing is wrong it shows the worse one:

| State | What it means |
|---|---|
| **No Program** | Nothing to run yet |
| **Program Missing** | The program is not at that path |
| **Switched Off** | Its tables use the default |

A fresh install with nothing set up says "Add a launcher for the program that plays your tables"

## Adding one

The plus button adds a launcher.  Choose Visual Pinball X for Visual Pinball, or **Generic** for any other program.  A generic launcher takes a program, its arguments, its environment and the file types it plays, and none of the Visual Pinball settings below.  The dialog is titled for the app you chose and asks for:

- A **Name**.  It is what the launcher is called wherever a table picks one, so give it something you will recognize in a list, such as the app followed by 4K.  Leave it blank and the next free name is used.  Names ignore capitals, so a second launcher cannot take a name that is already used.
- The paths the app needs.  For Visual Pinball that is the **Program**, and the **Settings File** if you keep one apart.  Each has a browse button.  A blank field is not an error: it means the app's own default, and the dialog says what that is.

The new launcher is switched on.  It becomes the default only if it is the first one for its app, or when you press **Default** on it.

## The panel

Reloading a launcher's page keeps you on the section you were in, and a link to a launcher opens the section it names.

### Details

**Details** holds the launcher itself:

- **Name** can be changed at any time.  Tables that use the launcher keep using it.
- **Default** makes it the launcher that tables use unless they name another, and moves it to the front of the list.  It will not work for a launcher with no program, or one that is switched off, and the message says which.
- **Enabled** switches the launcher off without removing it.  Turning it off asks first and counts the tables that will use the default instead.  It will not turn off when there is nowhere for the tables to go, or when the default cannot run them either.
- **Program** is the executable it runs.  A checkmark beside it says it was found at that path, and a launcher with no program says so in red.  The less-used settings sit under **Advanced**.
- **Arguments** are for a generic launcher.  They are quoted as a shell would quote them, and the program receives them where `{table}` or `{key}` appears, otherwise last.  [Settings](Settings) lists the names you can use there.
- **Files It Plays** is for a generic launcher, and lists the file types it plays as tables, such as `.fpt`.  Type a type and press Enter to add it, and remove one from its chip.  A game folder holding a listed type shows that table in your library, played by this launcher.  A line under the list says when it matters: a type another app already plays, a type VPinFE also reads as a table, or one another launcher lists too, with which of the two is the default.  Adding a type that VPinFE does not usually read as a table asks "Read every {type} as a table?" first, because every file of it in a game folder then shows as a table, ROMs and downloads included.
- **Settings File** is for Visual Pinball X, and is the settings file this launcher starts tables with.  Leave it empty and Visual Pinball uses its own.  Give two launchers different files and they play with different displays, sound or input, and neither disturbs the other.
  - VPinFE reads which version of Visual Pinball the launcher's program is, 10.8 or 10.9, and edits the settings in that version's own folder.  A 10.9 launcher and a 10.8 one each keep their own settings, so changing one does not reach the other.
  - On 10.9 a launcher can read each table's settings from a file named for a profile, such as `Table.cab.ini`, in place of the shared `Table.ini`.  **Profile Name** sets it, in the launcher's **All Settings**, and it is on a launcher only, never in a table's own settings.  [Tables](Tables) shows which profile a table plays under and which file a change goes to.
  - A Settings File that is a folder is refused with a message.  **Create Settings File** repairs it.
- **Environment** sets variables before launching, one `NAME=value` per line.
- **Clear the Log on Launch**, for Visual Pinball X, deletes Visual Pinball's log before each table, so the log covers only the table you just played.
- **Before a Table Starts** runs a command for each line, after the ones in [Settings](Settings).  **After a Table Exits** runs whenever the ones above ran, even if the program never started.  **A Failure Stops the Launch** decides whether a failing command stops the table from starting.  Off, the failure is only noted in [Logs](Logs).

### Visual Pinball's settings

For Visual Pinball X the remaining sections are its settings, and they edit the file named in **Settings File**.  These are the settings every table starts with.

- **Displays**, **Input**, **Sound**, **Graphics** and **Plugins** hold the ones most people change.  When a launcher's screens differ from VPinFE's, **Displays** says **Different from VPinFE** with **Match VPinFE**, and VPinFE's own [Screens](Screens) page names the launchers that differ as one notice.
- **Input** maps Visual Pinball's keys, one row for each action.  Click a row and press the key you want, or two together.  It is saved as you press.  When Visual Pinball's own controller library is beside the program, a controller button works the same way: press it and it is added to the row, named as Visual Pinball names it, with the controller's name when you rest on it.  Setting a button on a controller tells Visual Pinball to stop laying that controller out for itself, and it stays that way.  A button on an Open Pinball Device board works the same way.  Without the library the page is keys only, and a controller button already in the file is shown and left as it is.
- **All Settings** lists every one.  A search filters by label, key and description, and a filter shows only the settings you have changed.  A setting that is not at its default has a dot beside it and a button to reset it.
- A setting that some tables set for themselves says how many ("N tables set their own") and links to those tables on [Tables](Tables), so you can see what a change here will not reach.
- **Settings File** shows the file and its backups.
- Only the settings the build of Visual Pinball that last saved the file has are listed.
  - The file records that build, and a setting a newer build added is left out for a file an older build wrote, so you are not shown a setting that build cannot read.
  - A setting the program has dropped stays hidden.
  - A plugin the program has keeps its newer settings even for an older file, and when VPinFE cannot tell which build wrote the file, every setting is listed.

A program that has not written its settings file yet shows "{program} has no settings file yet. Run it once and its settings appear here", with **Create Settings File**.  It runs the program once, which makes it write its settings file and exit.  When that version cannot be asked for one, the page says "{program} will generate settings after it has been run for the first time", and you run it yourself.  It will not run while a table is playing.

### Settings left behind

After an upgrade, a program may no longer read a setting where VPinFE had put it, such as a renamed plugin setting or a DMD box that now lives in the backglass file.  The launcher's page then shows a line, "N settings this version no longer reads", with **Review**, and Overview shows a **Settings Left Behind** row that opens it.  Review lists each one, and:

- **Move** puts these settings where the program reads them now.  The notice carries an **Undo**.  Where a backglass file could not be written, the DMD stays in the settings and the notice says so.
- **Not Now** shrinks the line until an upgrade leaves more behind.
- **Turn On**, beside a setting, switches it on again, with its own **Undo**.

While a table is being played the settings are read-only, because Visual Pinball rewrites its file when the table exits and a change made now would be lost.  Wait for the table to end.

## The menu

A launcher's menu, and the menu for a selection, offers:

- **Duplicate** makes a copy to change.  It suggests "{name} copy" and you can rename it before it is made.  With several selected it goes through them one by one, with **Skip** and **Stop**.  The copy shares the original's settings file, so give the copy a file of its own when you want it to play differently.
- **Back Up Now** and **Restore…** keep and restore the settings file the launcher's program writes.  They appear for a launcher whose program is on this device and which has such a file.  [Backups](Backups) covers where the copies are kept and how restoring works.
- **Copy to Devices…** sends the launcher to another install that runs the frontend, and shows when **Device Management** is on.
  - It arrives with the same name, and if its program is somewhere else there, you change it on that device.
  - Check "Also copy which tables use it" and the assignments go too.
  - It is a one-time copy, and a later change on either device stays there.
  - With no other device that runs the frontend, it says so.
- **Remove** takes it away, after asking.  The program and any file it points at stay where they are.  The question counts the tables that use it and says what becomes of them: they launch with the default instead, or, when no other launcher can play them, they are left with no launcher.  An install keeps at least one launcher.

## Common setups

- _A few tables with different display settings._  **Duplicate** the launcher, give the copy its own **Settings File**, and change **Displays** on it.  Then pick the new launcher on each of those tables on [Tables](Tables).
- _Another build of Visual Pinball._  Add a launcher whose **Program** points at it.  Leave the default alone, and pick it only on the tables you want to test.
- _Change what most tables play with._  Open the default launcher and change its settings, or press **Default** on another.
- _Switch a launcher off for a while._  Turn **Enabled** off.  Its tables use the default until you turn it back on.
- _The same launcher on another device._  Use **Copy to Devices…**, then open **Launchers** on that device and set the **Program** to where Visual Pinball lives there.

## When a launcher misbehaves

- _It shows Program Missing._  The file is not at that path.  Change **Program** to where it is now, or restore the program.
- _Default is refused._  The launcher has no program, or it is switched off.  The message says which.
- _Enabled will not turn off._  The tables would have nowhere to go.  Make another launcher with a program the default first.
- _A table plays with the wrong settings._  Check which launcher it names on [Tables](Tables), and which **Settings File** that launcher has.  A table can also override a setting for itself.
- _Remove is unavailable._  An install keeps at least one launcher.
- _Back Up Now and Restore... are missing._  Its app keeps no settings file, or its program is not on this device.
- _Copy to Devices is missing._  Device Management is off on **Settings > VPinFE > This Device**.
