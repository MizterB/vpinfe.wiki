# Games

**Games** lists your library with one row per game, even when a game has several tables.  A game is a real machine in one folder, and [Your-Game-Library](Your-Game-Library) explains how a folder is laid out.  Use [Tables](Tables) when you want one row for each `.vpx` instead.

You come here with a question about a machine, not a file: "Which of my games have no match on the spreadsheet?", "What is this one rated?", "Which have I never played?", "Which are missing a backglass?"  The page answers each with a view, and every view is the same list with different columns.  Select a game and the panel on the right holds everything about it: its match, its details, what is yours, how it plays, its high scores, its collections, its media, its supporting files and its guides.

<!-- SCREENSHOT games-page.png | the Games page with a game selected and its panel open -->

The page has three parts: the grid on the left, the panel on the right for the row you select, and a foot under the grid with a count, the selection's menu and **Reload from Disk**.  When the library has no games yet, the page says "Games show up here once a folder of them is added under Settings › Library › Folders", with a **Reload from Disk** button beside it.

## The grid

### The bar

The bar, the columns menu, the sort and filter controls, your own views and the foot all work the way they do on [Tables](Tables), so that page has the full account.  What is particular to Games is below.

- **View** picks which columns the list shows.
- The button beside it is the columns menu, whose tooltip reads "Columns, and saving this view".
- **Search games** narrows the list to rows with the words you type in their columns.

### Views

| View | What it answers | Columns |
|---|---|---|
| **Game** | "What the game is, and your rating, tags and collections" | **Game**, **Table Count**, **Frontend**, **Community**, **Manufacturer**, **Year**, **Type**, **Game Themes**, **VPS Match**, **Game Rating**, **Tags** and **Collections** |
| **Media** | "Which media each game has, and which is standing in" | **Game**, then a column for each kind of media your library collects |
| **Assets** | "Which supporting files each game holds" | **Game**, then a column for each kind of supporting file |

The quoted lines are each view's own description, shown on hover.  **Game** is the first column of every view and stays on screen when you scroll right, so a row never loses its name.

### Every column

The columns below are those of the **Game** view, in the order they appear.  Hover a column header, or its name in the columns menu, for the tooltip given here.

| Column | What it shows | Tooltip |
|---|---|---|
| **Game** | The game's name with its picture, and under it a subtitle.  Drag a row from here onto a collection to add the game to it.  [Collections](Collections) covers them. | "The game, as your library names it" |
| **Table Count** | How many `.vpx` files the game's folder holds. | "How many table files this game folder holds" |
| **Frontend** | **Hidden** where the game has no table left to offer.  Blank for the ordinary case.  Hover the mark for the reason, "No table left to offer, so the frontend leaves it out". | "Hidden where the game has no table left to offer" |
| **Community** | **Private** where the game is never sent to a community service.  Blank for the ordinary case.  Hover the mark for "Never sent to VPinPlay or any community service". | "Private where the game is never sent to a community service" |
| **Manufacturer** | Who made the machine.  The filter lists the makers the library holds, as long as there are no more than sixty. | "Who made the game" |
| **Year** | The year the machine was released. | "The year the game was released" |
| **Type** | Solid state, electro-mechanical, mechanical, or an original.  The filter lists the types the library holds, and **Not recorded** for the games with none. | "Solid state, electro-mechanical, mechanical, or an original" |
| **Game Themes** | What the machine is about, taken from the spreadsheet. | "What the game is about, from VPS" |
| **VPS Match** | **Unmatched** where the game is not matched to an entry on the Virtual Pinball Spreadsheet, and blank where it is. | "Blank where the game is matched to a VPS entry" |
| **How Matched** | How the match was made.  Off at first.  The cell reads **Auto-matched** (from the folder name), **Matched on import** or **Matched by you**. | "How the match was made: from the folder name, on import, or by you" |
| **Game Rating** | Your 0 to 5 stars for the game.  The stars are the control, so you rate in the cell. | "Your rating for the game, 0 to 5" |
| **Tags** | Your own words for the game, as chips.  [Tags](Tags) covers them. | "Your own words for the game" |
| **Collections** | The collections the game is in, as chips. | "The collections this game is in, added by hand or matched by rule" |

Click **Unmatched**, **Hidden** or **Private** in a cell and the panel opens at the section where you change it, since that is where the answer is.

