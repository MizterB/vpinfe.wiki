# Assets

**Assets** lists the supporting files that sit beside each table's `.vpx` file: the backglass, the settings file, the script, the sounds and the rest it needs to play as its author intended.  It shows one row for each file or gap, and you open it when a table is missing something, when an unexpected file appears in a game folder, or when you want to change the script a table runs.  It is under **Library** in the left menu of the [Manager](The-Manager).  Pictures and video are Media, and [Media](Media) covers them.

![the Assets page on the Have view with a backglass open in the panel](images/assets-page.png)

## What a table needs

Five kinds of file are found by the name of the table that uses them, the way Visual Pinball itself looks for them.  A file named for one table belongs to that table, and a file named for the folder is shared by every table of the game that has none of its own.

| Kind | Found by | A folder-named file |
|---|---|---|
| **Backglass** | `<table>.directb2s` | stands in for a table with none |
| **Table INI** | `<table>.ini` | stands in for a table with none |
| **Table Script** | `<table>.vbs` | stands in for a table with none |
| **Score View Layout** | `<table>.scv` | stands in for a table with none |
| **Point of View** | `<table>.pov` | is never read |

The other four belong to the folder as a whole and have no name to match, so a row for one of them is the folder, and its **Path** is the folder's name.

- **PUP Pack** is a folder of PinUP Player screens and videos for the table.
- **Alt Color** is colorized DMD files, in two forms that **Settings > Library > Assets** lists as **Serum Color** and **VNI/PAL Color**.
- **AltSound** is replacement sounds for a table that runs a ROM.
- **Music** is the music files.

Folder kinds can be added, replaced and removed.  Only the four named text files open in the editor.

A game's own panel in [Games](Games) lists its **Assets** the same way, as a section for each kind the library collects, in alphabetical order, with **Add** in the heading and a row for each file under it.  A game can hold several files of any kind.  ROM files are one row for each zip in the game's ROM folder, and PUP packs are one row for each pack folder.  A ROM's card lists the tables that read it under **Details**, directly or as the parent set a clone names, and a quiet **Unused** chip marks one that no table reads.  **Add** takes several files at once, **Replace** keeps the new file's own name, because that is how a table finds its ROM, and **Remove** asks first when a table still reads the file.  A ROM a table wants and the folder lacks stays under **This Table** as **Not Installed**, with **Add**, and reads **Unknown** where VPinFE could not check.  Files in the folder that are not zips are not listed.

Supporting files of other kinds, such as a table patch or the author's notes, belong to a game and not to this list.  A game's own panel in [Games](Games) shows them, and the **Assets** view of the Games grid has a column for each folder kind, checked where a game has one.

**Settings > Library > Assets** switches kinds off for a library that does not collect them, so an all-EM library does not carry rows of missing backglasses it never wanted.  It has a switch for each kind here, with **Alt Color** split into **Serum Color** and **VNI/PAL Color**.  Five more switches cover files that show as columns and in a game's own panel instead: **ROM**, **Table Patch**, **Author's Notes**, **Metadata** and **Media**.  A kind that is off is not shown or counted, and its files stay where they are.  [Settings-Library](Settings-Library) covers the page.

## Finding what is wrong

**View** picks the rows and the columns, and the line under it carries the view's own description.  The page opens on **Have**.  The columns button beside **View** hides and shows columns, saves a view of your own and sets how the picture beside each name looks, exactly as [Grids-and-Panels](Grids-and-Panels) describes.  **Search assets** narrows any view as you type, across every column.

| You want | View | What it shows |
|---|---|---|
| What is here | **Have** | The files that are here: in use, unused or orphaned |
| What is missing | **Missing** | One row per game, whatever its tables have, for the kinds you collect.  Filter **Kind** to the one you want.  A gap is not always a fault, since a table with no PUP Pack does not need one, so switch off the kinds you do not collect and they stop counting. |
| Leftovers | **Orphans** | Files no longer used after a table was renamed, updated or deleted.  Nothing looks for these names again, so they are safe to clear out: select them all and use **Remove**. |
| Files that do nothing | **Unused** | Correctly named files that nothing loads |
| Where they came from | **Sources** | Where each file came from.  Bind it to its VPS record to tell a newer version from the one you have.  A **Source** of **Unknown** means nothing recorded who put the file there. |
| Everything | **Everything** | Every row, no filter |

After **Name** and **Kind**, each view shows:

