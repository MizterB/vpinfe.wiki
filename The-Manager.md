# The Manager

The Manager is VPinFE's library and settings pages.  It is where you add games, match them, fill in media, build collections and set VPinFE up.  VPinFE serves it itself, so any browser on your network can open it.  The address is in [Installation](Installation).

What plays on the screens of the VPinFE device, the one VPinFE is installed on, is the frontend, and a phone has the [Remote](The-Remote).

![the Games page with numbered marks on the menu down the left (1), the grid (2), the panel (3) and the panel sections (4)](images/manager-tour.png)

## The address is where you are

The address in the browser follows you around.  It carries:

- The page
- The game or table selected
- The section of the panel that is open
- The other things a page can point at, such as a log, a collection, a launcher, a player or a backup

Reload and you are back in the same place.  Bookmark it, or send someone the address, and they open the same game.

A bare Manager address opens the page you were last on.  With none remembered it opens the first place in the left menu, which is Overview when that is on.

## The left menu

The left menu holds every place, in groups:

| Group | Places |
|---|---|
| (no heading) | [Overview](Overview), when it is switched on, which a new install has |
| **Library** | [Games](Games), [Tables](Tables), **Media & Assets**, **Collections & Tags**, [Discovery](Discovery) |
| **Frontend** | [Players](Players), [Launchers](Launchers), [Themes](Themes) |
| **Community** | A place an extension adds, such as VPinPlay.  The group is there only when an extension adds one |
| **System** | [Settings](Settings), [Devices](Devices), [Extensions](Extensions), [Backups](Backups), [Jobs](Jobs), **Logs & Metrics**, [About](About) |

**Media & Assets**, **Collections & Tags** and **Logs & Metrics** are one entry each, with their pages as tabs along the top: [Media](Media), [Assets](Assets) and [Pictures](Pictures); [Collections](Collections) and [Tags](Tags); [Logs](Logs) and [Metrics](Metrics).  An entry opens on the tab you used last.  The page you are on has a bar along its left edge, and the group headings are tinted so they read apart from the pages.  Close a group with its arrow and the left menu remembers.  On a narrow screen the menu is a drawer.

Start on [Overview](Overview).  It lists what stands between you and a library that just works, one row per problem, cheapest to ignore last.  A row you do not want a notice about can be dismissed, and it returns only if something new is added to what it counted.  Dismissed rows, and checks you turned off, wait in a Dismissed block under the list, so you can always restore one.

The left menu marks what needs review:

- A badge on a place says something there wants attention.  **Jobs** counts the jobs that failed since you last opened it, so opening it clears the count.
- A count on **Devices** says how many devices have an update waiting.  Hover over it to see which.

The icon at the top of the left menu shrinks it to icons, with every place still one click away.  A narrow window does that by itself, and an icon you pressed yourself is respected.  The workbench, the panel beside the grid, has its own icon to show or hide it, and a button on its bar gives it the whole window, which also shrinks the left menu and gives it back when you leave.

At the foot of the left menu, in order:

- The VPinFE mark and the build you are running.
- **On your mobile device** opens a QR code that leads to the [Remote](The-Remote).
- What the install is doing, described next.
- The power icon, a menu for this install: **Restart VPinFE**, **Restart the Frontend**, **Quit VPinFE**, **Reboot** and **Power Off**.  It offers only what this device can do.  On a browser another device signed in, **Sign Out** is the last entry, under its own rule.  [Shutdown and Reboot](Shutdown-and-Reboot) covers the last two.

### Back and Forward

The browser's Back and Forward buttons walk the places you have been.  A click in the left menu, a Settings page, a Logs view or a Discovery tab is a step.  Moving between rows or a panel's sections is not, so Back goes to the page before and not through every game you arrowed past.  Discovery's tab is in the address, so a reload keeps it, and Back asks first when a page has changes you have not saved.

### What the install is doing

While nothing runs, the foot of the left menu is empty.  Otherwise it shows each job's message and a percentage, such as an import going through a folder.  With several jobs, the first is named, "+N more" follows, and the rest are in its tooltip.  A click opens [Jobs](Jobs).

- **Stop** is beside a job that can be stopped.  Stopping an import asks first and keeps what it has made so far.  Stopping a recording throws the game being recorded away.
- A recording run that was left waiting shows its state with **Resume** and **Discard**.
- A job that failed since the page opened shows in red.  A click opens [Jobs](Jobs), which also clears it.

