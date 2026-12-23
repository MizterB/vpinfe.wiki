# Key Concepts

A _game_ is the machine, and a _table_ is one way to play it.  Medieval Madness is a game.  A desktop version of it and a VR version of it are two tables of that one game.  VPinFE keeps the two apart everywhere, and the rest of the wiki leans on the difference.

![the Games page with a game that has two tables open, its Tables block listing both](images/key-concepts-games-and-tables.png)

## The Manager and the frontend

VPinFE has two faces.  The _frontend_ is what you play in: a wheel of your games, with the backglass and the other screens following it.  The _Manager_ is where you manage everything behind it: your library, your players, your settings.  It is a web page that VPinFE serves, so you open it in a browser on this device or any other on your network.

The Manager is the one you meet first.  Most of its pages are a grid with a panel beside it, which [Grids and Panels](Grids-and-Panels) explains.  [The Manager](The-Manager) is the tour of it and [The Frontend](The-Frontend) is the tour of the frontend.

## Game and table

A _game_ is a real pinball machine, such as Medieval Madness.  It is what the Virtual Pinball Spreadsheet lists, with a maker, a year and a type.  A _table_ is one way to play it.  Most are a Visual Pinball `.vpx` file in the game's folder.  One game can have several tables: a desktop version, a VR version, a patched variant.  Each is a table you can launch on its own.

So "is it a specific table, or a game?" has a plain answer.  If you mean the machine, it is a game.  If you mean one particular way to play it, it is a table.  A game with a single table is still a game that holds one table.

Where you see them:

- **Games** in the left menu lists one row for each game.  Its **Table Count** column says how many tables a game holds.  [Games](Games) covers it.
- **Tables** in the left menu lists one row for each table, so a game with two tables has two rows.  [Tables](Tables) covers it.
- A game's panel has a block headed "Tables (2)" that lists each table, with a mark on the one the game offers.  A game with one table has the heading "Table".

When a game has several tables, the frontend shows the game once and plays one of its tables, unless you set **Tables in the Frontend** to **Every Table**.  The one it plays is the **Default Table**.  VPinFE picks the newest table you added unless you keep one you prefer, and a table you hide stays on disk and is left out of the frontend.  [Tables](Tables) covers choosing, keeping and hiding, and [Several Tables of One Game](Several-Tables-of-One-Game) covers showing every table in the frontend and keeping tables as separate games.

### The game folder

A game lives in one folder, named the way the Visual Pinball file layout standard names it, "Name (Maker Year)".  The folder holds the game's tables and everything that belongs with them: backglass files, settings, scripts, ROMs, sounds, pictures and videos.  A game folder with a single `.vpx` and nothing else works.  VPinFE reads your folders where they are and does not move them.  [Your Game Library](Your-Game-Library) shows a full game folder, and the library folders are under **Folders** on **Settings > Library**.

### The .info file

VPinFE keeps a file named for the game, ending in `.info`, in each game folder.  It holds the game's match to the Virtual Pinball Spreadsheet, what VPinFE read from each table, your rating, tags and play history, and which media you added.  It travels with the folder, so moving the folder moves what VPinFE knows.  [Your Game Library](Your-Game-Library) covers it.

### The match

Each game can be matched to its entry on the Virtual Pinball Spreadsheet, which is what fills in the maker, year, type and themes and lets VPinFE look for media.  A game with no match shows **Unmatched** in the **VPS Match** column, and you fix it with **Match to VPS…** on [Games](Games).

## Media and assets

_Media_ is what a game looks and sounds like in the frontend: its playfield, backglass, wheel, DMD, videos, flyers and the rest.  Each of those is a _kind_, and a game needs none of them.  **Media & Assets** in the left menu lists one row for each file, on its **Media** tab.  [Media](Media) covers it, with a table of every kind, the files it accepts and where it shows, and [Filling Media](Filling-Media) covers filling it in.

_Assets_ are the supporting files a table needs to play as its author intended:

- Its backglass file, settings file, script and point of view
- A score view layout and a Nixie layout
- The folders that hold a PUP-Pack, DMD content, colorized DMD files, sounds and music

