# For Theme Authors

A _theme_ is the frontend's look: the wheel, the playfield art, the details of the game you are on, and what the backglass and score screens show.  This page is for someone who wants to build one, change one, or publish one for other people to install.

You need VPinFE 3.0 or later, a few tables in your library with some art and video, a text editor, and some HTML, CSS and JavaScript.  There is no build step and nothing to install.  A theme is plain files.

Two other pages sit beside this one.  [Themes](Themes) is the page people use to install and switch themes, and it is worth reading once so you know what your users see.  [Media](Media) explains where the pictures and videos a theme shows come from.  The full reference for everything below is [docs/theme.md](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/theme.md), and the publishing reference is [docs/theme-publishing.md](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/theme-publishing.md).

## How a theme runs

VPinFE opens each of your theme's pages in a Chromium window, one window per screen.  The pages talk to VPinFE through one script that VPinFE itself serves, `vpinfe-core.js`.  It gives you an object called `vpin`, and everything a theme needs is on it: the list of tables, the art for each, events when something happens, and the buttons the player pressed.

Three things follow from that.

- A theme is a website that runs on one machine and is looked at from across a room.  Big type, few words, and nothing that needs a mouse.
- You do not read files, open ports or decode anything.  You ask `vpin` for the table and it answers with plain data.
- Several windows run your files at the same time, one on each screen.  Only one of them takes the buttons.  The others follow it.

## The folder

A theme is a folder under `frontend_themes` in your config folder ([File-Locations](File-Locations) says where that is).  The folder's name is the theme's name.

```
Sample/
├── manifest.json        what the theme is
├── config.json          what the theme asks core to do for it (optional)
├── theme.json           options the player can change (optional)
├── preview.png          the picture the Themes page shows
├── index_playfield.html one page per window
├── index_backglass.html
├── index_scoreview.html
├── style.css
├── theme.js
└── fonts/               (optional)
```

Only `manifest.json` and the page for your first window are required.  Everything else is yours to name.  Keep all of it at the top of the folder, because that is where VPinFE looks.

## manifest.json

The manifest says what the theme is and what it needs.

```json
{
  "name": "Sample",
  "version": "1.0",
  "author": "Your Name",
  "description": "A wheel, the playfield art and the details of the selected game.",
  "preview_image": "preview.png",
  "type": "both",
  "change_log": "First release.",
  "min_vpinfe": "3.0",
  "windows": ["playfield", "backglass", "scoreview"]
}
```

| Field | What it does |
|---|---|
| `name` | What the Themes page calls the theme. |
| `version` | Your release number.  Update checks compare it as dotted numbers, so use `1.0`, `1.4` or `2.0.3` and raise it for every release. |
| `author` | Shown on the theme's panel. |
| `description` | Shown on the theme's panel. |
| `preview_image` | The picture file, `.png` or `.gif`.  Make it a screenshot of the theme running. |
| `type` | `desktop`, `cab` or `both`, shown as **Made For**: **Desktop**, **Cabinet**, or **Cabinet or desktop**. |
| `change_log` | What is new in this version.  Optional. |
| `min_vpinfe` | The oldest VPinFE the theme runs on.  Say `3.0` and you get the data described on this page. |
| `windows` | The windows the theme wants, controller first.  Optional.  See below. |

`name`, `version`, `author`, `description`, `preview_image` and `type` are all required.  A manifest missing one, or a `type` that is not one of the three, is refused and the theme is not offered.

### min_vpinfe decides the data you get

`version` and `min_vpinfe` are different questions.  `version` is how far along your theme is.  `min_vpinfe` is the oldest VPinFE that can run it, and the two move independently.

You never name a data format yourself.  VPinFE knows which format each of its own versions serves, so the version you ask for says which you get.

| `min_vpinfe` | What `vpin.entries` holds |
|---|---|
| `3.0` or later | An object, with an `entries` list.  Each entry is one table with the game it belongs to attached.  This page is about this one. |
| absent, or below `3.0` | A list of game rows, with the window names `table`, `bg` and `dmd`. |

New fields, media kinds and `vpin` methods appear at every level, so you do not need to raise `min_vpinfe` when VPinFE adds something.  Check that a method exists before you call it:

