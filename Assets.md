# Assets

_Assets_ are the supporting files a table needs to play as its author intended: its backglass, its settings file, its script, its point of view, a score view layout, and the folders that hold a PUP-Pack, colorized DMD files, sounds and music.  **Assets** lists them with one row for each file, so you can see what is missing, what was left behind and what nothing loads.  Media is the same idea for pictures and video, and [Media](Media) covers it.

Most people come here with one of three questions: "does this game have everything it needs?", "what is this stray file?" or "how do I change the script this table runs?"  Each is answered below.

<!-- SCREENSHOT assets-page.png | the Assets page on the Have view with a backglass open in the panel -->

## The kinds

A row is about one of nine kinds of file.  They split by how a file is found.

Five are found by the name of the table that uses them, the way Visual Pinball itself looks for them.  A file named for one table belongs to that table, and a file named for the folder is shared by every table of the game that has none of its own.

| Kind | Found by | A folder-named file |
|---|---|---|
| **Backglass** | `<table>.directb2s` | stands in for a table with none |
| **Table INI** | `<table>.ini` | stands in for a table with none |
| **Table Script** | `<table>.vbs` | stands in for a table with none |
| **Score View Layout** | `<table>.scv` | stands in for a table with none |
| **Point of View** | `<table>.pov` | is never read |

The other four belong to the folder as a whole and have no name to match: **PUP Pack**, **Alt Color**, **Alt Sound** and **Music**.  A row for one of them is the folder, and its **Path** is the folder's name.

That difference decides what you can do to a row, as the sections below say.  Supporting files of other kinds, such as a ROM, a table patch or the author's notes, belong to a game and not to this list.  A game's own panel in [Games](Games) shows them.

**Settings > Library > Assets** switches kinds off for a library that does not collect them, so an all-EM library does not carry rows of missing backglasses it never wanted.  Its list has 15 switches: one for each kind here, with **Alt Color** split into **Serum Color** and **VNI/PAL Color**, and five more for files that show as columns and in a game's own panel instead (**ROM**, **Table Patch**, **Author's Notes**, **Metadata** and **Media**).  A kind that is off is not shown or counted, and its files stay where they are.

## The page

The title is "Assets" and the line under it reads "The files a table needs to play as its author intended".  The list is on the left and the panel for the selected file is on the right.  Until you choose a row the panel is empty.

### The bar

- **View** picks which columns and which rows the list shows.  The views are below.
- The button beside it is the columns menu.  It saves a view of your own, hides and shows columns and sets how the picture beside each name is drawn, exactly as it does on [Tables](Tables).
- **Search assets** narrows any view as you type, across every column.
- The line under the bar carries the view's own description, and beside it the count.  It reads "{count} assets, {gaps} missing" while nothing is hiding any, "{shown} of {count} assets" when the view, a filter or the search leaves some out, and "{picked} of {shown} selected" while rows are ticked.
- The menu beside the count, "Actions for the selected files", appears when rows are ticked and acts on all of them.
- The button at the end reads the library folders from disk again.  Its tooltip says "Read the library from disk again".  Use it after copying files in by hand.

### The views

| View | What it shows |
|---|---|
| **Have** | The files that are here: in use, unused or orphaned.  This is the view the page opens on. |
| **Missing** | One row per game, whatever its tables have, for the kinds you collect |
| **Orphans** | Files left behind by a renamed, updated or deleted table.  Launchers never look for these names again, so they are safe to clear out. |
| **Unused** | Correctly named files that nothing loads |
| **Sources** | Where each file came from.  Bind it to its VPS record to tell a newer version from the one you have. |
| **Everything** | Every row, no filter |

The columns each view shows are:

| View | Columns |
|---|---|
| **Have** | **Name**, **Kind**, **Unused reason**, **Used by**, **Path** |
| **Missing** | **Name**, **Kind**, **Unused reason** |
| **Orphans** | **Name**, **Kind**, **Unused reason**, **Path** |
| **Unused** | **Name**, **Kind**, **Unused reason**, **Used by**, **Path** |
| **Sources** | **Name**, **Kind**, **Used by**, **Path**, **Source**, **VPS Match**, sorted by **Source** and then **Name** |
| **Everything** | every column |

### The columns

A row is one file, or one gap where a file should be.  The columns sit in three groups, **File**, **Source** and **Game**.

