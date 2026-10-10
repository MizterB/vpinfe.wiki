# Launchers

A _launcher_ is the program that plays a table, together with the settings it starts with.  **Launchers** lists the ones this install has, how many tables each plays and which one is the default.  Most installs have one, for Visual Pinball X.

You come here when you want some tables to play differently from the rest: a build of Visual Pinball that handles one set of tables better, a second settings file with a 4K display, or a different program altogether.  Make a second launcher, point it at what you want, and then tell the tables that need it to use it on [Tables](Tables).  Every other table carries on with the default.

<!-- SCREENSHOT launchers-page.png | the Launchers page with a launcher open on its Details section -->

## How a table finds its launcher

Each table can name a launcher.  A table that names none uses the default, which is a launcher of its own kind of app.  Three rules follow from that, and they explain most of what the page does:

- Making a launcher the default changes what every unnamed table runs with, all at once.  Tables that name a launcher are not touched.
- A launcher that is switched off cannot play anything.  Its tables go to the default instead, and the page tells you so before it happens.
- A launcher with no program cannot be the default, because nothing would start.

The same rules hold on the cabinet and on any other machine.  A launcher belongs to the install it was made on.  [Several-Machines](Several-Machines) covers keeping more than one in step.

## The grid

One row per launcher.  The default view, **Overview**, shows its **Name**, the number of **Tables** it plays, its **State** and whether it is the **Default**.  The column picker can add **Runs**, which is the app the launcher starts tables with, and **Program**, which is the path.  **Search launchers** filters as you type, and the count says how many launchers there are, or "N of M selected" while you have picked some.

**State** is blank while all is well.  Otherwise it says why the launcher cannot play its tables, and when more than one thing is wrong the worse one is shown:

| State | What it means |
|---|---|
| **No Program** | Nothing to run yet |
| **Program Missing** | The program is not at that path |
| **Switched Off** | Its tables use the default |

A fresh install with nothing set up shows "No launchers yet. Add one and point it at the program that plays your tables." 

## Adding one

The plus button adds a launcher.  Choose Visual Pinball X for Visual Pinball, or **Generic...** for any other program.  A generic launcher takes a program, its arguments and its environment, and none of the Visual Pinball settings described below.  The dialog is titled for the app you chose, such as "New {app} Launcher", and asks for:

- A **Name**.  It is what the launcher is called wherever a table picks one, so give it a name you will recognize in a list, such as the app followed by 4K.  Leave it blank and the next free name is used.  A name is unique without regard to capitals: "Another launcher is already called {name}".
- The paths the app needs.  For Visual Pinball that is the **Program**, and the **Settings File** if you keep one apart.  Each has a browse button.  A blank field is not an error: it means the app's own default, and the dialog says what that is.

The new launcher is switched on.  It becomes the default only if it is the first one for its app, or when you press **Default** on it.

## The panel

### Details

**Details** holds the launcher itself:

- **Name** can be changed at any time.  Tables that use the launcher keep using it.
- **Default** makes it the launcher that tables use unless they name another.  It moves the launcher to the front of the list.  It is refused with "{name} has no program. Set one to make it the default." when there is nothing to run, and with "{name} is switched off. Switch it on to make it the default." when it is off.
- **Enabled** switches the launcher off without removing it.  Turning it off asks first and counts the tables that will use the default instead.  It is refused, with "Switched off, its tables would have no launcher left to run them", when there is nowhere for them to go, and with "Switched off, its tables would go to {name}, which has no program" when the default cannot run them either.
- **Program** is the executable it runs.  A tick beside it says it was found at that path.
- **Arguments** are for a generic launcher.  They are quoted as a shell would quote them, and the program receives them where `{table}` or `{key}` appears, otherwise last.  [Settings](Settings) lists the names you can use there.
- **Settings File** is for Visual Pinball X, and is the `VPinballX.ini` this launcher starts tables with.  Leave it empty and Visual Pinball uses its own.  Give two launchers different files and they play with different displays, sound or input, and neither disturbs the other.
- **Environment** sets variables before launching, one `NAME=value` per line.
- **Clear the Log on Launch**, for Visual Pinball X, deletes Visual Pinball's log before each table, so the log covers only the table you just played.
- **Before a Table Starts** runs a command for each line, after the ones in [Settings](Settings).  **After a Table Exits** runs whenever the ones above ran, even if the program never started.  **A Failure Stops the Launch** decides whether a failing command stops the table from starting.  Off, the failure is only noted in [Logs](Logs).

