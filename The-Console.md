# The Console

The Console is where you run VPinFE: your library, your settings, and everything the frontend shows.  It is a web page served by VPinFE itself, so any browser on your network can open it.  The address is in [Installation](Installation).

You use it at a computer, with a mouse and a keyboard, to set VPinFE up and look after the library.  The cabinet's own screens are the frontend, and a phone has the [Remote](The-Remote).

![the Games page with numbered marks on the rail (1), the grid (2), the panel (3) and the panel sections (4)](images/console-tour.png)

## The address is where you are

The address in the browser follows you around.  It carries the page, the game or table selected, the section of the panel that is open, and the other things a page can point at, such as a log, a collection, a launcher, a player or a backup.  Reload and you are back in the same place.  Bookmark it, or send someone the address, and they open the same game.

A bare Console address opens the page you were last on.  With none remembered it opens the first place in the rail, which is Overview when that is on.

## The rail

The rail down the left holds every place, in groups:

| Group | Places |
|---|---|
| (no heading) | [Overview](Overview), when it is switched on, which a new install has |
| **Library** | [Games](Games), [Tables](Tables), [Media](Media), [Assets](Assets), [Collections](Collections), [Tags](Tags), [Discovery](Discovery) |
| **Frontend** | [Players](Players), [Launchers](Launchers), [Themes](Themes) |
| **System** | [Settings](Settings), [Devices](Devices), [Metrics](Metrics), [Logs](Logs), [Jobs](Jobs), [Backups](Backups), [About](About) |

A **Community** group appears when an extension adds a place, such as VPinPlay.  Close a group with its arrow and the rail remembers.

Start on [Overview](Overview).  It lists what stands between you and a library that just works, one row per problem, cheapest to ignore last.  A row you do not want to hear about can be dismissed, and it comes back only if something new joins what it counted.  Dismissed rows, and checks you turned off, wait in a Set Aside block under the list, so you can always bring one back.

The rail marks what needs a look:

- A badge on a place says something there wants attention.  **Jobs** counts the jobs that failed since you last opened it, so opening it clears the count.
- A count on **Devices** says how many devices have an update waiting.  Hover over it to see which.

The icon at the top of the rail shrinks it to icons, with every place still one click away.  A narrow window does that by itself, and an icon you pressed yourself is respected.  The workbench, the panel beside the grid, has its own icon to show or hide it, and a button on its bar gives it the whole window, which also shrinks the rail and gives it back when you leave.

At the foot of the rail, in order:

- The VPinFE mark and the build you are running.
- **On your phone** opens a QR code that leads to the [Remote](The-Remote).
- What the install is doing, described next.
- The power icon, a menu for this install: **Restart VPinFE**, **Reopen the frontend windows**, **Quit VPinFE**, **Reboot** and **Power off**.  It offers only what this computer can do.  [Shutdown-and-Reboot](Shutdown-and-Reboot) covers the last two.

### What the install is doing

While nothing runs, the foot of the rail is empty.  Otherwise it shows each job's message and a percentage, such as an import going through a folder.  With several jobs, the first is named, "+N more" follows, and the rest are in its tooltip.  A click opens [Jobs](Jobs).

- **Stop** sits beside a job that can be stopped.  Stopping an import asks first and keeps what it has made so far.  Stopping a recording throws the game being recorded away.
- A recording run that was left waiting shows its state with **Resume** and **Discard**.
- A job that failed since the page opened shows in red.  A click opens [Jobs](Jobs), which also clears it.

## The grid and the panel

A library page is a list with a panel beside it.  The list, called the grid, has one row per thing.  The panel on the right answers for whatever you selected, and it changes with the page.  Sort, filter, search, the columns menu, views of your own, the menu on a right-click and changing several rows at once work the same on every grid, and [Grids-and-Panels](Grids-and-Panels) describes them once.

A link can point at something that is gone.  One to a game that was removed says "No longer in this library", and one to something VPinFE never had says "Not in this library" or "Not found".  That means the link is out of date, not that the Console is broken.