- **Name** is the game, with its art beside it.  With a version and author beneath it, the file is named for that one table.  The column stays on screen when you scroll right.
- **Scope** is **Game** when every table of the game can use the file, and **Table** when it is named for a single table.  A file for one table beats the game's.
- **Kind** says what the file is for.  A **Not saved** mark appears here while an editor holds changes you have not saved.
- **Used by** is how many of the game's tables load the file.  0 means nothing loads it, and blank means there is no file.
- **Unused reason** is blank while the file is the one used.  **Missing** means no file at all.  **Orphan** means it is named for a table that is not here.  **Unused** means it is correctly named and nothing resolves to it.
- **Path** is where the file sits, relative to the game folder.
- **Source** says who put the file here, as far as anything recorded it, and **Unknown** where nothing did.
- **VPS Match** is the Virtual Pinball Spreadsheet file this is, and is blank until someone has said.
- **Manufacturer** and **Year** are the game's, for sorting and filtering.

### Sort, filter and arrange

- Click a header to sort and click again to reverse.
- The funnel on a header filters by that column.  **Scope**, **Kind**, **Unused reason** and **Source** offer their values as a list, and **Name** and **Path** take what you type.  Filters from several columns combine.
- Right-click a header for **Pin Left** and **Hide Column**.  Drag a header to move a column and its edge to resize it.  The arrangement is kept for each view.

[Tables](Tables) describes the columns menu in full: **Save As…**, **Revert**, **Delete View** and the rest work the same way here.

### Unused and Orphan are different jobs

An orphan names a table the folder no longer has, so nothing will ever look for it and it is dead.  An unused file is named correctly but something more specific wins, such as a folder-named script when the table also carries its own.  A **Point of View** named for the folder is unused for every table, because Visual Pinball never looks for it, and moving or renaming it is the way to make it work.  Removing an unused file gives up a fallback, so look before you clear it.

A **Missing** row shows that nothing in the game provides that kind.  It is not always a fault: a table with no PUP-Pack simply does not need one.  Switch off the kinds you do not collect and they stop counting.

## The panel

Select a row and the panel shows the file.  Use the arrows at the top to move to the previous or next row, and the enlarge button to give the panel the whole page.  A row with no file says "No {kind} for this game", or "No {kind} for this table" when you came from a table.

### File

- The file's name, with a copy button for its full path.  Hover for the path on disk.
- A line under it with the file's format, its size and when it changed, such as "DIRECTB2S · 60.8 MB · 22 Jul 2026".  For a folder it says how many files are in it.
- A sentence saying who uses it: "Only this table uses it", "Every table in this game uses it", "Used by the tables that have no file of their own" where some tables carry their own, or what is wrong with it: "Named for a table this folder does not have, so nothing can use it", "Launchers read this kind only when it is named for a table".
- **Source: {name}** where something recorded where the file came from, and a link to its page when there is one.
- The buttons below, described next.

### Add, Replace, Remove and Delete

- **Add** appears on a row with no file and **Replace** on one that has one.  Each opens a dialog for the file, titled for the kind.  Choose a file or, for a whole-folder kind, a folder, or drop one on the dialog.
- **Remove** deletes the file after asking.  The question is "Remove “{name}”?", and what follows says what changes: "Every table without a file of its own loses it." for a game-wide file, "This table goes back to the file named for the folder, where there is one." for a table's own file, "This table goes without one." where there is none to go back to, and "Nothing reads it now." for a file that nothing used.  For a whole-folder kind it says "The folder and the {count} files in it go."
- **Delete** replaces **Remove** on a table's own script.  The table goes back to the script inside its `.vpx`, and a patch or edit that file held goes with it.  The notice reads "Deleted - the table runs its own script".  This is the way to undo a table's script edit completely.

A file nothing reads, an orphan or an unused one, can be removed and cannot be replaced, since there is nothing in its place to put a file into.

### A backglass

A **Backglass** shows its picture in the panel's stage, with the lamps the file defines.  **Lamps** has **Off**, **On** and **Every Lamp**, and changes this preview only, not the table.  A file that holds both versions is marked **Two Versions**, whose tooltip says "Authentic and Fantasy share this file", and the preview has a **Version** choice for them.  A file with no lamps is marked **Still Picture**, whose tooltip says "It has no lamps, so On and Off look the same".

