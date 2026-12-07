# For Integrators

VPinFE serves an HTTP API at `/api/v1`, on the same port as the Manager.  The Manager and the Remote both use it, so what they do, your program can do.  The reference is [docs/http-api.md](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/http-api.md).

The API is marked unstable and may change without notice, so pin to a release.

## Find your way around

- `GET /api/v1` says what this install is and what it can do.  Read it first.
- `/api/v1/docs` is the generated reference, and `/api/v1/openapi.json` is the same as a spec for a client generator.
- The port is **Port** under **Settings > VPinFE > Network**, 8001 by default.  One server answers on it: the Manager, the Remote, the API, the themes at `/themes` and the table media at `/media` and `/tables`.  A program that shows media asks the same port and needs no address of its own.

## Games have an id

Address a game by its `id`.  It is minted once, survives renames, rematches and table updates.  The VPS id is an attribute, not the key: it can be empty or shared.

## Reading and changing a game's files

The reference lists every route.  These are the ones a program that works on files reaches for:

| Route | What it does |
|---|---|
| `GET /api/v1/library/discovery` | Every VPS entry against what the library holds.  Each row has a `releases` list, and the reply has `people`, which the releases name by position in the list |
| `GET /api/v1/vps/entry/{id}/releases` | The releases VPS lists for one entry, with every address it gives for each |
| `GET /api/v1/games/{id}/moves/{family}/{kind}` | What giving a game's file to its tables, or a table's file to the game, would start from |
| `POST /api/v1/games/{id}/moves/{family}/{kind}/to-tables`, `.../to-game` | Does the move, and answers with an `undo` token |
| `POST /api/v1/games/{id}/moves/undo` | Puts a move back, once, until VPinFE restarts |
| `GET /api/v1/uploads/{id}/picture` | A loose image in an upload session, at a smaller size when asked |
| `GET /api/v1/media-sources/changes` | Which VPS entries an extension's online source has something new for |
| `GET /api/v1/games/{id}/pictures`, `GET /api/v1/pictures` | The pictures taken during play, newest first, for one game or for every game.  `?q=` on the second keeps the games whose name holds it |
| `POST /api/v1/pictures/archive`, `POST /api/v1/pictures/delete` | Several pictures as one zip, or deleted together.  A picture that cannot be deleted is named and the rest go anyway |
| `GET /api/v1/devices/{id}/vpx` | A VPX Mobile device's `version` and `profile_name`, read from the device each time and never stored |
| `POST /api/v1/launchers/{id}/config/profile-file`, `.../profile-file/delete` | Makes a table's profile file for a Visual Pinball 10.9 launcher, a copy of its shared settings file, or deletes it.  Needs `config:write` |

A file that a write replaces is copied to Backups first.  When the backups folder cannot be written to, a media `PUT` or an import answers 409 and changes nothing.  **Backups Folder** under **Settings > VPinFE > Backups** is the setting that names the folder.

## Pointing a table at a launcher

`PUT /api/v1/launchers/mappings/{table_id}` with `{"launcher_id": "..."}` makes a table use that launcher.  `table_id` is the id of the table itself, the `id` a row of `/tables` carries, and not the id of its game.  Any other id answers 404 and stores nothing, as does a launcher that is not there.  Before beta.4 it stored the mapping and answered 200.  An empty `launcher_id` puts the table back on the default launcher, and does so for any id, so a mapping left by a table that is gone can be cleared.

## Features may be absent

Discovery lists capabilities, each saying whether it works here and why not.  A feature switched off on an install is left out entirely.

## Power and lifecycle

`GET /api/v1/actions` lists what this install can be asked to do, and `POST /api/v1/actions` does one.  The body names a pair and may give a reason, which is written to the log:

```
{"scope": "system", "action": "stop", "reason": "end of the night"}
```

