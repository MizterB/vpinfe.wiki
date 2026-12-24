# What's New in 3.0

If you have used VPinFE before, the biggest change in 3.0 is the Manager, VPinFE's library and settings pages.  It takes the place of the earlier Manager UI and opens in any browser on your network, with a page each for your games, tables, media, players and settings.

Behind it, your games are plain folders, matched to the Virtual Pinball Spreadsheet and given media from VPinMediaDB.  The part you play on, the frontend, still takes its look from the theme you pick, and extensions can add features.  VPinFE also drives DOF, the lights and shakers that react to a game, and a real DMD.

If you are moving an install across, [Upgrading](Upgrading) covers the move.  [Release Notes](Release-Notes) lists each release.

![the Games page in the Manager with a game selected, the menu on the left and the panel on the right](images/whats-new-manager.png)

## The Manager

- One place for everything.  The library, media, devices and settings are all in a web page VPinFE serves, which any browser on your network can open.  [The Manager](The-Manager)
- Addresses that mean something.  Bookmark a game, or send its address to someone, and it opens on the same game with the same part of its panel showing.  [The Manager](The-Manager)
- Grids.  Sort, filter and search, with a picture beside each name, and save the arrangement of columns as a view of your own.  Each grid opens on the view that answers its first question.  [The Manager](The-Manager)
- Your own appearance.  The Manager comes in System, Synthwave, Dark or Light, and dates, times and lengths are written the way you choose.  [Manager Settings](Settings-Manager)
- A panel for the selection.  Select a row and its panel answers for it.  Select several and you change them together, with one **Undo** for the lot.  [Changing Many Tables](Changing-Many-Tables)
- Drop files in.  Drop a file, a zip or a folder on the Manager to make a game, or on a game to add to it, and read the plan before anything is written.  [Adding Tables](Adding-Tables)
- Signing in.  Another device signs in with a six-digit code that appears on the VPinFE device and says who is asking, how long the code works and how long the sign-in lasts.  [Signing In](Signing-In)
- **Overview.**  The page the Manager opens on shows the game last played or playing now, the games before it, what needs you in the order of what leaving it costs, the library's size and the latest jobs.  [Overview](Overview)
  - A problem with a folder, a file or a table is a row under **Needs You**, with its fix beside it where there is one.
- **Jobs.**  A long piece of work keeps going when you leave the page, and you read how it went later: what it ran on, how long it took and what needs you.  [Jobs](Jobs)

## Games and tables

- A folder for each game.  One game holds one or more tables, such as a desktop table, a VR table and a patched variant, and each launches on its own.  [Your Game Library](Your-Game-Library)
- Two ways to look.  **Games** shows one row per game and **Tables** one row per `.vpx` file.  [Games](Games), [Tables](Tables)
- Which table plays.  Pick the table a game plays, lock the choice, or hide a table so the frontend stops offering it.  [Tables](Tables)
- Matching.  Pick a game's match to the Virtual Pinball Spreadsheet from a list, see how it was made, and go back to the earlier one.  [Games](Games)
- Details.  A game takes its details from the spreadsheet, you can type your own over any of them, and one click returns a field to the spreadsheet's.  [Games](Games)
- Releases.  Say which release of a game a table is, and see which tables have a newer version on the spreadsheet.  [Tables](Tables)
- What a script uses.  The Tables page shows which scripts use nFozzy, Fleep, SSF, LUT, Scorbit, FastFlips or FlexDMD.  [Tables](Tables)
- Visual Pinball 10.9 profiles.  Choose a profile, make a table's own profile file, or delete it, and a mobile device reads the one it is set to.  [Tables](Tables)
- Layered launcher settings.  A launcher's settings can apply to all tables, one game or one table, and the Manager shows which layer each value comes from.  [Tables](Tables)
- Patches.  Drop a `.dif` patch on a game and VPinFE applies it to the table in that folder and writes the result as a new table beside it.  [Release Notes](Release-Notes)
- ROM check.  The Manager shows whether the ROM a table names is installed before you launch it, and tables with no ROM folder of their own can read one shared PinMAME Folder.  [Tables](Tables), [Library Settings](Settings-Library)
- Ratings and plays.  Rate a game or a table, give each its own tags, mark favorites, keep a game out of community services, and reset a play record.  [Games](Games)
- **Discovery.**  A page lists every game the Virtual Pinball Spreadsheet knows against your library, shows what you have and what is missing for each kind of file, and adds a game from its entry.  [Discovery](Discovery)
  - Its **Releases** tab lists each table, backglass and other file the spreadsheet knows by who made it, and a search finds an author, a maker, a theme or a game.
  - It is in the left menu after **Tags**.