## The grid and the panel

A library page is a list with a panel beside it.  The list, called the grid, has one row per thing.  The panel on the right answers for whatever you selected, and it changes with the page.  These work the same on every grid, and [Grids and Panels](Grids-and-Panels) describes them once:

- Sort, filter and search
- The columns menu and views of your own
- The menu on a right-click
- Changing several rows at once

### Saying what a file is

You can drop files on the Manager.  Files dropped on a game add to that game.  Files dropped anywhere off a row make a new game, which needs a table among them.  What happens next is in [Adding Tables](Adding-Tables).

### Leaving with work unsaved

Some edits are drafts until you save them, such as the rules of a collection or a text file open in an editor.  Move to another place with a draft open and the Manager asks "Leave without saving?", listing what is unsaved.  **Leave** goes on and drops the changes.  Cancel keeps you where you are.  Edits that save as you make them never ask.

## Fields that take a path

A field that wants a folder, a file or a program has **Browse**.  It opens a picker that shows the VPinFE device, not the one holding the browser.  Start from **Places**, type in **Filter**, go **Up**, make a **New Folder**, and press **Choose**.  Folders that hold passwords, keys or browser profiles never show.

Use the picker even when you know the path, because it answers for the right device.  A path typed from the browser's device means nothing to the VPinFE device.

## Reading the library again

VPinFE reads the library when it starts and notices what it changes itself.  After you add, remove or rename folders yourself, press **Reload** on [Games](Games).  The scan is a job, so [Jobs](Jobs) lists it with its outcome, and when it ends the Manager says one of:

- "The library is up to date", when nothing differed.
- "Matched 1 new game", or the count, when the new games were identified.  A second line says how many earlier games that needed a match were matched as well.
- A notice says how many new games need a match.  With one game waiting, **Show** opens its **Game** section at the match.  With several, **Show Unmatched** lists them.
- "The scan failed", with the reason beneath it.

## Jobs

Work that takes time, such as a scan, an import or a download, runs as a job.  A bar of progress shows while it runs, and the work carries on when you leave the page.  [Jobs](Jobs) lists every one with its outcome, and **View Report** opens what it did.

A notice tells you how an import you started ended, whether it finished, left some games behind or was stopped.  Each has **View report**, which opens the games and the reasons.

## Appearance

**Settings > VPinFE > Manager** sets **Appearance**, which is System, Synthwave, Dark or Light, and how dates and times show.  Times are always in your own time zone.

## Features

Each install has four features, **Library**, **Frontend**, **Device Management** and **Overview**.  A new install has all four on.  You switch them at **Settings > VPinFE > This Device**, and an install that chose its own features keeps exactly those.  The left menu leaves out the places of a feature the install does not have, so a device that only holds the library does not show the frontend's pages.  [Several Devices](Several-Devices) says how to use that.

## Settings that are waiting

Some settings save at once and take effect later.  A line over the page then says "Waiting for a restart: {names}", or "Waiting for the windows to reopen: {names}" when the windows are all it needs, with a button to do it: **Restart VPinFE** or **Restart Frontend**.  **Undo Changes** returns the settings to what VPinFE is running with, and the cross hides the line until something new waits.

A restart asks first.  Once you confirm, the page follows VPinFE back when it answers, even at a new port.  With the line put away, the same action leads the power menu, with how many changes wait.

## Reaching the Manager

The Manager answers at `/` and at `/manager`.

## When the Manager itself misbehaves

- _"Could not load the Manager"._  Press **Try Again**.
- _"VPinFE took too long to answer"._  VPinFE is busy or restarting.  **Try Again** asks again.
- _A game is missing from the grid._  It may be filtered or searched out.  The count above the grid says how many there are.
- _A place is missing from the left menu._  Its feature is off on **Settings > VPinFE > This Device**.
- _A change did nothing yet._  Look for the "Waiting for a restart" line over the page.
- _A job seems stuck._  Open [Jobs](Jobs) and read its detail.  **Stop** beside it ends it if it can be stopped.

## Less common cases

- A link can point at something that no longer exists.  One to a game that was removed says "No longer in this library", and one to something VPinFE never had says "Not in this library" or "Not found".  That means the link is out of date, not that the Manager is broken.
