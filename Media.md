# Media

_Media_ is what a game looks and sounds like in the frontend: its playfield, backglass, wheel, DMD, videos and the rest.  It lives in the game's folder, and [Your-Game-Library](Your-Game-Library) explains how a file is named.  **Media** lists it with one row for each file, so you can see what you have, what is missing, what nothing uses and where each file came from.

You come here with a question about files: "Which of my games have no wheel?", "Which pictures were left behind when I replaced a table?", "Where did this backglass come from?", "Which games still need a playfield video?"  Each is a view, and each ends in an action you can run on a whole selection.

<!-- SCREENSHOT media-page.png | the Media page on the Have view with a media file open in the panel -->

The page has three parts: the grid on the left, the panel on the right for the row you select, and a foot under the grid with a count, the selection's menu and a refresh button.

## The kinds

Audio, Backglass, Backglass Video, Cab, DMD, DMD Video, Flyer, Instruction Card, Launch Audio, Loading Video, Logo, Playfield, Playfield FSS, Playfield Video, Real DMD, Real DMD Color, Real DMD Color Video, Real DMD Video, Rule Sheet, Topper, Topper Video and Wheel.  A game needs none of them.  Switch off the ones you do not want under **Kinds** on **Settings > Library > Media**.  A kind that is off is no longer shown or counted, and its files stay where they are.

A **Flyer** and an **Instruction Card** can have more than one page, each its own picture.  A later page is named like "Flyer, page 2", and has a row of its own.

## Whose file it is

Every file has an owner, and the page uses four words for it.  The words are the same wherever you meet them: here, on [Games](Games), on [Tables](Tables) and on [Assets](Assets).

| Word | Mark | Hover says | What it means |
|---|---|---|---|
| **This table** | Solid | "A file named for this table, and only it uses it" | The file is named for one table, so only that table loads it, and it beats the game's. |
| **All tables** | Hollow | "A file the whole game shares" | The file is named for the game, so every table in it can use it. |
| **Stand-in** | A mark of its own | "Something else is filling this slot" | The kind has no file, and a different file or a named set is showing in its place. |
| **Missing** | Dashed | "Nothing here" | Nothing fills the slot. |

Two more words describe a file that is here and serves nobody:

- **Orphan** is named for a table the folder does not have, so nothing can use it.  The hover says "Named for a table this folder does not have, so nothing can use it".
- **Unused** is named correctly, but a more specific file wins for every table.  The hover says "Correctly named, but something more specific wins for every table. It resolves again if that file goes".  Deleting it gives up a fall-back, which is not the same as tidying.

A line under a file's name says it in a sentence: "Only this table uses it", "Every table in this game uses it" or, from a table's side, "This table has none of its own, so it uses what the game shares".  For a stand-in it names the source, 'From the “{set}” set', or "Standing in from the {kind} - this kind has none of its own".

## The bar

- **View** switches what the list holds, and the line under it says what the view is for.  The views are below.
- The columns button, beside it, shows or hides columns and keeps arrangements as views of your own.  [Tables](Tables) describes it.
- **Search media** narrows the list by game name.

## The views

| View | What it answers | Columns |
|---|---|---|
| **Have** | "The files that are here: in use, unused or orphaned" | **Name**, **Kind**, **Unused reason**, **Used by**, **Path**, **Source** |
| **Missing** | "The media you do not have: one row per game, whatever its tables have, for the kinds you collect. Select rows to get them in one go." | **Name**, **Kind**, **Unused reason** |
| **Orphans** | "Media left behind when a table was renamed, replaced or deleted" | **Name**, **Kind**, **Unused reason**, **Path** |
| **Unused** | "Files nothing loads, because something more specific wins" | **Name**, **Kind**, **Unused reason**, **Used by**, **Path**, **Source** |
| **Sources** | "Where your media came from, unattributed first" | **Name**, **Kind**, **Used by**, **Path**, **Source**, **VPS Match** |
| **Everything** | "Every row, no filter" | Every column |

**Have**, **Missing**, **Orphans** and **Unused** are the same list filtered on **Unused reason**.  **Missing** counts a game once for each kind it lacks, whatever its tables have, so a game with three tables does not triple the list.  An empty **Orphans** view is the good result.  **Sources** keeps only the files in use.

## The columns

Hover a column header, or its name in the columns menu, for the tooltip.  The columns are in three groups.

**File**