### The Media view

A cell in the **Media** view answers two questions: does the game have this kind of media, and whose is it.  The mark says which:

- A solid mark means a file named for one table, and only that table uses it.  Hover says "A file named for this table, and only it uses it".
- A hollow mark means a file the whole game shares.  Hover says "A file the whole game shares".
- A mark of its own means something else is filling the slot.  Hover says "Something else is filling this slot".  [Media](Media) explains what can stand in for what.
- A dashed mark means nothing is there.

A key over the grid shows the marks your library has, each with its hover.  The tooltip of every column is "Which {label} shows, and whose", for instance which backglass picture shows.

The filter on a media column offers **This table**, **All tables**, **Stand-in** and **Missing**.  Hover a cell to play a video, and click it to enlarge the picture or video.

### The Assets view

A cell in the **Assets** view is a tick where the game holds the file, and blank where it does not.  The tooltip of every column is "Has the {label} file", and the filter offers **Present** and **Missing**.  [Assets](Assets) covers what each kind is and where it lives.

### The foot

- The count reads "{count} games" when nothing is filtered, and "{shown} of {count} games" when a search or a filter hides some.
- Tick rows and it reads "{picked} of {shown} selected".  With two or more ticked, the panel is about the selection and the count offers **Show the selection in the panel**.  [Changing-Many-Tables](Changing-Many-Tables) covers it.
- The menu beside the count, "Actions for the selected games", acts on whatever is ticked.
- **Reload from Disk** reads the library folders again, with the hint "Read the library folders again".  Press it after you change files by hand.

### Sort, filter and arrange

Click a header to sort, the funnel on a header to filter, and drag a header to move its column.  Right-click a header for **Pin Left** and **Hide Column**.  Each view keeps its own arrangement.  [Tables](Tables) describes all of these, and the columns menu's **Save As…**, **Revert**, **Name and Description…**, **Delete View**, **Thumbnail Settings…** and **Show {group} As**.

## The menu

Right-click a row for its menu.  Right-click inside a selection and it acts on every ticked row.  The same actions are in the foot's selection menu and in the panel's menu.

| Action | What it does |
|---|---|
| **Launch** | Starts the game on its default table.  Offered one game at a time.  The Console says "Launching {name}", and "Could not launch" with the reason when it fails. |
| **Rate...** | Opens a dialog titled "Rate {count} game" or "Rate {count} games" with stars.  Pick a rating and the Console says "{count} game rated {value} of 5", with **Undo**. |
| **Mark Private** | Keeps the game out of VPinPlay and any other community service.  The Console says "{count} game marked Private", with **Undo**.  Offered unless every game is already private. |
| **Mark Not Private** | Puts it back.  The Console says "{count} game marked Not Private", with **Undo**.  Offered where any game is private.  When a write fails it says "Could not save it". |
| **Match to VPS...** | Opens the match picker, below, for one game at a time and then the next. |
| **Auto-Match** | Matches each game again from its folder name.  A match you picked yourself stays.  The Console reports what it did: "Matched 12 games", "3 still need a match", and "2 games skipped, their folders cannot be written to", joined into one line.  If nothing changed it says "Nothing changed", and if it fails it says "Could not auto-match". |
| **Get Missing Media...** | Fills in the media the game lacks from the community library.  [Filling-Media](Filling-Media) covers it. |
| **Record Media...** | Records pictures and videos from the game running.  The dialog is titled "Record Media for “{name}”", or "Record Media for 3 Games".  [Filling-Media](Filling-Media) covers it. |
| **Send to Device...** | Sends the game to a mobile device.  [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) covers it. |
| **Back Up Now** | Takes a copy of the game's `.info` file, the record of everything on its panel.  [Backups](Backups) lists them. |
| **Add to Collection** | Opens the list of your collections and puts the game in the one you pick. |
| **Reset Play Record** | Offered only where a game holds a record.  Asks "Reset this game's play record?", or "Reset the play record of {count} games?", and says "Its rating, favorite and tags are kept. The counters cannot be recovered."  Then "Play record reset". |

### Matching to the spreadsheet

**Match to VPS...** opens a dialog titled "Match “{name}” to Virtual Pinball Spreadsheet".  A match is what fills the maker, year, type, themes and media, so fix unmatched games first.