```javascript
if (typeof vpin.someNewMethod === "function") vpin.someNewMethod();
```

A theme that asks for a newer VPinFE than the one running is refused when someone tries to install it, with "{key} needs VPinFE {needs}, and this is {running}".

## Windows

A theme can ask for up to four windows, one per screen.

| Window | What it is |
|---|---|
| `playfield` | The main screen.  The controller: it takes the buttons and owns the selection. |
| `backglass` | The backglass screen. |
| `scoreview` | The on-screen score display, which is not a real DMD. |
| `topper` | The topper screen. |

List the windows you want in `windows`, controller first.  Everything about a window follows from its name:

- It loads `index_<name>.html`, with `?window=<name>` on the end.
- It opens on the screen the player picked for that window under **Hardware > Displays** in the Console.  A window with no screen is not opened, so asking for four on a two-screen machine is fine.
- The window you list first is the controller.  `vpin.isController()` tells a page whether it is.

A theme that says nothing gets `playfield`, `backglass` and `scoreview`.  A default window whose page is missing is simply not opened.  A window you list yourself is opened even without a page, because listing it says you meant it.

_The topper belongs to the cabinet._  A player with a topper screen sets it up once and VPinFE opens a `topper` window on it whichever theme is playing.  If your theme has `index_topper.html` that page is used.  If not, VPinFE draws a plain one showing the game's topper video, or its topper picture, on black.

All the windows can load the same `theme.js` and branch on `vpin.windowName` or `vpin.isController()`.  A window with nothing to compute can have no script at all, as the example below shows.

## The page

Each page links two files that VPinFE serves, and the controller's page needs one element.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>VPinFE - Sample</title>
  <link rel="stylesheet" href="/core/common/vpinfe-style.css">
  <link rel="stylesheet" href="style.css">
  <script src="/core/common/vpinfe-core.js"></script>
</head>
<body>
  <!-- your page -->
  <div id="overlay-root"></div>
  <script src="theme.js"></script>
</body>
</html>
```

`vpinfe-core.js` is the whole interface.  `vpinfe-style.css` styles the menus VPinFE draws over your page.  `<div id="overlay-root">` is where the main menu and the collection menu open, and without it the menu key appears to do nothing.  A theme that asks for these files under `/web/` is served them there as well.

Two elements are optional.  `<div id="fadeContainer">` is a wrapper you can fade to black when a game launches.  `<div id="remote-launch-overlay">`, with a `<div id="remote-launch-table-name">` inside it, is what you show when someone starts a game from the Console and not from the cabinet.

## Starting up

Every theme script does the same four things first.

```javascript
const vpin = new VPinFECore();
window.vpin = vpin;                 // the menus call back in through this
window.receiveEvent = receiveEvent; // VPinFE calls this by name for every event

start();

async function start() {
  vpin.init();                      // open the connection
  await vpin.ready;                 // wait until the library has arrived
  if (vpin.isController()) vpin.registerInputHandler(handleInput);
  render();
}

