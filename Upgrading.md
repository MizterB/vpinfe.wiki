# Upgrading

If you run an earlier VPinFE, 3.x reads what you have and upgrades it on its first start.  Your games, tables, media and collections stay where they are.  VPinFE keeps a copy of every file it rewrites, and you can go back from the Console.

This page is for the move itself: what to do first, what VPinFE does on its own, what you may notice afterward, and how to return if you change your mind.  Most people read the first section, start 3.x and see a summary of what happened.

## Before you upgrade

1. _Update the earlier install to the newest release first,_ at least `2.6.0`, even if you plan to stay on 3.x.  If you go back, only `2.6.0` or newer knows how to put 3.x's backups back.  Earlier releases do not look for them.
2. Close the earlier VPinFE.
3. Get 3.x as [Installation](Installation) describes, and start it.

Expect a burst of disk writes on the first start, one for each game.  Nothing follows once it is done.  Setup does not run for an upgraded install.  **Settings > VPinFE > This Device > Setup > Open** asks the same questions when you want them.

## What you see

Open the Console on the first start and a window called **What's New** opens over it, with up to three parts, read in turn and ended with **Done**:

- **What changed** is the release notes for the version you are now running.
- **What it did to your files** says what VPinFE changed in your library.  It lists each thing with a count, such as "N games' metadata brought onto the current format" under **Game Metadata**.  A line under it says that a game whose metadata was changed has the copy it had before beside it.
- **What needs you** lists any step an update asks you to take, when it has one.

A part with nothing to say is left out.  Reading it is all that is asked of you.  However you close it, it counts as read and does not open again.  To see it again, press **What's New** on [About](About).  A link to a particular page shows that page and skips it, and the frontend's own window never shows it, since nobody at the cabinet is reading notes.

## What the first start does

| What | Change |
|---|---|
| Your games | Each game folder's `.info` file is rewritten with an id of its own, so a game keeps its collections and history when you rename it or update its table. The original is kept beside it as `<name>.info.vpinfe-<timestamp>`. |
| Collections | Membership is moved onto those game ids. A game it cannot find is kept in the collection, not dropped. |
| Settings | Read once from `vpinfe.ini` into a new settings file, `vpinfe.json`, beside it. The ini is left where it is, and the comments you wrote in it are not carried over. Every setting carries across, and a setting's older spelling keeps working. |
| Theme options | The options you set on a theme are lifted out of the installed theme and into your settings, so a theme update keeps them. |
| VPS matches | A match you set stays through an update of the table. One that named a particular build is attached to that table instead. |
| High scores | A game's last score is kept under the ROM it was played on. |
| Mobile device | The address of a mobile device you had set becomes a device on the **Devices** page. |
| Themes | A theme written for the earlier line keeps working. |

A collection whose filter picked a single digit or symbol as its letter matches nothing now, because digits and symbols share the `#` group.  Open the collection and save its filter again against `#`.

A collection that lists a game holding several tables uses the table named as the game's default.  [Your-Game-Library](Your-Game-Library) covers how a game is laid out.

## What you may notice

These are the places where VPinFE now behaves in a way you could see, and each is intended:

- A folder holding several tables starts the table the game's metadata describes.  A table you do not want offered can be hidden: see [Tables](Tables).
- A table launched from [The-Remote](The-Remote) records its play, the same as one launched from the wheel: its start count, **Last Played**, runtime and score.
- Media is found by the name of the game file first, then the name of the folder, then the plain name such as `wheel.png`, and a picture in a common format such as `.jpg` counts.  A file you placed by hand that was not shown before may now be.  [Media](Media) covers the names.
- Add-on folders such as `PUPVideos` are recognized whatever their capitalization.  A game that had one may now report a PUP-Pack.
- A game's export is one table, the default, with its companions and notes.  Readme files are imported and travel with the game.
- A media refresh leaves a file of yours alone.  `--claim-user-media` is accepted and does nothing.
- The command line takes `--game` to name a folder, and `--table` still works for a script that uses it.  [Command-Line-Options](Command-Line-Options) lists them.
- The log is quieter at its default level.  [Logs](Logs) shows what is there.

## Backups

Every copy VPinFE keeps is on **System > Backups**, with the reason it was taken.  The copies made by the upgrade have the reason **Upgrade**, and the page says **Taken before VPinFE upgraded this file from 2.x**.  Their **Kept** line says **Until this file is upgraded from 2.x again**.  Pick copies and press **Restore...** to put them back.  [Backups](Backups) covers everything else on the page.

<!-- SCREENSHOT upgrading-backups.png | System > Backups with the old copies and the Go back to 2.x... button -->

## Going back

While copies from the earlier line exist, **Go back to 2.x...** appears on the Backups page.  It asks **Go back to 2.x?** and counts what it will put back, such as how many games go back to their copies and whether your collections go back with them.  It says that VPinFE quits, then puts the copies back, and that nothing is deleted.  "Your 3.0 settings stay as they are for a return" is in there too.  Press **Go back** and VPinFE quits.

Then start the earlier VPinFE as you did before.  What goes back is each game's metadata and your collections.

If there is nothing to put back, the notice says **There is no 2.x copy to go back to**, as it does after the copies are cleaned up.

## Clearing the copies

**Clean up...** on the same page lists **2.x copies** as a group of their own.  Delete them once you are sure you are staying.  After that, the earlier VPinFE can no longer put your library back.  The other groups there, such as **Automatic older than**, do not touch them.

## Jobs people do here

To upgrade safely, update the earlier install to the newest release, close it, then start 3.x.

To read what happened afterward, press **What's New** on [About](About).

To go back, open **System > Backups** and press **Go back to 2.x...**.  Then start the earlier VPinFE.

To free the disk the copies take once you are sure, **Clean up...** and tick **2.x copies**.

## When something looks wrong

- The first start is slow.  It is writing one file for every game, once.
- A collection that matched games by their first letter shows none.  Save its filter again against `#` if the letter was a digit or symbol.
- **Go back to 2.x...** is missing.  There are no copies from the earlier line to go back to.  They may have been cleaned up.
- A setting looks different.  The old ini is where it was.  The new file is `vpinfe.json` beside it, and **Settings** shows the values.
