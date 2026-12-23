# Backups

You open **Backups** to see what backups VPinFE is keeping, to restore one after a mistake, or to remove them.  VPinFE makes one by itself before it changes something it cannot easily undo, and the **Reason** column says which change.  **Back Up Now…** makes one whenever you ask.  **Backups** is under **System** in the left menu of the [Manager](The-Manager).

You do not have to do anything for the automatic ones.  They are why the answer to "can I restore that?" is nearly always yes.  Most visits here are to look, and to restore when something went wrong.

![the Backups page on Everything with a backup open in the panel](images/backups-page.png)

## The list

There is one row per backup, newest first.  **Restore…** is the first button in a backup's panel, and **Clean Up…** is a button on the page.


| Column | What it shows |
|---|---|
| **Name** | What the backup is of |
| **Kind** | What sort of file it holds, such as a game's info, media or a theme, and **Backup** for one you made yourself |
| **Table** | In the **Tables** view, the table the file belonged to, with its version and authors where known |
| **Created** | When, in your time, without the seconds, with the seconds and UTC when you hover the cell |
| [**Reason**](#reason) | What led to the backup, below |
| **Note** | What you wrote when you made the backup |
| **Written by** | The VPinFE version that wrote the file the backup holds, which matters when you are going back from a newer version |
| **Size** | The disk the backup takes |
| **Original missing** | Whether its original is no longer here |
| **File** | The backup's own file name, with where it is kept when you hover the cell |

Each view below shows the columns that suit it.  **Search backups** filters the list as you type, and the line under it counts the backups and the disk they take.

Under the toolbar, a line says "Kept in" and the folder where backups go.  It is for reading, and **Backups Folder** under **Settings > VPinFE > Backups** is where you change it.  When something is wrong with the folder, the line says what, in red, and **Change** appears beside it to open that page.  A folder that is missing, on a share that is not connected, not a folder at all or read-only counts as wrong.

While the folder has a problem, **Settings** in the left menu and **Backups** among the pages of Settings carry a red mark, so you see it without opening Backups.

The views narrow the list by what the backup is of:

| View | What it shows |
|---|---|
| **Everything** | Every backup VPinFE keeps |
| **Games** | Each game's info, kept before an upgrade, an import or a restore |
| **Launchers** | Each launcher's settings file |
| **Media** | Pictures and videos kept before a rotation, a conversion, a move, a new file or a restore replaced them |
| **Tables** | A table file kept before another file took its place or before it was deleted, with its plays, rating and tags |
| **Assets** | Scripts, settings and notes kept before an edit, a move or a restore replaced them |
| **Themes** | The version of a theme kept before an update |
| **VPinFE** | VPinFE's own settings, collections, devices and players |
| **Yours** | The backups you made with **Back Up Now…** |

### Reason

**Reason** says what led to the backup.

| Reason | What it means |
|---|---|
| **Before first change** | Made before the first change VPinFE made to this file |
| **Edit** | Made before you edited the file in VPinFE |
| **Import** | Made before an import replaced the file |
| **Move** | Made before **Move to a Table…** or **Move to Game** replaced a file |
| **Delete** | Made before a table was deleted from disk with **Delete from Disk** |
| **Replace** | Made before a new file replaced this one |
| **Reset** | Made before a reset replaced it |
| **Restore** | Made before a restore replaced it, which is how a restore can be undone |
| **Rotate** | Made before a picture or video was rotated |
| **Convert** | Made before a file was converted to another format |
| **Update** | Made before an update replaced a theme |
| **Upgrade** | Made before VPinFE upgraded the file to the current format |
| **Yours** | A backup you made |

**Replace** is the one you meet most when you work on media.  A picture or video you drop on a game, import, choose from a source, download or record over one already there is kept first, so the one it replaced is a **Restore…** away.  A slot with nothing in it keeps nothing.  When the backups folder cannot be written to, the new file is refused and the old one stays where it is.

A table whose file is swapped for another with **Replace Table File…**, **Update** or **Use Instead** is kept the same way, with the reason **Replace**, and so is a table deleted with **Delete from Disk**, with the reason **Delete**.  A PinMAME file that an import replaces is kept first too, and so is the game's own scores file when **Use the shared scores** swaps it for the shared one.

The backup holds the table's file with its plays, rating and tags, and any of its own files that were not carried to the new table are kept as backups of their own.

**Restore…** on the table's backup puts the file back in the game's folder and gives the table its plays, rating and tags again.  Like any restore it is refused while the table is playing.  [Tables](Tables) and [Adding Tables](Adding-Tables#replace-or-keep-both) cover the swap.

### How long a backup is kept

Select a backup and its panel says how long, under **Kept**.

- Most automatic backups stay until VPinFE takes the next backup of the same file.
- A theme's backup stays until the theme's next update.
- A backup you made stays until you delete it.
- A backup made by an older VPinFE stays until the file is upgraded again.

The one to remember is the first.  An automatic backup is replaced by the next one of the same file, so it covers the last change and not the one before it.  Make a backup of your own when you want something kept.

## The panel

A backup's panel repeats the list's columns and adds a sentence under **Reason** on what led to the backup, the **File** it is kept in and how long it is **Kept**.  **Name** opens the game, launcher or theme the backup is of while that still exists.  **Original missing** means what the backup was a backup of is no longer here, such as a game you have since deleted.

A backup you made has a **Note** you can edit afterward, and a **Contents** list of the parts it holds, one line each with its own **Restore**.  A backup of all your games holds each game as a part.  Search narrows the list, and it shows the first 100 with "Showing 100 of N - search to find the rest" under them.  A part cannot be deleted on its own: "A file in a backup is not deleted on its own. Delete the whole backup."

## Making one

Make one before anything you would not enjoy repeating: a big edit across many games, an import, a move to a new device.  [Backing Up and Moving](Backing-Up-and-Moving) covers the move.

**Back Up Now…** opens a dialog.

- **What** is one of **Everything**, **All games**, **VPinFE's records** or **A launcher's settings file**.  The last adds a list of launchers.
- **Name** starts as your choice and follows it until you type your own.
- **Note** is optional.  It shows in the **Note** column, so write what you are about to do.

Press **Back Up**.  If there is nothing to keep, it tells you so.

## Restoring

Select a backup and press **Restore…** from its menu.  It restores the backup to where it came from.

- A restore keeps a backup of what it replaces, with the reason **Restore**.  When it replaced something, an **Undo** is offered that restores what was there before.
- Restoring VPinFE's own records, or a backup that contains them, restarts VPinFE.  It asks first, and the Manager follows it to its address afterward.
- To restore several, select them and press **Restore…**.  It asks "Restore N backups?" and restores them all.  Anything that could not go back is listed in a warning, with the reason.
- While a table is playing, a restore is refused until the table has closed.
- A backup whose original is missing cannot be restored, and the menu says _Its original is missing_.

To undo a mistake on one game, choose the **Games** view, find the game and **Restore…** its newest backup.  An edit made inside VPinFE leaves one.

**Copy Path** copies where the backup is kept, for when you want to open it yourself.

### Going back to the release you came from

When backups from before an upgrade exist, **Go Back to 2.x** appears beside **Back Up Now…**.  [Upgrading](Upgrading) covers what it asks and what it restores.

## Clearing out

**Delete** removes a backup for good.  It asks first and says "A deleted backup cannot be restored."

**Clean Up…** counts backups by group and deletes the groups you check.  Each group shows how many backups it holds and the disk they take.  A backup can be in more than one group, and it is deleted once.  To free disk space without losing anything you made yourself, check **Automatic older than**.

- **2.x backups** are the backups an older VPinFE wrote.  The dialog notes that the older VPinFE can no longer restore your library.
- **Original missing** are backups of things no longer here.
- **Yours older than** a number of months, three to start, up to 120.
- **Automatic older than** a number of months, three to start, up to 120.

Check the groups you want, read the total at the foot, and press **Delete**.  It asks once more with each group named.

## Moving the folder

Changing **Backups Folder** asks what to do with the backups already made, if there are any: "Move your N backups to the new folder?" with **Move** or **Leave them**.

- **Move** carries them across as a job you can follow under [Jobs](Jobs).  A backup named like one already in the new folder is skipped and stays where it was.  When it is done, a line says how many moved, how many stayed because of a name clash and how many failed.
- **Leave them** saves the setting, and the old folder stops being listed, so those backups no longer appear in Backups.  They are still on disk where they were.

If the new folder cannot hold the backups yet, the question says so and offers only **Leave them**.  A file that was not copied whole is kept in the old folder, and the move says "{name} was not copied whole, so the original was kept".

## When something looks wrong

- No backups.  Nothing has been upgraded, restored or reset yet, and you have made none.
- **Restore…** is unavailable.  The original is missing, or a table is playing.
- A restore asks to restart.  It includes VPinFE's records, and it restores them as VPinFE closes.
- Backups are missing after you changed the folder.  You chose **Leave them**, and the old folder is no longer listed.  Change the setting back to see them again.
- A backup is missing that you expected.  The next backup of the same file replaced it.  See "How long a backup is kept".
- The "Kept in" line is red and **Change** is beside it.  The backups folder cannot be written to.  Press **Change**, fix the folder or reconnect the share, and the mark goes.  Until then **Back Up Now…** cannot save, and a picture or video will not replace one that is already there.

## Less common cases

- A picture added to an empty slot keeps nothing, because nothing was replaced, so it goes in even while the folder has a problem.
- A game whose info file holds no game id has nothing to file a backup under, and a file replaced in its folder is not kept.
- The default folder is fine until it exists, and the first backup makes it.