The **Assets** tab of **Media & Assets** lists them.  [Assets](Assets) covers it, with a table of each type, the files it takes and what uses it.

Every media slot has an owner, and four words say whose it is.  They are the same on [Games](Games), [Tables](Tables), [Media](Media) and [Assets](Assets).

| Word | Meaning |
|---|---|
| **This table** | The file is named for one table, so only that table uses it, and it beats the game's. |
| **This game** | The file is named for the game, so every table of the game can use it. |
| **Stand-in** | The kind has no file, and something else is showing in its place. |
| **Missing** | Nothing fills the slot. |

A file moves from one owner to the other with **Move to Game** and **Choose Tables…**, which [Media](Media) describes.

A file that is there but serves nobody is an **Orphan** (named for a table the folder does not have) or **Unused** (named correctly, but a more specific file wins).

## Launchers

A _launcher_ is the program that plays a table, together with the settings it starts with.  Most installs have one, for Visual Pinball X.  A table that names no launcher uses the default one, and you can make a second launcher for the tables that want something different.  The default is shown in the **Launchers** page, and each table's launcher is a column on [Tables](Tables).  [Launchers](Launchers) covers it.

## Collections and tags

A _collection_ is a named group of games that the frontend offers as a list to browse, such as Williams or Favorites.  There are two kinds.  A **Smart** collection fills by rules, so a new game joins on its own.  A **Hand-picked** collection holds only the games you add.  **All Games** is always there and is the whole library.  **Collections & Tags** in the left menu is where you make them.  [Collections](Collections) covers it.

A _tag_ is your own word for a game, such as "Kids" or "Needs a rebuild".  You tag a game in the **Yours** group of its panel, and the **Tags** tab of **Collections & Tags** lists every word you have used and how many games carry it.  The difference between the two: a tag is a label on a game, and a collection is a list you browse.  A smart collection can match on tags.  [Tags](Tags) covers it.

## Players

A _player_ is a person who plays on this install.  Each has a name, initials and a picture, and what they play, rate and score is kept under them.

There are three kinds: the **Owner**, who set VPinFE up, a kept player who stays until you remove them, and a **Guest**, who is forgotten when VPinFE closes.  The next game counts for whoever is **Up**, and a score goes to the player whose initials it carries.

**Players** in the left menu is where you keep the list.  [Players](Players) covers the three kinds, and [Players and High Scores](Players-and-High-Scores) explains how a play or a score finds its player.

## Devices and features

A _device_ is one piece of hardware running VPinFE, or a mobile device running VPX Mobile.  **Devices** in the left menu lists the ones on your network, and it lists this one too.  [Devices](Devices) covers it.

What a device is for is its _features_.  There are four, and they are switches under **Features** on **Settings > VPinFE > This Device**:

- **Library** is for curating the games.
- **Frontend** is for playing them on this device.
- **Device Management** is for looking after the other devices on your network.
- **Overview** is a front page.

