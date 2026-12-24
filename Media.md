# Media

Media is every picture, video and sound a game shows or plays in the frontend.  **Media** lists them as files, and you open it to see what is missing or left over.  It answers questions like these, each a view of the list that lets you act on a whole selection at once:

- Which games have no wheel picture, the logo that stands for a game in the frontend's list of games
- Which pictures are no longer used after you replaced a table
- Where a backglass, the picture behind the playfield, came from
- Which games still need a playfield video

It is the first tab of **Media & Assets**, under **Library** in the left menu of the [Manager](The-Manager).  [Games](Games) shows the same media one game at a time, and [Filling Media](Filling-Media) covers adding more of it.

| You want to... | Go to |
|---|---|
| Know what each kind of media is | [The kinds](#the-kinds) |
| Know whose file a picture or video is | [Whose file it is](#whose-file-it-is) |
| Find the games that are missing something | [Finding things](#finding-things) |
| Look at one file | [One file](#one-file) |
| Replace, move, rotate or remove files | [Changing files](#changing-files) |
| Work on the media of one game | [From a game](#from-a-game) |

![the Media page on the Have view with a media file open in the panel](images/media-page.png)

The grid has one row for each file, or for each gap where a file should be.  The page opens on **Have**.

## The kinds

Media is what a game looks and sounds like in the frontend, and it lives in the game's folder.  [Your Game Library](Your-Game-Library) explains how a file is named.  A game needs none of them.

Every kind takes one of three families of file, except the Rule Sheet:

- **Picture:** PNG, JPG, JPEG, WebP, BMP, GIF or APNG
- **Video:** MP4 or WebM
- **Sound:** MP3 or OGG

A file in another format, such as a TGA picture, an MKV video or a WAV sound, is not used as it is.  [Converting Media](Converting-Media) turns it into one VPinFE reads.

| Kind | What it is | Accepted files | Where it shows |
|---|---|---|---|
| **Playfield** | The playfield, seen from above | Picture | The playfield screen, when the device plays the **Standard** playfield |
| **Playfield Video** | The playfield in motion | Video | The playfield screen |
| **Playfield FSS** | The playfield as Visual Pinball's Full Single Screen mode shows it | Picture | The playfield screen, when the device plays **Full Single Screen**.  It stands in for **Playfield** when that has none |
| **Playfield FSS Video** | The Full Single Screen playfield in motion | Video | The playfield screen, when the device plays **Full Single Screen** |
| **Playfield Desktop** | The playfield as a desktop table shows it, the whole table on a flat screen | Picture | The playfield screen, when the device plays **Desktop** |
| **Playfield Desktop Video** | The desktop playfield in motion | Video | The playfield screen, when the device plays **Desktop** |
| **Backglass** | The picture that stands behind the playfield | Picture | The backglass screen |
| **Backglass Video** | The backglass in motion | Video | The backglass screen |
| **Score View** | The score view as a picture: the score area, with its art | Picture | The score view screen |
| **Score View Video** | The score view in motion | Video | The score view screen |
| **Full DMD** | The score area with its art as a file of its own | Picture | The score view screen, when **Score View Shows** is **Full DMD** |
| **Full DMD Video** | The Full DMD in motion | Video | The score view screen, when **Score View Shows** is **Full DMD** |
| **Real DMD** | A frame made for a physical display such as a ZeDMD or PIN2DMD | Picture | A real DMD panel |
| **Real DMD Color** | The same frame, colorized | Picture | A real DMD panel |
| **Real DMD Video** | The physical display in motion | Video | A real DMD panel |
| **Real DMD Color Video** | The same video, colorized | Video | A real DMD panel |
| **Topper** | The picture for the topper above the backglass | Picture | The topper screen, where the device has one |
| **Topper Video** | The topper in motion | Video | The topper screen, which prefers it to the picture |
| **Wheel** | The logo that stands for a game in the list of games | Picture | The frontend's list of games.  A game with no wheel shows its **Logo**, and a wheel set can swap the pictures |
| **Logo** | The game's title art, usually what a wheel is made from | Picture | In the wheel's place when the game has no wheel |
| **Cab** | A picture of the cabinet | Picture | A theme that asks for it |
| **Flyer** | The promotional flyer for the machine, with one picture for each page | Picture | A theme that asks for it, and the game's **Media** section on [Games](Games) |
| **Instruction Card** | The card on the machine's apron that tells you how to play it, with one picture for each page | Picture | A theme that asks for it, and the game's **Media** section on [Games](Games) |
| **Rule Sheet** | A document that explains the rules | PDF, text (TXT or Markdown), a web page (HTML) or a picture of the sheet | The game's guides on [Games](Games), and its **Media** section |
| **Loading Video** | A video for the wait while a table starts | Video | A theme that plays it while a table loads |
| **Table Audio** | The game's own sound | Sound | A theme that plays it while the game is selected |
| **Launch Audio** | A sound for the moment a table starts | Sound | A theme that plays it when a table launches |

A **Score View** or **Score View Video** file is named for the score view, as `(ScoreView) Table Name.png`.  A file named `(DMD)`, which earlier betas wrote, shows too, and a new score view file for the same table replaces it.  A row on [Overview](Overview), **Older Score View Names**, counts the games that still have one and renames them to `(ScoreView)` when you press **Rename**.  It asks first, copies each file before it renames it, and offers **Undo**.

**Score View Shows** under **Settings > Frontend > Presentation** decides what a device's score view window plays: **Score View**, the default, **Full DMD**, which falls back to the Score View file, **Real DMD**, which plays only Real DMD files in the order **Real DMD Media Priority** gives, or **Nothing**, which leaves the window alone.  It changes what plays on that device and no file.

**Playfield Media** under **Settings > Library > Media** says which playfield a device plays: **Standard**, **Full Single Screen** or **Desktop**.  It changes which of these kinds plays and never renames a file, so each kind has a slot of its own and a download fills each.

The playfield, backglass, score view and topper screens are VPinFE's own, and [Screens](Screens) says how to put each on a physical screen.  A theme chooses what else to use, so a kind marked "a theme that asks for it" shows only in a theme that does.  That goes for **Cab**, **Flyer**, **Instruction Card**, **Loading Video**, **Table Audio** and **Launch Audio**, so look at the theme you use.  What a real DMD panel does with the **Real DMD** files is not confirmed either.  The **Cab** picture is read as a picture of the cabinet, and nothing says more than that.

Switch off the kinds you do not want under **Kinds** on **Settings > Library > Media**.  A kind that is off is no longer shown or counted, and its files stay where they are.

A **Flyer** and an **Instruction Card** can have more than one page, each its own picture.  A later page is named like "Flyer, page 2", and has a row of its own.  Whether a new flyer or card is named the way Visual Pinball names it or the way VPinFE does is a choice under **Kinds** on **Settings > Library > Media**, as [Settings Library](Settings-Library#kinds) describes.

## Whose file it is

A table can use a picture of its own or one the whole game shares, and a slot can be empty while something else fills it.  Four words say which, the same on [Games](Games), [Tables](Tables) and [Assets](Assets).

| Word | Mark | What it means |
|---|---|---|
| **This table** | Solid | The file is named for one table, so only that table loads it, and it beats the game's. |
| **This game** | Hollow | The file is named for the game, so every table in it can use it. |
| **Stand-in** | A mark of its own | The kind has no file, and a different file or a named set is showing in its place. |
| **Missing** | Dashed | Nothing fills the slot. |

Hover a word on the page for the same thing in a sentence.

Two more words describe a file that is here and serves nobody:

- **Orphan** is named for a table the folder does not have, so nothing can use it.  Hover it for the same sentence.
- **Unused** is named correctly, but a more specific file wins for every table.  If the more specific file is removed, this one is used again.  Deleting it gives up a fall-back, which is not the same as tidying.

A line under a file's name says the same in a sentence, such as that only this table uses it, or, from a table's side, that it has none of its own and uses what the game shares.  For a stand-in it names the source, a set or another kind.

## Finding things

**View** switches what the list holds, and the line under it says what the view is for.  **Search media** narrows the list by game name, and the columns button beside **View** shows and hides columns, and **Save** beside it keeps your columns, sort and filters as a view of your own, which [Grids and Panels](Grids-and-Panels) describes.

Pick the view that answers your question.

| You want | View | What it holds |
|---|---|---|
| The files you have | **Have** | The files that are here, whether in use, unused or orphaned |
| The gaps | **Missing** | The media you do not have, one row per game, whatever its tables have, for the kinds you collect.  Select the games you want and choose **Download Missing Media…**, which never replaces a file you have.  What is left after is for **Record Media…** or **Add…**.  To check one game, open its **Media** section on [Games](Games) and look for dashed tiles. |
| Leftovers to clear out | **Orphans** | Media no longer used after a table was renamed, replaced or deleted.  Select them all and use **Remove**. |
| Files that do nothing | **Unused** | Files nothing loads, because something more specific wins.  Removing the more specific file makes an unused one used again. |
| Where it all came from | **Sources** | Where your media came from, with the rows whose source is **Unknown** first. |
| Every row | **Everything** | Every row, with no filter |

Columns by view:

| View | Name and Kind, then |
|---|---|
| **Have** | **Path**, **Source**, **Used by**, **In Use** |
| **Missing** | **In Use** |
| **Orphans** | **Path**, **In Use** |
| **Unused** | **Path**, **Source**, **Used by**, **In Use** |
| **Sources** | **Path**, **Source**, **Used by**, **VPS Match**, sorted by **Source** and then **Name** |
| **Everything** | Every column |

**Have**, **Missing**, **Orphans** and **Unused** are the same list filtered on **In Use**.  **Missing** counts a game once for each kind it lacks, whatever its tables have, so a game with three tables does not triple the list.  An empty **Orphans** view is the good result.  **Sources** keeps only the files in use.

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
| **In Use** | Says whether the file is the one used.  It reads **In Use** while it is, **Missing** where there is no file at all, **Orphan** where the file is named for a table that is not here, and **Unused** where it is correct but outranked.  The filter offers each of those. |
| **Path** | Where the file sits, relative to the game folder. |
| **Covered by** | What shows for the kind while there is no file of its own: another kind, such as the wheel, or a named set. |

A row can say **Missing** while the frontend still shows a picture.  The file belongs to another slot, and **Covered by** names it.

**Source**

| Column | What it shows |
|---|---|
| **Source** | Who put the file there, as far as anything recorded it.  **You** is a file you added.  **Recorded** is one VPinFE captured from the game running.  **DirectB2S File** and **B2S Pro File** are a picture made from the game's `.directb2s` or `.b2spro` file.  An online source is named as it is, such as VPinMediaDB.  **Unknown** means nothing recorded it, which is normal for files that were already in your folders.  The filter lists them all, and **No file** for the rows where nothing is there. |
| **Added** | When the file was added here, else its date on disk.  Blank where there is no file. |
| **VPS Match** | The Virtual Pinball Spreadsheet file the media is for.  Blank until someone says. |
| **VPS Version** | The version of the Virtual Pinball Spreadsheet release the file is matched to.  Blank when there is no match or no version. |

**Game**

| Column | What it shows |
|---|---|
| **Manufacturer** | Who made the machine.  The filter is a list of checkboxes, as on [Games](Games), with **Not recorded** for games that have none, and a text filter past 300 makers. |
| **Year** | The year it was released, which sorts and filters as a number and sits last when blank. |

### The foot

- The count shows how many media files there are and how many are missing, or how many a search or filter leaves showing.
- Check rows and it shows how many you have selected.
- The menu beside the count acts on whatever is checked.
- The refresh button reads the library folders again.  You want it after copying files in yourself, and a new file that is not listed usually needs it.  Check too that its name follows the pattern in [Your Game Library](Your-Game-Library).

## One file

Select a row and the panel shows the file: its name, a button to copy it, its size and age, and for a picture its dimensions or for a video or sound its length.  Under that it says who uses it and its **Source**.  A video or sound plays in the panel.

A table that shows a different picture than the one you added is usually this case: a file named for that table beats the game's.  Look for a row with **Scope** **Table** for the same kind.  The one that loses reads **Unused**, with a **Used by** of 0.

A picture is shown at its size.  **Enlarge** opens it larger, where you can zoom with the mouse wheel, drag to move it, and turn it a quarter at a time.  The turn is for looking only, and the file is not changed.  A kind with pages, such as a flyer, steps through them with the arrows or the arrow keys, and the viewer counts the pages, with **Previous page** and **Next page**.

### Pages

A kind with pages shows its pages as a strip once it has two.  Each page is a card with its picture, its page number and five buttons:

| Button | What it does |
|---|---|
| **Enlarge** | Opens the viewer at that page. |
| **Replace** | Puts a file in place of that page. |
| **Remove** | Takes the page out after asking.  The pages after it move down a number, and for the game's own page every table without a file of its own loses it.  A page held under its default name, such as `flyer.png`, goes the same way when the game has no pages of its own. |
| **Move earlier** | Swaps it with the page before.  Gray on page 1. |
| **Move later** | Swaps it with the page after.  Gray on the last page. |

**Add Page**, after the last card, puts another picture after the last page.  It opens the same dialog that adds any media, which [Filling Media](Filling-Media) describes.  A kind with a single page has the same **Add Page** button without the strip.

## Changing files

The panel's buttons are **Replace…**, **Record** and **Remove**, with the buttons that move a file between the game and its tables beside them, and the menu beside the header buttons holds the rest.  The same menu is on a right-click on a row, and in the foot.  It acts on every checked row.

| Action | What it does |
|---|---|
| **Replace…** | Puts a file in the place of this one, and keeps the old one in [Backups](Backups) first.  On a row with no file it reads **Add…**, and on a mix **Add or Replace…**.  With several rows it walks them one at a time, each numbered, such as 2 of 7. |
| **Download Missing Media…** | Offered on rows with no file.  Asks first, then downloads from the online sources and makes pictures from the games' backglass files.  It never replaces a file you have.  [Filling Media](Filling-Media) covers the choice, including how the online lookup shows a game's files or a search for another game. |
| **Record Media…** | Captures the kind from the running game, where that kind can be recorded.  [Filling Media](Filling-Media) covers it. |
| **Match to VPS…** | Matches the file to its file on the Virtual Pinball Spreadsheet, so a later update can tell which one it is.  With several rows it goes through them one at a time, each numbered and titled with the game, with **Skip** and **Stop**.  A file that is matched already shows its match chosen, **Skip** keeps it, and **Clear Match** takes it back.  Gray until the game itself is matched, and the hint says to match the game first. |
| **Change Kind…** | Files the media under another kind that holds the same sort of file, such as a Score View picture as a Full DMD one.  <!-- confirm: game panel (lane A) is not merged yet.  Check this wording against what lands. -->  The dialog, **Change Kind for** and the file's name, shows the file and what the new kind already holds before anything moves.  **Move** stays gray until you pick a kind, and renames the file for it.  **Copy** makes a second file and leaves the first.  Where the game already has a file of the new kind, the dialog says so, and **Copy** or **Move** replaces it and keeps it in [Backups](Backups) first.  **Swap** takes the other file into the old kind and works only with **Move**.  A file at a shared default name, such as `wheel.png`, is filed under the game's own name.  **Undo** puts everything back.  You can also drag a file to another kind's slot on the game's page. |
| [**Rotate**](#rotate) | Offered on pictures and videos.  See below. |
| **Move to a Table…** or **Choose Tables…** | Offered on a file the whole game shares.  Gives the file to the tables you choose, so each plays it as its own.  See below. |
| **Move to Game** | Offered on a file named for one table.  Makes it the game's, so every table without a file of its own plays it.  See below. |
| [**Remove**](#remove) | Deletes the file after asking.  See below. |

**Download Missing Media…** is not offered when none of the rows you selected is missing a file, and **Match to VPS…** stays gray until you match the game on [Games](Games).  In a selection, files of a game that is not matched are left out of the walk.

### Replace keeps the old file

A file that takes the place of another goes through the same step whichever way it arrives: **Replace…**, a file dropped on the dialog, a picture chosen from a source, or a download.  The file it takes away is copied to [Backups](Backups) first, listed there with the reason **Replace**, and can be restored from there.  A slot with nothing in it keeps nothing, since there is nothing to take away.

### Move a file between the game and its tables

A picture, video or sound belongs to the game or to one table by its name.  These buttons change which, without you renaming anything.

- **Move to Game** is on a file named for one table.  The file becomes the game's, so every table without a file of its own plays it.
  - If the game already had a file of that kind, the new one takes its place and the old one is kept in Backups, with the reason **Move**.
  - The notice says every table without its own uses it, and names the tables that now play a different file.
- **Choose Tables…** is on a file the whole game shares.  It opens a dialog titled _Choose Tables for the Game_ and the kind, with the file at the top marked **This game** and a list headed **Used by**, a row for each table of the game.
  - A row is selected where the table plays the file now.  Select the tables that should have it and clear the others.
  - Under each table a line says what it will end up with, such as **Uses it now**, **Gets it as its own** or **Gets its own copy**.
  - A table that already has a file of its own says _Replaces its own_ with its size and date, and that the old one is kept in Backups.
  - A table that would be left with none says _Will have no_ and the kind, in a warning color.
  - **Save** stays gray until the choice changes, and while the choice would leave no table with the file, which is what **Remove** is for.
- **Move to a Table…** is the same button where the game has only one table to choose, since there is nothing to ask.  It moves the file at once and says where.

A table the game folder is named for is in the list, with a box you cannot change, because it plays the game's file under its own name.  Where there is no table to choose, the button is gray and says why when you hover it.  While a table of the game is playing, a notice says so and nothing moves.

![the Choose Tables for the Game Flyer dialog, with the flyer at the top marked This game and a row under Used by for each table of the game](images/move-to-a-table.png)

When it is done a notice says what moved, such as "Moved the flyer to" and the table, and carries **Undo**.  **Undo** puts every file back where it was.  Several files of one game at once, selected on this page, open one dialog titled for the number of files.  Files from two games cannot have their tables chosen together, and two table files of one kind cannot go to the game together.  The button is gray and says so.

### Rotate

Rotate is for cab pictures that arrive on their side.  Filter **Kind** to the cab, check them and choose **Rotate**, and keep the copies the first time.

**Rotate** has **Counter-Clockwise 90°**, **Clockwise 90°** and **180°**.  It asks how many files you are rotating and warns that videos are encoded again, which can cost a little quality.  A notice names the rows that hold nothing to turn, which are left out.  There are two answers:

- **Rotate and Keep Copies** is the default, and keeps the original of each file.
- **Rotate Without Copies** replaces it.

When it ends, the Manager says how many files were rotated and why any were skipped.  If nothing selected can be rotated, it asks you to select pictures or videos.  A file is skipped for one of these reasons:

- It is an animated picture, which cannot be rotated.
- FFmpeg is not available, or could not rotate the video, or took too long.  The Manager gives FFmpeg's reason.
- The file changed while it was being rotated, so it was left as it was.
- The file is not there, or is not part of the game's media.
- It is not a picture or a video.

### Remove

**Remove** asks first and says what happens next:

- For a file the game shares, every table without a file of its own loses it.
- For a table's own file, the table reverts to the file named for the folder, where there is one.
- Where something else will take over, the table shows that instead, and where nothing will, it has none.
- For a loose file, nothing reads it now.

<!-- confirm: game panel (lane A) is not merged yet.  Check this wording against what lands. -->
A removed file is kept in [Backups](Backups), and the notice says "A copy is kept in Backups" with **Undo**.  **Undo** refuses to put a file back over one added since.

With several rows it asks about all of them and says tables that used them go to the next file they can find, or without one, then lists the games and kinds.  Afterwards the Manager counts what it removed, or says there is nothing to remove at this level.  A failure gives the reason.

## From a game

A game's **Media** section on [Games](Games) shows the game's media as tiles.  The heading counts what the game has out of what it could have, and how many of those are borrowed from a stand-in.

- The tiles are laid out like the machine, two to a row and centered: the topper at the top, then the backglass, the score display, the DMDs, the playfield, then the playfield for a full-screen table.
  - A still and its video share a row.  Each tile keeps its own shape inside a box about 240 by 120, so a strip stays a strip.
  - The wheel, the cab, Table Audio and the other kinds that are not a screen come after a rule.
- A tile shows the picture, or plays the video when you hover it.  Table Audio, Launch Audio and the rule sheet show a symbol instead, and the two audio tiles are small squares.
- A dashed tile is empty.  A tile with a small cloud on it is empty and the spreadsheet holds a file for it.  The hover counts them.
- A tile with a mark in its corner says whose it is.  The mark is left off the ordinary case, **This game**, so only the exceptions show.
- A small dot on a tile means a table in the game uses something other than what the game shows.  The hover says how many.
- A tile with several pages says how many.
- **Won't play** marks a file that a device using this library's media cannot play.  The hover names the codec and each device, and says when a device last reported.  A device that is only paired, or that plays another library, is not counted.
- Hover a tile for its filename and whose it is.  Click it to open the same panel as on this page.  The enlarge button opens the picture or video larger.

A kind you switched off is not shown at all.

The **Media** view of the grid on [Games](Games) shows the same thing for the whole library, with a mark where the game has a kind.
