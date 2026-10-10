# For Extension Authors

An extension adds a feature to an install without being part of VPinFE.  It is a folder with a manifest and a Python entry point, and it reaches everything through a context it is handed, never the application itself.  The reference is [docs/extensions.md](https://github.com/superhac/vpinfe/blob/master/docs/extensions.md).

## What one looks like

```
my-extension/
    extension.json
    __init__.py
    i18n/
        en.json
```

The folder name is the extension's name, and the manifest has to agree.  `__init__.py` defines `register(ctx)`, which VPinFE calls once at startup.

## The manifest declares what it needs

`extension.json` lists the core scopes it uses, the capabilities it asks of the machine, the install features it needs and the platforms it supports.  Someone installing it can read all of that first, so an unknown name is refused rather than ignored.  An extension that needs a feature or platform this install lacks is not loaded, and it is still listed with the reason.

## What the context gives you

- A router under `/api/v1/ext/<name>/`, gated by a scope VPinFE mints from the actions you declare.
- The library, through the same code the HTTP API runs, limited to the scopes you declared.
- Events: subscribe to core events and publish your own.
- Settings, background jobs, logging and your own translations in `i18n/`.
- Ways to play a table, to add to a game, to offer an action in the Console and to add a Community list.

Launching a game is its own permission, `launch:invoke`, which a write scope does not grant.

## Where to put it

Put the folder in the `extensions` folder of your config folder ([File-Locations](File-Locations)).  One that ships with VPinFE under the same name gives way to yours.

## Words

Everything an extension shows goes through its own `i18n/en.json`, the way the app's own words do.  The sections on scopes, logs and failures are in the reference.
