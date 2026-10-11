# The Console

The Console is where you run VPinFE: your library, your settings and everything the frontend shows.  It is a web page served by VPinFE itself, so any browser on your network can open it.  Use the address in [Installation](Installation).

You come here at a computer, with a mouse and a keyboard, to set VPinFE up and to look after the library.  The cabinet's own screens are the frontend, and a phone has the [Remote](The-Remote).  This page is the tour of the parts every Console page shares, so the pages for each place can stick to what is particular to them.

<!-- SCREENSHOT console-tour.png | the Games page with numbered marks on the rail (1), the grid (2), the panel (3) and the panel sections (4) -->

In the picture, 1 is the rail, 2 the grid, 3 the panel and 4 the sections of the panel.

## The address is where you are

The address in the browser follows you around.  It carries the page, the game or table selected, the section of the panel that is open, and the other places a page can be pointed, such as a log, a collection, a launcher, a player or a backup.  Reload and the Console comes back to the same place.  A bare Console address opens the page you were last on.  With no page remembered it opens the first place in the rail, which is Overview when it is on.  Bookmark it, or send someone the address, and they land on the same game.  

## The rail

The rail down the left holds every place, in groups:

| Group | Places |
|---|---|
| **Overview** | [Overview](Overview), when it is switched on, which a new install has |
| **Library** | [Games](Games), [Tables](Tables), [Media](Media), [Assets](Assets), [Collections](Collections), [Tags](Tags) |
| **Frontend** | [Players](Players), [Launchers](Launchers), [Themes](Themes) |
| **System** | [Settings](Settings), [Devices](Devices), [Metrics](Metrics), [Logs](Logs), [Jobs](Jobs), [Backups](Backups), [About](About) |

[Overview](Overview) sits above them, first in the rail.  A **Community** group appears when an extension adds a place, such as VPinPlay.  Close a group with its arrow and the rail remembers.

The rail marks what needs a look:

- A badge on a place says something there wants attention.  **Jobs** counts the jobs that failed since you last opened it, so opening it clears the count.
- A count on **Devices** says how many devices have an update waiting.  Hover over it for "Update waiting: {devices}" naming them, or, past three, "{count} devices have an update waiting".

The icon at the top of the rail, with the tooltip "Show or hide the navigation", shrinks it to icons, with every place still one click away.  A narrow window does that by itself, and an icon you pressed yourself is respected.  The workbench, the panel beside the grid, has its own icon, "Show or hide the workbench", and a button on its bar, "Give the workbench the whole window", which also shrinks the rail and gives it back when you leave.

At the foot of the rail, in order:

- The VPinFE mark and the build you are running.
- **On your phone** opens a QR code that leads to the [Remote](The-Remote).
- What the install is doing, described next.
- The power icon, a menu for this install: **Restart VPinFE**, **Reopen the frontend windows**, **Quit VPinFE**, **Reboot** and **Power off**.  It offers only what this computer can do.  [Shutdown-and-Reboot](Shutdown-and-Reboot) covers the last two.

### What the install is doing

Nothing is drawn at the foot while nothing is running.  Otherwise:

- A running job shows its message and a percentage, such as an import going through a folder.  If several run, the first is named and "+N more" follows, with the rest in its tooltip.  A click opens [Jobs](Jobs).
- **Stop** sits beside a job that can be stopped.  Stopping an import asks "Stop the import?" first and explains "It stops after the game it is on. What it has made so far stays."  Stopping a recording asks "Stop recording?", and the game being recorded is thrown away.
- A recording run that was left waiting shows its state with **Resume** and **Discard**.
- A job that failed since the page opened shows in red.  A click opens [Jobs](Jobs), which also dismisses it.

## The grid and the panel

A library page is a list with a panel beside it.  The list, called the grid, has one row per thing.  The panel on the right answers for whatever you selected, and it changes with the page.

- _Sort and filter_ from any column header.  The funnel on a header filters by that column's values.
- _Search_ finds a row by the words its columns show.
- _Choose columns_ with the button beside **View**.  Drag a column to move it or its edge to resize it.  The Console keeps only what you changed.
- _View_ picks a preset set of columns.  Each page offers its own, and a view you build can be saved with **Save As…** from the same button.
- _Art in the list_ is set under **Thumbnail Settings…**, in the same menu.

Select a row and the panel shows it.  Select several and the panel is about all of them: a setting that differs reads **Varies**, and a change writes to every row, with **Undo**.  [Changing-Many-Tables](Changing-Many-Tables) covers it.  A search that hides part of a selection still counts it, and says so.

The arrows at the top of the panel step to the previous or next row.  The expand button gives the panel the whole window, and the button beside it hides it.  The panel's sections run down its left side, such as **Game**, **Media** and **Guides**.

A row's menu, the panel's menu and the menu for a selection hold the same actions.  Right-click a row for it, and right-clicking inside a selection acts on all of it.

Something you were pointed at may not be there.  A link to a game that was removed says "No longer in this library".  One to something VPinFE never had says "Not in this library", or "Not found".  Nothing is wrong with the Console: the thing in the address is gone.