- Type under **Search** a name, a maker or a year.  The box hints "Type a name, a maker or a year".
- The count reads "{count} found".  Each result shows its picture, or "No picture on VPS" where there is none.  A link opens the entry on the spreadsheet, with the tooltip "Open this entry in the Visual Pinball Spreadsheet".
- Press **Match to This** on the right one.  The Console says "1 match set", or "{count} matches set" if several games were picked.  If it fails it says "Could not set that match".
- With no result the list says "Nothing in VPS matches “{said}”".  If the spreadsheet has never been downloaded it says "VPS has not been downloaded yet".
- **Clear Match** says the game is in no catalog, which stops it asking.
- **Find Another** returns to the search for a game that is already matched.

The dialog also says how the match arose, so you know what is safe to change:

- "You picked this. The auto-match was {name}."
- "You picked this. Your earlier match was {name}."
- "You cleared the match. The auto-match was {name}."
- "You cleared the match. Your earlier match was {name}."

When you pick a match, VPinFE asks "Use the new entry's details?" and lists each field under **New** or **Changed**, all ticked.  Untick what you want to keep, and press **Use Selected**.

## The panel

Select a game and its panel has these sections.  The header names the game.  A game with no match is headed "Game - not matched".

- **Game**: the match to the Virtual Pinball Spreadsheet, the details, the folder, backups, what is yours and which table the frontend plays.
- **Play**: when you last played, how often and for how long, with the game's high scores and its pictures.
- **Collections**: the collections the game is in.
- **Media**: a tile for each kind.
- **Assets**: the supporting files.
- **Guides**: links to guides for the machine.

Where a section has a count, it is in the heading: "Media (4/9)", or "Media (4/9, 2 borrowed)" where some come from another table's file, "Assets (3)", "Collections (2)" and "Guides (5)".

### Match

Under **VPS Match**, the panel states where the game stands: **Not matched**, **No match** (you cleared it), **Not in VPS** or Unknown.  A line explains it, for instance "You cleared the match, so VPinFE leaves this game unmatched" or "VPS lists no game this one is matched to".  A matched game shows the entry, with a link to its page, and a chip for who matched it: **Matched by you**, **Matched on import**, or **Auto-matched** from a folder named like "Name (Maker Year)".

**Change Match** opens the picker described above.  A game with no match shows **Match to VPS** instead.  On a game whose match you have changed, **Go back to the auto-match** or **Go back to your earlier match** undoes it.

When the spreadsheet says something different from what the game holds, an amber block headed "The spreadsheet says something different" lists each field with your value, an arrow and the spreadsheet's.  **Use What the Spreadsheet Says** takes all of them at once, because a year from one machine beside a maker from another would describe no machine at all.

### Details

**Name**, **Manufacturer**, **Year**, **Type** and **IPDB** are fields you type into in place.  Press Enter or leave the field to save, and Escape to cancel.  What the spreadsheet says is shown until you type, and a value you type is yours and shows over it.

A small amber mark beside a value means it differs from the spreadsheet's.  Its tooltip reads "Revert to {value} - from {source}".  Press it and the field follows the spreadsheet again.  Typing the spreadsheet's own value back does the same.

**Themes** are read-only.  The link beside **IPDB** opens the machine's page on the Internet Pinball Database.  **Folder** has a button to copy the path.  **Backups** keeps copies of the game's `.info` file.  **Back Up Now** takes one, **Restore...** puts one back, and [Backups](Backups) lists them all.

### Yours

- **Game Rating** is your own, from 0 to 5 stars.
- **Favorite** marks the game.  The frontend can filter on favorites.
- **Private** keeps the game out of VPinPlay and any other community service, whatever each player's sharing choice says.
- **Tags** are your own words for a game, such as "Two player".  Tags the community sources attach are drawn as chips beside yours.  [Tags](Tags) has them in full.

### Frontend

The "DOF Event" field names the effect, solenoids and lights, that fires on the cabinet when this game is selected in the frontend.  Empty uses the default effect.

### A game's tables

Under **Table**, or **Tables** where there are several, the panel lists each `.vpx` the game holds, with a mark on the one the frontend plays.  [Tables](Tables) covers that block in full: the default mark, **Locked** and **Automatic**, the buttons on each row, **Add Table…**, and which release each table is.

### Play

For a game, this section shows the game's own record: **Last played**, with how long ago or **Never**, the number of times played or **Never**, and the play time in seconds, minutes or hours, or **None**.  Under a table the section is in two groups, headed **Game** and **Table**.