Each feature you turn on adds its pages to the Manager, and one you turn off takes them away, so the Manager on a device shows only what that device does.  [This Device](Settings-This-Device#features) lists the pages each one adds, and [Overview](Overview) covers the front page.

A device built into a cabinet is the same install with **Cabinet** chosen in Setup.  That is an answer of its own, which the features do not set.  [Setup](Setup) asks it.

## Signing in, and extensions

Any device on your network can open the Manager, so VPinFE asks who is there.  On the VPinFE device nothing asks.  On another device you sign in with a six-digit code that VPinFE shows on the VPinFE device, and the one who signs in is the Owner.  A few changes ask for a second code, a _Confirm_: the ones that run programs on the device, remove the way back, let someone else in or turn the device off.  [Security](Security) explains what VPinFE guards and why, and [Signing In](Signing-In) and [Confirming a Change](Confirming-a-Change) show the steps.

An _extension_ adds a feature to VPinFE without being part of it.  VPinFE comes with one, Library Importer.  Others, such as VPinPlay, are installed from the Extension List, and anyone can write another.  An extension runs inside VPinFE with the same reach as VPinFE, so one that did not come with it is marked **Unofficial** and stays off until the Owner trusts it.  [Extensions](Extensions) covers what trusting means.

## The ids

A game, a table, a spreadsheet entry and an install each have an id.  Most of the time you never see one.

- The _game's id_ is a short code of ten letters and digits that VPinFE makes when it first reads the game and keeps with the game.  Collections, players' histories, backups and the address of a Manager page all point at it.  It stays the same through a rename, a new match and a table update.
- The _table's id_ is the same kind of code, one for each table of the game.  The Manager address carries it when a table is selected, and it is how one table is told from another inside the game.
- The _VPS id_ belongs to the spreadsheet, not to VPinFE.  It names the game's entry there, and it is what a match records.  It can be empty, for a game that is not matched, and two folders can share one.  That is why VPinFE does not use it to tell games apart.
- The _install id_ names this install of VPinFE and is the same every time it starts.  The Manager does not show it.  A backup restored on a new device makes a new install with an id of its own.

The ids are why a game can be found again after it moves.  [Backing Up and Moving](Backing-Up-and-Moving) and [Several Devices](Several-Devices) cover what happens when a game folder goes to another disk or another device.

## Glossary

| Term | What it means | Page |
|---|---|---|
| Game | A real pinball machine, as the Virtual Pinball Spreadsheet lists it. | [Games](Games) |
| Table | One way to play a game, most often a `.vpx` file.  A game can hold several. | [Tables](Tables) |
| Default table | The table a game offers in the frontend when it has several. | [Tables](Tables) |
| Game folder | The folder that holds a game's tables and everything with them. | [Your Game Library](Your-Game-Library) |
| .info file | The plain JSON file in a game folder that records what VPinFE knows about the game. | [Your Game Library](Your-Game-Library) |
| Match | The link from a game to its Virtual Pinball Spreadsheet entry. | [Games](Games) |
| Media | The pictures, videos and sounds of a game, in kinds such as playfield, backglass and wheel. | [Media](Media) |
| Assets | The supporting files a table needs to run: backglass file, settings, script and the rest. | [Assets](Assets) |
| Kind | One sort of media or asset, such as a wheel or a backglass. | [Media](Media) |
| Stand-in | Something else showing where a kind has no file of its own. | [Media](Media) |
| Launcher | The program that plays a table, with its settings. | [Launchers](Launchers) |
| Collection | A named list of games that the frontend offers to browse, smart or hand-picked. | [Collections](Collections) |
| Tag | Your own word for a game. | [Tags](Tags) |
| Player | A person who plays on this install, with initials and a history. | [Players](Players) |
| Owner | The player who set VPinFE up.  There is always one, and only the Owner signs in to the Manager. | [Players](Players) |
| Confirm | A second code that a change to the device itself asks for, such as what programs run or powering off. | [Confirming a Change](Confirming-a-Change) |
| Extension | A folder of code that adds a feature to VPinFE.  One that did not come with VPinFE is Unofficial until trusted. | [Extensions](Extensions) |
| Guest | A visitor, forgotten when VPinFE closes. | [Players](Players) |
| Theme | How the frontend looks and what it shows. | [Themes](Themes) |
| Frontend | The software you pick a game and play in. | [The Frontend](The-Frontend) |
| Manager | The web page where you set VPinFE up and manage the library. | [The Manager](The-Manager) |
| Device | One piece of hardware running VPinFE, or a mobile device running VPX Mobile. | [Devices](Devices) |
| Feature | One of the four things a device can be for: library, frontend, device management and overview. | [This Device](Settings-This-Device) |
| Game id | The code VPinFE gives a game, kept in its `.info` file. | [Your Game Library](Your-Game-Library) |
| Table id | The code VPinFE gives each table of a game. | [Tables](Tables) |
| VPS id | The spreadsheet's own id for a game's entry. | [Games](Games) |
| Install id | The code that names this install of VPinFE. | [Devices](Devices) |

## Less common cases

- A table can also point at a file kept outside the game folder, or be only an id that a program knows it by, with no file at all.
- If you copy a game folder, the copy carries the same id.  VPinFE uses the copy in the library folder higher in the list and lists the other as a duplicate under **Settings > Library > Folders**, where **Make It Its Own Game** gives that copy an id of its own.
