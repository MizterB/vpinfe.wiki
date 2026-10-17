# Backups

You open **Backups** to see what copies VPinFE is keeping, to restore one after a mistake, or to remove them.  VPinFE takes one by itself before it changes something it cannot easily undo, and the **Reason** column says which change.  **Back Up Now...** takes one whenever you ask.  **Backups** is under **System** in the left menu of the [Manager](The-Manager).

You do not have to do anything for the automatic ones.  They are why the answer to "can I get that back?" is nearly always yes.  Most visits here are to look, and to restore when something went wrong.

![the Backups page on Everything with a copy open in the panel](images/backups-page.png)

## The list

There is one row per copy, newest first:

| Column | What it shows |
|---|---|
| **Name** | What the copy is of |
| **Kind** | What sort of file it holds, such as a game's info, media or a theme, and **Backup** for one you made yourself |
| **Created** | When, in your time, with UTC when you hover the cell |
| **Reason** | What led to the copy, below |
| **Note** | What you wrote when you made the backup |
| **Written by** | The VPinFE version that wrote the file the copy holds, which matters when you are going back from a newer version |
| **Size** | The disk the copy takes |
| **Original missing** | Whether what the copy was a copy of is no longer here |

**Search copies** filters the list as you type, and the line under it counts the copies and the disk they take.

Under the toolbar, a line says "Kept in" and the folder holding the copies, with **Change** beside it.  **Change** opens **Settings > VPinFE > Backups**, where **Backups Folder** is the setting.  If something is wrong with the folder, the line says what.

The views narrow the list by what the copy is of:

| View | What it shows |
|---|---|
| **Everything** | Every copy VPinFE keeps |
| **Games** | Each game's info, kept before an upgrade, an import or a restore |
| **Launchers** | Each launcher's settings file |
| **Media** | Pictures and videos kept before a turn or a restore replaced them |
| **Assets** | Scripts, settings and notes kept before an edit or a restore replaced them |
| **Themes** | The version of a theme kept before an update |
| **VPinFE** | VPinFE's own settings, collections, devices and players |
| **Yours** | The backups you made with **Back Up Now...** |

### Reason

**Reason** says what led to the copy.

| Reason | What it means |
|---|---|
| **Before first change** | Made before the first change VPinFE made to this file |
| **Edit** | Made before you edited the file in VPinFE |
| **Import** | Made before an import replaced the file |
| **Reset** | Made before a reset replaced it |
| **Restore** | Made before a restore replaced it, which is how a restore can be undone |
| **Turn** | Made before a picture or video was turned |
| **Update** | Made before an update replaced a theme |
| **Upgrade** | Made before VPinFE upgraded the file to the current format |
| **Yours** | A backup you made |

### How long a copy is kept

Select a copy and its panel says how long, under **Kept**.

- Most automatic copies stay until VPinFE takes the next copy of the same file.
- A theme's copy stays until the theme's next update.
- A backup you made stays until you delete it.
- A copy made by an older VPinFE stays until the file is upgraded again.

The one to remember is the first.  An automatic copy is replaced by the next one of the same file, so it covers the last change and not the one before it.  Make a backup of your own when you want something kept.

## The panel

A copy's panel repeats the list's columns and adds a sentence under **Reason** on what led to the copy, the **File** it is kept in and how long it is **Kept**.  **Name** opens the game, launcher or theme the copy is of while that still exists.  **Original missing** means what the copy was a copy of is no longer here, such as a game you have since deleted.

A backup you made has a **Note** you can edit afterward, and a **Contents** list of the parts it holds, one line each with its own **Restore**.  A backup of all your games holds each game as a part.  Search narrows the list, and it shows the first 100 with "Showing 100 of N - search to find the rest" under them.  A part cannot be deleted on its own: "A file in a backup is not deleted on its own. Delete the whole backup."

## Taking one

Take one before anything you would not enjoy repeating: a big edit across many games, an import, a move to a new device.  [Backing-Up-and-Moving](Backing-Up-and-Moving) covers the move.

**Back Up Now...** opens a dialog.

- **What** is one of **Everything**, **All games**, **VPinFE's records** or **A launcher's settings file**.  The last adds a list of launchers.
- **Name** starts as your choice and follows it until you type your own.
- **Note** is optional.  It shows in the **Note** column, so write what you are about to do.

Press **Back Up**.  If there is nothing to keep, it tells you so.

## Restoring

Select a copy and press **Restore...** from its menu.  It restores the copy to where it came from.

- A restore keeps a copy of what it replaces, with the reason **Restore**.  When it replaced something, an **Undo** is offered that restores what was there before.
- Restoring VPinFE's own records, or a backup that contains them, restarts VPinFE.  It asks first, and the Manager follows it to its address afterward.
- To restore several, select them and press **Restore...**.  It asks "Restore N copies?" and restores them all.  Anything that could not go back is listed in a warning, with the reason.
- While a table is playing, a restore is refused until the table has closed.
- A copy whose original is missing cannot be restored, and the menu says _What it was a copy of is missing_.

To undo a mistake on one game, choose the **Games** view, find the game and **Restore...** its newest copy.  An edit made inside VPinFE leaves one.

**Copy Path** copies where the copy is kept, for when you want to open it yourself.

### Going back to the release you came from

When copies from before an upgrade exist, **Go back to 2.x...** appears beside **Back Up Now...**.  [Upgrading](Upgrading) covers what it asks and what it restores.

## Clearing out

**Delete** removes a copy for good.  It asks first and says "A deleted copy cannot be restored."

**Clean up...** counts copies by group and deletes the groups you check.  Each group shows how many copies it holds and the disk they take.  A copy can be in more than one group, and it is deleted once.  To free disk space without losing anything you made yourself, check **Automatic older than**.

- **2.x copies** are the copies an older VPinFE wrote.  The dialog notes that the older VPinFE can no longer restore your library.
- **Original missing** are copies of things no longer here.
- **Yours older than** a number of months, three to start, up to 120.
- **Automatic older than** a number of months, three to start, up to 120.

Check the groups you want, read the total at the foot, and press **Delete**.  It asks once more with each group named.

## Moving the folder

Changing **Backups Folder** asks what to do with the copies already made, if there are any: "Move your N backups to the new folder?" with **Move** or **Leave them**.

- **Move** carries them across as a job you can follow under [Jobs](Jobs).  A backup named like one already in the new folder is skipped and stays where it was.  When it is done, a line says how many moved, how many stayed because of a name clash and how many failed.
- **Leave them** saves the setting, and the old folder stops being listed, so those copies no longer appear in Backups.  They are still on disk where they were.

If the new folder cannot hold the copies yet, the question says so and offers only **Leave them**.  A file that was not copied whole is kept in the old folder, and the move says "{name} was not copied whole, so the original was kept".

## When something looks wrong

- No copies.  Nothing has been upgraded, restored or reset yet, and you have made none.
- **Restore...** is unavailable.  The original is missing, or a table is playing.
- A restore asks to restart.  It includes VPinFE's records, and it restores them as VPinFE closes.
- Backups are missing after you changed the folder.  You chose **Leave them**, and the old folder is no longer listed.  Change the setting back to see them again.
- A copy is missing that you expected.  The next copy of the same file replaced it.  See "How long a copy is kept".
