# Key Concepts

This page is the short list of words VPinFE uses, read before you set it up.  Each one gets a paragraph in plain words, the label you will see for it on screen and the page that covers it in full.  A table of every term is at the end.

If you only want one answer: _a game is the machine, and a table is one way to play it._  Medieval Madness is a game.  A desktop build of it and a VR build of it are two tables of that one game.

<!-- SCREENSHOT key-concepts-games-and-tables.png | the Games page with a game that has two tables open, its Tables block listing both -->

## The Console and the frontend

VPinFE has two faces.  The _frontend_ is what you play in: a wheel of your games, with the backglass and the other screens following it.  The _Console_ is where you look after everything behind it: your library, your players, your settings.  It is a web page that VPinFE serves, so you open it in a browser on this computer or any other on your network.

The Console is the one you meet first, and the places in its rail are named in the rest of this page.  [The-Console](The-Console) is the tour of it and [The-Frontend](The-Frontend) is the tour of the frontend.

## Game and table

A _game_ is a real pinball machine, such as Medieval Madness.  It is what the Virtual Pinball Spreadsheet lists, with a maker, a year and a type.  A _table_ is one way to play it.  Most are a Visual Pinball `.vpx` file in the game's folder.  A table can also point at a file kept outside the folder, or be only an id that a program knows it by, with no file at all.  One game can have several tables: a desktop build, a VR build, a patched variant.  Each is a table you can launch on its own.

So "is it a specific table, or a game?" has a plain answer.  If you mean the machine, it is a game.  If you mean one particular way to play it, it is a table.  A game with a single table is still a game that holds one table.

Where you see them:

- **Games** in the rail lists one row for each game.  Its **Table Count** column says how many tables a game holds.  [Games](Games) covers it.
- **Tables** in the rail lists one row for each table, so a game with two tables has two rows.  [Tables](Tables) covers it.
- A game's panel has a block headed "Tables (2)" that lists each table, with a mark on the one the game offers.  A game with one table has the heading "Table".

When a game has several tables, the frontend shows the game once and plays one of its tables.  The one it plays is the **Default Table**.  VPinFE picks the newest table you added and calls that **Automatic**, and you can keep a table you prefer, which reads **Locked**.  A table you hide, with **Hidden**, stays on disk and is left out of the frontend.

### The game folder

A game lives in one folder, named the way the Visual Pinball file layout standard names it, "Name (Maker Year)".  The folder holds the game's tables and everything that belongs with them: backglass files, settings, scripts, ROMs, sounds, pictures and videos.  A game folder with a single `.vpx` and nothing else works.  VPinFE reads your folders where they are and does not move them.  [Your-Game-Library](Your-Game-Library) shows a full game folder, and the library folders are under **Folders** on **Settings > Library**.

### The .info file

VPinFE keeps a file named for the game, ending in `.info`, in each game folder.  It is plain JSON.  It holds the game's match to the Virtual Pinball Spreadsheet, what VPinFE read from each table, your rating, tags and play history, and which media you added.  It travels with the folder, so moving the folder moves what VPinFE knows.  [Your-Game-Library](Your-Game-Library) covers it.

### The match

Each game can be matched to its entry on the Virtual Pinball Spreadsheet, which is what fills in the maker, year, type and themes and lets VPinFE look for media.  A game with no match shows **Unmatched** in the **VPS Match** column, and you fix it with **Match to VPS...** on [Games](Games).

## Media and assets

_Media_ is what a game looks and sounds like in the frontend: its playfield, backglass, wheel, DMD, videos, flyers and the rest.  Each of those is a _kind_, and a game needs none of them.  **Media** in the rail lists one row for each file.  [Media](Media) covers it, and [Filling-Media](Filling-Media) covers getting it.

_Assets_ are the supporting files a table needs to play as its author intended: its backglass file, settings file, script and point of view, a score view layout, and the folders that hold a PUP-Pack, colorized DMD files, sounds and music.  **Assets** in the rail lists them.  [Assets](Assets) covers it.

Media and assets are told apart by what they are for.  Media is what you see and hear in the frontend.  Assets are what makes the table itself run.

Every media slot has an owner, and four words say whose it is.  They are the same on [Games](Games), [Tables](Tables), [Media](Media) and [Assets](Assets).

| Word | Meaning |
|---|---|
| **This table** | The file is named for one table, so only that table uses it, and it beats the game's. |
| **All tables** | The file is named for the game, so every table of the game can use it. |
| **Stand-in** | The kind has no file, and something else is showing in its place. |
| **Missing** | Nothing fills the slot. |

A file that is there but serves nobody is an **Orphan** (named for a table the folder does not have) or **Unused** (named correctly, but a more specific file wins).

## Launchers

A _launcher_ is the program that plays a table, together with the settings it starts with.  Most installs have one, for Visual Pinball X.  A table that names no launcher uses the default one, and you can make a second launcher for the tables that want something different.  The default is shown in the **Launchers** page, and each table's launcher is a column on [Tables](Tables).  [Launchers](Launchers) covers it.

## Collections and tags

A _collection_ is a named group of games that the frontend offers as a list to browse, such as Williams or Favorites.  There are two kinds.  A **Smart** collection fills by rules, so a new game joins on its own.  A **Hand-picked** collection holds only the games you add.  **All Games** is always there and is the whole library.  **Collections** in the rail is where you make them.  [Collections](Collections) covers it.

A _tag_ is your own word for a game, such as "Kids" or "Needs a rebuild".  You tag a game in the **Yours** group of its panel, and **Tags** in the rail lists every word you have used and how many games carry it.  The difference between the two: a tag is a label on a game, and a collection is a list you browse.  A smart collection can match on tags.  [Tags](Tags) covers it.

## Players