### Saying what a file is

You can drop files on the Console.  Files dropped on a game add to that game.  Files dropped on the page itself make a new game, which needs a table among them.  Drop something that is not a table there and the Console says "Drop this on a game to add it to that one, or drop a table to make a new game".  What happens next is in [Adding-Tables](Adding-Tables).

### Leaving with work unsaved

Some edits are drafts until you save them, such as the rules of a collection or a text file open in an editor.  Move to another place with a draft open and the Console asks "Leave without saving?", listing what is unsaved and saying "The changes you made are lost".  **Leave** goes on and drops them.  Cancel keeps you where you are.  Edits that save as you make them never ask.

## Fields that take a path

A field that wants a folder, a file or a program has **Browse**.  It opens a picker that shows the computer VPinFE runs on, not the one holding the browser.  Start from **Places**, type in **Filter**, go **Up**, make a **New Folder**, and press **Choose**.  Folders that hold passwords, keys or browser profiles never show.

Use the picker even when you know the path, because it answers for the right computer.  A path typed from the browser's computer means nothing to VPinFE on the cabinet.

## Reading the library again

VPinFE reads the library when it starts and notices what it changes itself.  When you have added, removed or renamed folders by hand, press **Reload from Disk** on [Games](Games), whose hint reads "Read the library folders again".  The Console says "Reading the library from disk" while it works, and then one of:

- "The library is up to date", when nothing differed.
- "Matched 1 new game", or the count, when the new games were identified.  A second line says how many earlier games that needed a match were matched as well.
- "1 new game needs a match", or the count, when none of the new ones could be identified.  "Matched {matched} of {total} new games. {count} need a match." when some could.  With one game waiting, **Show** opens its **Game** section at the match.  With several, **Show Unmatched** lists them.
- "The scan failed", with the reason beneath it.

The scan is a job, so it is listed in [Jobs](Jobs) with its outcome.

## Jobs

Work that takes time, such as a scan, an import or a download, runs as a job.  A bar of progress shows while it runs, and the work carries on when you leave the page.  [Jobs](Jobs) lists every one with its outcome, and **View Report** opens what it did.

An import you started tells you how it ended in a notice of its own:

- "Import finished", when everything came across.
- "Import finished - did not come across: {count}", when some did not.
- "Import stopped", when you stopped it.

Each has **View report**, which opens the games and the reasons.

## How it looks

**Settings > VPinFE > Console** sets **Look**, which is System, Synthwave, Dark or Light, and how dates and times show.  Times are always in your own time zone.

## Features

Each install has four features, **Library**, **Frontend**, **Device Management** and **Overview**.  A new install has all four on.  They are switched on at **Settings > VPinFE > This Device**, and an install that chose its own features keeps exactly those.  The rail leaves out the places of a feature the install does not have.  A computer that only holds the library does not show the frontend's pages.  [Several-Machines](Several-Machines) says how to use that.

## Settings that are waiting

Some settings are saved at once and take effect later.  A line over the page then says "Waiting for a restart: {names}", or "Waiting for the windows to reopen: {names}" when the windows are all it needs, with a button to do it: **Restart VPinFE** or **Reopen Windows**.  **Undo Changes** puts the settings back to what VPinFE is running with, and the cross puts the line away until something new waits.

A restart asks first.  Once confirmed, the line says "Restarting VPinFE. This page follows when it is back.", and the page reconnects when VPinFE answers, even at a new port.  With the line put away, the same action leads the power menu, with how many changes wait.

## Reaching the Console

The Console answers at `/` and at `/console`.  The Manager UI is still served at `/manager`.

If the Console cannot start, it says "Could not load the Console", with **Try Again**.  "VPinFE took too long to answer" means VPinFE is busy or restarting, and **Try Again** asks again.

## Jobs people do here

To go back to a game later, copy the address with it selected.

To compare two tables, filter the grid, select both, and read the panel: what differs says **Varies**.

To change many at once, select them, change the setting in the panel, and use **Undo** if it was wrong.

To make a game from files, drop them on the page.

To see what a long job did, open **Jobs**, or press **View report** on the notice.

To get at the library after editing it by hand, **Reload from Disk** on Games.

To make room, hide the navigation or the workbench with their icons, or give the workbench the whole window.

To restart VPinFE, use the power icon at the foot of the rail.

## When something looks wrong

- A game is missing from the grid.  It may be filtered or searched out.  The count above the grid says how many there are.
- A link says "No longer in this library".  The game was removed or renamed since the link was made.
- The Console asks "Leave without saving?".  There is a draft open.  **Leave** drops it.
- A place is missing from the rail.  Its feature is off on **Settings > VPinFE > This Device**.
- The Console says "VPinFE took too long to answer".  VPinFE is busy or restarting.  **Try Again**.
- A change did nothing yet.  Look for the "Waiting for a restart" line over the page.
- A job seems stuck.  Open [Jobs](Jobs) and read its detail.  **Stop** beside it ends it if it can be stopped.
