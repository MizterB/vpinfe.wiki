# Media

Open **Media** when you want to know about your pictures, videos and sounds as files: which games have no wheel, which pictures were left behind when you replaced a table, where a backglass came from, which games still need a playfield video.  Each of those is a view, and each ends in an action you can run on a whole selection.  [Games](Games) shows the same media one game at a time, and [Filling-Media](Filling-Media) covers getting more of it.

![the Media page on the Have view with a media file open in the panel](images/media-page.png)

The grid has one row for each file, or for each gap where a file should be.  The page opens on **Have**.

## The kinds

Media is what a game looks and sounds like in the frontend, and it lives in the game's folder.  [Your-Game-Library](Your-Game-Library) explains how a file is named.  The kinds are Audio, Backglass, Backglass Video, Cab, DMD, DMD Video, Flyer, Instruction Card, Launch Audio, Loading Video, Logo, Playfield, Playfield FSS, Playfield Video, Real DMD, Real DMD Color, Real DMD Color Video, Real DMD Video, Rule Sheet, Topper, Topper Video and Wheel.  Real DMD is media for a physical display such as a ZeDMD or PIN2DMD, and FSS is a playfield captured in Visual Pinball's Full Single Screen mode.  A game needs none of them.

Switch off the kinds you do not want under **Kinds** on **Settings > Library > Media**.  A kind that is off is no longer shown or counted, and its files stay where they are.

A **Flyer** and an **Instruction Card** can have more than one page, each its own picture.  A later page is named like "Flyer, page 2", and has a row of its own.

## Whose file it is

A table can use a picture of its own or one the whole game shares, and a slot can be empty while something else fills it.  Four words say which, the same on [Games](Games), [Tables](Tables) and [Assets](Assets).

| Word | Mark | Hover says | What it means |
|---|---|---|---|
| **This table** | Solid | "A file named for this table, and only it uses it" | The file is named for one table, so only that table loads it, and it beats the game's. |
| **All tables** | Hollow | "A file the whole game shares" | The file is named for the game, so every table in it can use it. |
| **Stand-in** | A mark of its own | "Something else is filling this slot" | The kind has no file, and a different file or a named set is showing in its place. |
| **Missing** | Dashed | "Nothing here" | Nothing fills the slot. |

Two more words describe a file that is here and serves nobody:

- **Orphan** is named for a table the folder does not have, so nothing can use it.  Hover it for the same sentence.
- **Unused** is named correctly, but a more specific file wins for every table.  If the more specific file goes, this one is used again.  Deleting it gives up a fall-back, which is not the same as tidying.

A line under a file's name says it in a sentence: "Only this table uses it", "Every table in this game uses it" or, from a table's side, "This table has none of its own, so it uses what the game shares".  For a stand-in it names the source, 'From the “{set}” set', or "Standing in from the {kind} - this kind has none of its own".

## Finding things

**View** switches what the list holds, and the line under it says what the view is for.  **Search media** narrows the list by game name, and the columns button beside **View** shows, hides and saves arrangements as views of your own, which [Grids-and-Panels](Grids-and-Panels) describes.

Pick the view that answers your question.

| You want | View | What it holds |
|---|---|---|
| The files you have | **Have** | "The files that are here: in use, unused or orphaned" |
| The gaps | **Missing** | "The media you do not have: one row per game, whatever its tables have, for the kinds you collect. Select rows to get them in one go."  Select the games you want and choose **Get Missing Media...**, which never replaces a file you have.  What is left after is for **Record Media...** or **Add...**.  To check one game, open its **Media** section on [Games](Games) and look for dashed tiles. |
| Leftovers to clear out | **Orphans** | "Media left behind when a table was renamed, replaced or deleted".  Select them all and use **Remove**. |
| Files that do nothing | **Unused** | "Files nothing loads, because something more specific wins".  Removing the more specific file brings an unused one back into use. |
| Where it all came from | **Sources** | "Where your media came from, unattributed first".  Rows with an **Unknown** source come first. |
| Every row | **Everything** | "Every row, no filter" |

Columns by view:

| View | Name and Kind, then |
|---|---|
| **Have** | **Path**, **Source**, **Used by**, **Unused reason** |
| **Missing** | **Unused reason** |
| **Orphans** | **Path**, **Unused reason** |
| **Unused** | **Path**, **Source**, **Used by**, **Unused reason** |
| **Sources** | **Path**, **Source**, **Used by**, **VPS Match**, sorted by **Source** and then **Name** |
| **Everything** | Every column |