- Importing.  Import a library from PinballX, PinballY or PinUP Popper, or from a plain folder of tables, after reading what the import will do.  A finished import shows its games in the list without a reload, and its report opens with a strip of figures and a section for each kind of thing to review.  [Importing a Library](Importing-a-Library)
- **Checks.**  Choose which gaps the library is held to, such as a game with no playfield, a missing ROM or a table with a newer release.  What a check finds is a row under **Needs You** on Overview, and the line above the Games and Tables grids opens Overview.  [Library Settings](Settings-Library)
- **Automatic.**  Choose how often the library is read from disk and whether new games are matched, filled with media and kept up to date without asking.  [Library Settings](Settings-Library)

## Media and assets

- 22 kinds of media.  Instruction cards, toppers and topper videos, loading videos, launch audio, rule sheets and logos are among them.  [Media](Media)
- Whose file it is.  Each file is this table's, all the game's tables', or missing, and a column says when it was added and who put it there.  [Media](Media)
- Move a file between a game and its tables.  **Move to a Table…** gives a file the whole game shares to the tables you choose, **Move to Game** makes a table's file the game's, **Change Kind…** files it under another kind, and **Undo** puts it back.  [Media](Media)
- Views of the gaps.  The files that are here, the ones that are missing, the ones no longer used and the ones nothing loads each have a view of their own.  [Media](Media)
- Laid out like the machine.  A game's media shows as tiles from the topper at the top down through the backglass, score display, DMDs and playfield.  [Media](Media)
- Filling the gaps.  Gaps fill from the community library, from a game's backglass file, from a file of your own, or by recording the table running.  [Filling Media](Filling-Media)
- Wheels and logos.  Choose a wheel set, the images the frontend's list of games is made of, or show logos in their place, and keep a folder of manufacturer logos.  [Library Settings](Settings-Library)
- Supporting files.  The backglass, settings, script, point of view, score view layout and the DMD folder a table needs are listed, with what is missing or left over.  [Assets](Assets)
- Editing in the Manager.  A table's INI, script, point of view or score view layout can be edited there, with a copy kept in Backups each time you save.  [Assets](Assets)
- Pictures.  The pictures taken during play have a page of their own where you can open, download, keep or delete them, and clear out old ones automatically.  [Pictures](Pictures)
- A file is kept before another replaces it.  A new file for a slot, from a drop, an import or a download, leaves the old one in Backups.  [Media](Media)

## Collections and tags

- Smart and hand-picked.  A smart collection fills itself from rules on letter, theme, type, manufacturer, year, rating, tags, favorite and played.  A hand-picked one holds what you add.  [Collections](Collections)
- Manual changes on top of a rule.  Adjust a smart collection yourself and restore a game you removed.  [Collections](Collections)
- Ready-made rules.  Start from recently played, favorites, never played or top rated.  [Collections](Collections)
- Order and size.  Order by title, year, rating, date added, last played, play count or play time, cap the number of games, or drag a hand-picked collection into your own order.  [Collections](Collections)
- The collection the frontend opens on is one you choose.  [Collections](Collections)
- Collections that hold.  A game stays in its collections when you rename its folder or update its table.  [Key Concepts](Key-Concepts)
- From the wheel.  Save the narrowing you did on the wheel as a smart collection, from the frontend.  [The Frontend](The-Frontend)
- **Tags.**  Tag games and tables with your own words, rename a tag everywhere, merge two spellings of one word, and give a tag a color and a description.  Unused tags are easy to find and clear.  [Tags](Tags)

## Players