async function receiveEvent(message) {
  await vpin.handleEvent(message);  // first, always
  // then your own switch on message.type
}
```

Two traps live here.  Nothing warns you about either.

- `window.vpin` and `window.receiveEvent` must exist.  The menus use the first and VPinFE sends events to the second.
- `receiveEvent` is a function declaration, which is hoisted, so it exists before `init()` opens the connection.  If you write it as a `const` after `init()`, the first event can arrive before your handler does.

`vpin.handleEvent(message)` goes first because it does core's share of the work: it reloads the list when it changes, plays and fades the per-game sound if you asked for that, and puts up VPinFE's own overlays.

## Reading table data

The list you work with is `vpin.entries`.  Each element is one table, with the game it belongs to attached.

```javascript
const entry = vpin.getTableMeta(index);   // one entry
const count = vpin.getTableCount();       // how many
const here  = vpin.getCurrentTableIndex();
```

An entry looks like this:

```json
{
  "game": {
    "id": "tuF3WogthK", "name": "Attack from Mars", "manufacturer": "Bally",
    "year": "1995", "type": "SS", "themes": ["Aliens"],
    "manufacturer_logo": "/manufacturers/bally/logo",
    "user": { "rating": 4, "favorite": false, "tags": [],
              "last_played": "2026-08-01T20:14:00Z",
              "play_count": 12, "play_time_seconds": 5400 }
  },
  "table": {
    "id": "Ls3JyWq7Fm", "filename": "Attack from Mars VPW Mod 1.2.vpx",
    "version": "1.3.0", "rom": "afm_113b", "authors": ["jpsalas"],
    "detects": { "ssf": true, "nfozzy": false, "fleep": false }
  },
  "assets": { "pup_pack": true, "alt_color": false, "alt_sound": false },
  "siblings": 2,
  "media": ["playfield", "backglass", "wheel"]
}
```

_An entry is a table, not a game._  A game's folder can hold several `.vpx` files, such as a desktop build, a VR build and a patched variant, and they are peers.  Whether a game gives you one entry or one per table is the player's choice, and it arrives as `vpin.expanded`.  Your theme does the same either way: it draws entries.

Everything you would put on screen has one named place.

| You want | Read |
|---|---|
| The title, ready to show | `entry.game.name` |
| Manufacturer and year | `entry.game.manufacturer`, `entry.game.year` |
| The manufacturer's logo | `entry.game.manufacturer_logo`, a web path or `null` |
| Who built this `.vpx` | `entry.table.authors`, a list |
| The player's rating, 0 to 5 | `entry.game.user.rating` |
| Plays and time played | `entry.game.user.play_count`, `entry.game.user.play_time_seconds` |
| When it was last played | `entry.game.user.last_played`, a UTC timestamp or `null` |
| What the `.vpx` contains | `entry.table.detects.ssf`, `.nfozzy`, `.fleep`, `.fastflips`, `.lut`, `.scorbit`, `.flex`, `.pinmame` |
| What sits beside it | `entry.assets.alt_sound`, `.alt_color`, `.pup_pack` |
| Other tables of this game | `entry.siblings`, a count where `1` means there is nothing to switch to |
| Which art exists | `entry.media`, a list of kind names |
| Which table this is, stably | `entry.table.id` |

Before you write the first line:

- `game.user` counts the machine and `table.user` counts one `.vpx` of it.  They add up separately, so deleting a table does not take away the game's hours.
- Feature flags are real booleans.  Nothing needs `=== "true"`.
- Durations name their unit and timestamps are UTC, whatever the library stores.
- There is no `meta` and no entry id.  `table.id` is the identity, and it stays the same when a file is renamed.
- A table the player hid is already gone from the list.

### Media

`entry.media` lists the kinds this table has a file for.  It holds names and not paths, so you know what exists without asking for it.  To show one, ask the file server for `/media/<table id>/<kind>`.

```javascript
function mediaURL(entry, kind) {
  if (!entry || !entry.media.includes(kind)) return null;
  return `${vpin.endpoints.files}/media/${entry.table.id}/${kind}`;
}