**Have**, **Missing**, **Orphans** and **Unused** are the same list filtered on **Unused reason**.  **Missing** counts a game once for each kind it lacks, whatever its tables have, so a game with three tables does not triple the list.  An empty **Orphans** view is the good result.  **Sources** keeps only the files in use.

A kind shows nothing at all when it is off under **Kinds**.

### The columns

Hover a column header, or its name in the columns menu, for what it means.  The columns are in three groups.

**File**

| Column | What it shows |
|---|---|
| **Name** | The game, with its picture, and the maker and year beneath.  Where a file is named for one table, a version and author appear too. |
| **Scope** | **Game** when every table of the game can use the file, **Table** when it is named for one table.  The filter offers both. |
| **Kind** | Which kind of media the row is about.  A later page is named like Flyer, page 2.  The filter lists the kinds you collect. |
| **Used by** | How many of the game's tables load the file.  0 means nothing loads it, and blank means there is no file to load. |
| **Unused reason** | Blank while the file is the one used.  **Missing** is no file at all, **Orphan** is named for a table that is not here, and **Unused** is correct but outranked.  The filter offers those and **In use**. |
| **Path** | Where the file sits, relative to the game folder. |
| **Covered by** | What shows for the kind while there is no file of its own: another kind, such as "Wheel", or a named set, such as "Set: {name}". |

A row can say **Missing** while the machine shows a picture.  The file belongs to another slot, and **Covered by** names it.

**Source**

| Column | What it shows |
|---|---|
| **Source** | Who put the file there, as far as anything recorded it.  **You** is a file you added.  **Recorded** is one VPinFE captured from the game running.  **Backglass File** is a picture taken from the game's backglass file.  A catalog is named as it is, such as VPinMediaDB.  **Unknown** means nothing recorded it, which is normal for files that were already in your folders.  The filter lists them all, and **No file** for the rows where nothing is there. |
| **VPS Match** | The Virtual Pinball Spreadsheet file the media is for.  Blank until someone says. |

**Game**

| Column | What it shows |
|---|---|
| **Manufacturer** | Who made the machine.  The filter is a list of checkboxes, as on [Games](Games), with **Not recorded** for games that have none, and a text filter past 300 makers. |
| **Year** | The year it was released, which sorts and filters as a number and sits last when blank. |

### The foot

- The count reads "{count} media, {gaps} missing" when nothing is filtered, and "{shown} of {count} media" when a search or filter hides some.
- Check rows and it reads "{picked} of {shown} selected".
- The menu beside the count, "Actions for the selected media", acts on whatever is checked.
- The refresh button, with the tooltip "Read the library from disk again", reads the library folders afresh.  You want it after copying files in by hand, and a new file that is not listed usually needs it.  Check too that its name follows the pattern in [Your-Game-Library](Your-Game-Library).

## One file

Select a row and the panel shows the file: its name, a button to copy it, its size and age, and for a picture its dimensions or for a video or sound its length.  Under that it says who uses it and its **Source**.  A video or sound plays in the panel.

A table that shows a different picture than the one you added is usually this case: a file named for that table beats the game's.  Look for a row with **Scope** **Table** for the same kind.  The one that loses reads **Unused**, with a **Used by** of 0.

A picture is shown at its size.  **Enlarge** opens it larger, where the wheel zooms up to eight times, a drag moves it, and two buttons turn the view a quarter at a time, "Turn a quarter left (view only)" and "Turn a quarter right (view only)".  The turn is for looking only, and the file is not changed.  A kind with pages, such as a flyer, steps through them with the arrows or the arrow keys, and the viewer counts the pages, "Page 2 of 3", with **Previous page** and **Next page**.

### Pages

A kind with pages shows its pages as a strip once it has two.  Each page is a card with its picture, "Page 2", and five buttons:

| Button | What it does |
|---|---|
| **Enlarge** | Opens the viewer at that page. |
| **Replace** | Puts a file in place of that page. |
| **Remove** | Takes the page out.  It asks "Remove “Flyer, page 2”?", warns "The pages after it move down a number." where later pages exist, and for the game's own page adds "Every table without a file of its own loses it."  A page at the default tier belongs to every game, and cannot be removed from here. |
| **Move earlier** | Swaps it with the page before.  Gray on page 1. |
| **Move later** | Swaps it with the page after.  Gray on the last page. |

**Add Page**, after the last card, has the tooltip "Put another picture after the last page", and opens the same dialog that adds any media, which [Filling-Media](Filling-Media) describes.  A kind with a single page has the same **Add Page** button without the strip.

