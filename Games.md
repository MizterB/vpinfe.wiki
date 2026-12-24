# Games

Games lists every pinball machine in your library, one row each.  It is where you rate a game, hide it from the frontend (the part you play on), see which pictures and videos it has and fix what is wrong with it.  It is the first page under **Library** in the left menu of the [Manager](The-Manager).

One row is one game, even when its folder holds several tables.  When the question is about a single `.vpx` file, use [Tables](Tables) instead.  [Your Game Library](Your-Game-Library) explains how a game folder is laid out.

A game can be matched to its entry on the Virtual Pinball Spreadsheet (VPS), the community's database of tables.  The match fills in the maker, year, type and themes and lets VPinFE look for media.

![the Games page with a game selected and its panel open](images/games-page.png)

The grid opens on **Details**, with **Game** pinned as the first column so a row never loses its name when you scroll right.  A library with no folder yet says to choose the one your tables are in, with **Add a Folder…** beside it.  A library with a folder and no games says "No games yet", with the page's add button and **Reload** beside it.

## Views

**View** picks the columns.  Each view has a one-line description under the picker.  The columns menu next to it, the sort and filter controls, and your own saved views work the same way on every grid, and [Grids and Panels](Grids-and-Panels) describes them once.

| View | What it answers | Columns after **Game** |
|---|---|---|
| [**Details**](#details) | What the game is, and your rating, tags and collections | **Table Count**, **VPS Match**, **Game Rating**, **Tags**, **Collections**, **Type**, **Game Themes**, **Manufacturer**, **Year** |
| [**Media**](#media-and-assets) | Which media each game has, and which is standing in | A column for each kind of media your library collects |
| [**Assets**](#media-and-assets) | Which supporting files each game holds | A column for each kind of supporting file |
| **No Tables** | Games waiting for a table, such as ones added from [Discovery](Discovery) | **Table Count**, **VPS Match**, **Type**, **Manufacturer**, **Year**, filtered to a count of 0 |
| **Unmatched** | Games with no match on VPS, so nothing is looked up for them | **VPS Match**, **Manufacturer**, **Year**, filtered to the unmatched |
| **Duplicates** | Games matched to a VPS entry that another game of yours is matched to as well | **Table Count**, **VPS Entry**, **Manufacturer**, **Year** |
| [**Frontend**](#frontend) | Whether the frontend offers each game, and the collections it is in | **Collections**, **Frontend**, **Community** |

After a drop makes several games, a **Just Added** view appears under **View** and holds them, described as "Added by the last Add".  It stays until the next add.  [Adding Tables](Adding-Tables) covers dropping several games.

### Details

- **Table Count** is how many `.vpx` files the game's folder holds.
- **VPS Match** reads **Matched** with a tick where the game has an entry on the spreadsheet, **Cleared** where you took the match off, and **Unmatched**, in amber, where it has none.
  - **How Matched** is off at first.  It reads **Auto-Matched** (from the folder name), **Matched on Import** or **Matched by You**, with **Unmatched** as its blank row.
  - **VPS Entry** reads **Shared**, in amber, where another game of yours is matched to the same entry, unless you marked the game **Not a Duplicate**.
- **Game Rating** is your own rating, 0 to 5 stars in half-star steps.  The stars are the control, so you rate in the cell.  A click sets the whole star.  A click on the last lit star makes it a half star, and the next click makes it whole again.  The panel also writes the rating beside the stars, such as 3 1/2, and the left and right arrow keys move it half a star.
- **Tags** and **Collections** are chips.  Drag a row from the **Game** column onto a collection to add the game to it.  [Tags](Tags) and [Collections](Collections) cover them.
- **Type** is solid state, electro-mechanical, mechanical or an original, and **Game Themes** is what the machine is about, from the spreadsheet.
- **Manufacturer** and **Type** filter by checkbox, listing the values your library holds and **Not recorded** for the games with none.  **Year** sorts and filters as a number, with games that have no year last.

A cell that names a problem is a shortcut.  Click **Unmatched**, **Hidden** or **Private** and the panel opens at the section where you change it.

### Frontend

**Frontend** reads **Hidden** where the game has no table left to offer, so the frontend leaves it out.  **Community** reads **Private** where you keep the game away from VPinPlay, the community service where players share ratings and plays, and any other community service.  Both are blank for the ordinary case.  Hover the word for the reason.

### Media and Assets

In **Media**, a cell tells you whether the game has that kind of media and whose it is.  A key over the grid shows the marks your library uses, and [Media](Media#whose-file-it-is) explains the four words behind them: **This table**, **This game**, **Stand-in** and **Missing**.

The filter on a media column offers those four.  Hover a cell to play a video, and click to enlarge a picture or video.

In **Assets**, a cell is checked where the game holds the file and blank where it does not.  The filter offers **Present** and **Missing**.  [Assets](Assets) covers what each kind is.

## Above and below the grid

A line above the grid appears when VPinFE could not read or write a game's folder, or a game is on an older format.  It says how many, such as "2 games are on an older format", and it goes away when none is left.  **Show** opens [Overview](Overview), where the same games are listed under **Needs You**, and the line counts only what Overview lists, so a check you turned off under **Choose Checks** is not in it.

The bar above the grid has **View**, **Search**, the count, **Columns**, **Reload** and the add button.

- The count shows how many games you have, or how many a search or filter leaves showing, and how many rows you have selected.
- With two or more selected the panel is about the selection, and the count offers **Show the selection in the panel**.  [Changing Many Tables](Changing-Many-Tables) covers that.
- The menu beside the count acts on whatever is selected.
- **Reload** reads the library folders again.  Press it after you change files yourself.

## What you can do to a game

Right-click a row, or open the menu in the foot or the panel.  Right-click inside a selection and the action applies to every selected row.  [Grids and Panels](Grids-and-Panels) covers the three menus.

| Action | What it does |
|---|---|
| **Play** | Starts the game on its default table.  One game at a time. |
| **Rate…** | Sets a rating for several games at once, so it is offered when two or more are selected.  One game is rated on its own page.  Pick the stars, then press **Apply**, which stays off until you pick.  **Undo** follows. |
| **Mark Private** and **Mark Not Private** | Keeps a game out of VPinPlay and any other community service, or includes it again.  Each has **Undo**. |
| **Match to VPS…** | Opens the match picker, below, for one game and then the next. |
| **Not a Duplicate** and **Not Duplicates** | On a game that shares a VPS entry on purpose, such as a separate game for each table.  Clears **Shared**, and the game leaves the **Duplicates** view.  Has **Undo**.  [Several Tables of One Game](Several-Tables-of-One-Game) covers it. |
| **Flag as a Duplicate** and **Flag as Duplicates** | Takes the mark off, so the game reads **Shared** again.  Has **Undo**. |
| **Auto-Match** | Matches each game again from its folder name and leaves a match you picked yourself alone.  It reports what it matched, what still needs a match and what it skipped because the folder cannot be written to. |
| **Move to the PinMAME Folder** | Moves the game's ROMs, scores and PinMAME settings into the library's shared PinMAME Folder.  It is offered where the library has one and the game has files to move.  A different file already there is never replaced: the move stops and names it.  Where the scores differ, **Use the shared scores** sends the game's own to Backups and keeps the shared ones.  It has **Undo**, which keeps any scores written since. |
| **Give this game its own copy** | Copies what the game reads from the PinMAME Folder into a folder of its own, so it then keeps its own scores.  With several games selected it reads **Give each its own copy**.  It has **Undo**. |
| **Download Missing Media…** | Fills in the media the game lacks from the community library.  [Filling Media](Filling-Media) covers it. |
| **Record Media…** | Records pictures and videos from the game running.  [Filling Media](Filling-Media) covers it. |
| **Send to Device…** | Sends the game to a mobile device.  [Playing on a Mobile Device](Playing-on-a-Mobile-Device) covers it. |
| **Back Up Now** | Copies the game's metadata file, the record of everything on its panel.  [Backups](Backups) lists the copies. |
| **Collections** | Lists the collections you used last.  A check beside one means every selected game is in it, and a count such as 2 of 3 means only some are.  Press a collection to add the games it lacks, or press its check, which reads **Remove** as you point at it, to take them out.  Both show a notice with **Undo**.  **Add to “{name}”** above it repeats your last collection in one press, **More Collections…** shows the rest and **New Collection…** makes one.  While the list shows a single collection, **Remove from “{name}”** takes the selected games out of it. |
| **Reset Game Play Record** | Clears the counters after asking.  The rating, favorite and tags stay, and the counters cannot be recovered.  It is there only for a game that holds a record. |

### Matching to the spreadsheet

A match is what fills the maker, year, type, themes and a game's online media, so the unmatched games are the first ones to fix.

1. Filter to **Unmatched**, or open that view.
2. Select the lot and choose **Auto-Match**.  A folder named like "Name (Maker Year)" matches on its own, and most of a library does.  The maker may leave off its company word, so "Spooky" finds a game VPS lists under Spooky Pinball, and "Williams" one under Williams Electronics.
3. For each one left over, choose **Match to VPS…**.
4. When the games are matched, open [Tables](Tables), choose the **No VPS Release Matched** view, select the tables and choose **Match to VPS…** to match each table to its release.  [Tables](Tables) says what matches on its own.

The picker names the game and the Virtual Pinball Spreadsheet.  Type a name, a maker or a year under **Search**, check the picture against your table, and press **Match to This**.  A link on each result opens its entry.  **Clear Match** says the game is not on VPS and stops it being asked about.  **Find Another** goes back to the search for a game that is already matched.  The picker also says how the current match arose: you picked it, or you cleared it, and what the auto-match was.

When you pick an entry, VPinFE asks whether to use the new entry's details, and lists each field as **New** or **Changed**, all checked.  Uncheck what you want to keep and press **Use Selected**.

## The panel

<!-- confirm: game panel (lane A) is not merged yet.  Check this wording against what lands. -->
The panel opens on the game.  The header names the game, or says it is not matched, and has **Play**.  Under it **Media** shows up to four of the game's images in a row, then **Game on VPS**, **Yours**, **Details**, **Tables** and **In the Frontend**.  Where the panel has the whole window, **Game on VPS** and **Yours** are one column and **Details**, **Tables** and **In the Frontend** the other.  Headings show a count, such as how many of the media kinds the game has, and how many are borrowed from another table's file.

A game's tab says each problem once.  A ROM missing from several sets, a folder that is away, a table that cannot be played or a base file gone from several patches is one notice with the tables named under it, not one per table.  A bulk action that fails on several games says so once, with the count and the reasons, rather than a message for each.

### Game

Under **VPS Match** the panel says where the game stands: **Not matched**, **Cleared** (you cleared it), **Not in VPS** or Unknown, and a line explaining which.  A matched game shows its entry as a card with the picture, the title, a link to it on VPS and a gray line of what tells it apart from other entries.  Under the card one row holds how the match was made and **Change Match…**.  On a game whose match you changed, **Go back to the auto-match** or **Go back to your earlier match** undoes it.

When the spreadsheet says something different from what the game holds, an amber block lists each field with your value and the one VPS has.  **Use What VPS Has** takes all of them at once.

**Name**, **Manufacturer**, **Year**, **Type** and **IPDB** are fields you type into.  Press Enter or leave the field to save, and Escape to cancel.  A saved field says **Saved** with **Undo** beside it for a few seconds.  A value you type is yours and shows over the spreadsheet's.  **Year** takes four digits and refuses more with "A year is four digits".

- A small amber mark beside a value means it differs from the spreadsheet's, and pressing it makes the field follow the spreadsheet again.
- **Themes** are read-only.
- **Folder** has a button to copy the path.
- **Backups** keeps copies of the game's metadata file: **Back Up Now** makes one and **Restore…** restores one.

Under **Frontend**, the **DOF event** field names the effect, solenoids and lights, that fires on any feedback hardware you have connected when this game is selected in the frontend.  Leave it empty and the field reads **Random**, so each selection picks a different event.  It takes a letter and a number, such as E905, within the range your DOF config holds, which the hint under the field gives.  On a device that runs the frontend, **Test** turns the event on until you press **Stop**.

### Yours

- **Game Rating**, 0 to 5 stars in half-star steps.
- **Favorite**, which the frontend can filter on.
- **Private**, which keeps the game out of community services whatever each player's sharing choice says.
- **Tags**, your own words such as "Two player".  Tags a community source attached are chips beside yours.

### Tables

The block headed **Tables** (**Table** for a game with one) lists each `.vpx` the game holds and marks the one the frontend plays.  [Tables](Tables) covers that block in full.  A game with none says so.

### History

**Last played** reads **Never** until the game has been played.  The number of times played reads 0 until then, and the play time says **None**.  Under a table the section is in two groups, **Game** and **Table**.

**High Scores** appears where a table has a ROM and a score file.  It shows the scores, headed with when they were read, and a chip headed **New** marks a score set in the latest game.  [Players and High Scores](Players-and-High-Scores) says how scores are read.

When it has no scores to show, it says why:

- There are none yet, because scores are saved as each game ends.
- VPinFE does not support that ROM's scores yet.
- It could not read them, and it gives the reason.

**Pictures** are the ones taken while the game was played.  [Pictures](Pictures) covers viewing, keeping, downloading and deleting them.

### Collections

Each row is a link to the collection and a chip saying why the game is in it: "Manually added", "Rule matched", or "Manually removed" where a rule would have matched and you took the game out.  The row's button removes it, or excludes a game a rule matched, and a removed game offers **Restore**.  **Add to Collection** lists every collection, with a check beside the ones the game is in.  Press a collection to add the game, or press its check to take it out.

### Media and Assets

**Media** is a tile for each kind, playing or showing its picture.

<!-- confirm: game panel (lane A) is not merged yet.  Check this wording against what lands. -->
Under the header it is one row of up to four of the game's images.  Each has an enlarge button for a closer look, and pressing the tile itself opens the file's own card.  An empty tile has a plus mark.  The count follows adding, removing, changing a kind and **Undo** without a reload.

**Media** and **Assets** open as one card with back and next buttons, so you can step through a game's files.  **Assets** lists the supporting files.  [Media](Media) and [Assets](Assets) cover what to do in each.

**Assets** has a section for each kind of file the library collects, in alphabetical order, with **Add…** in its heading and a row for each file the game holds.  A game can hold several of any kind: more than one ROM, or more than one PUP pack.  A file's card has **Add…**, **Replace…** and **Remove**, says whether the file is **This Game**'s or **This Table**'s, and for a ROM names the tables that read it.  [Assets](Assets) says how each works.

Select a file and its card has **Replace…**, **Remove** and, for a game with more than one table, a button that moves the file between the game and its tables.  **Move to Game** is on a file named for one table.  **Choose Tables…** is on a file every table shares, and opens a list of the tables with what each will end up with.  **Move to a Table…** is the same button where the game has only one table to choose, and moves the file at once.  The notice that follows has **Undo**.  [Media](Media) describes the dialog.

### Guides

A matched game lists the guides the spreadsheet knows, with yours beside them and any rule sheet kept in the game folder.  With more than one, drag the handle on a row to put them in your order, or press Space on it and use the arrow keys.  **Hide** keeps a spreadsheet guide out of the list, and a **Hidden** line with a count opens the ones you hid, each with **Unhide**.  **Remove** takes away one you added.

**Add a Guide…** opens a dialog for a link:

| Field | What goes in it |
|---|---|
| **Address** | The link, which must start with https://. |
| **Title** | What to call it. |
| **Kind** | **Tutorial**, **Rule Sheet** or **Manual**. |

## Questions that come up

- _A game is missing from the list._  Press **Reload**, then check the library folders under [Setup](Setup).
- _The year or maker is blank._  The game is probably unmatched.  Open **Unmatched** and match it.
- _Auto-Match skipped some._  Their folders cannot be written to, so VPinFE could not record a match there.
- _Auto-Match left some unmatched._  Their folder names did not match anything.  Search by name with **Match to VPS…**.
- _Mark Private is not offered._  Every game selected is already private.
- _A game is Hidden under Frontend._  Every table it holds is hidden or missing.  Offer one on [Tables](Tables), or add a table.
- _A game has no tables at all._  It is in **No Tables**.  Games added from [Discovery](Discovery) start there.

## Less common cases

- The line above the grid names games on an older format, games that are not in your library because VPinFE could not read their folder, and games it could not write.  A game with no table does not get a line here.  [Tables](Tables) has one, and the **No Tables** view is how you list them.
- If the Virtual Pinball Spreadsheet has never been downloaded, the match picker says so and there is nothing to match against yet.
- **Test** on the **DOF event** field says why it cannot turn the event on, for example that DOF is off or the config has not been downloaded.  If no board answers it says **No boards connected** and links to **DOF Setup**.
- Where **Clear NVRAM on Exit** is on for the table, **High Scores** says the saved scores are wiped when the table exits.  A game whose tables use more than one ROM lists each under its table.  Turning it on asks first, and says how many other games share the ROM, since their scores and settings go too.