const art = mediaURL(entry, "playfield_video") || mediaURL(entry, "playfield");
```

That one check is how you choose between a video, a picture, and nothing.  There is no placeholder image to detect afterwards.

The kinds are `playfield`, `playfield_fss`, `backglass`, `scoreview`, `wheel`, `logo`, `cab`, `flyer`, `instruction_card`, `topper`, `real_dmd`, `real_dmd_color`, `playfield_video`, `backglass_video`, `scoreview_video`, `topper_video`, `real_dmd_video`, `real_dmd_color_video`, `loading`, `audio`, `audio_launch` and `rule_sheet`.  A flyer or an instruction card can have several pages: `entry.pages` gives the count for those that do, and page _n_ is the same address with `?page=n`.

If you would rather honor the player's own preference for video or picture, `vpin.getMedia(index, kind)` returns what to show and falls back for you.  Use `entry.media` when your theme decides, and `getMedia` when the player's priority should.

[Media](Media) covers how files get into a game's folder and which one wins when there are several.

## Events

VPinFE tells every window what happened by calling `receiveEvent(message)`.  The ones to handle:

| `message.type` | When it comes | What to do |
|---|---|---|
| `TableIndexUpdate` | The selection moved. | Move your wheel to `message.index`. |
| `TableDataChange` | The list changed: a collection or filter was chosen, a game finished, something was edited in the Console. | Take `message.index` and redraw.  `handleEvent` has already refreshed the list. |
| `TableLaunching` | A game is about to start. | Fade out, stop anything you play. |
| `TableRunning` | The game has finished loading. | Hide a loading screen. |
| `TableLaunchComplete` | The game has exited. | Fade back in. |
| `RemoteLaunching`, `RemoteLaunchComplete` | A game was started, or ended, from the Console. | Show and hide an overlay.  `message.game_name` has the name. |
| `PlayersChanged` | A player was added, removed, or became the one up. | Read `vpin.players` again. |

`TableIndexUpdate` carries more than the new index.  Read what you need:

| Field | Meaning |
|---|---|
| `index`, `previous` | Where the selection is, and where it was.  A wrap from 149 to 0 cannot be told from a jump by comparing the two. |
| `direction` | `"previous"` or `"next"`, or empty. |
| `reason` | `"step"` for one item, `"page"` for a page press, `"restore"` at startup, `"enter"` and `"leave"` when a list opens or closes. |
| `moving` | True while the wheel is still settling, so you can hold back the full-size art. |
| `group`, `groupKind` | The letter, year or rating the selection landed in, and which of those it is.  Empty when the order has no groups.  This is what a "now in the Ts" badge draws from. |
| `list`, `kind` | Which list moved, and what it holds, `"table"` or `"collection"`. |

Animate by `reason`.  Sliding one place suits a `"step"`.  A `"page"` can move a long way, and a slide through it shows two wheels stacked, so cut instead.

Send your own events to every window with `vpin.sendMessageToAllWindows({ type: "MyEvent", ... })`.  Use `sendMessageToAllWindowsIncSelf` if the sender should hear it too.

## Input

Only the controller window gets input.  Whatever the player used, a keyboard, a gamepad or the cabinet's flipper buttons, reaches your handler as one named action.  [Controls](Controls) lists the defaults and how the player changes them.

```javascript
vpin.registerInputHandler(async (action) => {
  if (action === "select") await vpin.launchTable(vpin.getCurrentTableIndex());
});
```

A theme that asks for `3.0` receives these names:

| Action | Meaning |
|---|---|
| `previous`, `next` | Left and right. |
| `up`, `down` | Up and down. |
| `select` | Start the selected game. |
| `back` | Go back. |

VPinFE handles the rest and your handler never sees them: the main menu, the collection menu, the tutorial, exit, and paging.  Stepping and paging belong to core too, so `previous` and `next` move the wheel and announce `TableIndexUpdate` before your handler runs.  Your theme usually has nothing to do but listen for the update and draw it, and `select` is the one action it must answer.

A theme that does not ask for `3.0` receives `joyleft`, `joyright`, `joyselect` and the rest instead.  A `3.0` theme gets the names above, and one that switches on the `joy` names matches nothing.

_Taps and holds._  One input can carry a tap and a hold.  While an input is held, VPinFE draws a ring in the middle of the window that fills over the hold, after the first quarter second so a tap never flashes it.  The ring is `div.vpinfe-hold`, and you can restyle it.  A theme that draws its own sets `hold_ring.enabled` to `false` in `config.json`.

_An open overlay owns the buttons._  While the main menu or the collection menu is up, your handler is not called.  `vpin.overlay` says which is open, or `null`, so a theme that dims itself can read it.

_Collections._  `vpin.openCollectionPicker()` opens the list of collections for you to draw.  While it is open, `TableIndexUpdate` messages have `kind: "collection"` and `index` points into the collections.  Core owns `select` and `back` for as long as it is open.

## What core does for you

Several jobs are the same in every theme, so VPinFE does them unless you say otherwise.  Each is a capability, `vpin.enabled("name")` says whether it is on right now, and an unknown name answers `false` and does not fail.

Switch them in `config.json`, the author's file, in a block named for the capability.

```json
{
  "audio":   { "enabled": true },
  "preload": { "enabled": true, "kinds": ["playfield", "wheel"] },
  "layout":  { "enabled": true }
}
```

| Capability | `config.json` key | Default | What it does |
|---|---|---|---|
| `core_navigation` | `navigation.enabled` | On at `3.0` | Moves the selection by a step or a page, wraps it, and announces it. |
| `core_paging` | `paging.enabled` | On | Jumps by page. |
| `core_audio` | `audio.enabled` | Off | Plays, fades and mutes each game's audio. |
| `core_preload` | `preload.enabled` | Off | Fetches the art for the selection and its neighbors once the wheel has settled.  `preload.kinds` chooses what, and starts as `playfield`, `backglass` and `wheel`.  Delete your own preloading when you turn this on. |
| `core_layout` | `layout.enabled` | Off | Turns the UI and the playfield art to suit the cabinet.  See below. |
| `core_media_window` | `media_window.enabled` | On | Shows a display window the media named for it. |
| `core_launch_dim` | `launch_dim.enabled` | On | Dims every window while a game launches. |
| `core_waiting` | `waiting.enabled` | On | Covers each window with what an empty library is waiting for, such as a NAS that is asleep. |
| `core_hold_ring` | `hold_ring.enabled` | On | Draws the ring while a held input is down. |

Turn on _Audio_, because running your own `Audio` beside core's fights it.  _Preloading_ is off by default only because a theme that already preloads would then ask for everything twice.

### Screens with nothing to compute

A window that is a display has one obvious thing to show.  A media kind is named after the display it captures, so the `backglass` window shows `backglass_video` if there is one and `backglass` if not.  Core does this into any element marked `data-vpin-media`.  The page needs no script at all.

```html
<body>
  <div class="stage" data-vpin-media></div>
