# Upgrading

You run an earlier VPinFE and want to move to 3.x.  Start 3.x and it reads what you have and upgrades it on its first start.  Your games, tables, media and collections stay where they are.  VPinFE keeps a copy of everything it rewrites, so you can go back from the Manager if you change your mind.

## Before you upgrade

1. Update the earlier install to the newest release first, at least `2.6.0`, even if you plan to stay on 3.x.  If you go back, only `2.6.0` or newer knows how to restore 3.x's backups.  Earlier releases do not look for them.
2. Close the earlier VPinFE.
3. Download 3.x as [Installation](Installation) describes, and start it.

The first start writes one file for every game, so a big library takes a while and the disk is busy.  Leave it until the Manager opens.  It happens once.

Setup does not run for an upgraded install, because your answers are already there.  **Settings > VPinFE > This Device > Setup > Open** asks the same questions when you want them.

## What you see

The first time you open the Manager, a window called **What's New** opens over it, with up to three parts you read in turn and end with **Done**:

- **What changed** is the release notes for the version you are now running.
- **What it did to your files** says what VPinFE changed in your library, with a count for each, such as "N games' metadata upgraded to the current format" under **Game Metadata**.  A game whose metadata was changed has the copy it had before beside it.
- **What needs you** lists any step an update asks you to take, when it has one.

On a beta release, the last part also carries the **Tell Me About New Beta Releases** switch, switched on, which offers each new beta as soon as it is published.  Switch it off to stay on Stable.  [This Device](Settings-This-Device#version) covers **Channel**, the same setting.

A part with nothing to say is left out.  However you close the window, it counts as read and does not open again.  To see it again, press **What's New** on [About](About).  The frontend's own window never shows it, since nobody playing is reading notes.

## What the first start changes

| What | What happens |
|---|---|
| Your games | Each game gets an id of its own, so it keeps its collections and history when you rename it or update its table.  The copy it had before is kept beside it. |
| Collections | Membership moves onto those ids.  A game VPinFE cannot find stays in the collection. |
| Settings | Every setting carries across.  Your old settings file stays where it was, and **Settings** shows the values VPinFE now uses.  Comments you wrote in the old file are not carried over. |
| Theme options | The options you set on a theme are kept with your settings, so a theme update leaves them alone. |
| VPS matches | A match you set stays through an update of the table.  One that named a particular build is attached to that table instead. |
| High scores | A game's last score is kept under the ROM it was played on. |
| Mobile device | The address of a mobile device you had set becomes a device on the **Devices** page. |
| Themes | A theme written for the earlier line keeps working. |

One collection may need a second look.  A collection whose filter picked a single digit or symbol as its letter matches nothing now, because digits and symbols share the `#` group.  Open it and save its filter again against `#`.

A collection that lists a game holding several tables uses the table named as the game's default.  [Your Game Library](Your-Game-Library) covers how a game is laid out.

## What you may notice

- A folder holding several tables starts the table the game's metadata describes.  Hide a table you do not want offered: see [Tables](Tables).
- A table launched from [The Remote](The-Remote) records its play, the same as one launched from the wheel: its start count, **Last Played**, runtime and score.
- Media is found by the name of the game file first, then the name of the folder, then the plain name such as `wheel.png`, and a picture in a common format such as `.jpg` counts.  A file you placed yourself that was not shown before may now be.  [Media](Media) covers the names.
- Add-on folders such as `PUPVideos` are recognized whatever their capitalization.  A game that had one may now report a PUP-Pack.
- A game's export is one table, the default, with its companions and notes.  Readme files are imported and travel with the game.
- A media refresh leaves a file of yours alone.
- A release id from the earlier line moves onto its table when the game is upgraded, so media downloads for a table that had one.
- A script that starts VPinFE can name a game folder with `--game`, and `--table` still works.  [Command Line Options](Command-Line-Options) lists them.
- The log is quieter at its default level.  [Logs](Logs) shows what is there.

## The backups it keeps

Every backup VPinFE keeps is on **System > Backups**, with the reason it was made.  The backups made by the upgrade have the reason **Upgrade**, and the page says **Made before VPinFE upgraded this file from 2.x**.  Their **Kept** line says **Until this file is upgraded from 2.x again**.  Pick backups and press **Restore…** to restore them.  [Backups](Backups) covers everything else on the page.

![System > Backups with the old backups and the button that goes back](images/upgrading-backups.png)

## Going back

While backups from the earlier line exist, **Go Back to 2.x** appears on the Backups page.  It asks **Go back to 2.x?** and counts what it will restore, such as how many games return to their backups and whether your collections go with them.  It says that VPinFE quits, then restores the backups, and that nothing is deleted.  "Your 3.0 settings stay as they are for a return" is in there too.

1. Open **System > Backups** and press **Go Back to 2.x**.
2. Read the counts, then press **Go Back**.  VPinFE quits.
3. Start the earlier VPinFE as you did before.

What is restored is each game's metadata and your collections.

If there is nothing to restore, the notice says **There is no 2.x backup to go back to**.  That is the case after the backups are cleaned up.

## Clearing the backups

Once you are sure you are staying, **Clean Up…** on the same page lists **2.x backups** as a group of their own.  Check it and delete them to free the disk.  After that, the earlier VPinFE can no longer restore your library.  The other groups there, such as **Automatic older than**, do not touch them.

## When something looks wrong

- The first start is slow.  It is writing one file for every game, once.
- A collection that matched games by their first letter shows none.  Save its filter again against `#` if the letter was a digit or symbol.
- **Go Back to 2.x** is missing.  There are no backups from the earlier line to go back to.  They may have been cleaned up.
- A game is listed as **Older Format** under **Needs You** on [Overview](Overview).  Its metadata is still on an earlier format.  Press **Upgrade** and confirm "Upgrade every game to the current format?".  Each game's metadata file is copied first, with the reason **Upgrade**.
- A setting looks different.  Your old settings file is where it was, and **Settings** shows the values VPinFE now uses.
