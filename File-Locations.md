# File Locations

Where VPinFE keeps its settings, which folder to copy to a new device and what you can safely delete all come down to four folders, each in the place your operating system gives that kind of file.  Your games are not in any of them.  [About](About), under **System** in the left menu of the [Manager](The-Manager), shows the config folder, the log file and your library folders for the device you are using.

![the Locations group on About, with Configuration, Log file and one Library Folder](images/about-locations.png)

## The four folders

| Folder | Linux | macOS | Windows |
|---|---|---|---|
| [Config](#config) | `~/.config/vpinfe` | `~/Library/Application Support/vpinfe` | `%LOCALAPPDATA%\vpinfe\vpinfe` |
| [State](#state) | `~/.local/state/vpinfe` | `~/Library/Application Support/vpinfe/state` | `%LOCALAPPDATA%\vpinfe\vpinfe\State` |
| [Logs](#logs) | `~/.local/state/vpinfe/log` | `~/Library/Logs/vpinfe` | `%LOCALAPPDATA%\vpinfe\vpinfe\Logs` |
| [Cache](#cache) | `~/.cache/vpinfe` | `~/Library/Caches/vpinfe` | `%LOCALAPPDATA%\vpinfe\vpinfe\Cache` |

`~` is your home folder.  `%LOCALAPPDATA%` is the per-user application folder on Windows, usually `C:\Users\<you>\AppData\Local`, and the config folder there has the name twice, `vpinfe\vpinfe`.  On Linux, `XDG_CONFIG_HOME`, `XDG_STATE_HOME` and `XDG_CACHE_HOME`, when set, replace `~/.config`, `~/.local/state` and `~/.cache`, and the logs follow the state variable.

macOS and Windows give state no folder of its own, so there it is a subfolder of the config folder.  The config folder still holds only the setup at its top.

To keep all four in one folder of your choice, start VPinFE with `--configdir DIR` or set `VPINFE_CONFIG_DIR` to `DIR`.  The config folder is then `DIR`, and the others are `DIR/state`, `DIR/logs` and `DIR/cache`.  If you set both, the environment variable wins.  [Command-Line-Options](Command-Line-Options) lists the other options.

On [About](About), under Locations:

| Line | Shows |
|---|---|
| **Configuration** | The config folder |
| **Settings file** | A file in it |
| **Log file** | The file VPinFE is writing now |
| **Library Folder** | One line for each of your library folders |

About does not show the state or cache folders.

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
| `secrets.json`, `accepted.json`, `sessions.json`, `tokens.json`, `connections.json` | Who can reach the Manager and what may run: this install's secrets, the themes and extensions you accepted, the browsers signed in, the tokens you made, and your trusted proxies and networks |
| `backups/` | Backups, until **Backups Folder** names another place |
| `ui-preferences.json` | How you arranged the Manager, such as column layouts |
| `manufacturer_logos/` | Manufacturer logos, until **Manufacturer Logos Folder** names another place |
| `tools/ffmpeg/` | FFmpeg, if you pressed **Download FFmpeg** |
| `window-rules-*.conf` | Window placement rules, written for a Sway or Hyprland session |

A folder can also hold files VPinFE keeps while it works, such as a restore waiting for VPinFE to restart.  Leave the files that begin with a dot alone.

### State

The state folder is this install.  It holds what VPinFE knows about this copy of itself:

- Its identity
- The other installs it has seen on the network, and whether each mobile device answered
- What it last showed
- Which Setup steps it has answered
- What you have dismissed
- The report of each job that asked to be kept, which [Jobs](Jobs) opens

It also holds a recording in progress and a downloaded release waiting to be swapped in.

### Logs

The logs folder holds the file [Logs](Logs) reads and the three earlier ones.  After an update it also holds a log of the update.

### Cache

The cache holds what VPinFE downloaded or worked out and can do again:

- The Virtual Pinball Spreadsheet, as downloaded
- The theme list
- The ROM list
- The result of the last check for a new release
- Community lists
- The downloaded DOF config
- Resized pictures and backglass images

Delete it and VPinFE downloads or rebuilds it again.

## Where your games are

Not in these folders.  Your games stay in the library folders you added under **Settings > Library > Folders**, with each game's pictures, videos and tables in its own folder.  VPinFE reads them where they are and does not copy or move them.  [Your-Game-Library](Your-Game-Library) describes a game folder.

## Where backups go

In the `backups` folder of the config folder, until you name another place.  **Settings > VPinFE > Backups** has **Backups Folder** for that, and [Backups](Backups) lists what is in it.

## What travels and what stays

_The config folder is the setup._  Copy it, and the copy carries settings, launchers, library folders, mobile devices, collections, players, tags, themes and extensions.  Close VPinFE first.

_The state folder is this install._  Never copy it.  It holds this install's identity, and a copy would make the new device a clone of this one rather than a new install.  A device started without a state folder makes a new identity of its own, which is what you want.

_The cache needs no copying._  VPinFE downloads or rebuilds it again.

Two kinds of entry in the config folder name a place on this device, so a copy to a different operating system, or to a device where things sit elsewhere, needs them pointed again:

- A launcher's **Program** is a path to the program that plays your tables.  Open it on [Launchers](Launchers) and set the path as it is on the new device.
- A library folder is a path under **Settings > Library > Folders**.  Use **Change Folder...** on each row.

`tools/ffmpeg/` holds the FFmpeg build for the device it was downloaded on, so do not carry it to another operating system.  Press **Download FFmpeg** on **Settings > VPinFE > Tools** there instead.

## Finding things

- _Move to a new device._  Install VPinFE there and start it once.  Copy your library folders.  Then bring the setup across with a backup, or by copying the config folder when both devices run the same operating system.  A backup carries your settings, collections, tags, players, launcher settings, game information and device list, but not themes, extensions or player pictures, so copy the config folder if you want those.  [Backing-Up-and-Moving](Backing-Up-and-Moving) takes it step by step.
- _Back up the setup._  Take a backup with **Back Up Now...** on [Backups](Backups) and choose **Everything**, or copy the config folder to a drive or a share.  On macOS and Windows the state folder is a subfolder of the config folder, so leave `state` out of a copy.
- _Find the file a bug report asks for._  Open [Logs](Logs) and download the log.
- _Try VPinFE without touching your real setup._  Start it with `--configdir` and a new folder, and delete the folder afterward.
- _Free disk._  Delete the cache.  It is the only folder meant for that.  For the backups, use **Clean up...** on [Backups](Backups).

## When something looks wrong

- VPinFE is reading a different folder than the one you edited.  Compare it with **Configuration** on [About](About).  A run started with `--configdir` or `VPINFE_CONFIG_DIR` uses that folder and none of the system ones.
- A copied setup shows your old library folders as **Not found** or **Not connected**.  They are paths on the old device.  Point each at its place with **Change Folder...**.
- A copied setup shows launchers as **Program Missing**.  The path is the old device's.  See [Launchers](Launchers).
- A copy has the identity of the install it came from.  The state folder was copied.  Close VPinFE on the copy and delete its state folder.  VPinFE then makes an identity of its own when it starts.
- A folder named in the table does not exist yet.  VPinFE makes each when it first writes to it.