</body>
```

A page with that attribute and no script of its own still gets a working connection.  Leave the attribute off, or set `media_window.enabled` to `false`, and the window is yours to draw.

## Options for the player

A theme can offer settings.  Put a `theme.json` in the folder, and the Themes page shows a **Settings** section for the theme when it is installed.

```json
{
  "title": "Sample Options",
  "description": "What this theme shows on the playfield.",
  "options": [
    {
      "key": "showTags", "name": "Show feature tags",
      "description": "Show Nfozzy, Fleep and SSF under the title.",
      "type": "boolean", "value": true
    },
    {
      "key": "wheel.span", "name": "Wheel size",
      "description": "How many games either side of the selected one the wheel shows.",
      "type": "number", "min": 1, "max": 5, "step": 1, "value": 3
    }
  ]
}
```

Each option has a `key`, a `name` and a `description` shown under it, a `type` and a starting `value`.  The types are `text`, `textarea`, `number` (with `min`, `max` and `step`), `boolean`, `select` (with `options`) and `json`.  A dot in a key makes a nested object, so `wheel.span` arrives as `vpin.themeConfig.wheel.span`.

A `select` can set `"source": "wheelsets"` and the page fills it from the wheel sets found in the library.

Read the answers from `vpin.themeConfig`.  It is `config.json` with the player's choices laid over `theme.json`'s starting values.  The choices are kept outside your theme's folder, so an update never resets them.

## Cabinet screens

A cabinet's playfield screen may be mounted upright, and the picture may need turning to fill it.  Do not work that out yourself from `window.innerWidth`.  Those numbers move with the OS orientation, the scaling, and whatever transform your own page applies.

Read `vpin.layout` instead.

```javascript
vpin.layout = {
  cabinet: false,       // true on a cabinet, for type size and target size, never geometry
  uprightRotation: 0,   // how far VPinFE turns the whole UI to face the player
  surface: "portrait"   // the shape to design for, after that turn
}
```

`surface` is the one to design against.  It reads the same whether the OS turned the screen or VPinFE turns the UI, so one layout serves both.  To have core do the turning, set `layout.enabled` in `config.json`, put the class `vpinfe-upright` on the element holding your UI, put `vpinfe-playfield-media` on the playfield picture, and call `vpin.applyPlayfieldMediaRotation(element)` on it.  Core turns the art only when its shape disagrees with `surface`, so a portrait render on a portrait cabinet is left alone.

Design with `vh` and `vw`, not `px`.  A cabinet playfield, a 4K backglass and a score strip are very different shapes, and a pixel size looks right on exactly one.  Animate `transform` and `opacity`, which the browser does not re-lay-out for.  A held key repeats many times a second, and anything heavier shows.  Build the wheel once and move it, because rebuilding the page on every step is the first thing to remove from a theme that feels choppy.

## A worked example

A complete theme in a few short files.  It draws a wheel, the playfield art and the details on the controller screen, and it shows the backglass and the score screen with no code.  Make a folder called `Sample` and put these in it.

`manifest.json`

```json
{
  "name": "Sample",
  "version": "1.0",
  "author": "Your Name",
  "description": "A wheel, the playfield art and the details of the selected game.",
  "preview_image": "preview.png",
  "type": "both",
  "change_log": "First release.",
  "min_vpinfe": "3.0",
  "windows": ["playfield", "backglass", "scoreview"]
}
```

`config.json` asks core to preload the art and play each game's sound.

```json
{
  "audio": { "enabled": true },
  "preload": { "enabled": true, "kinds": ["playfield", "wheel"] }
}
```

`theme.json` offers one option.

```json
{
  "title": "Sample Options",
  "options": [
    {
      "key": "showTags", "name": "Show feature tags",
      "description": "Show Nfozzy, Fleep and SSF under the title.",
      "type": "boolean", "value": true
    }
  ]
}
```

`index_backglass.html` and `index_scoreview.html` are the same file, apart from the title.  They are a page and no script.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>VPinFE - Sample (backglass)</title>
  <link rel="stylesheet" href="/core/common/vpinfe-style.css">
  <link rel="stylesheet" href="style.css">
  <script src="/core/common/vpinfe-core.js"></script>
</head>
<body>
  <div class="stage" data-vpin-media></div>
</body>
</html>
```

