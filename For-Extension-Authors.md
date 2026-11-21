# For Extension Authors

You want to add a feature to VPinFE without patching it: a page of ratings, a way to import another format, a list under Community.  That is an extension.  It is a folder with a manifest and a Python entry point, and it reaches everything through a context VPinFE hands it, never the application itself.  It runs inside VPinFE as the same account, with no sandbox.  VPinFE reads the `extensions` folder once at startup, so restart VPinFE to see a change.

The reference lives with the code, in `docs/extensions/` in the repository, so it changes with each release.  [Extensions](Extensions) shows what a user sees.

## Where to start

| You want to | Read |
|---|---|
| Know what an extension can add, and try the smallest one | [The README](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/README.md) |
| Build one from an empty folder, a lesson at a time | [Learn](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/tutorial.md) |
| Copy a small complete extension that does one thing | [The Cookbook](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/cookbook.md) |
| Look up a call, a declaration or a field | [The Reference](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference.md) |
| Understand what VPinFE shows for you, what trusting means for your users, and how scopes and Private games work | [How it works](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/how-it-works.md) |
| Make it feel like part of VPinFE before you give it to anyone | [Good extensions](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/good-extensions.md) |
| See every key of `extension.json` | [The manifest](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/manifest.md) |
| Import files, a folder or an archive into the library | [`ctx.uploads`](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/games.md#ctxuploads) and [Importing a folder](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/cookbook.md#24-importing-a-folder) |
| Offer files from your own service in the Online tab of Add and Replace, and in Discovery | [An Online source](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/offers.md#an-online-source) and [`ctx.sources`](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/games.md#ctxsources) |
| Look up a VPS entry and the releases it lists | [`vps_entry` and `vps_releases`](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/games.md#offered-by-name) |
| Put words on screen, and translate them | [Words](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/words.md) |
| Know where it keeps settings, how it switches off and on, and what a user sees when it breaks | [Running one](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/running.md) |

To check a folder without running it, start VPinFE with `--check-extension` and the folder's path.  It loads the extension the way VPinFE does, lists what it declared and exits with 1 if something would not pass.  [Command Line Options](Command-Line-Options) lists the other options.

## Where to put it

Put the folder in the `extensions` folder of your config folder.  [File Locations](File-Locations) says where that is on each system, and a folder counts as an extension when it holds an `extension.json`.  VPinFE reads your folder first and the extensions it ships second.

Your extension is Unofficial to everyone who installs it, and stays off until they trust it.  A user who switches your extension off keeps it off through a restart.

## What your users read about you

Before an extension runs, the person installing it sees who made it and where the code is kept.  Both come from your manifest, on your extension's page and in the window that asks them to trust it.

| Key | Required | What your users see |
|---|---|---|
| `author` | yes | Who made it, under the extension's name and in the trust window.  One line of up to 60 characters |
| `version` | yes | The version, under the name and in the trust window.  It starts with a number, such as `1.2.0` |
| `source` | yes | **Source**, a link to your repository.  An `https` address of the form host/owner/repo |
| `home` | no | **Home**, a link to a page of yours about the extension, where people can ask for help |
| `picture` | no | A picture before the name, once the person trusts it.  A path inside your folder to an image of up to 8 MB |

A manifest without `author`, `version` or `source` fails to load.  [The manifest](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/manifest.md) has the rest of each rule.

## What your users read about permissions

The extension's Details and the window that asks for trust show **What It Can Do**.  It turns each scope and capability you declared into a short line under a heading for the area it touches, and shows a name VPinFE has no line for exactly as you wrote it.  The page says these are reported by the author, because VPinFE cannot check them.  Ask for what you need and nothing more.

| Declared | Area | Shown as |
|---|---|---|
| `games:read` | Your Library | Reads it |
| `games:write` | Your Library | Adds and changes games |
| `players:read` | Players | Sees who plays here |
| `input:read` | Your Controls | Sees the buttons you press |
| `filesystem:read` | Your Files | Reads folders you point it at |
| `config:read` | Your Library | Sees where your games are kept |
| `config:write` | VPinFE | Adds library folders |
| `ui:mount` | VPinFE | Adds to the Manager |
| `config:own` | VPinFE | Keeps its own settings |
| `net:outbound` | The Internet | Sends and receives data |
| `proc:spawn` | Other Programs | Runs them |
| `hardware:usb` | USB Devices | Talks to them |
| `fs:read` | Your Files | Reads files |
| `fs:write` | Your Files | Writes files |
| `os:updates` | This Device | Applies system updates to this device |

A scope with no row here, such as `uploads:write` for importing files or `vps:read` for the VPS lookups, shows exactly as you wrote it.

`input:read` is the one that lets an extension hear `input.action`, the named actions people press, such as Take Picture, Back and the arrows.  It never carries a key or button code, so an extension hears no more than the cabinet does.  An extension without it that subscribes gets a contract error.  `table.picture_taken` needs no scope of its own: it announces that a picture is saved in a game's Pictures, with the file name, the time it was taken and whether the game is Private.  [Offers](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/offers.md) has the fields of both.

A scope that belongs to an extension is granted only while that extension is running.  Launching a game is its own permission, `launch:invoke`, and `games:write` does not grant it.

An update that declares more than the version a person trusted stops and asks them again, naming the author and only what is new, under what is new.  One that declares the same keeps running.

## When an extension fails to load

Reading the manifest, importing your package and calling `register` can each fail without taking VPinFE with them.  The extension's page shows **Failed** and one line saying why, such as "Its manifest cannot be read" or "Asks for scopes that do not exist: {scopes}".  A line of that kind names the manifest key to fix, and your user will send it to you word for word.

"The log says why it did not start" means the import or `register` raised, and [Logs](Logs) has the lines that name your extension.  A **Failed** extension stays failed until you fix the cause and VPinFE restarts.

An extension that was running and then raised an unhandled error out of a route or an event handler shows **Stopped** instead.  It reads "Failed while handling {event}" or "Unhandled error serving {path}".  The user tries it again by switching **Enabled** off and on, or by restarting VPinFE.

[Running one](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/reference/running.md) lists every case, what VPinFE does with it and what your user sees.

## Less common cases

- A folder with the name of an extension that comes with VPinFE waits to be trusted, then starts at the next restart.
- A manifest can limit an extension to `windows`, `macos`, `linux` or one distribution such as VPinOS.  On any other system it has no entry in Settings, so nobody sees why.
