# Command Line Options

Options you can add when you start VPinFE. Most are for one-off jobs: they do the job and exit instead of starting VPinFE.

| Option | What it does |
|---|---|
| `--version` | Show the app version. |
| `--listres` | ID and list your screens. |
| `--check-extension DIR` | Load the extension in DIR as VPinFE would and say what it declares, what it reads and any word it is missing. Sends and changes nothing. |
| `--listmissing` | List the games from VPSdb. |
| `--listunknown` | List the games we can't match in VPSdb. |
| `--configdir DIR` | Use DIR as the config directory (vpinfe.json, frontend_themes) instead of the OS default, with the caches in DIR/cache, the state in DIR/state and the logs in DIR/logs. Same as the VPINFE_CONFIG_DIR env var; applied at startup in main.py. |
| `--buildmeta` | Builds the .info file in each game dir. |
| `--vpxpatch` | Attempt to apply patches automatically. |
| `--gamepadtest` | Test and map your gamepad via JS API. |
| `--headless` | Run web servers/services only, skip the Chromium frontend. |

## More options

Some of these change what another option does; the help for each says which.

| Option | What it does |
|---|---|
| `--no-media` | Do not download images when building the .info files. |
| `--update-all` | Reparse all games when building the .info files. |
| `--user-media` | With --buildmeta: skip vpinmediadb downloads entirely and supply all media yourself. |
| `--upgrade-info` | Upgrade every game's .info file to the current format, backing up each one first. Normally done automatically at startup; use this to finish an upgrade that was interrupted. |
| `--restore-info` | Put back the .info files saved before they were upgraded, for every game that has one. Your current .info is kept first. |
| `--reset-3x-state` | Remove the state 3.x wrote so the next start migrates from scratch: its settings and collections files, the .info files it made, and every backup copy it kept. Settings you changed under 3.x are lost, and so is any rating or play count on a game 3.x added. Refuses while VPinFE is running. |
| `--config-only` | With --reset-3x-state: reset the config directory and leave the game library alone. |
| `--dry-run` | With --reset-3x-state: list what would be removed and change nothing. |
| `--game` | Specify a single game folder name to process with --buildmeta, --upgrade-info or --restore-info. |