### Visual Pinball's settings

For Visual Pinball X the remaining sections are its settings, and they edit the file named in **Settings File**.  These are the settings every table starts with.

- **Displays**, **Input**, **Sound**, **Graphics** and **Plugins** hold the ones most people change.
- **All Settings** lists every one.  A search filters by label, key and description, and a filter shows only the settings you have changed.  A setting that is not at its default has a dot beside it and a button to put it back.
- A setting that some tables set for themselves says how many ("N tables set their own") and links to those tables on [Tables](Tables), so you can see what a change here will not reach.
- **Settings file** shows the file and its backups.

While a table is being played the settings are read-only, with "Read-only while a table is playing" and the reason "The program rewrites this file when the table exits, and a change made now would be lost".  Wait for the table to end.

## The menu

A launcher's menu, and the menu for a selection, offers:

- **Duplicate** makes a copy to change.  It suggests "{name} copy" and you can rename it before it is made.  With several selected it goes through them one by one, with **Skip** and **Stop**.  The copy points at the same settings file without owning it, so give the copy a file of its own when you want it to play differently.
- **Back Up Now** and **Restore...** keep and bring back the settings file the launcher's program writes.  They appear for a launcher whose program is on this machine and which has such a file.  [Backups](Backups) covers where the copies are kept and how restoring works.
- **Copy to Devices** sends the launcher to another install that runs the frontend.  It is shown when **Device Management** is on, and asks "Copy “{name}” to which devices?".  The dialog notes that it arrives with the same name, and that if its program is somewhere else there you change it on that device.  Tick "Also copy which tables use it" and the assignments go too.  It is a one-time copy: "A later change on either device stays there".  Without a device to send to, it says "No other known device runs the frontend.", and with none ticked, "No devices picked".
- **Remove** takes it away, after asking "Remove “{name}”?".  The program and any file it points at stay where they are.  The question counts the tables that use it and says what becomes of them: they launch with the default instead, or, when no other launcher can play them, they are left with no launcher.  An install keeps at least one launcher: "A device keeps at least one launcher".

## Jobs people do here

To play a few tables with different display settings, **Duplicate** the launcher, give the copy its own **Settings File**, and change **Displays** on it.  Then pick the new launcher on each of those tables on [Tables](Tables).

To try another build of Visual Pinball, add a launcher whose **Program** points at it.  Leave the default alone, and pick it only on the tables you want to test.

To change what most tables play with, open the launcher that is the default and change its settings, or press **Default** on another.

To switch a launcher off for a while, turn **Enabled** off.  Its tables use the default until you turn it back on.

To put the same launcher on the cabinet, use **Copy to Devices**, then open **Launchers** on that device and set the **Program** to where Visual Pinball lives there.

## When something looks wrong

- A launcher shows **Program Missing**.  The file is not at that path.  Change **Program** to where it is now, or restore the program.
- **Default** is refused.  The launcher has no program, or it is switched off.  The message says which.
- **Enabled** will not turn off.  The tables would have nowhere to go.  Make another launcher with a program the default first.
- A table plays with the wrong settings.  Check which launcher it names on [Tables](Tables), and which **Settings File** that launcher has.  A table can also override a setting for itself.
- **Remove** is greyed.  A device keeps at least one launcher.
- **Back Up Now** and **Restore...** are missing.  Its app keeps no settings file, or its program is not on this machine.
- **Copy to Devices** is missing.  Device Management is off on **Settings > VPinFE > This Device**.