- A list of the people who play, each with a name, initials and a picture.  [Players](Players)
- Who is up.  The next game counts for them: its plays, its time and its last-played date.  [Players and High Scores](Players-and-High-Scores)
- High scores find their player by the initials entered at the machine, whoever was up.  [Players and High Scores](Players-and-High-Scores)
- Guests.  A visitor joins for a session, with a card or just their initials.  [Players](Players)

## The frontend

- Moving through the wheel by page, by the next letter or year under the order it is sorted by, or by a fixed number.  [The Frontend](The-Frontend)
- Narrowing the wheel by letter, theme, type, manufacturer, year and rating, and sorting it from the collection menu.  [The Frontend](The-Frontend)
- A confirmation before quitting, if you want one, before VPinFE quits or powers off the device.  [Shutdown and Reboot](Shutdown-and-Reboot)
- The Main Menu rates the game on the wheel, chooses who is up and records media.  [The Frontend](The-Frontend)
- Screens by dragging.  Drag a screen onto the part it belongs to to place the playfield, backglass, score view and topper.  [Screens](Screens)
- **Controls.**  Bind any key or controller button to an action, make chords and holds, and bind a key to take a picture of the screens during play.  [Controls](Controls)
- The Remote.  A mobile device follows the wheel, finds a game and starts it, rates it, ends it and lets a visitor join.  [The Remote](The-Remote)
- A library that is not connected yet is waited for, and the wheel fills when it is.  [The Frontend](The-Frontend)

## Several devices

- More than one install, finding each other on the network.  [Several Devices](Several-Devices)
- What each device is for: holding the library, playing, managing the others, or showing Overview.  [Several Devices](Several-Devices)
- **Devices.**  Every device side by side: its version, what it can do, and what its log says.  [Devices](Devices)
- From another device, update another, close the table it is playing, restart it or power it off.  [Devices](Devices)
- VPX Mobile.  Several mobile devices at once, each sent tables.  [Playing on a Mobile Device](Playing-on-a-Mobile-Device)
- A library on another device that a playing device uses.  [Network](Settings-Network)
- DOF and a real DMD, with a DOF event named for a game and a test for it in the Manager.  [DOF and Real DMD](DOF-and-Real-DMD)

## Settings and backups

- Saved as you go.  A change is saved as you make it, with a tag on the ones that wait for a restart or a reopen.  [Settings](Settings)
- Every setting and its default, one table for each page of Settings.  [Settings Reference](Settings-Reference)
- The browser the frontend runs in, with a check that it plays your videos and a place for its flags.  [Browser](Settings-Browser)
- One port for the Manager, the Remote, the API, themes and table media, and **Reachable From** to keep all of it to the VPinFE device itself.  [Network](Settings-Network)
- Copies before changes.  VPinFE keeps a copy before it changes or replaces something it cannot easily undo, and **Backups** lists, restores or clears them.  A red mark in the left menu says when the folder they go to cannot be written.  [Backups](Backups)
- Your own backups, made whenever you like and carried to another device.  [Backing Up and Moving](Backing-Up-and-Moving)

## Extensions and themes

- **Extensions** add a feature without changing VPinFE, with a page of their own under **System > Extensions**.  [Extensions](Extensions)
- One comes with it, the Library Importer.  VPinPlay for community ratings and top lists, and others, are installed from the Extension List.  [Extensions](Extensions)
- Community lists in the Manager, and a collection that follows the service's ranking.  [Community](Community)
- **Themes.**  Install one, make it the one playing, take its updates and set its options, all from **Themes**.  [Themes](Themes)
- Your own sources for themes, in an order you choose, so you decide which one wins.  [Themes](Themes)
- **Launchers** run beside each other, each with its own program and settings, and you choose one for a table.  A generic launcher can list the file types it plays, such as `.fpt`.  A launcher's Visual Pinball settings list only what the build that saved the file has.  [Launchers](Launchers)

## For developers

- An HTTP API with a written contract, one error format and a permission scope on every endpoint, and a live event stream you can filter to the events you want.  [For Integrators](For-Integrators)
- A game's id that your own records can key on, which a rename, a new match or a table update leaves as it is.  [For Integrators](For-Integrators)

## Where to go next

[Upgrading](Upgrading) says what to do before you start 3.0, what VPinFE does on its own the first time, what you may notice, and how to go back.  [Release Notes](Release-Notes) lists the changes in each release.