`index_playfield.html` has the art behind everything, the details beside it, the wheel along the bottom, and the element the menus need.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>VPinFE - Sample</title>
  <link rel="stylesheet" href="/core/common/vpinfe-style.css">
  <link rel="stylesheet" href="style.css">
  <script src="/core/common/vpinfe-core.js"></script>
</head>
<body>
  <div id="stage" class="stage"></div>

  <main class="details">
    <h1 id="title"></h1>
    <p id="manufacturer"></p>
    <p id="plays"></p>
    <ul id="tags"></ul>
  </main>

  <ul id="wheel" class="wheel"></ul>

  <div id="overlay-root"></div>
  <script src="theme.js"></script>
</body>
</html>
```

`theme.js` is the whole of the behavior.

```javascript
const vpin = new VPinFECore();
window.vpin = vpin;
window.receiveEvent = receiveEvent;

let selected = 0;
let options = { showTags: true, wheel: { span: 3 } };

start();

async function start() {
  vpin.init();
  await vpin.ready;
  options = { ...options, ...vpin.themeConfig };
  if (vpin.isController()) vpin.registerInputHandler(handleInput);
  selected = vpin.getCurrentTableIndex();
  render();
}

async function receiveEvent(message) {
  await vpin.handleEvent(message);
  switch (message.type) {
    case "TableIndexUpdate":
      if (message.kind === "collection") break;   // a picker is moving, not the wheel
      selected = message.index;
      render();
      break;
    case "TableDataChange":
      selected = message.index;
      render();
      break;
  }
}

async function handleInput(action) {
  if (action === "select") await vpin.launchTable(selected);
}

function render() {
  if (!vpin.isController()) return;
  const entry = vpin.getTableCount() ? vpin.getTableMeta(selected) : null;
  showArt(entry);
  showDetails(entry);
  showWheel();
}

function mediaURL(entry, kind) {
  if (!entry || !entry.media.includes(kind)) return null;
  return `${vpin.endpoints.files}/media/${entry.table.id}/${kind}`;
}

function showArt(entry) {
  const stage = document.getElementById("stage");
  const kind = ["playfield_video", "playfield"].find((name) => mediaURL(entry, name));
  if (!kind) return stage.replaceChildren();
  const isVideo = kind.endsWith("_video");
  const node = document.createElement(isVideo ? "video" : "img");
  node.src = mediaURL(entry, kind);
  if (isVideo) Object.assign(node, { autoplay: true, loop: true, muted: true });
  stage.replaceChildren(node);
}