### Saying what a file is

You can drop files on the Console.  Files dropped on a game add to that game.  Files dropped anywhere off a row make a new game, which needs a table among them.  Drop something that is not a table there and the Console tells you to drop it on a game instead.  What happens next is in [Adding-Tables](Adding-Tables).

### Leaving with work unsaved

Some edits are drafts until you save them, such as the rules of a collection or a text file open in an editor.  Move to another place with a draft open and the Console asks "Leave without saving?", listing what is unsaved.  **Leave** goes on and drops the changes.  Cancel keeps you where you are.  Edits that save as you make them never ask.

## Fields that take a path

A field that wants a folder, a file or a program has **Browse**.  It opens a picker that shows the computer VPinFE runs on, not the one holding the browser.  Start from **Places**, type in **Filter**, go **Up**, make a **New Folder**, and press **Choose**.  Folders that hold passwords, keys or browser profiles never show.

Use the picker even when you know the path, because it answers for the right computer.  A path typed from the browser's computer means nothing to VPinFE on the cabinet.

## Reading the library again

VPinFE reads the library when it starts and notices what it changes itself.  After you add, remove or rename folders by hand, press **Reload from Disk** on [Games](Games).  The scan is a job, so [Jobs](Jobs) lists it with its outcome, and when it ends the Console says one of:

- "The library is up to date", when nothing differed.
- "Matched 1 new game", or the count, when the new games were identified.  A second line says how many earlier games that needed a match were matched as well.
- "1 new game needs a match", when none of the new ones could be identified, or "Matched {matched} of {total} new games. {count} need a match." when some could.  With one game waiting, **Show** opens its **Game** section at the match.  With several, **Show Unmatched** lists them.
- "The scan failed", with the reason beneath it.

## Jobs

Work that takes time, such as a scan, an import or a download, runs as a job.  A bar of progress shows while it runs, and the work carries on when you leave the page.  [Jobs](Jobs) lists every one with its outcome, and **View Report** opens what it did.

An import you started tells you how it ended in a notice of its own: "Import finished" when everything came across, "Import finished - did not come across: {count}" when some did not, and "Import stopped" when you stopped it.  Each has **View report**, which opens the games and the reasons.

## How it looks

**Settings > VPinFE > Console** sets **Look**, which is System, Synthwave, Dark or Light, and how dates and times show.  Times are always in your own time zone.

## Features

Each install has four features, **Library**, **Frontend**, **Device Management** and **Overview**.  A new install has all four on.  You switch them at **Settings > VPinFE > This Device**, and an install that chose its own features keeps exactly those.  The rail leaves out the places of a feature the install does not have, so a computer that only holds the library does not show the frontend's pages.  [Several-Machines](Several-Machines) says how to use that.

## Settings that are waiting

Some settings save at once and take effect later.  A line over the page then says "Waiting for a restart: {names}", or "Waiting for the windows to reopen: {names}" when the windows are all it needs, with a button to do it: **Restart VPinFE** or **Reopen Windows**.  **Undo Changes** puts the settings back to what VPinFE is running with, and the cross puts the line away until something new waits.

A restart asks first.  Once you confirm, the page follows VPinFE back when it answers, even at a new port.  With the line put away, the same action leads the power menu, with how many changes wait.

## Reaching the Console

The Console answers at `/` and at `/console`.  The Manager UI is still served at `/manager`.

## When the Console itself misbehaves

- _"Could not load the Console"._  Press **Try Again**.
- _"VPinFE took too long to answer"._  VPinFE is busy or restarting.  **Try Again** asks again.
- _A game is missing from the grid._  It may be filtered or searched out.  The count above the grid says how many there are.
- _A place is missing from the rail._  Its feature is off on **Settings > VPinFE > This Device**.
- _A change did nothing yet._  Look for the "Waiting for a restart" line over the page.
- _A job seems stuck._  Open [Jobs](Jobs) and read its detail.  **Stop** beside it ends it if it can be stopped.