| Column | What it shows | Tooltip |
|---|---|---|
| **Name** | The game, with its picture, and the maker and year beneath.  Where a file is named for one table, a version and author appear too. | "The game this file belongs to" |
| **Scope** | **Game** when every table of the game can use the file, **Table** when it is named for one table.  The filter offers both. | "Game - every table of the game can use it" and "Table - named for one table" |
| **Kind** | Which kind of media the row is about.  A later page reads "Flyer, page 2".  The filter lists the kinds you collect. | "Which media kind this row is about" |
| **Used by** | How many of the game's tables load the file. | "How many of this game's tables load this file", with "0 - nothing loads it" and "Blank - no file to load" |
| **Unused reason** | Blank while the file is the one used.  The filter offers **In use**, **Missing**, **Orphan** and **Unused**. | "Why this file is not the one used, blank while it is", with "Missing - no file at all", "Orphan - named for a table that is not here" and "Unused - correct, but something more specific wins" |
| **Path** | Where the file sits, relative to the game folder. | "Where the file sits, relative to the game folder" |
| **Covered by** | What shows for the kind while there is no file of its own: another kind, such as "Wheel", or a named set, such as "Set: {name}".  The file belongs to another slot, so the row is **Missing** while the machine is still showing something. | "What shows for this kind while there is no file of its own" |

**Source**

| Column | What it shows | Tooltip |
|---|---|---|
| **Source** | Who put the file there, as far as anything recorded it.  **You** is a file you added.  **Recorded** is one VPinFE captured from the game running.  **Backglass File** is a picture taken from the game's backglass file.  A catalog is named as it is, such as VPinMediaDB.  **Unknown** means nothing recorded it, which is normal for files that were already in your folders.  The filter lists them all, and **No file** for the rows where nothing is there. | "Who put the file here, as far as anything recorded it", with "Unknown - nothing recorded it" and "Blank - there is no file" |
| **VPS Match** | The Virtual Pinball Spreadsheet file the media is for.  Blank until someone says. | "The VPS file this media is for", with "Blank - nobody has said" |

**Game**

| Column | What it shows | Tooltip |
|---|---|---|
| **Manufacturer** | Who made the machine. | "Who made the game" |
| **Year** | The year it was released. | "The year the game was released" |

### The foot

- The count reads "{count} media, {gaps} missing" when nothing is filtered, and "{shown} of {count} media" when a search or filter hides some.
- Tick rows and it reads "{picked} of {shown} selected".
- The menu beside the count, "Actions for the selected media", acts on whatever is ticked.
- The refresh button, with the tooltip "Read the library from disk again", reads the library folders afresh.  You want it after copying files in by hand.

## One file

Select a row and the panel shows the file: its name, a button to copy it, its size and age, and for a picture its dimensions or for a video or sound its length.  Under that it says who uses it and its **Source**.  A video or sound plays in the panel.

A picture is shown at its size.  **Enlarge** opens it larger, where the wheel zooms up to eight times, a drag moves it, and two buttons turn the view a quarter at a time, "Turn a quarter left (view only)" and "Turn a quarter right (view only)".  The turn is for looking only, and the file is not changed.  A kind with pages, such as a flyer, steps through them with the arrows or the arrow keys, and the viewer says "Page 2 of 3" with **Previous page** and **Next page**.

### Pages

A kind with pages shows its pages as a strip once it has two.  Each page is a card with its picture, "Page 2", and five buttons:

| Button | What it does |
|---|---|
| **Enlarge** | Opens the viewer at that page. |
| **Replace** | Puts a file in place of that page. |
| **Remove** | Takes the page out.  It asks "Remove “Flyer, page 2”?", warns "The pages after it move down a number." where later pages exist, and for the game's own page adds "Every table without a file of its own loses it."  A page at the default tier belongs to every game, and cannot be removed from here. |
| **Move earlier** | Swaps it with the page before.  Dimmed on page 1. |
| **Move later** | Swaps it with the page after.  Dimmed on the last page. |

**Add Page**, after the last card, has the tooltip "Put another picture after the last page", and opens the same dialog that adds any media, [Filling-Media](Filling-Media) describes it.  A kind with a single page has the same **Add Page** button without the strip.

### The menu

The panel's buttons are **Replace**, **Record** and **Remove**, and the menu beside the arrows holds the rest.  The same menu is on a right-click on a row, and in the foot.  It acts on every ticked row.

| Action | What it does |
|---|---|
| **Replace...** | Puts a file in the place of this one.  On a row with no file it reads **Add...**, and on a mix **Add or Replace...**.  With several rows it walks them one at a time, each headed "2 of 7". |
| **Get Missing Media...** | Offered on rows with no file.  Asks "Get media for 3 missing files?", then fetches from the online sources and the games' backglass files.  It never replaces a file you have.  [Filling-Media](Filling-Media) covers the choice. |
| **Record Media...** | Captures the kind from the running game, where that kind can be recorded.  [Filling-Media](Filling-Media) covers it. |
| **Match to VPS...** | Ties the file to its Virtual Pinball Spreadsheet file, so a later update can tell which one it is.  Dimmed until the game itself is matched, with the hint "Match the game to VPS first, then its files can be named". |
| **Turn** | Offered on pictures and videos.  See below. |
| **Give to All Tables** | Offered on a file named for one table.  Makes it the game's, so every table uses it.  The Console says "Now used by all tables in this game".  If it cannot, it says "Could not move it". |
| **Remove** | Deletes the file after asking.  See below. |

