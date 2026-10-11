# Adding Tables

A downloaded table is usually a `.vpx` alone, or a zip with the table and its extras.  Either way it ends up in a game's folder, and the folder is the game.  If your tables are already in PinballX, PinballY or PinUP Popper, [Importing-a-Library](Importing-a-Library) brings the whole library at once.

You come here with a table you have just downloaded, or one that someone sent you, and you want it in the library.  There are four ways in: drop it on the Console, use **Add Table…** on a game, put the folder in yourself, or point VPinFE at a folder it should leave where it is.  All of them end in the same place, a game you can see in [Games](Games) and [Tables](Tables).

![a zip dragged over a game in the Games list, with that game lit as the place it will go](images/adding-drop.png)

## Drop it on the Console

Drop the file, or the folder it came in, on the Console.  Where you let go is the whole question of where it goes:

- On the empty space of a grid, it makes a new game.
- On a game's row, it adds to that game.
- On a media cell, it fills that one slot of that game, and nothing else is asked.

A table dropped on a game's row joins the game as one more table and replaces nothing.  A table with the same filename as one the game already has is refused with "This game already has a file by that name", and the other files in the drop carry on.

A zip, 7z or rar is opened for you, and a folder is read as it lies.  A rar needs a tool on the computer VPinFE runs on, and when it is missing the Console says which one and which setting points at it, before you are asked to confirm anything.  What is inside is sorted by what it is: the table, its backglass, `.ini`, script and point of view, a ROM, AltSound and color DMD files, a PinUP pack, a readme and media.  Each goes where VPinFE keeps that kind of thing for a game, so you never choose a folder for a ROM or a backglass.  [Assets](Assets) covers each kind.

A drop with no table in it cannot make a new game.  The Console says "Drop this on a game to add it to that one, or drop a table to make a new game", and nothing is kept.

### The plan

Nothing is written until you have seen the plan.  The dialog is titled by what you dropped, such as "Import from “{name}”" for one item, "Import {count} files" for several, or "Import into “{name}”" when a game is the target.  Under it is a row for each thing found:

- Its kind and name.
- "→" and where it will go in the game's folder, with "replaces" when something is already there.
- Its size.

Untick a row to leave that file out.  A line over the buttons counts what is left, "{wanted} of {count} will be imported".  **Import** starts it, and is greyed when no row is ticked.  A drop of one thing with nothing blocked has no tick boxes, since there is nothing to choose.

Files that cannot come across are listed under "Not imported ({count})", each as its kind and the reason,.  They do not stop the rest.

![the import dialog for a dropped zip, with the folder name field and a row for each file](images/adding-import-plan.png)

If you cancel, the files you dropped are thrown away and nothing changes.  If you press **Import** and nothing is ticked, the Console says "Nothing was selected, so nothing was imported".  When it finishes it says "Imported {count} item(s)", and the grid reads the library again so the new game is there.

### A new game's folder

For a new game the dialog also names the folder.  The note beside it reads "The files keep their names. Only the folder is named here."  Edit the name, or press **Match** (hint "Name the folder from the upstream record") to find the game in the Virtual Pinball Spreadsheet.  The picker asks "Which one is this?" and explains "The folder is named Name (Maker Year), as other tools expect".  Pick the entry and press **Use This**.  The folder takes that name.  [Your-Game-Library](Your-Game-Library) says why the Name (Maker Year) form is worth keeping.

If an import cannot match the new game, the table is still in: the Console says "Imported, but could not match it", and the game waits as **Unmatched**.

### Where a new game goes

With more than one library folder, the Console asks **Where should this game go?** before the plan, and you pick a folder.  Tick **Always use this one, do not ask again** to stop being asked, or change **Ask Where a New Game Goes** under **Settings > Library > Automatic**.

It does not ask when there is nothing to choose.  If the folder it would use cannot take a new game, the reason leads and the others are offered, without the tick box.  If no folder can, the Console says "There is nowhere to put a new game".  [Your-Game-Library](Your-Game-Library) covers the folders, and the fix is usually **Add a Folder** under **Settings > Library > Folders**.