A _player_ is a person who plays on this install.  Each has a name, initials and a picture, and what they play, rate and score is kept under them.  There are three kinds: the **Owner**, who set VPinFE up and cannot be removed, a kept player who stays until you remove them, and a **Guest**, who is forgotten when VPinFE closes.  The next game counts for whoever is **Up**.  A score goes to the player whose initials it carries.  **Players** in the rail is where you keep the list.  [Players](Players) covers it, and [Players-and-High-Scores](Players-and-High-Scores) explains how a play or a score finds its player.

## Devices and features

A _device_ is a computer running VPinFE, or a mobile device running VPX Mobile.  **Devices** in the rail lists the ones on your network, and it lists this one too.  [Devices](Devices) covers it.

What a device is for is its _features_.  There are four, and they are switches under **Features** on **Settings > VPinFE > This Device**:

| Feature | What it adds | At first |
|---|---|---|
| **Library** | Curating the games: **Games**, **Tables**, **Media**, **Assets**, **Collections** and **Tags**. | On |
| **Frontend** | Playing the games on this device: **Players**, **Launchers**, **Themes**, and the screens and controls in Settings. | On |
| **Device Management** | Looking after the other devices on your network: **Devices**. | On |
| **Overview** | A front page: the game last played or playing now, the games before it, what needs you, the library's size and media, and the latest jobs. | On |

An install that has chosen its own features keeps exactly those.  Each feature you turn on adds its pages to the Console, and one you turn off takes them away, so the Console on a machine shows only what that machine does.  A cabinet is the same install with the hardware attached - more screens, flipper buttons, feedback devices - and **Cabinet** chosen in Setup, an answer of its own that the features do not set.  [Setup](Setup) asks it, and [Settings-This-Device](Settings-This-Device) covers the switches, and [Overview](Overview) covers the front page.

## The two ids

VPinFE gives each game, and each table, an id of its own, and each install one too.  You rarely type one, and the Console does not label them as ids, but they are what holds things together, so it helps to know what each one is.

- The _game's id_ is a short code of ten letters and digits that VPinFE makes when it first reads the game, and writes into the game's `.info` file.  Collections, players' histories, backups and the address of a Console page all point at it.  It stays the same through a rename, a new match and a table update.  If you copy a game folder, the copy carries the same id.  VPinFE uses the folder in the higher library folder and lists the other as a duplicate under **Settings > Library > Folders**, where **Make It Its Own Game** gives that copy an id of its own.
- The _table's id_ is the same kind of code, one for each table of the game.  The Console address carries it when a table is selected, and it is how one table is told from another inside the game.
- The _VPS id_ belongs to the spreadsheet, not to VPinFE.  It names the game's entry there, and it is what a match records.  It can be empty, for a game that is not matched, and two folders can share one.  That is why VPinFE does not use it to tell games apart.

The _install id_ is the third.  It names this install of VPinFE and is the same every time it starts.  The Console does not show it.  A program asking `GET /api/v1` sees it as `install_id`, and [For-Integrators](For-Integrators) covers that.  A backup restored on a new computer makes a new install with an id of its own.

The ids are why a game can be found again after it moves.  [Backing-Up-and-Moving](Backing-Up-and-Moving) and [Several-Machines](Several-Machines) cover what happens when a game folder goes to another disk or another machine.

## Glossary

| Term | What it means | Page |
|---|---|---|
| Game | A real pinball machine, as the Virtual Pinball Spreadsheet lists it. | [Games](Games) |
| Table | One way to play a game, most often a `.vpx` file.  A game can hold several. | [Tables](Tables) |
| Default table | The table a game offers in the frontend when it has several. | [Tables](Tables) |
| Game folder | The folder that holds a game's tables and everything with them. | [Your-Game-Library](Your-Game-Library) |
| .info file | The plain JSON file in a game folder that records what VPinFE knows about the game. | [Your-Game-Library](Your-Game-Library) |
| Match | The link from a game to its Virtual Pinball Spreadsheet entry. | [Games](Games) |
| Media | The pictures, videos and sounds of a game, in kinds such as playfield, backglass and wheel. | [Media](Media) |
| Assets | The supporting files a table needs to run: backglass file, settings, script and the rest. | [Assets](Assets) |
| Kind | One sort of media or asset, such as a wheel or a backglass. | [Media](Media) |
| Stand-in | Something else showing where a kind has no file of its own. | [Media](Media) |
| Launcher | The program that plays a table, with its settings. | [Launchers](Launchers) |
| Collection | A named list of games that the frontend offers to browse, smart or hand-picked. | [Collections](Collections) |
| Tag | Your own word for a game. | [Tags](Tags) |
| Player | A person who plays on this install, with initials and a history. | [Players](Players) |
| Owner | The player who set VPinFE up.  There is always one. | [Players](Players) |
| Guest | A visitor, forgotten when VPinFE closes. | [Players](Players) |
| Theme | How the frontend looks and what it shows. | [Themes](Themes) |
| Frontend | The software you pick a game and play in. | [The-Frontend](The-Frontend) |
| Console | The web page where you set VPinFE up and look after the library. | [The-Console](The-Console) |
| Device | A computer running VPinFE, or a mobile device running VPX Mobile. | [Devices](Devices) |
| Feature | One of the four things a device can be for: library, frontend, device management and overview. | [Settings-This-Device](Settings-This-Device) |
| Game id | The code VPinFE gives a game, kept in its `.info` file. | [Your-Game-Library](Your-Game-Library) |
| Table id | The code VPinFE gives each table of a game. | [Tables](Tables) |
| VPS id | The spreadsheet's own id for a game's entry. | [Games](Games) |
| Install id | The code that names this install of VPinFE. | [For-Integrators](For-Integrators) |
