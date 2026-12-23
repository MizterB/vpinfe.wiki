# Adding Tables

You have a table you just downloaded, or one someone sent you, and you want it in the library.  There are four ways in: drop it on the [Manager](The-Manager) (VPinFE's library and settings pages, in your browser), use **Add Table…** on a game, use **Import a File…** on a game in [Discovery](Discovery), or put the folder in yourself.  All of them end in the same place, a game you can see in [Games](Games) and [Tables](Tables).

A downloaded table is usually a `.vpx` alone, or a zip with the table and its extras.  Either way it ends up in a game's folder, and the folder is the game.  If your tables are already in PinballX, PinballY or PinUP Popper, [Importing a Library](Importing-a-Library) imports the whole library at once.

![a game lit in the Games list as the place a dragged zip will go](images/adding-drop.png)

## Drop it on the Manager

Drop the file, or the folder it came in, on the Manager.  Try this first, since nothing is written until you have seen the plan.

What you drop it on decides where it goes:

- Anywhere off a row, such as the empty space of a grid, it makes a new game, unless its file name is a game's folder name.  Then it joins that game.
- On a game's row, it adds to that game.
- On a media cell, it fills that one slot of that game, and nothing else is asked.

A table dropped on a game's row, or one whose file name is the folder of a game, joins that game as one more table, unless the game already has a table kept in its folder.  Then the plan asks whether it replaces one of them, as [below](#replace-or-keep-both) describes.

A zip, 7z or rar is opened for you, and a folder is read in place.  What is inside is sorted by what it is, from the table and its backglass to a ROM, a PinUP pack and media.  Each goes where VPinFE keeps that kind of thing for a game, so you never choose a folder for a ROM or a backglass.  [Assets](Assets) covers each kind.

An .ini that follows a table's name keeps its profile, so `Table.cab.ini` stays the table's file for the `cab` profile on Visual Pinball X 10.9.  Any other .ini becomes the table's own settings file.

A table can run a fixed script kept beside it instead of the one inside its file.  VPinFE looks for it the way the player does, so the ROM and the folders it names are read from the script the table really runs, and the script comes in with the table.  A fixed script kept in the table's `user` or `scripts` folder keeps its folder.

The same script names the DMD, music and PUP folders a table reads.  A folder added as a folder keeps its name, so a PUP pack lands in `pupvideos/<name>/` and music in `music/<name>/`, where PinUP Player and the script look.  Files that arrive without a folder take the name the script gives.  Where the script gives no name, or several, the files are refused with a line that says to add a folder.  A DMD folder is placed beside the table, found by its `.UltraDMD` or `.FlexDMD` ending. 

### The plan

The dialog is titled by what you dropped, such as "Import from “{name}”" for one item, "Import {count} files" for several, or "Import into “{name}”" when a game is the target.  Under it is a row for each thing found:

- Its kind and name.
- "→" and where it will go in the game's folder, with "replaces" when something is already there.  A media file that is replaced is kept in [Backups](Backups) first, with the reason **Replace**.
- Its size.

Clear the check on a row to leave that file out.  A line over the buttons counts what is left, "{wanted} of {count} will be imported".  The button says what will be made, such as **Add Table**, **Add 2 Games** or **Add 2 Games and 1 Table**, and **Import** when it is something else.  It starts the work, and stays gray while no row is checked.

A bundle's `pinmame` folder holds more than ROMs: the scores in `nvram`, the settings in `cfg`, `alias.txt` and what is in `memmaps` and `gamedefs`.  Each is a row of kind **PinMAME File**, placed at the same path in the game's folder, beside `pinmame/roms`, where PinMAME reads it.  One that would replace a file the game already has starts unchecked and reads "replaces the current one, backup kept".  Checking it keeps the old file in [Backups](Backups) before the new one is written, and nothing is replaced if Backups cannot take the copy.

![the import dialog for a dropped zip, with the folder name field and a row for each file](images/adding-import-plan.png)

If you cancel, the files you dropped are discarded and nothing changes.  When it finishes it says "Added {name}" for one game, "Added {count} games" for several, or "Added {count} file(s)" for files that went into a game.  The new game is in the grid at once, with its table and wheel, so you do not press **Reload**.

### Replace or Keep Both

When a game already has a table kept in its folder and you bring it another, the dialog opens with "{name} already has a table" and a choice of **Replace {old}** or **Keep Both**.  It starts on **Keep Both**, with **Replace** beside it.  The same choice opens from **Replace Table File…** on the table's row in [Tables](Tables), from **Update** on a table in [Discovery](Discovery), and from **Use Instead** on another release of the table.

With **Replace** chosen the dialog is titled "Replace {old} with {new}?".  A game with more than one table has **Replace** to pick which.  Two cards read **Replace** and **With**, and under them is **Files to Keep**, a check for each file the old table has under its own name:

- **Table INI**, **Backglass**, **B2S Pro Backglass**, **Point of View**, **Score View Layout** and **Nixie Layout** start checked, so they come along renamed for the new table, with a table's profile files beside its **Table INI**.  **Use Instead** starts with only **Backglass**, **B2S Pro Backglass**, **Score View Layout** and **Nixie Layout** checked.
- A kind the new file brings of its own starts unchecked and says "{new} brings its own".
- Anything not kept goes to [Backups](Backups) with the old table, and the line under the checks says so.

When tables were made from the old one, a line says "Made from it: {names}", so you know before its base goes.

Clear the check on the table's own row and the old table stays as it is.  **Replace** does the swap and **Keep Both** adds the file as another table, as a drop always did.  When it is done it says "Replaced {old} with {new}", with **Undo**, which puts the old table back and says "Back to {old}".  The table keeps its plays, rating and collections.  A game that is running refuses the swap until it has closed.

### A new game's folder

For a new game the dialog also names the folder.  A game whose name VPS knows shows its VPS name and maker, and one it does not know shows its own name with **Unmatched**.  Edit the folder name, or press **Match to VPS…** to find the game in the Virtual Pinball Spreadsheet.  Pick the entry and press **Use This**, and the folder is named Name (Maker Year), the form other tools expect.  A folder name that is already taken, on disk or by another game in the same drop, is refused before anything is written, and the window stays open with your names and choices.  [Your Game Library](Your-Game-Library) says why the Name (Maker Year) form is worth keeping.

### A drop of several games

A folder or zip that holds several games is added as several games.  Each game gets a card of its own, with its **Folder** and its match.  A game your library already has says so under **In Your Games**, and its table is asked about as [below](#replace-or-keep-both) describes, on its own card.  Two versions of a game VPS does not list, such as Zonk v1 and Zonk v2, are one game with two tables.  Two games in one drop each keep their own backglass, wheel and settings file.

A file that nothing ties to one game, such as a backglass named for no table, is asked about under **Which Game?**.  Choose a game for it and say what it is there.  Nothing is added until every file has an answer or is left out.  A picture named for a different game than the new one is asked about too, and is not put on the new game on a guess.

**Back** from the second step keeps the files you ticked.  When a drop has made several games, [Games](Games) opens on **Just Added**, a view that holds them until the next time you add.

### Where a new game goes

With more than one library folder, the Manager asks **Where should this game go?** before the plan, and you pick a folder.  Check **Always use this one, do not ask again** to stop being asked, or change **Ask Where a New Game Goes** under **Settings > Library > Automatic**.

## Add Table…

Use this when you have the table file but want to say which game it belongs to, or when the file is somewhere other than the device you are using.  Select a game and press **Add Table…** in its panel, under the tables.  The dialog is titled "Add a Table to “{name}”".

![the Add a Table dialog with its tabs](images/adding-add-table.png)

- The tab named for the device VPinFE runs on browses that device's folders: **This Device** when you are on it, **On** and its name from another device.
  - Click a table file to pick it.  **New** shows it, and nothing is written until you press **Add This Table**.
  - It opens where the last table came from, with **Last Used** and **Downloads** under **Places**.
  - Use it when the table is already on that device, or on a share it can see.
  - **Keep It** has two ways to take the file:
    - **Copy Into This Game** puts the file in the game's folder, so the game is complete on its own.  It moves, backs up and exports with the game.
    - **Use It Where It Is** plays the file from where it is, and it won't travel with the game.  That suits a share, another drive, or one file two games use, and it won't play while that place is away.
- **Without a File** is for a game whose program starts it from an ID rather than a file, such as a MAME ROM name or a store's game ID.
  - Give the ID, choose the launcher if more than one can use it, and press **Add**.  The ID is only checked when you play.
  - With no launcher that plays from an ID, the tab says so and offers **Add a Launcher…**, which opens [Launchers](Launchers).

The new table appears in the game's list, marked as new for a few seconds.

## From Discovery

You found the game on [Discovery](Discovery), a game VPS lists that you may not have yet, and you have its table file.  Select the game, open its **Table** section and choose **Import a File…** at the foot.  The file goes through the same plan as a drop, and a file you drop on one of VPS's releases is matched to that release.  If the game is not in your library, the first file you import adds it, in the folder new games go in.  Nothing is written until you have seen the plan.

## Put it in the folder yourself

Copy a game folder into your library folder, named Name (Maker Year).  A folder holding only a `.vpx` is enough.  VPinFE finds it when it next reads the library.  **Reload** on [Games](Games) does that at once, and the **Reload** schedule under **Settings > Library > Automatic** does it every hour, every 6 hours or daily.

A library that lives somewhere else can stay there.  **Add a Folder** under **Settings > Library > Folders** points VPinFE at it, and its games appear as the others do.

Adding it yourself skips the plan, so nothing is sorted for you.  A ROM, a backglass or a script has to be in the folder where VPinFE looks for it, which [Assets](Assets) describes.  If you would rather not think about it, drop the folder on the Manager instead and let the plan do the sorting.

## After it arrives

Two settings under **Settings > Library > Automatic** decide what VPinFE does next on its own:

- With **Match New Games** on, it matches the game to the spreadsheet from its folder name.
- With **Download Media for New Games** on, it downloads the pictures and videos the game is missing, from the sources you have switched on.

A game that could not be matched is **Unmatched**, and [Games](Games) is where you match it manually.  [Filling Media](Filling-Media) covers what is still missing.

## When something looks wrong

- "Drop this on a game to add it to that one, or drop a table to make a new game".  The drop had no table and you let go on empty space.  Drop it on the game it belongs to.
- "This game already has a file by that name".  The game has a table with that filename.  Rename the file you are adding, or leave it out of the plan.
- A rar will not open.  The Manager names the tool it needs and the setting that points at one.  A zip or 7z needs nothing.
- A file is under "Not imported".  Its reason is beside it.
- The dialog asks **Where should this game go?** every time.  Check **Always use this one, do not ask again**.
- "There is nowhere to put a new game".  No library folder can take one.  **Add a Folder** under **Settings > Library > Folders**.
- The game is there but has no media.  It is probably **Unmatched**, and the sources under **Settings > Library > Discovery** need the game's VPS ID.  See [Filling Media](Filling-Media).
- A table you copied into the folder is not in the grid.  Press **Reload** on [Games](Games).

## Less common cases

- A table with the same filename as one the game already has gets "This game already has a file by that name", and the other files in the drop carry on.
- A rar needs a tool on the VPinFE device.  When it is missing, the Manager says which one and which setting points at it, before you are asked to confirm anything.
- A drop with no table in it cannot make a new game.  The Manager says "Drop this on a game to add it to that one, or drop a table to make a new game", and nothing is kept.
- In the plan, a drop of one thing with nothing blocked has no check boxes, since there is nothing to choose.
  - Files that cannot be imported are listed under "Not imported ({count})", each as its kind and the reason, and they do not stop the rest.
  - If you press **Import** with nothing checked, the Manager says "Nothing was selected, so nothing was imported".
- If an import cannot match the new game, the table is still in: the Manager says "Imported, but could not match it", and the game waits as **Unmatched**.
- The Manager does not ask **Where should this game go?** when there is nothing to choose.
  - If the folder it would use cannot take a new game, the reason leads and the others are offered, without the check box.
  - If no folder can, the Manager says "There is nowhere to put a new game".  [Your Game Library](Your-Game-Library) covers the folders, and the fix is usually **Add a Folder** under **Settings > Library > Folders**.
