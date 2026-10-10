# For Theme Authors

A theme is a folder of HTML, CSS and JavaScript that draws the frontend.  VPinFE opens it in Chromium and hands it the library through `vpin.*` calls from `vpinfe-core.js`.  The reference is [docs/theme.md](https://github.com/superhac/vpinfe/blob/master/docs/theme.md).

## Start with the manifest

Every theme has a `manifest.json` with a `name`, `version`, `author`, `description`, `preview_image` and a `type` of `desktop`, `cab` or `both`.  Two more fields decide what your theme gets:

- `min_vpinfe`: the oldest VPinFE it runs on.  Set it to `3.0` and the theme is served the current game payload, an `entries` array with one entry per table and its game attached.
- `windows`: the windows it wants, controller first.  The default is `playfield`, `backglass` and `scoreview`, and `topper` is a fourth.
A theme with no `min_vpinfe` keeps the earlier payload and the window names `table`, `bg` and `dmd`.  It is described in [docs/theme-contract-1.md](https://github.com/superhac/vpinfe/blob/master/docs/theme-contract-1.md).

## One theme, both setups

A theme that works on a cabinet should also work on a desktop with a mouse, and not the other way round, so design for the cabinet first.  If yours adapts to both, set `type` to `both`.

## Media and input

Ask `vpin.getImageURL` or `vpin.getVideoURL` for a URL and use it in an `img` or `video` element; [docs/media_flow.md](https://github.com/superhac/vpinfe/blob/master/docs/media_flow.md) lists the kinds.  Input arrives as actions, taps and holds, so one theme answers a keyboard, a gamepad and flipper buttons.  [Controls](Controls) covers the keys and buttons.

## Try it

Copy the folder into the `themes` folder of your config folder ([File-Locations](File-Locations)) and choose it on the Themes page ([Themes](Themes)).

## Publish it

Put the theme at the root of its own GitHub or Forgejo repository, with a numeric `version`.  Add an entry for it to `themes.json` in the registry, `superhac/vpinfe-themes`.  To ship an update, raise `version` and push.  [docs/theme_publishing.md](https://github.com/superhac/vpinfe/blob/master/docs/theme_publishing.md) has the steps and the common mistakes.
