# Backing Up and Moving

You can keep a copy of your VPinFE setup that you restore after a mistake or a failed disk, and carry it to a new computer.  Your tables and their pictures and videos are big and live in your library folders, so they are copied the way you copy any large folder.  The rest of the setup is small, and VPinFE copies it for you.

[Backups](Backups) is the page that lists every copy.  This page is the job from start to finish.

## What makes up a setup

| What | Where it lives | Does **Back Up Now...** keep it |
|---|---|---|
| Your games' info: names, matches, ratings, ids | A `.info` file in each game's folder | Yes, under **All games** |
| Settings, collections, tags, players and mobile devices | Files in the config folder | Yes, under **VPinFE's records** |
| Launcher settings files | Where each launcher keeps them | Yes, for each launcher |
| Tables, backglasses, ROMs, pictures, videos | Your library folders | No |
| Themes, extensions and player pictures | Folders in the config folder | No |
| This install's own identity and running state | The state folder | No, and it should not travel |

**Everything** is **All games**, **VPinFE's records** and every launcher's settings file in one backup.  It never holds tables or media, so a backup stays small.  Where the folders are on your computer is on [About](About), and [File-Locations](File-Locations) lists them.

A game keeps its id in its own `.info` file.  Collections and each player's history are tied to that id, which is why the library folders and the backup fit together after a move.

## Take a copy

On [Backups](Backups), open the plus menu and choose **Back Up Now...**.  Pick **What** to keep:

- **All games** keeps every game's info.
- **VPinFE's records** keeps settings, collections, tags, players and devices.
- **A launcher's settings file** keeps one launcher's settings file.  It appears once a launcher exists.
- **Everything** keeps all of them.

**Name** is filled in for you and can be changed.  **Note** is optional, and is the place for "before the cabinet move".  Press **Back Up**.  One press makes one backup, which is one zip, and one row on the page.  A game's panel and the Games menu offer **Back Up Now...** for just that game.

VPinFE never deletes a backup you take to make room, and you can edit its **Note** later.  Copies VPinFE takes on its own, before an upgrade or an edit, are kept differently, and [Backups](Backups) says how.

## Put it back

Select a backup and choose **Restore...**.  It asks first, and puts back every part it can.  A part that has nowhere to go is listed, with the reason, under "Some could not go back".  A launcher's settings file goes back only to a launcher with the same id on this computer.

- Game info goes back to the game with the same id, and what it replaces is kept as a copy.
- Records wait until VPinFE restarts, and the dialog says "VPinFE restarts to put its records back".
- A launcher's settings file is not put back while a table is playing.  Close it first.

To put back one part, open the backup, search under **Search this backup**, and restore that part alone.  A restore keeps a copy of what it replaced, so a wrong restore can be undone.

## Keep them somewhere safe

Backups go in the config folder at first.  A disk that fails takes them with the setup.  Under **Settings > VPinFE > Backups**, **Backups Folder** names another place, such as a share on another computer.  VPinFE asks first whether to move the backups already taken.  **Move** carries them, and **Leave them** keeps them where they are, and Backups stops listing them.  A backup whose name is already in the new folder is skipped.  A folder that is missing or cannot be written to is refused, so a share that is not connected never fills the wrong disk.

## Carry it to another computer

1. Install VPinFE on the new computer, as [Installation](Installation) describes, and start it once.
2. Copy your library folders to it.  Copy each game's whole folder, with its `.info`, so the ids come with it.  A backup of the library to a drive or a share is the same copy.
3. Copy the backup file to the new computer's backups folder, the one named under **Backups Folder**.  It appears on the Backups page.  Or point **Backups Folder** at the share that holds it.
4. Under **Settings > Library > Folders**, add the library folders as they are on this computer.
5. On [Backups](Backups), select the **Everything** backup and choose **Restore...**.  VPinFE restarts to put its records back.
6. Check **Settings > Library > Folders** again.  Your library folders are part of the settings, so they come back as the old computer had them, and the paths will not match a different one.
7. Reinstall your themes on [Themes](Themes), and copy over the `themes`, `extensions` and `player_pictures` folders from the old config folder if you made your own.

The new computer is a new install.  It has an identity of its own, because the state folder does not travel, and devices restored from a backup keep this computer's own entry.  Do not copy the state folder to make it the same install twice.

### Between machines of the same kind

On the same operating system, the config folder can be copied whole instead.  Copy it with VPinFE closed, to the same place on the new computer.  It carries settings, themes, extensions, player pictures and the backups folder in one step.  Then check the paths in step 6.

## Going back to an earlier VPinFE

[Upgrading](Upgrading) covers moving between versions and returning to an earlier one.  It uses the same Backups page.

## When a backup will not take

"There is nothing to put in a backup" means the choice held nothing, such as a launcher with no settings file yet.  "Could not back up" gives its reason under it.
