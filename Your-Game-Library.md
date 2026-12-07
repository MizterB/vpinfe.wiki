# Your Game Library

Your library is the games you can play, and it is plain folders on your disk, one for each game.  A _game_ is one title, such as Medieval Madness.  Its folder holds the tables made for it, which are the Visual Pinball files you play, and what goes with them: its ROM (the machine's original software), sounds, pictures and the `.info` file VPinFE keeps about it.

VPinFE uses your folders where they are and does not copy or move your games.  You choose the folders on **Settings > Library > Folders**, or on the first run in [Setup](Setup).  [Key Concepts](Key-Concepts) says what each word means.

## The library folder

The library folder holds one folder per game:

```
games/
├── 24 (Stern 2009)/
├── AC-DC LUCI Premium VR (Stern 2013)/
├── American Graffiti (Original 2024)/
├── Medieval Madness (Williams 1997)/
└── ...
```

Name each game folder Name (Maker Year), as the [Visual Pinball file layout standard](https://github.com/vpinball/vpinball/blob/master/docs/FileLayout.md) asks.  VPinFE matches a game to its entry in the Virtual Pinball Spreadsheet by that name.

You can have more than one library folder.  **Settings > Library > Folders** lists them under **Library Folders**, one row each, with how many games it holds.

- **Add a Folder** takes a folder of games, or a single game folder.  The dialog asks what the folder contains: **A folder for each game**, or **One game**.
- **Import a Library** reads the library another program kept and makes a game for each table, as [Importing a Library](Importing-a-Library) describes.
- **Put New Games Here** in a row's menu picks the folder where a game you add is created, shown by the chip **New games go here**.  With more than one folder that can take a game, **Ask Where a New Game Goes** is on at first, and adding a game asks instead.
- **Change Folder…** points a row at another path or changes what it contains.
- When two folders hold the same game, the higher one in the list is used.  Drag a row, or use **Move Up** and **Move Down** in its menu, to change the order.

Each row says what the disk says each time you open the page: **Ready**, **Read-only**, **Not connected**, **Not found** or **Not answering**.

**Remove** takes a folder out of the library.  Its games leave the library, and nothing on disk is touched.

Below the folders, **Manufacturer Logos Folder** is where you put one image per manufacturer, named for the manufacturer.  It takes effect after VPinFE restarts.

![Settings > Library > Folders with two folders and a New games go here marker](images/library-folders.png)

## Inside a game folder

Only the `.vpx` is required, and a game folder with one table and nothing else works.  A full one looks like this:

```
Medieval Madness (Williams 1997)/
├── Medieval Madness (Williams 1997).info    what VPinFE knows about the game
├── Medieval Madness Remake 1.2.vpx          a table
├── Medieval Madness Remake 1.2.directb2s    that table's backglass
├── Medieval Madness Remake 1.2.ini          that table's Visual Pinball settings
├── Medieval Madness Remake 1.2.vbs          that table's script
├── Medieval Madness Remake 1.2.pov          that table's point of view
├── Medieval Madness Remake VR 1.2.vpx       a second table, the VR version
├── Medieval Madness Remake VR 1.2.directb2s
├── readme.txt                               the author's notes
├── altsound/                                AltSound packs
├── music/                                   background music
├── pupvideos/                               a PinUP Player pack
├── serum/                                   color DMD files for the ROM
├── pinmame/
│   ├── cfg/
│   ├── ini/
│   ├── nvram/
│   └── roms/
│       └── mm_109c.zip
└── medias/
    ├── table.png                            the playfield, as a picture
    ├── table.mp4                            and as a video
    ├── bg.png                               the backglass
    ├── dmd.png
    ├── wheel.png
    ├── logo.png
    ├── flyer.png
    ├── audio.mp3
    └── (Wheel) Medieval Madness Remake VR 1.2.png   a wheel for the VR table alone
```

- _Files named for a table_ go with that table: the backglass, settings, script and point of view above each follow the `.vpx` they sit beside.  A backglass, settings file or script named for the game folder serves any table in it that has none of its own.
- _Media_ is looked for in `medias/` first and then in the game folder itself.  A file named for a table is used for that table.  It beats one named for the game, which beats the plain `wheel.png`.  [Filling Media](Filling-Media) covers filling it in.
- _ROMs, sounds and packs_ live inside the game, and `altsound/`, `pupvideos/`, `music/` and a `serum/` or `vni/` folder are recognized by their names.  A DMD folder sits beside the table and ends `.UltraDMD` or `.FlexDMD`.
- _Hidden tables._  A table you hide stays on disk and is left out of the frontend.  Hide the original when a patched variant is built from it and you only want the variant offered.

## The .info file

VPinFE writes a `.info` file in each game folder and keeps it current.  It holds the match to the spreadsheet, the details it read from each table, your ratings and play history, and which media you added.  Leave it alone.  It travels with the folder.

## Matching

Each game is matched to its [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io/) entry from the folder name.  **Auto-Match**, in the menu on the **Games** page, matches the games you select again from their folder names, and a match you picked yourself stays.  A game it could not match is listed as **Unmatched**.  Open it and use **Match to VPS…**.

![the Games page filtered to a game that is not matched, with its panel open on Match to VPS...](images/library-unmatched.png)

[Adding Tables](Adding-Tables) covers adding a new table, and [Games](Games) and [Tables](Tables) cover managing them in the Manager.

## Less common cases

- A folder that repeats a game from one above it shows a count of duplicates.  Open it to see them, and use **Make It Its Own Game** to keep a copy as a game of its own.  Its collections and plays stay with the other copy.
- A read-only folder warns that scores and table settings may not be kept.  A folder on a share that has dropped says so, and while it cannot be reached, adding a game asks where it goes.