function showDetails(entry) {
  if (!entry) return;
  const { game, table } = entry;
  document.getElementById("title").textContent = game.name;
  document.getElementById("manufacturer").textContent =
    [game.manufacturer, game.year].filter(Boolean).join(" · ");
  document.getElementById("plays").textContent = game.user.play_count
    ? `${game.user.play_count} plays`
    : "Never played";

  const tags = options.showTags
    ? [["Nfozzy", table.detects.nfozzy], ["Fleep", table.detects.fleep], ["SSF", table.detects.ssf]]
        .filter(([, on]) => on)
    : [];
  document.getElementById("tags").replaceChildren(...tags.map(([label]) => {
    const item = document.createElement("li");
    item.textContent = label;
    return item;
  }));
}

function showWheel() {
  const count = vpin.getTableCount();
  const span = options.wheel.span;
  const slots = [];
  for (let offset = -span; offset <= span; offset++) {
    const entry = vpin.getTableMeta((((selected + offset) % count) + count) % count);
    const slot = document.createElement("li");
    slot.className = offset === 0 ? "slot current" : "slot";
    const art = mediaURL(entry, "wheel");
    if (art) {
      const image = document.createElement("img");
      image.src = art;
      image.alt = entry.game.name;
      slot.appendChild(image);
    } else {
      slot.textContent = entry.game.name;
    }
    slots.push(slot);
  }
  document.getElementById("wheel").replaceChildren(...slots);
}
```

`style.css` puts it on the screen, in `vh` and `vw`.

```css
html, body { margin: 0; height: 100%; overflow: hidden; background: #000; color: #fff;
             font-family: sans-serif; }
.stage { position: fixed; inset: 0; display: grid; place-items: center; }
.stage img, .stage video { width: 100%; height: 100%; object-fit: cover; }