### Turn

**Turn** has **Left**, **Right** and **Around**, which are a quarter turn left, a quarter turn right, and a half turn.  It asks "Turn 3 files?" and says "Each file is replaced by its turned version. Videos are encoded again, which can cost a little quality."  Rows that hold nothing to turn are named: "2 selected rows have no picture or video to turn, and are left out".  There are two answers:

- **Turn and Keep Copies** is the default, and keeps the original of each file.
- **Turn Without Copies** replaces it.

The turn runs as a job, and the Console says "Turned 3 files" when it ends, or "Turned 3 files, 1 skipped" with the reasons.  If nothing was selected that can turn it says "Select pictures or videos to turn", and if the job stops it says "Turning stopped".  A file is skipped for one of these reasons:

- "An animated picture cannot be turned".
- "FFmpeg is not available, so videos cannot be turned".
- "FFmpeg could not turn the video: {reason}", or "Turning the video took too long".
- "The file changed while it was being turned, so it was left as it was".
- "The file is not there", or "That file is not part of the game's media".
- "Only pictures and videos can be turned".

Turning one set of media while another is under way says "Media is already being turned".

### Remove

**Remove** asks "Remove “{file}”?" and says what happens next:

- "Every table without a file of its own loses it." for a file the game shares.
- "This table goes back to the file named for the folder, where there is one." for a table's own file.
- "This table shows “{name}” instead." where something else will take over, and "This table goes without one." where nothing will.
- "Nothing reads it now." for a loose file.

With several rows it asks "Remove 4 files?" and says "Tables that used them go to the next file they can find, or without one.", and lists the games and kinds.  Afterwards the Console says "Removed 1 file" or "Removed 4 files", or "Nothing to remove at this level".  A failure says "Could not remove it" with the reason.

## From a game

A game's **Media** section on [Games](Games) is the cabinet drawn as tiles.  The heading counts what the game has, "Media (4/9)", or "Media (4/9, 2 borrowed)" where some come from a stand-in.

- The tiles are laid out like the machine: the topper at the top, then the backglass, the score display, the DMDs, the playfield, then the playfield for a full-screen table and the cab.  A still and its video share a row.  Audio and the other kinds that are not a screen come after a rule.
- A tile shows the picture, or plays the video when you hover it.  Audio and the rule sheet show a symbol instead.
- A dashed tile is empty.  A tile with a small cloud on it is empty and the spreadsheet holds a file for it.  The hover says "One in the spreadsheet", or "3 in the spreadsheet".
- A tile with a mark in its corner says whose it is.  The mark is left off the ordinary case, **All tables**, so only the exceptions show.
- A small dot on a tile means a table in the game uses something other than what the game shows.  The hover says "1 table uses something else here" or "3 tables use something else here".
- A tile with several pages says "3 pages".
- **Won't play** marks a file one of your devices cannot play.
- Hover a tile for its filename and whose it is.  Click it to open the same panel as on this page.  The enlarge button opens the picture or video larger.

A kind you switched off is not drawn at all, because an empty tile would say you were missing something nobody wants.

The **Media** view of the grid on [Games](Games) shows the same thing for the whole library, with a mark where the game has a kind.

## Jobs people do here

To clear out leftovers, choose **Orphans**, select them all and use **Remove**.  They are named for a table that is gone, so nothing can use them.

To fill gaps, choose **Missing**, select the games you want and choose **Get Missing Media...**.  It never replaces a file you have.  What is left after is for **Record Media...** or **Add...**.

To find files that do nothing, choose **Unused**.  A file there is correct, but a more specific one wins, so removing the more specific file brings it back into use.

To see where your pictures came from, choose **Sources**.  Rows with an **Unknown** source come first.

To give one table's picture to the whole game, select it and choose **Give to All Tables**.

To turn a batch of cab pictures, filter **Kind** to the cab, tick them and choose **Turn**.  Keep the copies the first time.

To check one game, open its **Media** section on [Games](Games) and look for dashed tiles.

## When something looks wrong

- A table shows a different picture than the one you added.  A file named for that table beats the game's, so look for a row with **Scope** **Table** for the same kind.  The one that loses reads **Unused**, with a **Used by** of 0.
- A new file is not listed.  Press the refresh button, and check that the name follows the pattern in [Your-Game-Library](Your-Game-Library).
- A kind shows nothing at all.  It may be off under **Kinds**.
- **Match to VPS...** is dimmed.  The game is not matched.  Match it on [Games](Games) first.
- **Turn** does nothing for a video.  FFmpeg is not available, and the Console says so.
- **Get Missing Media...** is not offered.  The rows you selected are not missing.
- A row says **Missing** while the machine shows a picture.  Another slot is standing in, and **Covered by** names it.