The scopes are `table`, `frontend`, `vpinfe` and `system`, and the actions are `start`, `stop` and `restart`.  Powering off is `system` with `stop`, and rebooting is `system` with `restart`.  Only the pairs this install performs are listed, so a headless install lists no window action.  Listing needs `system:read` and doing needs `system:admin`, its own scope because it is the one that can end someone's game.

The reply says `performed` is true when VPinFE has started the work.  A request that takes VPinFE or the device down answers first and acts afterward, since a process that is stopping cannot report that it stopped.  For the `table` scope `performed` is false when no table is running. 

A pair that does not exist gets a 400 ("Not something VPinFE does: {action} the {scope}. GET /actions lists them.") and a pair this install does not perform gets a 501 ("This device cannot do that").  A caller is never asked to confirm, so put the question to your own user first.

The log line for a request reads like "Power off, asked for by api".  What asked is `frontend`, `signal`, `extension` or `api`, and the Manager's own requests read as `api`.

### What it asks the system to do

VPinFE starts one command and does not wait for it.

| System | Power off | Reboot |
|---|---|---|
| Linux | `systemctl poweroff -i` | `systemctl reboot` |
| macOS | `osascript`, telling System Events to shut down | `osascript`, telling System Events to restart |
| Windows | `shutdown /s /t 1` | `shutdown /r /t 1` |

The `-i` on Linux ignores inhibitors, so a program that has asked to delay shutdown does not hold the device on.  The reboot command does not carry it.  On Linux the command runs with the library and Python search paths that a packaged VPinFE sets for itself removed.  macOS and Windows start theirs with VPinFE's environment as it is.

Whether the system accepts the command depends on the account VPinFE runs as, and VPinFE neither ships nor checks a permission rule.  On Linux, if the account may not power off or reboot, a polkit rule is one thing to try.  This is a sketch for the standard systemd actions, saved in `/etc/polkit-1/rules.d/` with the account's name in place of `<user>`:

```
polkit.addRule(function(action, subject) {
    if (
        (
            action.id == "org.freedesktop.login1.power-off" ||
            action.id == "org.freedesktop.login1.power-off-multiple-sessions" ||
            action.id == "org.freedesktop.login1.power-off-ignore-inhibit" ||
            action.id == "org.freedesktop.login1.reboot" ||
            action.id == "org.freedesktop.login1.reboot-multiple-sessions" ||
            action.id == "org.freedesktop.login1.reboot-ignore-inhibit"
        ) &&
        subject.user == "<user>"
    ) {
        return polkit.Result.YES;
    }
});
```

Then run `sudo systemctl restart polkit`.  Which rule a desktop and distribution want varies, so check what the system reports if the command is still refused.

VPinFE never reads the command's answer.  If the system says no, VPinFE has already started quitting: the windows close, VPinFE exits and the device stays on, with nothing on screen reporting it.  A command that cannot be started at all, such as a Linux system with no `systemctl`, fails the request and VPinFE keeps running.

### The order of events

A request for power off or reboot starts the command, then quits VPinFE the way a quit does:

1. The frontend loop ends and the windows close.
2. The services stop: the channel the windows use, the DOF and DMD services, the announcement on the network, and the web servers, including the Manager.
3. Restores that were waiting for VPinFE to close are carried out, then a request to go back to the earlier version.
4. The exit commands under Settings-Commands run.
5. A request to restart VPinFE is carried out, if one was made.  Only a restart makes one.

The device and VPinFE are closing side by side, and nothing holds the device back for the exit commands.  A running table is not closed first.  Only `table` with `stop` ends it gently, waits up to 5 seconds for Visual Pinball to write its NVRAM, ends it by force if it is still there, and records the play.

### Signals

A `SIGTERM`, a `SIGINT`, or a `SIGBREAK` on Windows, sent to VPinFE takes the route a quit takes, so the services stop and the exit commands run.  Nothing asks.  A second signal of the same kind is left to the system and ends VPinFE outright, because stopping waits on services and one of them can hang.  A `--headless` run waits for the same event.  A signal that arrives while VPinFE is starting stops it at the next step.  `SIGHUP` is not handled, and the system's default applies.