.details { position: fixed; left: 4vw; top: 6vh; max-width: 40vw; text-shadow: 0 0 2vh #000; }
.details h1 { font-size: 6vh; margin: 0; }
.details p { font-size: 3vh; margin: 1vh 0; }
#tags { display: flex; gap: 1vw; list-style: none; padding: 0; font-size: 2.4vh; }

.wheel { position: fixed; left: 0; right: 0; bottom: 3vh; display: flex;
         justify-content: center; align-items: center; gap: 2vw;
         list-style: none; margin: 0; padding: 0; }
.slot { width: 10vw; text-align: center; opacity: .55; transform: scale(.8);
        transition: transform .2s, opacity .2s; }
.slot img { width: 100%; }
.slot.current { opacity: 1; transform: scale(1.15); }
```

Read it from the top.  `start` waits for the library, picks up the player's options, and registers the one input it needs.  `receiveEvent` hands every event to core, then moves `selected` whenever the selection moves.  Core has already moved the wheel before `previous` and `next` get anywhere near the theme, so `handleInput` only has to answer `select`.  `render` runs on the controller only.  The backglass and score screens never run it, because their pages have no script.

Add a `preview.png` that is a screenshot of this running, and the theme is complete.

## Try it

Put the folder under `frontend_themes` in your config folder, and open **Themes** in the Console.  The theme is there under its folder name, marked **Installed**.  A theme that no source offers says "No source offers this theme, so it gets no updates", which is right for one you are building.  Press **Make Active**, then restart VPinFE.  The frontend reads the theme when it opens, so a change to a file shows after the next restart.

Keep a short loop going: edit, restart the frontend, look.

Nothing on a cabinet reads the browser's console, so VPinFE forwards your page's errors to its log.  To write a line of your own, call `vpin.call("console_out", "message")`.  [Logs](Logs) shows how to read it.

Check the theme with a library you do not know as well.  Try a table with no art, a game with several tables, an empty collection, a very long title, and a library of a few hundred.

## Publish it

Publishing is a repository of your own and a pointer to it.  You do not send anyone a zip.

_1. Make the repository._  Put the theme's files at the root of a repository on GitHub or on a Forgejo server.  The root matters: VPinFE downloads the repository as an archive and expects `manifest.json` and your pages at the top, so a theme inside a subfolder is not found.  Keep `version` a dotted number.

_2. Make it findable._  There are two ways to do it, and a theme can use both.

- _A theme list._  A list is a `themes.json` file.  The **VPinFE Theme List** is the one VPinFE ships with, and the file is in the `vpinfe/themes` repository.  Add an entry for your theme, keyed by its name, with `url` set to your repository's address.  An entry may give `theme_base_url` and `theme_manifest_url` in place of `url`, and both forms are read.  You register once, and every release after that is a change in your own repository.
- _A single theme._  Anyone can add your repository's address on the Themes page with **Add Theme**, and VPinFE treats it as a theme in its own right.  A theme added this way is called whatever its manifest says its `name` is.  This is also how you share a theme you have not registered, and how someone holds a published theme at one version.

_3. Release._  VPinFE reads `manifest.json` from your repository's default branch, compares its `version` with the installed one, and downloads that branch as the update.  A release is therefore a push with a higher `version` and a `change_log` that says what changed.  Without a `vpinfe-theme.json`, the default branch is the release, whatever its name is, `master` or `main`.

_4. Serve installs that cannot run your newest release, if you need to._  A theme that asks for `3.0` does not work on an install below 3.0, and that install cannot tell before it downloads.  So say which release is for which in a `vpinfe-theme.json` at the root of your default branch.

```json
{
  "releases": [
    { "contract": 1, "ref": "master", "version": "1.6" },
    { "contract": 2, "ref": "v2", "version": "2.1" }
  ]
}
```

Each entry names the data format a release speaks and the branch or tag that serves it.  VPinFE installs the highest one it can run and reads that line's manifest and archive from its ref.  Contract `2` is a theme that asks for `min_vpinfe` `3.0`.  A theme whose only release needs a newer VPinFE than the one asking is not offered to it at all.  Write refs bare, as `v2` and not `refs/heads/v2`, because GitHub and Forgejo spell the long form differently.  Do not give a branch and a tag the same name.

One choice is yours to make deliberately.  An install below 3.0 ignores `vpinfe-theme.json` and takes the default branch.  Keep the release for those installs on the default branch and the newer one on its own branch, and they keep working.  Move the default branch to the newer release and they stop.

_5. Update._  Raise `version` on the line you changed, push, and update `change_log`.  Leave the other line alone.  A player sees **Update available** on the next check, which happens at the interval they set under **Settings > Frontend > Themes**, or at once when they press **Check for updates**.

On a player's install, the folder is named for the theme, and an update does not delete the old copy.  It moves it aside as `<name>.previous` and installs the new one, and puts the old one back if the new one fails.

_Test the whole path before you announce._  From a second install, or after you uninstall your own copy, add the repository with **Add Theme**, **Install** it, **Make Active**, restart VPinFE, bump the version, push, press **Check for updates**, and **Update**.  That is every step a stranger takes.

### Pinning and forks

A single theme's address can end in `#<ref>` to hold it at a branch or tag, such as `https://example.net/you/vpinfe-theme-aurora#v1.4`.  A pinned theme is never offered an update, because a ref does not change.  A fork of a theme is called what its manifest says, so a fork of a registered theme has the same name as the original.

## Mistakes that cost an evening

- _The page is blank and the log is silent._  `window.vpin` or `window.receiveEvent` is not set, or `<div id="overlay-root">` is missing from the controller's page.
- _The wheel moves and nothing launches._  A `3.0` theme is switching on `joyselect`.  It receives `select`.
- _Your theme gets a list of rows, not an object._  `min_vpinfe` is missing or below `3.0`, so it is served a list of game rows, and the window names are `table`, `bg` and `dmd`.
- _A window is black._  Its screen is not set under **Hardware > Displays**, its page name does not match its window name, or `media_window.enabled` is `false` with no script of your own.
- _A theme installs and then nothing seems to change._  **Make Active** applies after VPinFE restarts.
- _An update never shows._  The `version` did not go up, it is not a dotted number, or the theme is pinned.  A suffix such as `-beta` is ignored, so `1.0-beta` and `1.0` are the same version.
- _Two sounds play at once._  Core audio is on and your own `Audio` is playing as well.
- _The art is the wrong way round on a cabinet._  Read `vpin.layout.surface`, or turn on `layout.enabled`.  Do not read the window's size.

## Where to look next

- [docs/theme.md](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/theme.md) is the full reference: every `vpin` method, every event field and every capability.
- [docs/theme-publishing.md](https://github.com/vpinfe/vpinfe/blob/vpinfe-3.0/docs/theme-publishing.md) covers the registry and the install flow in detail.
- [Themes](Themes) is what your players see.
- [Controls](Controls) is what their buttons do.
