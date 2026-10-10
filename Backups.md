# Backups

**Backups** lists every copy VPinFE keeps, so you can see what exists, bring one back, or clear them out.  VPinFE keeps one before it changes something it cannot easily undo: when it upgrades a file, edits one, imports over one, resets or restores one, turns a picture or video, or updates a theme.  **Back Up Now...** keeps one whenever you ask.

You do not have to do anything for the automatic ones.  They exist so that the answer to "can I get that back?" is nearly always yes.  Most of what you do here is look, and restore when something went wrong.

<!-- SCREENSHOT backups-page.png | the Backups page on Everything with a copy open in the panel -->

## The list

One row per copy, newest first, with its **Name** (what it is a copy of), **Kind**, **Taken**, **Reason**, **Note**, **Written by**, **Size** and whether the **Original gone**.  **Search copies** filters the list as you type, and the line under it counts the copies and the disk they take.

Under the toolbar, a line says "Kept in" and the folder the copies are kept in, with **Change** beside it.  That line goes to **Settings > VPinFE > Backups**, where **Backups Folder** is the setting.  If something is wrong with the folder, the line says what.

| View | What it shows |
|---|---|
| **Everything** | Every copy VPinFE keeps |
| **Games** | Each game's info, kept before an upgrade, an import or a restore |
| **Launchers** | Each launcher's settings file |
| **Media** | Pictures and videos kept before a turn or a restore replaced them |
| **Assets** | Scripts, settings and notes kept before an edit or a restore replaced them |
| **Themes** | The version of a theme kept before an update |
| **VPinFE** | VPinFE's own settings, collections, devices and players |
| **Yours** | The backups you took with **Back Up Now...** |

**Kind** says what sort of file the copy holds: a game's info, a launcher's settings, media, an asset, a theme, settings, collections, devices, players or records, and a **Backup** for one you took yourself.

**Taken** is in your time, and hovering a cell shows UTC.  **Written by** is the VPinFE that wrote the file the copy holds, which matters when you are going back from a newer version.  **Size** is the disk the copy takes.

### Reason

**Reason** says what led to the copy.

| Reason | What it means |
|---|---|
| **Before first change** | Taken before the first change VPinFE made to this file |
| **Edit** | Taken before you edited the file in VPinFE |
| **Import** | Taken before an import replaced the file |
| **Reset** | Taken before a reset replaced it |
| **Restore** | Taken before a restore replaced it, which is how a restore can be undone |
| **Turn** | Taken before a picture or video was turned |
| **Update** | Taken before an update replaced a theme |
| **Upgrade** | Taken before VPinFE upgraded the file to the current format |
| **Yours** | A backup you took |

### How long a copy is kept

Select a copy and its panel says how long, under **Kept**.

- Until VPinFE takes the next copy of the same file, for most automatic copies.
- Until the theme's next update, for a theme.
- Until you delete it, for a backup you took.
- Until the file is upgraded again, for a copy made by an older VPinFE.

## The panel

A copy's panel reads **Name** (which opens the game, launcher or theme it is of, while that still exists), **Kind**, **Reason** with a sentence that says what led to it, **Note**, **Taken**, **Written by**, **Size**, **File** and **Kept**.  **Original gone** means what the copy was taken of is no longer here, such as a game you have since deleted.

A backup you took has a **Note** field you can edit afterward, and a **Contents** list of the parts it holds, one line each with its own **Restore**.  A backup of all your games holds each game as a part.  Search narrows the list, and it shows the first 100 with "Showing 100 of N - search to find the rest" under them.  A part cannot be deleted on its own: "A file in a backup is not deleted on its own. Delete the whole backup."

## Taking one

**Back Up Now...** opens a dialog.

- **What** is one of **Everything**, **All games**, **VPinFE's records** or **A launcher's settings file**.  Choosing the last adds a list of launchers.
- **Name** starts as the choice, and follows it until you type your own.
- **Note** is optional, and shows in the **Note** column so you can find it later.