## Add Table…

Use this when you have the table file but want to say which game it belongs to, or when the file is somewhere other than the computer you are using.  Select a game and press **Add Table…** in its panel, under the tables.  The dialog is titled "Add a Table to “{name}”".

![the Add a Table dialog with its three tabs](images/adding-add-table.png)

- **Upload** takes a table dropped on it, or **Choose Files** or **Choose a Folder** on the computer you are using.  Its extras can come along: the dialog says so, "Its backglass, INI, script and point of view can come along".  What you send goes through the same plan as a drop.
- The tab named for the machine VPinFE runs on browses that machine's folders.  Use it when the table is already on the cabinet, or on a share it can see.  It has two ways to take the file, and the choice is made on what each one does:
  - **Copy Into This Game** puts the file in the game's folder, so the game is complete on its own.  It moves, backs up and exports as one folder.
  - **Use It Where It Is** plays the file from where it is, on a share, another drive, or one file two games use.  It won't play while that place is away, and it doesn't travel with the game.
- **Without a File** is for a game whose program starts it from an ID rather than a file, such as a MAME ROM name or a store's game ID.  Give the ID, choose the launcher if more than one can use it, and press **Add**.  The ID is only checked when you play.  With no launcher that plays from an ID, the tab says so and offers **Add a Launcher…**, which opens [Launchers](Launchers).

The new table appears in the game's list, marked as new for a few seconds.

## Put it in the folder yourself

Copy a game folder into your library folder, named Name (Maker Year).  A folder holding only a `.vpx` is enough.  VPinFE finds it when it next reads the library.  **Reload from Disk** on [Games](Games) does that at once, and **Re-Read the Library Every** under **Settings > Library > Automatic** does it on a schedule.

A library that lives somewhere else can stay there.  **Add a Folder** under **Settings > Library > Folders** points VPinFE at it, and its games show up as the others do.

Adding by hand skips the plan, so nothing is sorted for you.  A ROM, a backglass or a script has to be in the folder where VPinFE looks for it, which [Assets](Assets) describes.  If you would rather not think about it, drop the folder on the Console instead and let the plan do the sorting.

## After it arrives

Two settings under **Settings > Library > Automatic** decide what VPinFE does next on its own:

- With **Match New Games** on, it matches the game to the spreadsheet from its folder name.
- With **Get Media for New Games** on, it fetches the pictures and videos the game is missing, from the sources you have switched on.

A game that could not be matched is **Unmatched**, and [Games](Games) is where you match it by hand.  [Filling-Media](Filling-Media) covers what is still missing.

## Jobs people do here

To add a downloaded zip, drop it on the empty space of **Games**, press **Match** if you want the folder named from the spreadsheet, and press **Import**.

To add a second version of a table you already have, drop it on that game's row.  The game keeps both.

To add a table that lives on a share, open the game, press **Add Table…**, go to the tab named for the machine, and choose **Use It Where It Is**.

To add a ROM-only game such as a MAME table, press **Add Table…** and use **Without a File**.

To check a drop before it does anything, read the plan and press Cancel.  Nothing is kept.

## When something looks wrong

- "Drop this on a game to add it to that one, or drop a table to make a new game".  The drop had no table and you let go on empty space.  Drop it on the game it belongs to.
- "This game already has a file by that name".  The game has a table with that filename.  Rename the file you are adding, or leave it out of the plan.
- A rar will not open.  The Console names the tool it needs and the setting that points at one.  A zip or 7z needs nothing.
- A file is under "Not imported".  Its reason is beside it.
- The dialog asks **Where should this game go?** every time.  Tick **Always use this one, do not ask again**.
- "There is nowhere to put a new game".  No library folder can take one.  **Add a Folder** under **Settings > Library > Folders**.
- The game is there but has no media.  It is probably **Unmatched**, and the online sources need the game's VPS ID.  See [Filling-Media](Filling-Media).
- A table added by hand is not in the grid.  Press **Reload from Disk** on [Games](Games).