## Changing files

The panel's buttons are **Replace**, **Record** and **Remove**, and the menu beside the arrows holds the rest.  The same menu is on a right-click on a row, and in the foot.  It acts on every checked row.

| Action | What it does |
|---|---|
| **Replace...** | Puts a file in the place of this one.  On a row with no file it reads **Add...**, and on a mix **Add or Replace...**.  With several rows it walks them one at a time, each headed "2 of 7". |
| **Get Missing Media...** | Offered on rows with no file.  Asks "Get media for 3 missing files?", then fetches from the online sources and the games' backglass files.  It never replaces a file you have.  [Filling-Media](Filling-Media) covers the choice, including how the online lookup shows a game's files or a search for another game. |
| **Record Media...** | Captures the kind from the running game, where that kind can be recorded.  [Filling-Media](Filling-Media) covers it. |
| **Match to VPS...** | Ties the file to its Virtual Pinball Spreadsheet file, so a later update can tell which one it is.  Gray until the game itself is matched, with the hint "Match the game to VPS first, then its files can be named". |
| **Turn** | Offered on pictures and videos.  See below. |
| **Give to All Tables** | Offered on a file named for one table.  Makes it the game's, so every table uses it.  The Console confirms that all tables in this game use it now, or says it could not move it. |
| **Remove** | Deletes the file after asking.  See below. |

**Get Missing Media...** is not offered when none of the rows you selected is missing a file, and **Match to VPS...** stays gray until you match the game on [Games](Games).

### Turn

Turn is for cab pictures that arrive on their side.  Filter **Kind** to the cab, check them and choose **Turn**, and keep the copies the first time.

**Turn** has **Left**, **Right** and **Around**, which are a quarter turn left, a quarter turn right, and a half turn.  It asks how many files you are turning and warns that videos are encoded again, which can cost a little quality.  Rows that hold nothing to turn are named: "2 selected rows have no picture or video to turn, and are left out".  There are two answers:

- **Turn and Keep Copies** is the default, and keeps the original of each file.
- **Turn Without Copies** replaces it.

The turn runs as a job, and the Console counts the files turned when it ends, and the ones skipped with the reasons.  If nothing selected can turn, it asks you to select pictures or videos.  A file is skipped for one of these reasons:

- It is an animated picture, which cannot be turned.
- FFmpeg is not available, or could not turn the video, or took too long.  The Console gives FFmpeg's reason.
- The file changed while it was being turned, so it was left as it was.
- The file is not there, or is not part of the game's media.
- It is not a picture or a video.

A second turn started while one is under way does not run, and the Console says media is already being turned.

### Remove

**Remove** asks "Remove “{file}”?" and says what happens next:

- "Every table without a file of its own loses it." for a file the game shares.
- "This table goes back to the file named for the folder, where there is one." for a table's own file.
- "This table shows “{name}” instead." where something else will take over, and "This table goes without one." where nothing will.
- "Nothing reads it now." for a loose file.

With several rows it asks "Remove 4 files?" and says tables that used them go to the next file they can find, or without one, then lists the games and kinds.  Afterwards the Console counts what it removed, or says there is nothing to remove at this level.  A failure gives the reason.

## From a game

A game's **Media** section on [Games](Games) is the cabinet shown as tiles.  The heading counts what the game has, "Media (4/9)", or "Media (4/9, 2 borrowed)" where some come from a stand-in.

- The tiles are laid out like the machine: the topper at the top, then the backglass, the score display, the DMDs, the playfield, then the playfield for a full-screen table and the cab.  A still and its video share a row.  Audio and the other kinds that are not a screen come after a rule.
- A tile shows the picture, or plays the video when you hover it.  Audio and the rule sheet show a symbol instead.
- A dashed tile is empty.  A tile with a small cloud on it is empty and the spreadsheet holds a file for it.  The hover counts them.
- A tile with a mark in its corner says whose it is.  The mark is left off the ordinary case, **All tables**, so only the exceptions show.
- A small dot on a tile means a table in the game uses something other than what the game shows.  The hover says how many.
- A tile with several pages says "3 pages".
- **Won't play** marks a file one of your devices cannot play.
- Hover a tile for its filename and whose it is.  Click it to open the same panel as on this page.  The enlarge button opens the picture or video larger.

A kind you switched off is not shown at all, because an empty tile would say you were missing something nobody wants.

The **Media** view of the grid on [Games](Games) shows the same thing for the whole library, with a mark where the game has a kind.