Under **Details** the panel lists what the file says about itself: **Author**, **Artwork** where it differs, **ROM**, **Players**, **Picture** with its size, and **Score View Art**.  When the ROM in the file is not the one the table reads, **ROM** shows **Different**, and hovering says "The table reads {rom}".  A backglass file that cannot be read says "This backglass file cannot be read".

### Settings

Where the table's launcher is a program the Console can configure, a backglass also shows the program's settings tied to it: whether the backglass draws on its own screen, hides the grill or the DMD, and where the DMD sits inside the art.  They are the same settings as on the launcher, and changing them here changes them there.  **Fit to Art** sizes the DMD box to the score area it finds in the picture, and says "No DMD window found in this artwork" when there is none.  Drag the box to move it and a corner or an edge to resize it.  When more than one table reads the file, the panel says how many tables a change writes to.

## Editing a file

A table INI, a script, a Point of View or a Score View Layout opens in an editor in the panel, with the language highlighted.  **Save** writes the change and keeps the file as it was in [Backups](Backups).  **Cancel** drops the changes and loads the file as it is now.  A mark reads "This file has changes that are not saved" while there are some.

- The enlarge button opens the same file in a bigger dialog, and **Open in New Window** gives it a window of its own.  The menu says "Save or cancel first" while there are unsaved changes.  When you come back to a window, the editor reads the file again, in case the other one saved it.
- If the file changed on disk since you opened it, the editor asks "Save over the newer version?" and says a copy of it is kept in Backups.  **Save Anyway** writes your version.
- If no copy can be kept, it asks "Save without a copy?" and **Save Without a Copy** writes it anyway.
- A **Table INI** is read-only while a table is playing, with the note "Read-only while a table is playing".  The program rewrites that file when the table exits, and a change made now would be lost.
- A file too large, or with characters the editor cannot keep, is shown and not edited.

[Your-Game-Library](Your-Game-Library) explains where each file lives in the folder.

## Several at once

Tick rows and the menu "Actions for the selected files" acts on all of them.  Right-click inside a selection and the row menu acts on every ticked row too, and its heading reads "{count} files" in place of a game and a kind.

| Action | What it does |
|---|---|
| **Add...**, **Replace...** or **Add or Replace...** | Opens one dialog for each file, one after another, with the position "{index} of {total}", **Skip** and **Stop**.  The name is **Add or Replace...** when the selection holds both. |
| **Remove** | Asks once, "Remove {count} files?", lists the first few by name and says "Tables that used them go to the next file they can find, or without one."  A row with no file is left out. |
| **Delete** | On the table scripts in the selection.  Asks "Delete the scripts beside {count} tables?" and then says "Deleted - {count} tables run their own scripts". |

A row of a kind without these actions has no menu.  **Delete** on a selection where no table has a script of its own says "Nothing to remove at this level".

## From a game

A game's own panel lists its files by kind, and the [Games](Games) grid has an **Assets** view, with a column for each folder kind, ticked where a game has one.

## Jobs people do here

To find what is missing, choose **Missing**, filter **Kind** to the one you want and sort by **Name**.  Each row is a game without it.

To clear out leftovers, choose **Orphans**, tick them all and use **Remove**.  They are named for tables that are gone.

To change a table's script, select its **Table Script** row, edit it in the panel and press **Save**.  To put it back as the author made it, **Delete** it.

To see where the files in use came from, choose **Sources**.  A **Source** of **Unknown** means nothing recorded who put the file there.

To fix a backglass that shows the wrong ROM, look for **Different** beside **ROM** in the panel.  The file was made for another ROM than the one the table reads.

## When something looks wrong

- A game shows a file and the table does not use it.  Look at **Used by**: 0 and a reason of **Unused** means something more specific wins.
- **Replace** is missing.  The file is an orphan or unused, which have nothing in their place to replace.
- A row you expected is not listed.  The kind is switched off under **Settings > Library > Assets**, or the view filters it out.  **Everything** shows every row.
- A ROM, a table patch or the author's notes do not appear here.  This list is the nine kinds above, and the rest are in the game's own panel.
- Files you copied in by hand do not appear.  Use the button at the end of the bar to read the library from disk again.
- A row shows **Not saved**.  An editor holds changes you have not saved, so **Save** or **Cancel** them.
- A table INI will not save.  A table is playing, and the program rewrites the file when it exits.
