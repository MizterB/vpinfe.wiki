# For Extension Authors

You want to add a feature to VPinFE without patching it: a page of ratings, a way to import another format, a list under Community.  That is an extension.  It is a folder with a manifest and a Python entry point, and it reaches everything through a context VPinFE hands it, never the application itself.  The full reference, with every call on the context, is [docs/extensions/README.md](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/extensions/README.md).  This page covers the parts you meet first, and the messages your users will quote back to you.

## What one looks like

```
my-extension/
    extension.json
    __init__.py
    i18n/
        en.json
```

The folder name is the extension's name, and the manifest has to say the same name.  `__init__.py` defines `register(ctx)`, which VPinFE calls once at startup.  A small one looks like this:

```python
from fastapi import APIRouter


def register(ctx):
    router = APIRouter()

    @router.get("/rating/{game_id}")
    def rating(game_id: str) -> dict:
        return {"stars": ctx.config.get("default_stars", "0")}

    ctx.add_router(router, scope=ctx.scope("read"))
```

## The manifest

`extension.json` is read before anything of yours runs, so a person installing it can see everything it asks for first.  Names VPinFE does not know are refused, not ignored.

| Key | What it holds |
|---|---|
| `name` | Lowercase letters, digits and `_`, starting with a letter, 2 to 40 characters.  It has to match the folder, and it is also the Python package name. |
| `display_name` | A product name, shown as written in every language.  Left out, VPinFE reads `name` from your `i18n/` files, and then falls back to `name`. |
| `version` | Your own version.  It is shown and never compared. |
| `description` | One line, shown beside the name.  Left out, it comes from `i18n/`. |
| `requires_platform` | The extension platform you built against.  This build offers `1`. |
| `scopes` | The core scopes you use, such as `games:read`. |
| `provides` | The actions that gate your own routes.  VPinFE turns each into `ext:<name>:<action>`. |
| `capabilities` | What you ask of the machine: `ui:mount`, `config:own`, `net:outbound`, `proc:spawn`, `hardware:usb`, `fs:read`, `fs:write`. |
| `requires_features` | Install features you need: `library`, `frontend`, `devices`, `overview`. |
| `platforms` | `linux`, `windows`, `macos`.  Empty means all three. |
| `events` | Events you publish, without your namespace. |
| `has_settings` | `true` if you register settings with `ctx.ui.settings`.  Only a running extension has registered, so this is how a stopped one's page says its settings show while it runs. |

An extension that needs a feature or platform this install lacks is not loaded.  It is still listed, with the reason, on its page under **Extensions**.  [Extensions](Extensions) shows what a user sees.

## What the context gives you

- A router under `/api/v1/ext/<name>/`, gated by a scope VPinFE builds from the actions you declared.
- The library, through the same code the HTTP API runs, limited to the scopes you declared.
- Events: subscribe to core events and publish your own.
- Settings, background jobs, logging and your own translations in `i18n/`.
- Ways to play a table, to add to a game, to offer an action in the Console and to add a Community list.

Launching a game is its own permission, `launch:invoke`, and `games:write` does not grant it.  Whoever installs your extension reads that permission by name.

## What your users read about permissions

The **What It Says It Uses** section of your extension's page turns each scope and capability into plain words.  A name VPinFE has no words for is shown exactly as you wrote it.

| Declared | Shown as |
|---|---|
| `games:read` | "read your library" |
| `games:write` | "add and change games" |
| `players:read` | "see who plays here" |
| `filesystem:read` | "read folders you point it at" |
| `config:read` | "see where your games are kept" |
| `config:write` | "add library folders" |
| `ui:mount` | "add a page to the Console" |
| `config:own` | "keep its own settings" |
| `net:outbound` | "reach the internet" |
| `proc:spawn` | "run other programs" |
| `hardware:usb` | "talk to USB devices" |
| `fs:read` | "read files" |
| `fs:write` | "write files" |

The scopes appear under **Library** and the capabilities under **This Device**.  A scope that belongs to an extension is granted only while that extension is running.

## When an extension fails to load

Reading the manifest, importing your package and calling `register` can each fail without taking VPinFE with them.  The extension's page shows **Failed** and one of these lines.

| Message | What to change |
|---|---|
| "The log says why it did not start" | Read [Logs](Logs) for the lines that name the extension.  The import or `register` raised. |
| "Its manifest cannot be read" | `extension.json` is not valid JSON, or is not an object. |
| "Its manifest name must be 2 to 40 characters: a-z, 0-9 and _, starting with a letter" | Rename the extension in its manifest. |
| "Its manifest calls it {name}, so its folder has to be called that too" | Rename the folder to match the manifest. |
| "{field} in its manifest is not a list" | Make that field a list. |
| "Its manifest provides {action}, which cannot be an action name" | Rename that action. |
| "Its manifest does not say which extension platform it is for" | Add `requires_platform`. |
| "Built for extension platform {abi}, and this build offers {offered}" | You wrote it for another version of the extension platform. |
| "Asks for capabilities this version of VPinFE does not offer: {capabilities}" | Remove the capability, or run it on a build that has it. |
| "Asks for scopes that do not exist: {scopes}" | The same, for scopes. |
| "Needs features that do not exist: {features}" | `requires_features` names a feature VPinFE does not have. |
| "Names platforms that do not exist: {platforms}" | `platforms` names an operating system VPinFE does not know. |

A **Failed** extension stays failed until you fix the cause and restart VPinFE.

An extension that was running and then raised an unhandled error out of a route or an event handler shows **Stopped** instead.  It reads "Failed while handling {event}" or "Unhandled error serving {path}".  VPinFE drops its subscriptions, its scopes and anything it provided, and its routes keep their paths but answer with 501 and "The {display} extension is not running: {value}", so a 404 never makes it look like a typo.  Nothing is written down, so the next start tries it again.  An error you raise on purpose, such as a `NotFoundError` or an `HTTPException`, is an answer and changes nothing.

A broken extension is one extension not running.  The rest, and VPinFE, keep going.

## Where to put it

Put the folder in the `extensions` folder of your config folder ([File-Locations](File-Locations)).  A folder counts as an extension when it holds an `extension.json`.  VPinFE reads that folder first and the extensions it ships second, so yours replaces a bundled one of the same name.

A person switches an extension on or off with **Enabled** on its page.  The off list is kept in the `extensions.switched_off` setting, and the same switch is `PUT /api/v1/extensions/{name}/enabled`.  Off takes effect at once.  On takes effect at the next start, because routes mount once.  Each extension's own settings are saved in `extension_settings/<name>.json` in the same config folder.

## Words

Everything an extension shows goes through its own `i18n/en.json`, the way the app's words do.  Action labels, column headers, setting labels and the text of your errors all come from there, and a translation is the same file under the language's name.  `ctx.why(exc)` words a failure the way VPinFE words its own.  The reference lists every key.

Your log lines go to `vpinfe.ext.<name>`, so [Logs](Logs) can tell whose they are.