Press **Back Up**.  It says **Backed up**.  If there is nothing to keep, it says "There is nothing to put in a backup".

Take one before anything you would not enjoy repeating: a big edit across many games, an import, a move to a new computer.  [Backing-Up-and-Moving](Backing-Up-and-Moving) covers moving to another machine.

## Restoring

Select a copy and press **Restore...** from its menu.  It puts the copy back where it came from.

- A restore keeps a copy of what it replaces, with the reason **Restore**.  When it replaced something, an **Undo** is offered that puts back what was there before.
- Restoring VPinFE's own records, or a backup that contains them, restarts VPinFE, and it asks first: "VPinFE restarts to put its records back."  The Console follows it to its address afterward.
- Select several and **Restore...** asks "Restore N copies?" and puts them all back.  Anything that could not go back is listed in a warning, with the reason.
- While a table is playing, a restore is refused: "A table is playing. Put the copy back when it has closed."
- A copy whose original is gone cannot be restored, and the menu says _What it was taken of is gone_.

**Copy Path** copies where the copy is kept, for when you want to open it yourself.

[Upgrading](Upgrading) describes the copies an upgrade makes and going back.

### Going back

When there are copies from before the upgrade to go back to, **Go back to 2.x...** appears beside **Back Up Now...**.  It counts first, such as how many games go back to their old copies and whether your collections do too, and says that VPinFE quits, then puts the copies back, and that nothing is deleted.  Your 3.0 settings stay as they are for a return.  **Go back** quits VPinFE.

## Clearing out

**Delete** removes a copy for good.  It asks first and says "A deleted copy cannot be brought back."

**Clean up...** counts copies by group and deletes the ones you tick.  Each group shows how many copies it holds and the disk they take.  A copy can be in more than one group, and it is deleted once.

- **2.x copies** are the copies an older VPinFE wrote.  The dialog notes that the older VPinFE can no longer put your library back.
- **Original gone** are copies of things no longer here.
- **Yours older than** a number of months, three to start, up to 120.
- **Automatic older than** a number of months, three to start, up to 120.

Tick the groups you want, check the total at the foot, and press **Delete**, which asks once more with each group named.

## Moving the folder

Changing **Backups Folder** asks what to do with the copies already taken, if there are any.  "Move your N backups to the new folder?" with **Move** or **Leave them**.

- **Move** carries them across as a job you can follow under [Jobs](Jobs).  A backup named like one already in the new folder is skipped and stays where it was.  When it is done, a line says how many moved, how many stayed because of a name clash and how many failed.
- **Leave them** saves the setting and the old folder stops being listed, so those copies are no longer in Backups.  They are still on disk where they were.

If the new folder cannot hold the copies yet, the question says so and offers only **Leave them**.  A file that was not copied whole is kept in the old folder, and the move says "{name} was not copied whole, so the original was kept".

## Jobs people do here

To undo a mistake on one game, open **Backups**, choose the **Games** view, find the game and **Restore...** its newest copy.  An edit made inside VPinFE leaves one.

To be safe before a big job, **Back Up Now...** with **Everything** and a note saying what you are about to do.

To get disk back, **Clean up...** and tick **Automatic older than**.

To go back to the version you came from, use **Go back to 2.x...**.

## When something looks wrong

- No copies.  The page says "No copies yet. VPinFE keeps one when it upgrades, restores or resets something, and Back up now keeps one on request."
- **Restore...** is greyed out.  The original is gone, or a table is playing.
- A restore asks to restart.  It includes VPinFE's records, and it puts them back as VPinFE closes.
- Backups are missing after you changed the folder.  You chose **Leave them**, and the old folder is no longer listed.  Change the setting back to see them again.
- A copy is missing that you expected.  Automatic copies are replaced by the next one of the same file.  Take a backup of your own when you want one kept.
