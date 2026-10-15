# File Locations

Read this page when you want to know where VPinFE keeps its settings, which folder to copy to a new computer, or what you can safely delete.  VPinFE keeps what it holds about itself in four folders, each in the place your operating system gives that kind of file.  Your games are not in any of them.

![the Locations group on About, with Configuration, Log file and one Library Folder](images/about-locations.png)

## The four folders

| Folder | Linux | macOS | Windows |
|---|---|---|---|
| Config | `~/.config/vpinfe` | `~/Library/Application Support/vpinfe` | `%LOCALAPPDATA%\vpinfe\vpinfe` |
| State | `~/.local/state/vpinfe` | `~/Library/Application Support/vpinfe/state` | `%LOCALAPPDATA%\vpinfe\vpinfe\State` |
| Logs | `~/.local/state/vpinfe/log` | `~/Library/Logs/vpinfe` | `%LOCALAPPDATA%\vpinfe\vpinfe\Logs` |
| Cache | `~/.cache/vpinfe` | `~/Library/Caches/vpinfe` | `%LOCALAPPDATA%\vpinfe\vpinfe\Cache` |

`~` is your home folder.  `%LOCALAPPDATA%` is the per-user application folder on Windows, usually `C:\Users\<you>\AppData\Local`, and the config folder there has the name twice, `vpinfe\vpinfe`.  On Linux, `XDG_CONFIG_HOME`, `XDG_STATE_HOME` and `XDG_CACHE_HOME`, when set, replace `~/.config`, `~/.local/state` and `~/.cache`, and the logs follow the state variable.

macOS and Windows give state no folder of its own, so there it is a subfolder of the config folder.  The config folder still holds only the setup at its top.

To keep all four in one folder of your choice, start VPinFE with `--configdir DIR` or set `VPINFE_CONFIG_DIR` to `DIR`.  The config folder is then `DIR`, and the others are `DIR/state`, `DIR/logs` and `DIR/cache`.  If you set both, the environment variable wins.  [Command-Line-Options](Command-Line-Options) lists the other options.

To see the folders on your own computer, open [About](About).  Under Locations, **Configuration** is the config folder, **Settings file** names a file in it, **Log file** is the file VPinFE is writing now, and **Library Folder** appears once for each of your library folders.  About does not show the state or cache folders.

## What is in each

### Config

The config folder is the setup.  It holds what you set, what you made and what you installed:

| In the config folder | What it is |
|---|---|
| `vpinfe.json` | Settings, launchers, library folders, mobile devices and theme options |
| `collections.json`, `collection_icons/` | Your collections, and the pictures you gave them |
| `tags.json` | Your tags, with their colors and descriptions |
| `players.json`, `player_records/`, `player_pictures/` | Players, what each has done with each game, and their pictures |
| `frontend_themes/` | Installed themes |
| `extensions/`, `extension_settings/` | Installed extensions, and a settings file for each |
| `backups/` | Backups, until **Backups Folder** names another place |
| `ui-preferences.json` | How you arranged the Console, such as column layouts |
| `manufacturer_logos/` | Manufacturer logos, until **Manufacturer Logos Folder** names another place |
| `tools/ffmpeg/` | FFmpeg, if you pressed **Get FFmpeg** |
| `window-rules-*.conf` | Window placement rules, written for a Sway or Hyprland session |

A folder can also hold files VPinFE keeps while it works, such as a restore waiting for VPinFE to restart.  Leave the files that begin with a dot alone.

### State

The state folder is this install.  It holds what VPinFE knows about this copy of itself: its identity, the other installs it has seen on the network and whether each mobile device answered, what it last showed, which Setup steps it has answered, what you have dismissed, and the report of each job that asked to be kept, which [Jobs](Jobs) opens.  It also holds a recording in progress and a downloaded release waiting to be swapped in.

### Logs

The logs folder holds the file [Logs](Logs) reads and the three earlier ones.  After an update it also holds a log of the update.

### Cache

The cache holds what VPinFE downloaded or worked out and can do again: the Virtual Pinball Spreadsheet catalog, the theme list, the ROM list, the result of the last check for a new release, community lists, the downloaded DOF config, and resized pictures and backglass images.  Delete it and VPinFE fetches it again.

## Where your games are

Not in these folders.  Your games stay in the library folders you added under **Settings > Library > Folders**, with each game's pictures, videos and tables in its own folder.  VPinFE reads them where they are and does not copy or move them.  [Your-Game-Library](Your-Game-Library) describes a game folder.

## Where backups go

In the `backups` folder of the config folder, until you name another place.  **Settings > VPinFE > Backups** has **Backups Folder** for that, and [Backups](Backups) lists what is in it.

## What travels and what stays

_The config folder is the setup._  Copy it, and the copy carries settings, launchers, library folders, mobile devices, collections, players, tags, themes and extensions.  Close VPinFE first.

_The state folder is this install._  Never copy it.  It holds this install's identity, and a copy would make the new computer a clone of this one rather than a new install.  A computer started without a state folder makes a new identity of its own, which is what you want.

_The cache needs no copying._  VPinFE fetches it again.

Two kinds of entry in the config folder name a place on this computer, so a copy to a different operating system, or to a computer where things sit elsewhere, needs them pointed again:

- A launcher's **Program** is a path to the program that plays your tables.  Open it on [Launchers](Launchers) and set the path as it is on the new computer.
- A library folder is a path under **Settings > Library > Folders**.  Use **Change Folder...** on each row.

`tools/ffmpeg/` holds the FFmpeg build for the computer it was downloaded on, so do not carry it to another operating system.  Press **Get FFmpeg** on **Settings > VPinFE > Tools** there instead.

## Finding things

- _Move to a new computer._  Install VPinFE there and start it once.  Copy your library folders.  Then bring the setup across with a backup, or by copying the config folder when both computers run the same operating system.  A backup carries your settings, collections, tags, players, launcher settings, game information and device list, but not themes, extensions or player pictures, so copy the config folder if you want those.  [Backing-Up-and-Moving](Backing-Up-and-Moving) takes it step by step.
- _Back up the setup._  Take a backup with **Back Up Now...** on [Backups](Backups) and choose **Everything**, or copy the config folder to a drive or a share.  On macOS and Windows the state folder is a subfolder of the config folder, so leave `state` out of a copy.
- _Find the file a bug report asks for._  Open [Logs](Logs) and download the log.
- _Try VPinFE without touching your real setup._  Start it with `--configdir` and a new folder, and delete the folder afterward.
- _Free disk._  Delete the cache.  It is the only folder meant for that.  For the backups, use **Clean up...** on [Backups](Backups).

## When something looks wrong

- VPinFE is reading a different folder than the one you edited.  Compare it with **Configuration** on [About](About).  A run started with `--configdir` or `VPINFE_CONFIG_DIR` uses that folder and none of the system ones.
- A copied setup shows your old library folders as **Not found** or **Not connected**.  They are paths on the old computer.  Point each at its place with **Change Folder...**.
- A copied setup shows launchers as **Program Missing**.  The path is the old computer's.  See [Launchers](Launchers).
- A copy has the identity of the install it came from.  The state folder was copied.  Close VPinFE on the copy and delete its state folder.  VPinFE then makes an identity of its own when it starts.
- A folder named in the table does not exist yet.  VPinFE makes each when it first writes to it.
