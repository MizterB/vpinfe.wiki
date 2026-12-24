# Release Notes

The notes for each release of VPinFE 3, newest first.  This wiki describes the newest release listed here.

| You want to... | Go to |
|---|---|
| See what changed since 3.0 | [Since 3.0](#since-30) |
| Read a short overview of 3.0 | [3.0](#30) |
| Prepare to move from an older version | [Before you upgrade](#before-you-upgrade) |
| See everything 3.0 adds | [What's New](#whats-new) |
| See what behaves differently | [Changes you may notice](#changes-you-may-notice) |
| See what was fixed | [Fixes](#fixes) |
| Build a theme or use the API | [For theme and API authors](#for-theme-and-api-authors) |
| Read the betas that came first | [Earlier betas](#earlier-betas) |

## Since 3.0

The releases after 3.0, newest first.  Their changes are not in the 3.0 notes below.

### New in 3.2

#### Highlights of 3.2
- **Manager** - VPXMedia brings wheels, logos, flyers and sounds.  Enter a key, choose the media you want on the site, and a sync fetches your choices.
- **Manager** - Media now comes from sources, and extensions can add more.  VPinMediaDB, VPXMedia and Media Folders come with VPinFE, and Download Missing Media… fills the gaps from all of them, with one Undo.
- **Frontend** - Back on the game wheel shows your collections as a wheel, so you can switch collection without opening the menu.  (#212)
- **Manager** - Settings has a search box.
- **Manager** - The side menu is simpler, grouped under Library, Frontend, Community and System.
- **Manager** - Many layout and wording tweaks, and a better Manager on a mobile device.

#### What's New in 3.2
- **Manager** - Media Folders reads media you already keep in folders, including PinUP Popper, PinballX and PinballY folders, and never changes them.
- **Manager** - Games you add later get their own VPXMedia line, Add N New Games to VPXMedia.
- **Manager** - Updates for Your Games on Discovery names where each newer file comes from, with Update and Update All.
- **Manager** - Views keep your filters as well as your columns and sort.
- **Manager** - The count, Reload and Add sit in the title row, and a search that matches nothing offers Clear Filters.
- **Manager** - A game's panel opens on the game, with Play in the header and Undo for a change or a Remove.
- **Manager** - Add games in one dialog, with a card for each game in a drop.
- **Manager** - Move a game's PinMAME files to the shared PinMAME Folder and back, with Undo.  (#191)
- **Manager** - Double-click a row to give the panel the whole window.
- **Manager** - Remove keeps a copy in Backups and offers Undo.
- **Manager** - All Games works like any other collection.
- **Manager** - Record Media starts from what the device can record, its settings open inside the dialog, and Sound is dimmed where the device cannot record it.  (#215)
- **Manager** - A folder VPinFE may not read says so, and the rest of the library still loads.
- **Frontend** - Open On can start VPinFE on the collections.
- **Frontend** - Two Presentation settings choose what the topper, backglass and Score View show while the collections are up.
- **Frontend** - The main, collection, tutorial and sign-in menus share one look, and a theme can restyle them with one stylesheet.  (#130)

#### Changes in 3.2 you may notice
- **Frontend** - Back on the game wheel used to do nothing.  Holding Back, or Quit in the menu, still leaves VPinFE.
- **Manager** - The Remote's Collections button is now Collection Menu, and its Back goes up like the cabinet's.
- **Manager** - VPinFE no longer replaces downloaded media on its own.  A newer file from VPinMediaDB is listed under Updates for Your Games, and you choose whether to take it.  The Update Downloaded Media setting is gone.
- **Manager** - Download Media for New Games is now Get Media for New Games.
- **Manager** - The backglass and Score View window setting is now Theme Window Bounds, and it moves nothing.
- **Frontend** - A collection with no picture of its own is drawn by its name, so a theme that drew a game's wheel there now draws the name.
- **Manager** - A game's media fill starts without kinds most libraries never use, such as DMDs, Topper and Rule Sheet.  A kind you already have a file of stays on.
- **Manager** - Renaming and deleting a view moved to a menu beside the view's name.

#### Fixes in 3.2
- **Core** - The library is read once Setup has added its folder.
- **Manager** - A game's year must be four digits.
- **Manager** - A game folder named for its maker, such as Spooky 2017, finds its VPS entry.  (#241)
- **Core** - The real DMD stays closed until the table exits, so Visual Pinball finds its port free.  (#248)
- **Core** - A B2S Pro backglass's displays file stays with it when its table is replaced, renamed or deleted.  (#216)
- **Frontend** - The tutorial opens on the first try.  (#244)
- **Frontend** - The sign-in card faces the player on a turned playfield.
- **Frontend** - On a portrait playfield the Playfield picture on the loading screen is no longer sideways.  (#245)  Thanks @francisdb.
- **Core** - The VPX Displays page no longer reports a difference that is not there on Sway and Hyprland.  (#222)
- **Manager** - A drop that fails says why when it can.

### New in 3.1

#### What's New in 3.1
- **Frontend** - An Open Pinball Device board, such as a Pinscape Pico, now works the wheel and menus, on Linux, Mac and Windows.  Its buttons come bound already, and you can change them in Settings > Input.
- **Manager** - The Visual Pinball Input page can set Open Pinball Device buttons.

#### Changes in 3.1 you may notice
- **Frontend** - An install that already has a settings file gets the board's bindings added once, so a board's flippers start moving the wheel.  A button you already use for something else is left alone.
- **Frontend** - Like DOF, the board is handed to Visual Pinball while a table plays, so its buttons do nothing in VPinFE until the table exits.

## 3.0

VPinFE 3.0 is our biggest release yet.  It has a new Manager, games that can hold several tables, backups, devices that find each other, and much more.  If you are coming from 2.x, read Before you upgrade first.

### Highlights
- **Manager** - A new Manager: one place on this device or any other to run your library, set up your screens and controls, and keep it all backed up.  Setup walks a new install through its first run.
- **Manager** - Import a library from PinballX, PinballY, PinUP Popper or a plain folder of tables, or drop files, zips and folders on the Manager and read what will happen before anything is written.
- **Core** - A game can hold several tables, each launching on its own, and every game has an id that survives renaming a folder or updating a `.vpx`, so collections keep their games.
- **Manager** - Discovery sets your library against everything on the Virtual Pinball Spreadsheet: which of your games have a newer version, what is new, what a game still lacks.
- **Manager** - Twenty-two media kinds, filled from VPinMediaDB, from your files, or by recording the table running.
- **Core** - Backups: VPinFE keeps a copy before it changes something it cannot easily undo, and System > Backups restores it.
- **Core** - Visual Pinball 10.8 and 10.9, with 10.9's table profiles, and a table that starts playing the moment it opens on Windows, Mac and Linux.
- **Manager, Core** - Devices find each other on your network: update them, restart them, send them tables, or play a library kept on another.  Other devices sign in once with a code.
- **Frontend** - On a Mac the frontend uses the WebKit that comes with macOS, and the app is signed and notarized.
- **Core** - An HTTP API with a written contract, extensions, and every word on screen in a translation catalog.

### Before you upgrade
- **Update the earlier install to its latest release first, even if you plan to stay on 3.0.** If you go back, only the latest release of the earlier version knows how to put 3.0's backups back.  Older releases do not look for them.
- The first start rewrites every game's `.info` and moves your collections onto game ids.  Your settings are read once from `vpinfe.ini` into a new `vpinfe.json` beside it, and the ini is left where it is.  The original of each `.info` is kept beside it as `<name>.info.vpinfe-<timestamp>`, and collections are backed up the same way.  Expect a burst of writes on the first start and nothing after.
- To undo it, open System > Backups and press Go back, or run `--restore-info`. That puts back each game's metadata and your collections.  Clean up on the same page deletes the copies once you are sure you are staying.
- **Other devices sign in once, with a code.** A browser on another device asks for a code and VPinFE shows it on this device, where whoever is there chooses Show or Ignore.  Settings > Security lists the browsers signed in and ends any of them.  This device never asks.  A change that can run programs or cannot be undone, such as installing an update or restoring a backup, asks another device for a second Confirm code, and skips it over a VPN, behind a proxy or on HTTPS. An authenticator app set up on the same page can give both codes.  Themes and extensions that are not included with VPinFE stay off until you accept them.  Traffic on your network is not encrypted, so away from home connect through a VPN. Set Reachable From in Settings to This Device Only to keep other devices out altogether, at the cost of the Manager and the Remote working from other devices.
- Back up your library first and keep a copy of the earlier version's latest release to hand.

### What's New

#### The Manager
- **Manager** - A new interface, and the page that opens first.  One place for the library, media, devices and settings, in grids you can sort, filter and search, with an image beside each name.  Column layouts are kept as views of your own.  Select a row and its panel answers for it; select several and change them together, with one Undo for the lot.
- **Manager** - Overview is the first page: the game last played, what needs you ordered by what leaving it costs, the size of the library and the latest jobs.  Each check has a switch in Settings > Library > Checks.  Setup asks the first-run questions as a desktop or as a cabinet, and What's New opens once after an update and again from About.
- **Manager** - A page address opens the same game with the same part of its panel showing, so a game can be bookmarked or sent to someone.  Back and Forward walk the Manager's places.  The Manager can be set to System, Synthwave, Dark or Light.
- **Manager** - A game's tab says each problem once, with the tables named under it, and a bulk action that fails on several items says so once with the count and the reasons.
- **Manager** - A column that answers one question about each row reads the same way on every page: a green tick is in place, a question mark is not known yet, amber is something VPinFE needs you to fix, red stops play, and grey is a choice you made or a gap that costs nothing.  Filters list each state with how many rows hold it.
- **Manager** - The Remote, the page opened on a mobile device to drive VPinFE, has three tabs: Wheel to browse and launch, Games to browse the library, and Now to control the running table, including pressing the table's own buttons.
- **Manager** - Settings save as you change them, with a tag on the ones that wait for a restart.  Metrics shows the processor, memory, graphics card and disks of this device, and Logs shows what VPinFE has been doing as a stream or as a digest that collapses repeats.

#### Getting a library in
- **Manager, Core** - Import a library from PinballX, PinballY, PinUP Popper or a plain folder of tables.  The import shows each page of what it found, asks only what it cannot settle, ends with a summary of exactly what it will do, runs as a job and keeps a report of what needs review.  Games are matched to the Virtual Pinball Spreadsheet, and several library folders can be kept at once.
- **Manager** - Drop a file, a zip or a folder on the Manager to make a game, or on a game to add to it.  VPinFE works out where each file goes, asks when more than one place could fit, and writes nothing until you confirm.  Long work runs as a job, so you can leave the page and read how it went in Jobs.
- **Manager** - Images, sounds and videos a device cannot play can be converted as they are dropped or all at once from Media, with the originals backed up first.
- **Frontend** - A library on a drive or share that is not connected yet is waited for, and the wheel fills when it is.

#### Games, tables and launchers
- **Core** - Every game gets an id, minted once and kept in its `.info`. It survives renaming a folder and updating a `.vpx`, which a VPS id does not.  Collections hold their games by it, so an ordinary table update no longer drops a game out of its collections.
- **Core, Manager** - A game folder can hold several tables.  A desktop table and a VR table, or a table and a patched variant, are peers: each launches on its own, each has its own details, rating, tags and plays, one is the game's default, and any of them can be hidden.  Games lists one row per game and Tables one row per `.vpx`.
- **Manager** - A table's file can be swapped without losing the table: Replace Table File, Update and Use Instead keep its plays, rating and collections, with the old file kept in Backups and an Undo.  Delete from Disk takes a table's file off the disk the same way.
- **Manager** - Launchers run beside each other, each with its own program and settings, and can be chosen for a game or a table.  A game can name a launcher for files that are not a `.vpx`. Launcher settings can be given to all tables, to one game or to one table, and the Manager shows which layer a value comes from.
- **Manager** - A Generic launcher has a Files It Plays list, so a type such as `.fpt` can be played as a table by the launcher that lists it.
- **Core** - `.dif` patches apply directly, with no external tool, and VPinFE records which base and which patch produced the result, so a patched table ends Matched to its release.
- **Manager** - Collections are smart (filled by rules on letter, theme, type, manufacturer, year, rating, tags, favorite and played) or hand-picked.  Tags are your own words, with rename, merge and color.  Ratings take half stars.
- **Manager, Core** - Players: a list of the people who play, each with a name, initials and a picture.  Say who is up and the next game counts for them, and a high score finds its player by the initials entered at the machine.

#### Media and files
- **Manager, Core** - Media has 22 kinds, including instruction cards, toppers, loading videos, launch audio, rule sheets and logos, and a game's coverage is laid out like the machine.  Images and videos turn a quarter or a half turn with the original kept.  Gaps fill from VPinMediaDB, from a game's backglass file, from a file of your own, or by recording the table running.
- **Manager** - Record Media can have Visual Pinball 10.9 draw each screen itself, so a recording matches how the table plays on the device.  Each table is recorded for 30 seconds at the screen's own size, and What to Record picks Image or Video for each screen.  A playfield is filed under the view the table plays in, and a table whose score view is switched off gets a black picture for it.
- **Manager** - Change Kind files a media file under another kind from its menu or by dragging it to another slot, with Undo, and asks once when the kind already has a file.
- **Manager** - Score View Shows chooses what a device's score view window plays: Score View, Full DMD, Real DMD or Nothing.  Record Media saves a score view as Score View unless Save As under Recording says Full DMD or Real DMD.
- **Manager** - Assets lists each supporting file a table needs (backglass, settings, script, point of view, score view layout) and what is missing or left over.  A table's INI, script, point of view or score view layout can be edited there, with a copy kept in Backups each time you save.  A game can hold more than one ROM file.
- **Manager** - Tables that name DMD, music or PUP folders in their script get them: VPinFE reads the script, carries it on import, and adds the folders.
- **Manager** - A PinMAME Folder on Library Folders: tables that do not carry their own `pinmame/roms` read one shared folder, so ROMs, scores and settings live in one place every device playing the library can reach.  Nothing is moved or copied, and when the folder cannot be reached a table says it cannot tell instead of Missing ROM.
- **Manager, Core** - Backups: VPinFE keeps a copy before it changes something it cannot easily undo, and System > Backups lists, restores or clears them.  A backup of your whole setup can be taken at any time and carried to another device.
- **Manager** - A game's panel has a Pictures section and Library > Pictures lists every game's pictures, with automatic clean-up off by default.

#### Your library and VPS
- **Manager** - Match a game to the Virtual Pinball Spreadsheet from a picker, see how the match was made, and go back to the earlier one.  Take a game's details from the spreadsheet, type your own over any of them, and revert a field with a click.  VPinFE matches a table to its VPS release by itself when the spreadsheet names it exactly, and an unbind you make is kept.
- **Manager** - Discovery sets your library against every game and release on the spreadsheet and keeps the comparison current on its own.  It opens on Home, a set of shelves that each answer a question, such as which of your games have a newer version, what is new on VPS, what a game of yours still lacks and which games you don't have.  Ignore and Wanted marks keep an item off Home or on a shelf of its own.
- **Manager** - Every asset picker has an Online tab that lists what the game has and the other files listed for it, with VPinMediaDB's own files first.  A file added from it is saved as that file, so Discovery can tell when a newer one is out.

#### Visual Pinball
- **Core** - Visual Pinball 10.8 and 10.9 are supported.  The settings offered follow the program you run and the renderer plugins it has, and a setting the build does not have is hidden.
- **Manager** - 10.9's table profiles: Table Settings shows a table's Profile and File, and Create Profile File and Delete Profile File manage the table's own.  A table's settings open in a card with Visual Pinball's own areas down the side, and show which values are defaults.
- **Manager** - After an upgrade a notice offers to move settings the program no longer reads to where it reads them now, with an Undo.  A program that has not written its settings file yet offers Create Settings File.
- **Core** - A table starts playing as soon as it opens, on Windows, Mac and Linux, with no paused start and no key press.  The loading screen and launch audio you choose play while it starts.
- **Manager** - Displays shows your screens laid out as they sit on the desk, and presets set them up for a cabinet or a desktop in one step.  The rotation check shows a card with TOP at one edge and asks whether the playfield is turned correctly, then sets Rotation and Mounting for you.
- **Manager** - Setup asks before it changes a screen Visual Pinball already has set.

#### Devices
- **Manager, Core** - Installs find each other on your network and show their version, what they can do and what their log says.  A device can be updated, restarted, powered off, or told to close the table it is playing.  A cabinet can play a library kept on another device.  Mobile devices running VPX Mobile can be added and sent tables.
- **Manager** - Settings > VPinFE > This Device shows the version running and the latest, with a Channel of Stable for everyday use or Beta to be offered beta builds as well.
- **Manager** - Create Support Package, on About and in the Logs menu, makes a zip to attach when you ask for help, with every line open to review before it is shared.  It is made on this device and sent nowhere.

#### The frontend
- **Frontend** - Screens are placed by dragging each one onto the part of your cabinet it belongs to, including a topper.
- **Frontend** - Any key or controller button can be bound to an action, with chords and holds, and a key can take a picture of the screens during play.  VPinFE reads game pads itself, so every button can be mapped, and a Manager open on another device can listen for the device's own controller while you bind one.
- **Frontend** - The wheel pages by the groups in whatever it is sorted by.  The Main Menu rates the game on the wheel, chooses who is up and records media, and the Menu shows where the Manager is as an address and a QR code to scan from a mobile device.
- **Frontend** - While the wheel travels on a long hold it shows the letter, year or rating it is passing and its place in the list, and a theme can restyle it or turn it off.  Everything core draws turns with a rotated playfield: menus, the quit question, the hold ring and the loading screen.
- **Frontend** - Tables in the Frontend lists each game once or every table of every game, so a second version of a machine with its own media is on the wheel.  One per Game is the default.
- **Frontend** - Playfield Media offers Standard, Full Single Screen and Desktop, with Playfield Desktop and Playfield FSS Video as kinds of their own.
- **Frontend** - Videos, sound and animations stop while a table runs and pick up again when it closes.
- **Frontend** - VPinFE can ask before it quits or powers off the device.  It is off by default.
- **Core** - Choose what VPinFE does at start and when the frontend quits, including running in the background.
- **Frontend** - On a Mac the frontend uses the WebKit that comes with macOS, so full screen is clean when a table starts and closes, and the Mac app is signed and notarized and updates itself from the Devices page. `[browser] engine = chromium` goes back to Chrome.

#### For everyone
- **Core** - VPinFE is localization ready.  Every word it puts on screen comes from a translation catalog, so adding a language is a JSON file rather than a patch.  English is the only language that ships.
- **Core** - Extensions add a feature without changing VPinFE, with a page of their own under Extensions in Settings.  The Library Importer and VPinPlay are extensions, and VPinPlay is added from the Extension List.
- **Core** - An HTTP API at `/api/v1` with a written contract, and a live event stream at `/api/v1/events`. Documented in `docs/`.

### Changes you may notice
These are deliberate. `docs/compatibility-3.0.md` has the full list with the reasoning.

- **Frontend** - A folder with several `.vpx` files may launch a different one than before.  VPinFE now picks the file the game's metadata describes.
- **Core** - Launches from the Remote page and the API count as plays now.
- **Core** - Settings live in `vpinfe.json`, read once from `vpinfe.ini` on the first start.  A setting's older spelling keeps working, and the comments you wrote in the ini are not carried over.
- **Core** - Media resolves through a precedence chain: `(Wheel) <game file>.png` over `(Wheel) <folder>.png` over `wheel.png`, and a `.jpg` counts where the old code only looked for one exact `.png`. Media you placed manually that was silently ignored now appears.
- **Core** - Your own media is protected by hash rather than by claiming it: a file already on disk is compared against the MD5 VPinMediaDB publishes, and anything that does not match is left alone.
- **Core** - Themes, table media and logos are served from the same port as the Manager, and the separate theme server on port 8000 is gone.  Another device now needs the `games:read` scope to read media and tables.
- **Core** - The command line takes `--game` to name a folder. `--table` still works.
- **Core** - A collection whose filter picked a single digit or symbol as its letter matches nothing now, because digits and symbols share the `#` group.  Open it and save its filter again against `#`.
- **Core** - A library that kept `fss.png` as its playfield now lists the standard playfield as missing, because every device downloads the standard playfield into its own slot.  What plays is unchanged.
- **Core** - The log is much quieter at INFO.
- **Frontend** - Page-up moves the wheel backward now, and page-down forward.  If you prefer the old feel, swap the two bindings.
- **Manager** - On a beta release, the last page of Setup and of What's New offers Tell Me About New Beta Releases.

### Fixes
- **Frontend** - Tables no longer start paused on Windows, and VPinFE's screens stay up while a table runs so they are ready for your buttons when it closes.
- **Frontend** - Holding a direction no longer freezes the wheel.
- **Frontend** - Chrome no longer leaves a profile directory behind for every window on every launch.
- **Core** - A `.info` is written through a temporary file and renamed into place, so an interrupted write cannot leave a truncated one behind.  One unreadable `.info` no longer stops the whole library from loading.
- **Core** - A collection from an earlier version that filters on type keeps its type.
- **Core** - A fresh or headless install no longer ends on a dead end.

### For theme and API authors
`docs/` has the details; these are the changes a theme author has to act on.
- **Themes** - The selection surface keeps the names earlier versions published: `get_tables`, `launch_table`, `TableIndexUpdate`, `vpin.tableData` and the rest.  A row on the wheel is a table.
- **Themes** - Nothing changes unless you opt in.  The payload is served in the shape your `manifest.json` declares as `contract`, and `min_vpinfe` says the oldest VPinFE a theme runs on.  A theme that needs a newer VPinFE is refused before anything downloads.
- **Themes** - Core owns the wheel's list and cursor, and the menus run on the same one. `vpin.enableCorePaging(false)` still hands paging back to you.  The paging actions are `page_previous` and `page_next`, and a contract 1 theme still receives `joypageup` and `joypagedown`.
- **Themes** - Core's files are served at `/core/`, and `/web/` still serves the same files. `vpin.themeAssetsPort` reports the HTTP port, not 8000. `vpin.endpoints.player` is now `vpin.endpoints.device`, and the window url carries `devicePort` rather than `playerPort`.
- **Themes** - Themes can declare a loading video, picture and sound, and can ask for full DMD images and videos.  The wheel's `core_scrub_marker` is split into `core_scrub_letter` and `core_scrub_place`, `data-vpinfe-scrub-anchor` is now `data-vpin-scrub="anchor"`, and `#overlay-root` sits beside the upright element.
- **Themes** - New: `DesktopImagePath`, `DesktopVideoPath` and `FSSVideoPath`, and the contract 2 payload carries `expanded` when Tables in the Frontend is Every Table.  A contract 1 theme keeps one row per game.
- **Core** - New: `dependencies.pinmame` gains `where` and `folder`, and `GET /locations/pinmame-folder` reports the shared PinMAME folder.
- **Core** - Breaking: `/api/v1/players` is `/api/v1/devices`, with scopes `devices:read` and `devices:write`. The endpoints that predate `/api/v1` are removed, not aliased.  The WS bridge method `update_frontend_dof_for_table` is now `notify_table_selected`.
- **Core** - Breaking: the `.info` is reshaped: `VPXFile` becomes `game_files` with one entry per `.vpx`, `Medias` becomes `assets`, and the `VPinFE` section becomes `vpinfe` with snake_case keys.  Ratings are 0 to 10 in Contract 2 and the HTTP API; Contract 1 stays on whole stars.
- **Extensions** - Extensions can add actions to a page's + and to a game's or table's menu, list the dependencies they need, update from their own repository, and keep media of a kind VPinFE has no slot for.

### Notes
VPinFE supports Visual Pinball 10.8 and 10.9.  10.9 is still in beta.  On a Mac, the app is signed and notarized and opens without extra steps.  On Windows, the system may ask to let VPinFE through the firewall the first time, so other devices can find it.

An earlier 2.x install on Windows or Linux is offered 3.0 from the app's update page once 3.0 is released.  Read Before you upgrade first.


## Earlier betas

The betas that came before 3.0, newest first.  Their changes are part of the 3.0 notes above.

### New in beta.6

#### Highlights
- **Manager** - Visual Pinball 10.9 table profiles: Table Settings shows a table's Profile and File, and Create Profile File and Delete Profile File manage the table's own.
- **Manager** - Keep, download or delete a game's pictures, and have old ones cleared out for you.
- **Manager** - Tables that name DMD, music or PUP folders in their script get them: VPinFE reads the script, carries it on import, and adds the folders.  (#134)
- **Frontend** - On a Mac, full screen is clean when a table starts and closes: the frontend now uses the WebKit that comes with macOS.  (#138)
- **Core** - Choose what VPinFE does at start and when the frontend quits, including running in the background.  (#139)

#### New
- **Core** - VPinFE reads game pads itself, so every button after the standard 17 (Share, Capture and the rest) can be mapped, and the Manager hears pads with no frontend window open.  (#138)
- **Core** - On a Mac, `[browser] engine = chromium` goes back to Chrome.
- **Manager** - A game's panel has a Pictures section, and Library > Pictures lists every game's pictures.
- **Manager** - Settings > Library > Automatic can delete pictures after a month to a year, and keep the last few per game.  Both are off.
- **Manager** - The Overview says "N pictures from this play" and opens that game's Pictures.
- **Manager** - Add a DMD folder to a table from its panel.
- **Manager** - A table bundle's PinMAME data files are placed where PinMAME reads them, and replacing one keeps a copy in Backups.
- **Manager** - An import's report lists the DMD and music folders it could not settle under Needs Review.

#### Improved
- **Manager** - A PUP pack or music added as a folder keeps its folder, so it plays.
- **Manager** - New score view pictures and videos are named (ScoreView), as Visual Pinball's own frontend names that screen.  Files named (DMD) still show.
- **Manager** - Rebuilding metadata skips a table whose .info can't be saved, carries on, and lists it at the end.  (#142)
- **Manager** - Sending to a mobile device on Visual Pinball 10.9 uses the profile the device is set to.  (#144)
- **Manager** - A mobile device's page shows its Visual Pinball version and Profile Name, and the send confirmation says when it reads a different profile.  (#144)
- **Extensions** - Library Importer 1.1.0 imports the DMD, music and PUP folders a table's script names.  (#134)
- **Core** - On Windows and Linux, starting VPinFE again opens the running copy instead of a second one.
- **Manager** - The Input page warns, live, when Take Picture is bound to a key the table also pauses on, and its Live Input line no longer moves the page.

#### Fixed
- **Core** - Mac: Take Picture works with two screens, and a picture is kept even if the table closes during the grab.
- **Manager** - New pictures appear in Library > Pictures and a game's Pictures section without a page refresh.
- **Core** - A 2.x library's release ids move onto their tables, so media downloads for them.  (#141)
- **Extensions** - VPinPlay 1.0.1 sends a table's release id again, where 1.0.0 sent it empty and cleared the stored one.  It needs beta.6.  (#143)
- **Manager** - A launcher whose Settings File is a folder is refused with a message, and Create Settings File repairs it.
- **Core** - VPinFE follows screens being docked and undocked, on every system, with no restart.
- **Core** - The playfield always opens: if its screen is gone, it opens on the main one.
- **Core** - Linux: Record Media works when VPinFE starts beside Hyprland, as on VPinOS.
- **Core** - With no Chrome installed, first run Setup says so and keeps running.  (#140)
- **Core** - The debug log no longer fills with "No value for" lines.  (#147)
- **Core** - Windows: a file on another drive is refused cleanly instead of failing the request.
- **Core** - A new install no longer answers every API request with an error.

#### For theme and API authors
- **Extensions** - A game's description carries `discovered_vps_id`, and list columns can use the key `vps_base`.
- **Extensions** - `ctx.games.script_reads_of` answers a table's ROM, names and folders from its script alone.
- **Core** - The table API's `flexdmd.declared` lists the DMD names a script gives.
- **Core** - New API for a game's pictures, `GET /pictures`, `POST /pictures/archive` and `/pictures/delete`.
- **Core** - New `GET /api/v1/devices/{id}/vpx` returns a mobile device's version and Profile Name, and the send plan reports how the device's profile compares to yours.
- **Core** - New `POST /api/v1/launchers/{id}/config/profile-file` and `.../profile-file/delete`.

### New in beta.5

#### Highlights
- **Core** - A table starts playing as soon as it opens, on Windows, Mac and Linux, with no paused start and no key press from you.  Experimental Table Focus is gone, because it is always on now.  (#103)
- **Core** - Windows: the Loading Screen and Launch Audio you choose play while a table starts, as they already do on Mac and Linux.  (#103)
- **Core** - Windows: VPinFE's screens stay up while a table runs, so they are still there, and ready for your buttons, the moment the table closes.  (#107)
- **Core** - Mac: a table that still starts paused is un-paused by VPinFE, with no key press from you.  (#103)

#### Improved
- **Core** - Mac: Visual Pinball's windows are set to full screen when you set up Visual Pinball, and a choice you already made is left alone.  (#114)
- **Core** - GNOME: when the add-on that hands the table the keyboard isn't working, the Overview says so and offers the fix.  (#103)
- **Manager** - Displays shows launchers that use other screens than VPinFE as one notice, "Visual Pinball is using other screens", with one Match VPinFE button for all of them.
- **Manager** - Reloading a launcher's page keeps you on the section you were in, and Set on the Launcher's Page opens the right section.  (#121)

#### Fixed
- **Manager** - Choosing a Loading Screen or Launch Audio saves again, instead of saying Could not save that.  (#110)
- **Manager** - A Generic launcher, for an app with no settings file, can be added again.  (#127)
- **Frontend** - A notice no longer stays on your screens after a table closes.  They say "VPinFE is quitting" or "This device is rebooting" only when that is happening.  (#113)
- **Core** - The Pinball Primer tutorial opens again for a table that came from a 2.x library.  (#109)
- **Core** - Linux x64: the DOF library loads again on systems with an older glibc, down to 2.38.  (#111)

### New in beta.4

#### Highlights
- **Core** - VPinFE for Mac is signed and notarized, so it opens without the Open Anyway steps.
- **Core** - The Mac app updates itself from the Devices page, as Windows and Linux already did, and says why when it can't.
- **Core** - Experimental Table Focus hands a starting table the keyboard, so it doesn't start paused.  Off by default.  (#103)
- **Core** - Visual Pinball 10.9 is supported: VPinFE reads the version of the launcher you set up and edits its settings in that version's own folder, so a 10.9 launcher and a 10.8 one each keep their own.
- **Frontend** - Choose what plays while a table starts: its own loading video, its loading picture, its playfield picture, the theme's, or a spinner.  (#105)
- **Extensions** - Extensions have their own page of official extensions, can add actions to a page's + and to a game's or table's menu, can list the dependencies they need, and update from their own repository.

#### New
- **Frontend** - Videos, sound and animations stop while a table runs, and pick up again when it closes.
- **Core** - Experimental Table Focus works on Windows, macOS, Linux and, through a small add-on, GNOME.  (#103, #107)
- **Extensions** - System > Extensions lists the official extensions, and asks before an unofficial one is turned on.
- **Extensions** - An extension can add an action to the + of a page and to a game's or table's menu, and show Links and Help in its panel.
- **Extensions** - An extension can keep media of a kind VPinFE has no slot for.
- **Extensions** - An extension is updated from its own repository, including one you added by hand.
- **Extensions** - An extension can list the dependencies it needs.  VPinFE shows them before you turn it on and fetches them with Get Its Dependencies, then starts it without a restart.
- **Manager** - Set a Visual Pinball table's buttons with a controller as well as a keyboard: press the button on the controller and it is saved as you press.
- **Manager** - Import a Library appears in the + of Games and Tables.

#### Improved
- **Manager** - Replace is offered beside Add on a table's panel when the file is the game's shared one.
- **Manager** - The Overview says when Visual Pinball logging is off, and Turn On Logging fixes it.
- **Manager** - Rows alternate in the folder chooser.
- **Manager** - Import a Library asks for a folder only where the source uses one, and calls it Importing From.
- **Manager** - Importing from PinUp Popper reads Popper's own media folders and keeps media VPinFE has no slot for.  (#104)
- **Core** - Tables start full screen on a Mac, so the Dock and menu bar stay hidden.
- **Core** - Signed Mac downloads are named like the unsigned ones.
- **Extensions** - Only the Library Importer comes with VPinFE; VPinPlay is added from the Extension List.

#### Fixed
- **Core** - Windows: a table that starts paused is brought to the front and starts playing, with no key press sent, and the screen grab is chosen once at startup.
- **Core** - Windows: Get FFmpeg unpacks the pinned build.
- **Core** - Windows: Visual Pinball makes a launcher's settings file in under a second, and its version box no longer shows.
- **Frontend** - Take Picture and Back keep working from the Remote and the API while a table is running.  (#102)
- **Core** - Windows: VPinFE picks the PinMAME library that matches its own 32 or 64 bit, stops retrying one that won't load, and no command window opens.
- **Core** - VPinFE starts when another run still holds its log.
- **Core** - A Windows launcher's Visual Pinball version is read without PowerShell.
- **Core** - Chromium no longer asks macOS for notification permission.

#### Removed
- **Extensions** - VPinPlay no longer comes with VPinFE.  If you had it on a beta, add it again from the Extension List under System > Extensions, and your VPinPlay settings are still there.

#### For theme and API authors
- **Core** - Themes gain a Loading Screen capability, and can name their own loading video, picture and sound in `config.json`.
- **Core** - Themes pause their own drawing loops while a game runs; the theme guide has a section.
- **Core** - `PUT /api/v1/launchers/mappings/{table_id}` answers 404 for an id that is not a table's own, where it used to store it and answer 200.

#### For extension authors
- **Extensions** - New: actions in the + of a page and in a game's or table's menu, Links in a panel, and media of a kind VPinFE has no slot for.

### New in beta.3

#### New
- **Frontend** - Full builds now play H.264 video and AAC audio, so more of your media plays without converting it.
- **Core** - Each game's `.info` now follows the latest Visual Pinball's FileLayout.md, changed once on first start.
- **Manager** - Rate tables in half stars: click the last lit star again to flip between half and whole.  Collection rules take half stars too.
- **Manager** - A game with several tables can keep each table's own details, rating, tags and plays.
- **Manager** - Choose whose play counts the wheel and sorting use: the game's, the table's or Visual Pinball's own.
- **Manager** - Presets set up your screens for Cabinet or Desktop in one step, with Undo.
- **Manager** - Displays shows your screens laid out as they sit on your desk, and you can drag each part onto the screen you want.
- **Manager** - A table's settings open in a card with Visual Pinball's own areas down the side, and show which values are defaults.
- **Manager** - Choose a Visual Pinball launcher's settings file when you add or copy it.  A launcher copied to another device takes its file along.
- **Manager** - Setup has Visual Pinball write its own settings file, so every setting has its label and choices.
- **Manager** - Visual Pinball launchers take Arguments, and show the command that starts a table.
- **Manager** - Add on Games, Tables, Media and Assets, from this device or the VPinFE device.
- **Manager** - Match to VPS… walks through several tables or files at once, and a ROM zip named exactly as its VPS ROM matches on its own.
- **Manager** - Discovery shows when a game you have has an update, and lets you skip it or ignore updates for a table.
- **Manager** - Read a game's rule sheet or readme in its card, and edit a text one in place.
- **Manager** - A `.B2SPro` backglass counts as a backglass, travels with its table and shows in Assets.
- **Manager** - Full DMD pictures and videos are kept and listed, and come in with the PinballX and Popper imports.
- **Manager** - Choose Visual Pinball's names for new flyers and instruction cards in Settings > Library > Media.
- **Manager** - Dropping a `.info` on a game asks how to merge it, and keeps a backup.
- **Frontend** - Holding the wheel is smoother: the other screens catch up when you let go.

#### Improved
- **Manager** - Menus group their actions, with Delete from Disk last in red.
- **Manager** - The Collections menu on Games and Tables puts a check beside each collection that holds your selection.  Press a check to take it out again, with Undo.
- **Manager** - A file's Source is a row in its Details on Assets and Media, so you can see whether you added it or it came from somewhere else.
- **Manager** - Themes and extensions are Trusted instead of Accepted, and Trust All covers several themes at once.
- **Manager** - Assets and Media keep their place when you pick a file.
- **Manager** - File dialogs open on the game's own folder.
- **Manager** - A device that is asleep or closed shows grey, not red.
- **Manager** - Setup isn't finished is an amber notice on every page.
- **Manager** - The System badge counts a problem once.
- **Manager** - Importing works beside your library, and an import with no room is refused before it starts.
- **Manager** - Hash and Checksum values have a Copy button.
- **Manager** - A rating given in the grid shows at once in the open panel, and Rate games has an Apply button.
- **Manager** - Dialogs line up: one margin, a rule under the title and above the buttons, and the same sizes everywhere.  Match to VPS… shows what the game is matched to above the search.
- **Manager** - Smaller touches: Show Updates replaces Show Update Count, help text is shorter, panels share one content width, and the Visual Pinball Input page says keys only.

#### Fixed
- **Frontend** - Rapid wheel taps no longer leave the cards waiting on pictures.
- **Frontend** - A held page button repeats at a pace you can read.
- **Frontend** - On a Mac, starting the frontend no longer stops on a keychain dialog.
- **Manager** - A web page in a game's folder can no longer run as the Manager.
- **Manager** - Upgrading replaces the retired VPinFE Theme List address.
- **Manager** - A rule sheet that is a picture is shown, not linked.
- **Manager** - Files named Full DMD no longer land in the DMD slot.

#### Removed
- **Manager** - Move to Game for a Table INI.
- **Manager** - Add a Setting and Commonly Set per Table.  All Settings holds every setting the table can have.

#### For theme and API authors
- **Core** - Ratings are 0 to 10 in Contract 2 and the HTTP API.  Contract 1 stays on whole stars, 0 to 5.
- **Core** - A game's `.info` is schema 3, and a table can have its own.  The API's `user` fields follow the Plays setting.
- **Core** - Extensions gain `table.picture_taken` and `input.action`, which needs the See Actions permission.
- **Core** - Themes gain `fullDMDImagePath` and `fullDMDVideoPath`.
- **Core** - Themes can set `vpin.mediaSettleMs` and `vpin.pageRepeatMs`, and a long hold ends with one `TableIndexUpdate` with reason `settle`.
- **Core** - New: `POST /api/v1/launchers/{id}/settings-file/received`, `PUT /uploads/{id}/file`, and `set_aside` on `GET /discovery/updates`.

### New in beta.2

#### New
- **Manager** - The Remote, the page you open on a mobile device to drive VPinFE, is redone with three tabs: Wheel to browse and launch, Games to browse the library, Now to control the running table.  It can be installed as an app.
- **Manager** - Table Controls: from the Remote, press the running table's own buttons (Start, flippers, Launch Ball, coin door, service keys, Pause).
- **Manager** - Drop files, an archive or a folder onto the library.  VPinFE works out where each file goes, asks you when more than one could fit, and writes nothing until you confirm.
- **Manager** - Convert pictures, sounds and videos a device cannot play, as you drop them or all at once from the Media view.  Originals are backed up first.
- **Manager** - Support Package: one button gathers system details, screen details and logs, with private details removed, to attach to a bug report.
- **Manager** - The asset picker has an Online tab to find media for a game on VPS and VPinMediaDB.
- **Manager** - The browser's Back and Forward buttons now move between Manager pages, dialogs and setup steps.
- **Manager** - The frontend Menu shows the Manager's address and a QR code, to open it from a mobile device.
- **Manager** - A game's Assets lists a section for each kind of file the library collects, with Add in its heading and a row for each file, so a game can hold several of any kind.  ROM files and PUP packs are a row each, with Add, Replace and Remove, and a pack's folder can be removed.  A file's card says whether it belongs to the game or to a table, shows the VPS release it is matched to, and can be matched from there.
- **Manager** - The rotation check shows a test card and asks "Is the Playfield Rotated Correctly?" Looks Right then reopens the open windows, so the turn takes effect at once.
- **Manager** - Create Settings File: makes the settings file a Visual Pinball install is missing.
- **Manager** - Setup asks before it changes a screen Visual Pinball already has set.  The question comes once, after you confirm the Visual Pinball program, as one dialog, "Change Visual Pinball's screens?", with Leave as Is and Match VPinFE.  Screens it leaves unset are filled in without asking, and the Screens step itself shows only VPinFE's screens.
- **Manager** - Setup and What's New offer to tell you about new beta releases.
- **Manager** - Discovery shows maker and year on suggestions, and lists a mod under the table it modifies.
- **Manager** - The Record panel says which screens are asleep and checks again on its own, and can record a table's Full Single Screen view as a picture (ticked off until you tick it, since it launches the table a second time).
- **Frontend** - Show Numbers windows now open in the right place on Sway and Hyprland.

#### Improved
- **Manager** - A table is named by the release it is matched to.  A game's default table is chosen from a short list with Automatic first.
- **Manager** - Plainer words: VPS release, Matched and Skip, where it said tied and Leave Out.
- **Manager** - Each problem is said once on the Game tab, and a failure across many games once.
- **Manager** - Won't play counts only the devices that play your library.
- **Manager** - The authenticator is optional on update and is no longer offered on first launch.
- **Manager** - The Input page and Setup explain how mapping works.  The Controls step keeps that explanation open, cut to two sentences, and the switch for mapping a device's buttons from another device has a closed "What does this do?" under it.  It says the device redirects its buttons, pauses while a table plays, and turns itself off after 2 minutes without a press.
- **Manager** - Setup's playfield screen step lists where each size came from: Your screen reports, Already set in Visual Pinball, I measured it, or Leave Visual Pinball's own size.  The one Visual Pinball already holds is picked on arrival, so Next changes nothing.  Each question has a picture, and the step says where to change the answers later.
- **Manager** - The playfield screen's slope is called Screen Angle in Setup and on Visual Pinball's Displays page, with Inclination in Visual Pinball as its tooltip.  An angle you have not measured shows Not measured, with a hint to use a level app on the screen.
- **Manager** - Setup's card is wider and taller on every step, so steps no longer feel cramped.
- **Frontend** - The main menu's address and QR code section is clearer: the headings read Manager, Remote Control and Join as Player, the Manager addresses show their http:// or https:// start, and the text and QR codes are larger.
- **Manager** - A media file has a panel with an Edit row, and the other files of a kind, which take over if the one above is removed, each get a panel of their own.
- **Manager** - The media card is tidier: no name row, Path cut from the start, the Edit toolbar above the picture, and Open in Media is a button like the others.  Used by is a chip, This table, This game or Library default, and a stand-in file says which set or kind it stands in for.  A thin line separates the name from Details on the media and Assets cards.
- **Manager** - The Media list shows two tiles to a row, each in its own shape within a 240 by 120 box and centered, with the types you switch off closing the gap.  Table Audio and Launch Audio fill the whole box, with a sound icon.  Download Missing Media... and Record Media... stay in a strip above the tiles.  Audio is now called Table Audio.
- **Manager** - On Discovery, the releases VPS lists that a game does not hold are headed Online, not Available, and a game you hold shows its Have chip beside its name on the Home shelves.
- **Manager** - Smaller touches: the Settings list keeps its place, and a patched table matches the release it came from.

#### Fixed
- **Manager** - Matching a ROM file to its VPS release now keeps the match.
- **Manager** - A fresh install, or one with no screen, no longer gets stuck or floods the log.
- **Manager** - Opening the Remote from its QR code no longer blocks signing in with a code.
- **Manager** - The Remote's tab bar is no longer hidden under Safari's toolbar on a mobile device.
- **Manager** - On macOS the Remote's right flipper no longer presses the left one.
- **Manager** - A Windows device's file paths now read correctly when you pick a source.
- **Manager** - The main menu no longer leaves the previous page showing.
- **Manager** - A long value no longer stretches a game's panel past its edge, and long file names in the table list are cut at the front.
- **Frontend** - Backglass and other display windows no longer flash the wrong game while the frontend starts, and the splash no longer hangs on a video the browser cannot play.

#### Removed
- **Manager** - VPX Patch Scripts support is removed, since the VPX engine no longer needs them: the script fix source, its Tables column and notice, and the `--vpxpatch` option.  Take `--vpxpatch` out of any command that passes it.  Scripts already beside their tables run as before, and Table Patches (.dif) are unaffected.

#### For theme and API authors
- **Core** - Import stops on a drop with unanswered choices (HTTP 422, `choose_one`), and its report gains `written` and `not_written`.
- **Core** - `GET` and `POST /api/v1/play/controls` list and press the running table's controls.
- **Core** - The Remote's `?screen=` takes `wheel`, `games` or `now`.
- **Core** - A game's files and folders can be renamed, moved or removed, and a folder made, over the API.  Each call is asked about first, so what it would change is known before anything is written.