The channel the frontend's windows use can start a game and power the device off, which is why **Window Port** answers on this device only.

## DOF

These routes do what the Output page does.  They act on the device they are sent to.

| Route | Scope | What it does |
|---|---|---|
| `GET /api/v1/dof/event` | `config:read` | Which event is on, and why one could not be turned on |
| `POST /api/v1/dof/event` | `input:act` | Turns an event on until it is stopped |
| `DELETE /api/v1/dof/event` | `input:act` | Turns it off |
| `GET /api/v1/dof/config` | `config:read` | When the config was last downloaded, and whether a key is stored.  The key is never returned |
| `POST /api/v1/dof/config` | `config:write` | Starts the download as a job, answering 202 |

An event is a letter and a number such as E905.  The reference above has the replies.

## Listen, do not poll

`GET /api/v1/events` is a Server-Sent Events stream.  Each event is named, such as `game.selected` or `play.state_changed`, and `?events=` takes a comma-separated filter.  Some events say only that something changed, so re-read what you hold.

## Know the network

A program on the VPinFE device itself needs nothing.  A program on another device sends a token with each request, and a request without one is told only what this instance is.  [Scripts and Other Programs](Scripts-and-Other-Programs) covers creating one and what each kind of token can do, and [Security](Security) covers the rest.

A program on another device also needs `games:read` to fetch media from `/media` and `/tables`, and `games:export_full` for a file outside the default export bundle.

VPinFE answers on every interface by default, which the Remote and the Manager on other devices need.  Set **Reachable From** to **This Device Only** and restart to keep it on this device, at the cost of the Remote, the Manager and the media from other devices.  **Your Network** is the default.

## Install identity and state files

`GET /api/v1` reports this install's id as `install_id`.  It names an install, is the same on every start and is not shown in the Manager.  A backup restored on a new device makes a new install with its own id.

The state folder carries the identity of the install it came from, so a copied folder answers as the original.  To give a copy its own, close VPinFE on the copy and delete `devices.json` in its state folder.  VPinFE makes a new identity when it starts.  `devices.json` also holds the other installs this one has seen and which Setup steps it has answered, and those start empty after the delete.  Leave the rest of the state folder alone unless you mean to lose it: it also holds `watching.json`, the saved job reports and, on Linux, the logs.

## Browser options and log lines

**Additional Options** is the setting `chromium.options`, and **Skip** is `chromium.options_exclude`.  **Use XWayland** adds `--ozone-platform=x11` to the options.  Two lines in the log are worth searching for:

- `Ignoring invalid chromium.options value: No closing quotation` is a quote that never closes.
- `Chromium binary not found:` is a **Browser Program** path that does not exist.

A copy can be pointed at its own configuration folder with `--configdir` or the `VPINFE_CONFIG_DIR` environment variable, and the variable wins.  [Command Line Options](Command-Line-Options) lists both.  The importer's folder check looks for `Databases` (PinballX and PinballY) or `PUPDatabase.db` (PinUP Popper).

## Recording commands

The encode and capture commands in [Filling Media](Filling-Media) report what they cannot run:

| Message | Meaning |
|---|---|
| "Needs {output}" | A command must say where it writes.  The encode command also needs `{input}`. |
| "VPinFE has no {name}" | The name does not exist |
| "{name} belongs in the Encode Command" | The name is for the other command |
| "{name} stands for several arguments, so it has to stand alone" | Names such as `{input}`, `{video_filters}`, `{video_codec}` and `{hwaccel}` stand for a list, so they take an argument to themselves |
| "A quotation mark is never closed" | Close it |

## Related

[docs/common.md](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/common.md) describes the shared layer under it, and [docs/remote.md](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/remote.md) the Remote, itself a client.