| View | Columns |
|---|---|
| **Have** | **Path**, **Source**, **Used by**, **In Use** |
| **Missing** | **In Use** |
| **Orphans** | **Path**, **In Use** |
| **Unused** | **Path**, **Used by**, **In Use** |
| **Sources** | **Path**, **Source**, **Used by**, **VPS Match**, sorted by **Source** and then **Name** |
| **Everything** | every column |

### Unused and Orphan are different

An orphan names a table the folder no longer has, so nothing will ever look for it and it is dead.  An unused file is named correctly but something more specific wins, such as a folder-named script when the table also carries its own.  A **Point of View** named for the folder is unused for every table, because Visual Pinball never looks for it, and **Choose Tables...** on it, which gives it to the tables you pick, is the way to make it work.  Removing an unused file gives up a fallback, so look before you clear it.

When a game shows a file and the table does not use it, look at **Used by**: 0 and a reading of **Unused** under **In Use** means something more specific wins.

### The columns

A row is one file, or one gap where a file should be.  The columns sit in three groups, **File**, **Source** and **Game**.

- **Name** is the game, with its picture beside it.  With a version and author beneath it, the file is named for that one table.  The column stays on screen when you scroll right.
- **Scope** is **Game** when every table of the game can use the file, and **Table** when it is named for a single table.  A file for one table beats the game's.
- **Kind** says what the file is for.  A **Not saved** mark appears here while an editor holds changes you have not saved.
- **Used by** is how many of the game's tables load the file.  0 means nothing loads it, and blank means there is no file.
- **In Use** says whether the file is the one used, and reads **In Use** while it is.  **Missing** means no file at all.  **Orphan** means it is named for a table that is not here.  **Unused** means it is correctly named and nothing resolves to it.
- **Path** is where the file sits, relative to the game folder.
- **Source** says who put the file here, as far as anything recorded it, and **Unknown** where nothing did.
- **VPS Match** is the Virtual Pinball Spreadsheet file this is, and is blank until someone has said.
- **Manufacturer** and **Year** are the game's, for sorting and filtering.  **Manufacturer** filters by checkbox, as on [Games](Games), and **Year** sorts as a number with a blank year last.

The funnel on a header filters by that column: **Scope**, **Kind**, **In Use** and **Source** offer their values as a list, and **Name** and **Path** take what you type.  Sorting, pinning, moving columns and the columns menu work as [Grids-and-Panels](Grids-and-Panels) describes.

The foot counts the files and the gaps, or how many the view, a filter or the search leaves showing, or how many rows you have checked.  A menu beside the count appears when rows are checked and acts on all of them.  The button at the end rereads the library folders.  Use it after copying files in yourself, because they do not appear until you do.

A row you expected can be missing because its kind is switched off under **Settings > Library > Assets**, or because the view filters it out.  **Everything** shows every row.

## One file

Select a row and the panel shows the file.  Use the arrows at the top to move to the previous or next row, and the enlarge button to give the panel the whole page.  A row with no file says there is no file of that kind for the game, or for the table when you came from a table.

- The file's name, with a copy button for its full path.  Hover for the path on disk.
- A line under it with the file's format, its size and when it changed, such as "DIRECTB2S · 60.8 MB · 22 Jul 2026".  For a folder it says how many files are in it.
- A chip beside the name saying whose file it is, **This Game** or **This Table**.
- A sentence under it only where something needs saying: that some of the game's tables read another file, or what is wrong with the file, such as "Named for a table this folder does not have, so nothing can use it" or "Launchers read this kind only when it is named for a table".
- **Source: {name}** where something recorded where the file came from, and a link to its page when there is one.
- The VPS release the file is matched to, or "Not matched", and a **Match to VPS** button to say which one it is.  A match made for a ROM is kept under the ROM's own file name.
- A thin line, then **Details**: size, and for a backglass, a script or a ROM, the facts that go with it.  The line is drawn only where there is a file.

### Add, Replace, Remove and Delete

- **Add** appears on a row with no file and **Replace** on one that has one.  Each opens a dialog for the file, titled for the kind.  Choose a file or, for a whole-folder kind, a folder, or drop one on the dialog.
- **Remove** deletes the file after asking.  The question says what changes: every table that relied on the file uses the one named for the folder where there is one, or has none.  For a whole-folder kind it says the folder and the files in it go.
- **Delete** replaces **Remove** on a table's own script.  The table reverts to the script inside its `.vpx`, and a patch or edit that file held is deleted with it.  The notice says the table runs its own script.  This is the way to restore a table's script to how the author made it.