**High Scores**, where a table has a ROM and a score file, reads one of these:

- "None yet", with "Saved as each game ends".
- "VPinFE can't read this game's high scores yet", with "The community score map has no entry for the ROM {rom}".
- "Couldn't read the high scores", with the reason.
- The scores, headed "Read just now", or "Read after the last game - {when}" or "Read after the last game".
- "Cleared when the table exits", when **Clear NVRAM on Exit** is on for the table.

When a game's tables use more than one ROM, each list is headed 'From "{table}"'.  A row has an optional rank, the player's initials and the score.  A chip headed **New** marks a score set in the latest game, with the tooltip "New after the game on {day}".

**Pictures** are the pictures taken while the game was played, as tiles with the date taken and the size.  Where they come from more than one table, each tile names its table.  Delete one and the Console says "Picture deleted", with **Undo**.  If they cannot be read it says "Couldn't read the pictures".

### Collections

Heading "Collections ({count})".  Each row is a link to the collection and a chip saying why the game is in it:

- "Manually added": you put it there.
- "Rule matched": a rule the collection holds picked it.
- "Manually removed": a rule would have matched, and you took it out.

The row's button is "Remove from this collection", or the same for excluding a game a rule matched.  A removed game offers **Put Back**, with the tooltip "Put back in “{name}”".  A game in none says "In no collections yet".  **Add to Collection** adds it to one.

### Media and Assets

**Media** has a tile for each kind of media, playing or showing its picture, and **Assets** lists the supporting files.  [Media](Media) and [Assets](Assets) cover what to do in each.

### Guides

Heading "Guides ({count})".  A matched game lists the guides the spreadsheet knows, and your own beside them.  Each is a link with its source and its makers underneath.  A rule sheet kept in the game folder is listed as "In the game folder".  With more than one, each row has a handle: drag it to put the guides in your order, or press Space on it and use the arrow keys.  The tooltip says "Drag to move, or press Space and use the arrow keys".

- **Hide** on a guide the spreadsheet lists keeps it out of the list.  "Hidden ({count})" opens the ones you hid, each with **Unhide**, whose tooltip is "Shows this guide again".
- **Remove** on a guide you added takes it away.
- A game with none says "No tutorials or rule sheets for this game".

**Add a Guide...** has the tooltip "Opens a place to add a link to a guide".  It opens a dialog titled "Add a guide to “{name}”":

| Field | What goes in it |
|---|---|
| **Address** | The link, which must start with https://.  Otherwise the field says "An address that starts with https://". |
| **Title** | What to call it. |
| **Kind** | **Tutorial**, **Rule Sheet** or **Manual**. |

Press **Add** to save it.

## Jobs people do here

To fix unmatched games, filter **VPS Match** to the unmatched, select them all and choose **Auto-Match**.  Open each one left over and use **Match to VPS...**.

To see when one game was last played, open its **Play** section.

To find the games with no backglass, switch **View** to **Media** and filter that column to **Missing**.

To rate a lot at once, tick them and choose **Rate...**.  **Undo** on the notice puts every rating back.

To keep a game out of the frontend, hide its tables on [Tables](Tables).  The **Frontend** column then says **Hidden**.

To keep a game out of community services, switch **Private** on in **Yours**, or choose **Mark Private** for a batch.

To put a game in a collection, drag it from the first column onto a collection, or choose **Add to Collection**.

## When something looks wrong

- A game is missing from the list.  Press **Reload from Disk**, and check the library folders on [Setup](Setup).
- The year or maker is blank.  The game is probably unmatched.  Open it and use **Match to VPS...**.
- A field in **Details** shows an amber mark.  It differs from the spreadsheet.  Press the mark to follow the spreadsheet again, or leave your value.
- **Auto-Match** says games were skipped.  Their folders cannot be written to, so VPinFE could not record a match there.
- **Auto-Match** left some unmatched.  Their folder names did not match anything.  Use **Match to VPS...** and search by name.
- The picker says "VPS has not been downloaded yet".  There is nothing to match against until the spreadsheet is downloaded.
- **Mark Private** is not offered.  Every game selected is already private.
- A game says **Hidden** in **Frontend**.  Every table it holds is hidden or gone.  Offer one on [Tables](Tables).
