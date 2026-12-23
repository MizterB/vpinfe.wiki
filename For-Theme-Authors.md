# For Theme Authors

A theme is the look of the frontend, the part of VPinFE you play on: the wheel you scroll through, the media around your games, the details of the one you have selected, and what the backglass and score screens show.  You might want to change a theme you already like, build your own, or share one so other players can install it from the **Themes** page.

A theme is a website: plain HTML, CSS and JavaScript files in a folder, with no build step.  You ask VPinFE for your games and their media and it answers with plain data.  Start from [Template](https://github.com/vpinfe/theme-template), a small working theme with each part commented.

You need VPinFE 3.0 or later, a few tables in your library with media to show, and a text editor.  Read [Themes](Themes) once to see what your players see, and [Media](Media) for where the pictures and videos a theme shows come from.

## How a theme runs

VPinFE opens each of your theme's pages in a Chromium window, one window per screen.  The pages talk to VPinFE through one script that VPinFE serves, `vpinfe-core.js`.  It gives you an object called `vpin`, and everything a theme needs is on it: the list of tables, the media for each, events when something happens, and the buttons the player pressed.

- A theme is shown on the screens of the VPinFE device.  Players move through it with keys or controller buttons and not a pointer, so big type and few words suit it.
- You do not read files, open ports or decode anything.  You ask `vpin` for a table and it answers with plain data.
- Your theme's files and the media for every table are served from the same port as the Manager, **Port** under **Settings > VPinFE > Network**, 8001 by default.  Build an address from `vpin.endpoints.files` and never from a host and port of your own, because the player can change the port.
- Several windows run your files at the same time, one on each screen.  Only one takes the buttons, and the others follow it.

For a theme that says `min_vpinfe` `3.0`, VPinFE also does the jobs every theme would repeat, and a theme turns any of them off in `config.json` to do the job itself:

- Moving the selection.
- Playing each game's sound.
- Loading the media ahead of the wheel.
- Dimming the screens while a game starts.
- Drawing the wheel of collections that a tap of Back opens on the game wheel, and dimming the other screens while it is up.  A collection with no picture of its own is drawn by its name, so a wheel that drew a game's picture for a collection draws the name instead.
- Filling the backglass and score screens, with no code at all.

## The folder

A theme is a folder under `frontend_themes` in your config folder.  [File Locations](File-Locations) says where that is on each system.

```
Sample/
├── manifest.json        what the theme is
├── config.json          what the theme asks VPinFE to do for it (optional)
├── options.json         options the player can change (optional)
├── preview.png          the picture the Themes page shows
├── index_playfield.html one page per window
├── index_backglass.html (optional)
├── index_scoreview.html (optional)
├── style.css
├── theme.js
├── locales/             the theme's own words, one file per language (optional)
└── fonts/               (optional)
```

A theme can be as small as a manifest, a playfield page, a stylesheet and a script that builds the wheel.  Keep the files at the top of the folder, because that is where VPinFE looks.

## manifest.json

The manifest says what the theme is and what it needs.

```json
{
  "name": "Sample",
  "version": "1.0",
  "author": "Your Name",
  "description": "A wheel, the playfield media and the details of the selected game.",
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
| `version` | Your release number.  Update checks compare dotted numbers, so use `1.0`, `1.4` or `2.0.3` and raise it for every release. |
| `author`, `description` | Shown on the theme's panel. |
| `preview_image` | The picture file, `.png` or `.gif`.  Make it a screenshot of the theme running. |
| `type` | `desktop`, `cab` or `both`.  The Themes page shows it as **Made For**: **Desktop**, **Cabinet** or **Cabinet or desktop**. |
| `change_log` | What is new in this version.  Optional. |
| `min_vpinfe` | The oldest VPinFE the theme runs on.  Say `3.0` and you get the current data format. |
| `windows` | The windows the theme wants, controller first. |

A theme needs `name`, `version`, `author`, `description`, `preview_image`, `type` and `windows`.  A manifest missing one, or with a `type` that is not one of the three, is refused.  The source then says **Not a theme** with the field named, so you see it on the Themes page when you **Add Theme…**.

`version` is how far along your theme is.  `min_vpinfe` is the oldest VPinFE that can run it, and the two move independently.  With `3.0` a theme gets its tables as an object with an `entries` list, one entry for each table with its game attached.  A theme that asks for a newer VPinFE than the one running is refused when someone tries to install it.

## Windows

A theme can ask for up to four windows, one per screen: `playfield`, `backglass`, `scoreview` and `topper`.  The first one listed is the controller, which takes the buttons and owns the selection.  Everything about a window follows from its name.  It loads `index_<name>.html`, and it opens on the screen the player picked for it under **Hardware > Displays** in the Manager.  A window with no screen is not opened, so asking for four on a device with two is fine.

The topper belongs to the device and not to the theme.  A player with a topper screen sets it up once, and VPinFE opens a `topper` window on it whichever theme is playing.  If your theme has `index_topper.html` that page is used.  If not, VPinFE opens a plain one that shows the game's topper video, or its topper picture.

## Where to look for each job

The full reference is [docs/theme.md](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md), and it has a worked example, [Template](https://github.com/vpinfe/theme-template), a small theme that is read from top to bottom with each part commented.  Come back to the reference for the job in front of you.

| You want to | Read |
|---|---|
| Start a page and connect it to VPinFE | [HTML Files](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#html-files) and [theme.js](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#themejs) |
| Read the tables, their games and their play history | [Entry Data Object](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#entry-data-object) and [Contract 2 payload](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#contract-2-payload) |
| Show a picture, a video or play a sound for a game, and find where the files are served from | [Media Files](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#media-files), [Video Support](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#video-support) and [Audio Support](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#audio-support) |
| React when the selection moves or a game starts and ends | [Event Types](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#event-types) |
| Answer the player's buttons | [Input Actions](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#input-actions) |
| See what VPinFE does for you, and how to take any of it back | [What core does for you](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#what-core-does-for-you) |
| Lay a screen out for how it is mounted and turned | [Playfield Geometry](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#playfield-geometry-mounting-rotation-and-cab-mode) |
| Restyle VPinFE's own menus with one stylesheet | [Menu Look](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#menu-look) |
| Let the player change something about your theme | [Configuration Schema](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#configuration-schema-optionsjson) |
| Keep the wheel smooth | [Media And Transition Performance Tips](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#media-and-transition-performance-tips) and [Carousel Motion Guidance](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#carousel-motion-guidance) |
| Look up a `vpin` method | [vpinfe-core.js](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#vpinfe-corejs) |
| Understand what changed for a theme written before 3.0 | [Theme contract](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md#theme-contract) |

## Trying it

Put the folder under `frontend_themes` and open **Themes** in the Manager.  The theme is there, marked **Installed**.  A theme that no source offers says "No source offers this theme, so it gets no updates", which is right for one you are building.  Press **Make Active**, then restart VPinFE.  The frontend reads the theme when it opens, so a change to a file shows after the next restart.

Keep a short loop going: edit, restart VPinFE, look.  Nothing reads the browser's log on the VPinFE device, so VPinFE forwards your page's errors to its log, and `vpin.call("console_out", "message")` writes a line of your own.  [Logs](Logs) shows how to read it.

Check the theme with a library you do not know as well.  Try:

- a table with no media
- a game with several tables
- an empty collection
- a very long title
- a library of a few hundred

## Publishing it

Publishing is a repository of your own and a pointer to it.  You do not send anyone a zip.

1. Put the theme's files at the root of a repository on GitHub or on a Forgejo server.  A theme inside a subfolder is not found.
2. Make it findable.  Either ask for an entry in the official VPinFE Theme List, which is a pull request against the `vpinfe/themes` repository, or give people your repository's address to paste into **Add Theme…** on the Themes page.  A theme does not have to be listed to be installed.
3. To release, push to the branch your entry reads with a higher `version` and a `change_log` that says what changed.  A player sees **Update available** on the next check, or at once when they press **Check for Updates**.

Test the whole path before you announce it, from a second install or after you remove your own copy.  That is every step a stranger takes:

1. Add the repository with **Add Theme…**.
2. **Install** it, then **Make Active**.
3. Restart VPinFE.
4. Raise the version and push.
5. Press **Check for Updates**, then **Update**.

## Where to look next

- [docs/theme.md](https://github.com/vpinfe/vpinfe/blob/master/docs/theme.md) is the full reference: every `vpin` method, every event field and every capability.
- [docs/theme-publishing.md](https://github.com/vpinfe/vpinfe/blob/master/docs/theme-publishing.md) covers the list and the install flow in detail.
- [Themes](Themes) is what your players see.
- [Controls](Controls) is what their buttons do.

## Less common cases

- A theme for an older VPinFE.  Without `min_vpinfe`, or below `3.0`, a theme gets the older list of game rows and the window names `table`, `bg` and `dmd`.
- A theme that needs 3.0, beside one that works on an older VPinFE.  Keep the older one on your default branch and list the newer one as an entry of its own with a `ref`.  [docs/theme-publishing.md](https://github.com/vpinfe/vpinfe/blob/master/docs/theme-publishing.md) covers the list entry, pinning a single theme to a branch or tag, and what VPinFE does on an install and an update.