A file nothing reads, an orphan or an unused one, can be removed and cannot be replaced, since there is nothing in its place to put a file into.

### Move to a Table, Choose Tables and Move to Game

A backglass, a table INI or a Score View Layout is the game's when it is named for the folder and one table's when it is named for that table.  The move buttons change which, without renaming anything yourself.

- **Move to Game** is on a file named for one table.  It becomes the game's, so every table without a file of its own uses it.  Where the game already had one of that kind, the new one takes its place and the old is kept in [Backups](Backups).
- **Choose Tables...** is on a file the game shares.  It asks which tables are to have the file, and each table's line says what it ends with.  **Move to a Table** is the same button where the game has just one table to choose, and it moves the file at once.
- Both end in a notice with **Undo**.

A **Table Script** and a **Point of View** have no **Move to Game**.  **Choose Tables...** on one named for the folder gives it to the tables you choose.  [Media](Media) describes the dialog in full, and it is the same for assets.

### A backglass

A **Backglass** shows its picture in the panel's stage, with the lamps the file defines.  **Lamps** has **Off**, **On** and **Every Lamp**, and changes this preview only, not the table.  A file that holds both versions is marked **Two Versions**, meaning Authentic and Fantasy share the file, and the preview has a **Version** choice for them.  A file with no lamps is marked **Still Picture**, meaning On and Off look the same.

Under **Details** the panel lists what the file says about itself: **Author**, **Artwork** where it differs, **ROM**, **Players**, **Picture** with its size, and **Score View Art**.  When the ROM in the file is not the one the table reads, **ROM** shows **Different**, and hovering says which ROM the table reads.  The file was made for another ROM than the one the table reads, and that is the thing to fix.  A backglass file that cannot be read says so.

Where the table's launcher is a program the Manager can configure, a backglass also shows the program's settings tied to it: whether the backglass appears on its own screen, hides the grill or the DMD, and where the DMD sits inside the picture.  They are the same settings as on the launcher, and changing them here changes them there.  **Fit to Art** sizes the DMD box to the score area it finds in the picture, and says so when it finds none.  Drag the box to move it and a corner or an edge to resize it.  The panel says how many tables a change affects.

## Editing a file

A table INI, a script, a Point of View or a Score View Layout opens in an editor in the panel, with the language highlighted.  To change a table's script, select its **Table Script** row, edit it in the panel and press **Save**, which writes the change and keeps the file as it was in [Backups](Backups).  **Cancel** drops the changes and loads the file as it is now.  A mark says the file has unsaved changes.

- The enlarge button opens the same file in a bigger dialog, and **Open in New Window** gives it a window of its own.  The menu asks you to save or cancel first while there are unsaved changes.  Come back to a window and it shows the latest saved version.
- If the file changed on disk since you opened it, the editor asks "Save over the newer version?" and says a copy of it is kept in Backups.  **Save Anyway** writes your version.
- If no copy can be kept, it asks "Save without a copy?" and **Save Without a Copy** writes it anyway.
- A **Table INI** is read-only while a table is playing, with the note "Read-only while a table is playing".  The program rewrites that file when the table exits, and a change made now would be lost.
- A file too large, or with characters the editor cannot keep, is shown and not edited.

[Your-Game-Library](Your-Game-Library) explains where each file lives in the folder.

## Several at once

Check rows and the menu "Actions for the selected files" acts on all of them.  Right-click inside a selection and the row menu acts on every checked row too, and its heading gives the number of files in place of a game and a kind.

| Action | What it does |
|---|---|
| **Add...**, **Replace...** or **Add or Replace...** | Opens one dialog for each file, one after another, with the position "{index} of {total}", **Skip** and **Stop**.  The name is **Add or Replace...** when the selection holds both. |
| **Remove** | Asks once, "Remove {count} files?", lists the first few by name and says tables that used them go to the next file they can find, or without one.  A row with no file is left out. |
| **Move to a Table**, **Choose Tables...** or **Move to Game** | On the files of one game.  Several files of a game open one dialog, and files of two games are not moved together. |
| **Delete** | On the table scripts in the selection.  Asks "Delete the scripts beside {count} tables?" and then says the tables run their own scripts.  On a selection where no table has a script of its own it says there is nothing to remove at this level. |

A row of a kind without these actions has no menu.
