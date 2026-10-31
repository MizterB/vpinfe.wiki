# Backing Up and Moving

You want a copy of your VPinFE setup to restore after a mistake or a failed disk, or you are moving to a new device and want everything to come with you.  The tables and their pictures and videos are big and are in your library folders, so you copy them the way you copy any large folder.  The rest of the setup is small, and VPinFE copies it for you.

You take and restore those copies on [Backups](Backups), under **System** in the left menu of the [Manager](The-Manager), VPinFE's library and settings pages.

## What makes up a setup

| What | Where it lives | Does **Back Up Now...** keep it |
|---|---|---|
| Your games' details: names, matches, ratings, ids | In each game's own folder | Yes, under **All games** |
| Settings, collections, tags, players and mobile devices | The config folder | Yes, under **VPinFE's records** |
| Launcher settings | Where each launcher keeps them | Yes, for each launcher |
| Tables, backglasses, ROMs, pictures, videos | Your library folders | No |
| Themes, extensions and player pictures | The config folder | No |
| This install's own identity and what it is doing right now | The state folder | No, and it should not travel |

**Everything** is **All games**, **VPinFE's records** and every launcher's settings in one backup.  It never holds tables or media, so a backup stays small.  [About](About) shows where each folder is on your device, and [File-Locations](File-Locations) lists them.

Each game carries its id in its own folder.  Collections and each player's history are tied to that id, which is why your library folders and a backup fit together after a move.

## Make a copy

On [Backups](Backups), open the plus menu and choose **Back Up Now...**.  Pick **What** to keep:

- **All games** keeps every game's details.
- **VPinFE's records** keeps settings, collections, tags, players and devices.
- **A launcher's settings file** keeps one launcher's settings.  It appears once a launcher exists.
- **Everything** keeps all of them.  If you only do one, do this one.

**Name** is filled in for you and can be changed.  **Note** is optional, and is the place for "before the move".  Press **Back Up**.  One press makes one backup, one zip and one row on the page.  A game's panel and the Games menu offer **Back Up Now...** for just that game.

VPinFE never deletes a backup you make to free room, and you can edit its **Note** later.  Copies VPinFE makes on its own, before an upgrade or an edit, are kept differently: [Backups](Backups) says how.

## Restore it

Select a backup and choose **Restore...**.  It asks first, then restores every part it can.  A part that has nowhere to go is listed, with the reason, under "Some could not go back".

- A game's details go back to the game with the same id.  What they replace is kept as a copy.
- Your records wait until VPinFE restarts.  The dialog says "VPinFE restarts to restore its records".
- A launcher's settings go back only to a launcher with the same id on this device, and not while a table is playing.  Close the table first.

To restore one part, open the backup, search under **Search this backup**, and restore that part alone.  A restore keeps a copy of what it replaced, so a wrong restore can be undone.

## Keep them somewhere safe

Backups go in the config folder at first, so a disk that fails takes them with the setup.  Under **Settings > VPinFE > Backups**, **Backups Folder** names another place, such as a share on another device.  VPinFE asks first whether to move the backups already made.  **Move** carries them.  **Leave them** keeps them where they are, and Backups stops listing them.  A backup whose name is already in the new folder is skipped.

A folder that is missing or cannot be written to is refused, so a share that is not connected never fills the wrong disk.  [Backups](Backups) then says what is wrong in red under the toolbar, with **Change** beside it, and **Settings** in the left menu carries a red mark until the folder works again.

## Carry it to another device

1. Install VPinFE on the new device, as [Installation](Installation) describes, and start it once.
2. Copy your library folders to it.  Copy each game's whole folder, so its id comes with it.  A backup of the library to a drive or a share is the same copy.
3. Copy the backup file into the new device's backups folder, the one named under **Backups Folder**.  It appears on the Backups page.  Or point **Backups Folder** at the share that holds it.
4. Under **Settings > Library > Folders**, add the library folders as they are on this device, so the restore can find each game by its id.
5. On [Backups](Backups), select the **Everything** backup and choose **Restore...**.  VPinFE restarts to restore its records.
6. Check **Settings > Library > Folders** again.  Your library folders are part of the settings, so the restore replaced the paths you added with the ones the old device had.  Set them to where the folders are on this device.
7. Reinstall your themes on [Themes](Themes).  If you made your own themes, extensions or player pictures, copy those folders over from the old config folder.

The new device is a new install.  It has an identity of its own, because the state folder does not travel, and the devices list restored from a backup keeps this device's own entry.  Do not copy the state folder to make it the same install twice.

### Between devices of the same kind

On the same operating system, you can copy the config folder whole instead.  Close VPinFE first, and copy it to the same place on the new device.  It carries settings, themes, extensions, player pictures and the backups folder in one step.  Then check the paths, as in step 6.

## Moving to a new release

A new release has its own page: see [Upgrading](Upgrading).  It uses the same Backups page.

## When a backup will not take

- "There is nothing to put in a backup".  What you chose held nothing, such as a launcher with no settings yet.
- "Could not back up".  The reason is under it, and a backups folder that cannot be written to is one reason.
