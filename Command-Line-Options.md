# Command Line Options

You start VPinFE with no options and it opens as usual.  Add one of these on the command line when you want a one-off job instead, such as listing your screens or rebuilding the details of your games.  Most of them do the job and exit without starting VPinFE.

| Option | What it does |
|---|---|
| `--version` | Show the app version. |
| `--listres` | List your screens, with the number, name, position and size of each. |
| `--check-extension DIR` | Check the extension in the folder DIR the way VPinFE would load it, and report what it declares, what it reads and any on-screen word it has no entry for. Nothing is sent, saved or run. |
| `--support-package DIR` | Gather your system report and logs into a zip in the folder DIR, or here, with private details replaced and every file unzipped beside it so you can read it before you send it. Nothing is sent anywhere. |
| `--listmissing` | List the games the Virtual Pinball Spreadsheet has that your library does not. |
| `--listunknown` | List the games in your library that VPinFE cannot match to the Virtual Pinball Spreadsheet. |
| `--configdir DIR` | Keep your settings in the folder DIR instead of the usual place for your system, with the cache in DIR/cache, the state in DIR/state and the logs in DIR/logs. Setting VPINFE_CONFIG_DIR to DIR does the same. |
| `--buildmeta` | Build the .info file, which holds a game's details, in each game folder. |
| `--gamepadtest` | Open the gamepad button tester. |
| `--headless` | Run VPinFE's servers and services only, with no frontend windows. |

## More options

Some of these change what another option does; the help for each says which.

| Option | What it does |
|---|---|
| `--no-media` | Do not download images when building the .info files. |
| `--update-all` | Read every game again when building the .info files. |
| `--user-media` | With --buildmeta: download nothing from VPinMediaDB and use only the media you supply. |
| `--upgrade-info` | Upgrade every game's .info file to the current format, backing up each one first. Normally done automatically at startup; use this to finish an upgrade that was interrupted. |
| `--restore-info` | Put back the .info files saved before they were upgraded, for every game that has one. Your current .info is kept first. |
| `--reset-3x-state` | Remove the state 3.x wrote so the next start migrates from scratch: its settings and collections files, the .info files it made, and every backup copy it kept. Settings you changed under 3.x are lost, and so is any rating or play count on a game 3.x added. Refuses while VPinFE is running. |
| `--config-only` | With --reset-3x-state: reset the config directory and leave the game library alone. |
| `--dry-run` | With --reset-3x-state: list what would be removed and change nothing. |
| `--game` | Do just the one game folder with this name, for --buildmeta, --upgrade-info or --restore-info. |
