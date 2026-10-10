# Tables

**Tables** lists every table in your library, one row each.  Most are a `.vpx` file in a game's folder.  A game with a desktop build and a VR build has two rows here and one on [Games](Games).  Use this page for what a table needs to run, whether a newer version is out, which program plays it, or which file a game starts when it has several.

You come here with a question about a file, not a game: "Which of these is the one that plays?", "Which tables have a newer version?", "Which ones run on FlexDMD?", "Which launcher is this on?"  The page answers each with a view, and every view is the same list with different columns.

<!-- SCREENSHOT tables-page.png | the Tables page with a table selected and its Table section open -->

The page has three parts: the grid on the left, the panel on the right for the row you select, and a foot under the grid with a count, the selection's menu and **Reload from Disk**.  When the library has no tables yet, the page says that tables will show up once a folder is added and links to the Folders page, which [Your-Game-Library](Your-Game-Library) covers.

## The grid

### The bar

- **View** picks which columns the list shows.  The views are below.
- The button beside it is the columns menu, whose tooltip reads "Columns, and saving this view".  It is described under _Your own views_.
- **Search tables** narrows the list to rows with the words you type in their columns.

### Views

| View | Columns | What it answers |
|---|---|---|
| **Table File** | **Table**, **Game Rating**, **Table Rating**, **Default Table**, **Hidden**, **File** | "What the file is, and which table a game offers" |
| **Launch** | **Table**, **File**, **Launcher**, **Settings**, **ROM**, **ROM State**, **Default Table**, **Hidden**, **Missing** | "What each table needs to run, and whether it is offered" |
| **Features** | **Table**, and a column each for nFozzy, Fleep, SSF, LUT, Scorbit, FastFlips and FlexDMD | "What each table's script uses" |
| **Updates** | **Table**, **Version**, **On VPS**, **Default Table**, **Hidden**, **File**, only the rows where **Update** is **Newer on VPS** | "Tables with a newer version out on VPS" |
| **Assets** | **Table**, **ROM**, **ROM State**, and a column for each kind of file a table can hold of its own | "Which files a table has of its own, and which it takes from the game" |

The quoted lines are each view's own description, shown on hover.  **Table** is the first column of every view and stays on screen when you scroll right, so a row never loses the name of its game.

### Every column

The columns are in groups, and the columns menu lists them under those headings: **Game**, **Table**, **In this library**, **Assets** and **Features**.  Hover a column header, or its name in the columns menu, for the tooltip given here.

**Game**

| Column | What it shows | Tooltip |
|---|---|---|
| **Table** | The game's name with its picture, and under it the table: its version and author, or its filename when it has neither.  Drag a row from here onto a collection to add the table to it.  [Collections](Collections) covers them. | "The game this table is of" |
| **Game Rating** | Your 0 to 5 stars for the game.  The stars are the control, so you rate in the cell. | "Your rating for the game, 0 to 5" |

**Table**

| Column | What it shows | Tooltip |
|---|---|---|
| **Version** | The version the table's author gave it. | "The table's version, as its author set it" |
| **On VPS** | The version the Virtual Pinball Spreadsheet lists for the release this table is matched to.  Blank when it is not matched. | "The version VPS lists for the release this table is matched to" |
| **Update** | **Newer on VPS** where the spreadsheet lists a newer version, and blank where it does not or where the table is not matched.  The filter offers **Newer on VPS** and **None known**. | "Whether VPS lists a newer version of this table" |
| **Mod of** | What the table's release is a mod of, as the spreadsheet records it.  Blank where it knows of none.  The filter offers **Mod** and **None known**. | "What this table's release is a mod of, as VPS records it" |
| **Author** | Who built the table. | "Who built this table" |
| **ROM** | The PinMAME ROM the table uses. | "The PinMAME ROM this table uses" |
| **ROM State** | **Installed**, **Not installed** or **Unknown**.  **Unknown** is where VPinFE cannot check, which needs a Visual Pinball X chosen in [Setup](Setup).  A table that names no ROM holds nothing here. | "Whether the ROM this table uses is installed" |
| **Launcher** | The program that plays the file.  A dot beside the name means this table chose its launcher rather than following the default.  An amber dot means the launcher it chose is switched off, and the tooltip says so. | "Which launcher plays this file" |
| **Settings** | A count of what the table's settings file changes for it: "1 of its own" or "{count} of its own", and "1 from This Game" or "{count} from This Game" where the game sets them.  The filter keeps **Has Settings of Its Own**, **Point of View**, **From This Game** or **Same as All Tables**. | "What this table sets differently from all tables, itself or through its game" |
| **Own Settings** | The settings this table sets itself, one chip each.  Off at first. | "Which settings this table sets differently from all tables" |
| **Table Rating** | Your 0 to 5 stars for this table alone.  The stars are the control. | "Your rating for this table, 0 to 5" |
| **Tags** | Your own words for this table, apart from its game's. | "Your own words for this table, apart from its game's" |
| **File** | The table file itself.  Last and widest, because the part that tells two tables of one game apart sits at its end. | "The table file itself" |

**In this library**

| Column | What it shows | Tooltip |
|---|---|---|
| **Default Table** | **Automatic** on the table the frontend plays because it is the newest you added, and **Locked** on one you chose to keep.  A game with one table has nothing to say here, and the cell is blank.  The filter offers **Automatic**, **Locked** and **Not the default**. | "Which table the frontend offers when it can show only one" |
| **Hidden** | Ticked where the frontend does not offer the table.  The filter reads **Hidden** and **Offered**. | "Ticked where the frontend does not offer this table" |
| **Missing** | Ticked where the file is not on disk.  The filter reads **Missing** and **Present**. | "Ticked where the file is not on disk" |

**Assets**, in the **Assets** view and the columns menu, has a column for each kind of file a table can hold of its own: **B2S** (the backglass file), **Table INI**, **Table Script**, **Point of View** and **Score View Layout**.  Only the kinds your library collects are listed.  Each has the tooltip "Its own {label}, or the game's" and answers with a mark:

- A solid mark means a file named for this table, and only this table uses it.
- A hollow mark means a file the whole game shares.
- No mark means the table has none.

The filter offers each in the legend's own words: **This table**, **All tables**, **Stand-in** and **Missing**.  [Assets](Assets) covers what each kind is and where it lives.

**Features** has one column for each of nFozzy, Fleep, SSF, LUT, Scorbit, FastFlips and FlexDMD, with the tooltip "Script uses {label}".  A tick means the script uses it, no mark means it does not, and a third mark means nothing has read that table's script yet.  The **Features** view shows a key over the grid with the states your library has, **In the script**, **Not used** and **Not parsed yet**, each with a hover that explains it, "The script uses it", "The script does not use it" and "Nothing has read this table's script".  The filter offers the same three words.

A table is unread only between being found and the scan reaching it, so on a settled library every row is ticked or blank.

### Sort, filter and arrange

- Click a header to sort.  Click again to reverse.
- The funnel on a header filters by that column.  A column of states offers them as a list with a **Filter this list** box, a text column takes what you type, and a list column such as **Tags** filters by the chips it holds.  Filters from several columns combine.
- Right-click a header for **Pin Left** or **Unpin**, and **Hide Column**.  When there is no room to pin another, **Pin Left** is dimmed with "Not enough room to pin this column".
- Drag a header to move a column and its edge to resize it.  Pinned, hidden, ordered and resized columns are kept for each view, so **Launch** and **Features** each remember their own arrangement.
- Clicking a cell in **Settings** or **Own Settings** opens the panel at **Settings**, since that is where the answer is.

### Your own views

The columns menu is where a view is made:

- **Save As…** keeps what you see, the columns, their order, the sort and the filters, as a view of your own.  The dialog is titled "Save this view as" and asks for a **Name** and a **Description**, whose hint reads "What is this view for?".  A name is required.  Saving over a name you already used replaces that view.  The Console says "Saved the view “{name}”".
- **Revert** appears once the screen has drifted from the view you picked, and puts it back.
- **Name and Description…** renames a view of your own and changes its description.  The built-in views cannot be renamed.
- **Delete View** removes a view of your own.  It appears when the view is yours and unchanged, and the built-in ones cannot be deleted.
- **Thumbnail Settings…** opens the Console setting that decides how the picture in the first column is drawn.
- **Show {group} As** appears for a group of columns that can be drawn more than one way.  Choose among **Ticks**, **Thumbnails**, **State** and **Chips**, wherever the group offers them.
- A tick for each column, under the group headings, shows or hides it.

A view saved with a column this library no longer has says "{name} was saved with columns this library no longer has, so the grid is unchanged".

### The foot

- The count reads "{count} tables in {games} games" when nothing is filtered, and "{shown} of {count} tables" when a search or a filter hides some.
- Tick rows and it reads "{picked} of {shown} selected".  With two or more ticked, the panel is about the selection and the count offers **Show the selection in the panel**.  [Changing-Many-Tables](Changing-Many-Tables) covers it.
- The menu beside the count, "Actions for the selected tables", acts on whatever is ticked.
- **Check Scripts** asks the community whether it has a script fix for your tables, as _Script fixes_ below describes.
- **Reload from Disk** reads the library folders again.  See [The-Console](The-Console) for what it reports.

## The menu

Right-click a row for its menu.  Right-click inside a selection and it acts on every ticked row.  The same actions are in the foot's selection menu and in the panel's menu.  The menu's heading is the game and the table.

| Action | What it does |
|---|---|
| **Make Default** | Makes this table the one its game offers when the game has several, and says "{game} now plays {table}."  Offered on a table that is not the default.  It is not offered on a table that is hidden or whose file is gone: the panel gives the reason, "Hidden, so it cannot be the default" or "Not on disk, so it cannot be the default".  With several rows ticked it is dimmed, with the hint "One at a time". |
| **Lock to this table** | On the default table of a game that has more than one.  Keeps a table you add later from taking its place, and says "Locked to {table}". |
| **Unlock: VPinFE picks the newest** | On a locked default.  The game follows the newest table again.  When that moves the default, the item names the table, "Unlock: VPinFE picks the newest, {table}", and the result says "Unlocked. {game} now plays {table}." |
| **Hide** | Leaves the table out of the frontend, collections and the Remote.  The file stays on disk.  Hiding the default hands the game to another table, "Hidden. {game} now plays {table}.", and hiding a locked default also unlocks it, "Hidden and unlocked. {game} now plays {table}."  Hiding the last table a game offers says "Hidden. {game} has no other table to offer, so the frontend leaves it out."  Several at once say "{count} tables hidden".  It has **Undo**. |
| **Unhide** | Offers the table again, "Offered." or "Offered. {game} now plays {table}." where it becomes the default.  Several say "{count} tables unhidden".  It has **Undo**. |
| **Extract Script** | Saves the table's script as a `.vbs` beside it, and the table then runs that file, so you can patch it.  It says "Extracted - the table now runs the .vbs".  Offered unless every row already runs its own.  A published fix arrives as the same kind of file, as _Script fixes_ below describes. |
| **Delete Script** | Removes that `.vbs`.  It asks "Delete the script beside this table?", lists the files, and warns "The table goes back to the script inside its .vpx. Anything the sidecar held - a patch, an edit - goes with it."  When the file is one the folder shares, it warns "Every table without its own .vbs loses it, and any patch or edit it holds."  Afterwards the table runs the script inside its `.vpx`.  Offered where a row runs its own. |
| **Reset Play Record** | Clears the table's plays.  It asks "Reset this table's play record?" and says "Its rating and tags are kept, and the game's own record is not touched. The counters cannot be recovered."  Then "Play record reset".  Offered where a table holds a record. |
| **Reset game's play record** | Clears the game's record instead, with "Its rating, favorite and tags are kept. The counters cannot be recovered." |
| **Forget** | Drops the record of a table the game folder does not hold: one with no file, one that is only an ID, or one whose file lives outside the game folder.  It asks "Forget this table?" and says what goes: "Its record goes. The file stays where it is." for a table that points elsewhere, "Its record goes. It never had a file, so nothing on disk changes." for one that is an ID, and for a missing one that no file is deleted and that putting the `.vpx` back returns it as a new table.  A table with patches made from it also lists "Made from it: {names}".  Then "Table forgotten". |
| **Record Media...** | Records pictures and videos from the table running.  [Filling-Media](Filling-Media) covers it. |
| **Add to Collection** | Opens the list of your collections and puts the table in the one you pick. |

When a write fails the Console says what failed and why, for example "Could not change it", "Could not save", "Could not extract the script", "Could not delete the script" or "Could not forget it".

## Script fixes

The community publishes script fixes that let a table run under Standalone.  A fix is a `.vbs` that the launcher runs in place of the script the table ships with, the same kind of file **Extract Script** makes.  VPinFE matches a fix to the script a table really runs and not to its name, because one script appears under many filenames and a fix is correct only for the bytes it was built against.

The index is matched against one table of each game, the one the game starts, which is its **Default Table**.  A table whose script nothing has read yet has nothing to match, so it is not counted as checked.

### Check Scripts

**Check Scripts** is in the foot, beside the count.  Hover it for "Asks the community index whether it has script fixes for these tables".  Nothing is asked until you press it, because it is a request to another server.  It says one of three things:

- _Fixes are published._  A notice appears above the grid, such as "3 of 40 can take a published fix: Attack from Mars, Medieval Madness, Twilight Zone".  It names the first three by their folder names, and "and more" follows them when more than three can take a fix.  The notice has **Show** and **Fetch**.
- _Nothing matches._  A message says "Nothing published matches your tables (40 checked)", with ", and 2 already run one" after the count where tables already run a `.vbs`.
- _The index is not reachable._  A warning says "The index could not be reached, so nothing has been checked".  That is not the same as nothing to do, because no table was looked at.  Press **Check Scripts** again when you are online.

The notice stays above the grid each time you open Tables, until a fetch begins or you reload the Console in your browser.

A table that runs a `.vbs` of its own is left alone: a fix is never written over a file that is already there.  To take a fix for such a table, use **Delete Script** on it, then press **Check Scripts** again.

### Show

**Show** on the notice opens Tables on the tables that have a fix.  Hover it for "Opens Tables on the ones with a fix".  The grid is narrowed with the **Script Fix** column set to **Has a Fix**, with one row for each game: its default table.  Clear the filter on that column to see the whole list again.

When none of the folders the index named is in the library any more, no grid opens and the Console says "Those tables are gone from the library".

**Script Fix** is a column like any other, in the columns menu under **Table**, so you can show it on any visit.  The cell holds **Has a Fix** on a table the index has a fix for and is blank on the rest, and the filter offers **Has a Fix**.  Its tooltip is "The community index has a fix for what this table runs".  It is filled from the last check, so it is blank until somebody has pressed **Check Scripts**.

### Fetch

**Fetch** asks first: "Fetch fixes for 3 tables?" or, for one, "Fetch fixes for 1 table?"  Under it the dialog says "Each one lands as a .vbs beside the table it is for, and the launcher runs it instead of the script the table ships with. A table that already has one is left alone."  **Fetch** confirms.  The Console says "Fetching under way" and the work runs as a job named **Table Script Fixes** in [Jobs](Jobs).  It fetches for the games the check offered and no others.  A game whose folder cannot be written is skipped, and the job says "1 game skipped, its folder cannot be written to" or "{count} games skipped, their folders cannot be written to".  If the fetch cannot start, the Console says "Could not fetch the fixes" with the reason.

Once a fetch begins, the Console forgets the answer of the check, because the offers no longer say what is left.  The notice and the Overview row go until the next time you press **Check Scripts**.  Each fixed table then runs a `.vbs`, and **Delete Script** on it puts the table back on the script inside its `.vpx`.

### On Overview

[Overview](Overview) has a **Table Script Fixes** row under **Needs You**, between **Newer on VPS** and **Recordings to Review**.  It counts the tables the last check found a fix for, in tables.  Hover its name for "The community has published script fixes for these tables".  A click opens Tables on those tables, as **Show** does, and the icon at its end is **Fetch**, with the same question first.  **Dismiss** in its menu sets it aside, and says under it "Comes back when another table has a fix published".

The row does not draw until someone has pressed **Check Scripts**, and it does not draw when the last check could not reach the index.  A row you have set aside stays set aside through both.

## The panel

Select a table and the panel gains two sections beside the ones of its game: **Table** and **Settings**.  The game's sections stay, and the header says which game you are in and which table.

### A game's tables

In the panel of a game, the block headed "Tables (2)" lists every table the game holds.  A game with one table is headed "Table", with no count.  A game with none says "No tables yet".  Each table is a row:

- A round mark at the left says which table the game offers.  A filled mark is the one it offers.  Hover it for the reason, "The table this game offers", or, where VPinFE chose it, "The newest table you added. Lock it to keep it.".  An empty mark on another table is a button: click it and the Console says "{game} now plays {table}.".  A table that cannot be the default shows the mark dimmed, with the reason as its tooltip: "Not on disk, so it cannot be the default" or "Hidden, so it cannot be the default".
- The table's name, and after it only what tells two rows apart, such as the version and the author.  Where two rows match on both, the filename is added.  The table the rest of the panel is about is drawn in bolder type.
- A padlock and **Locked** on the default when you chose it ("Stays on this table if the game's default changes").  Where VPinFE picked it, the grid uses the word **Automatic**.
- A chip for each exception, and none for the ordinary case.  **Missing** with "Not on disk since {value}" when the file is gone.  **Hidden** when the table is hidden, with its reason: "Kept out of the frontend, collections and the Remote. The file stays on disk.", or "The only table this game offers, so the game leaves the frontend with it" when it is the last one.  The name of its launcher, when it is not the one most of the game's tables use.
- Under it, in quiet type, the release it is matched to: the version and up to three authors, then "Mod of" and what the mod is based on.  A mod of a table the library holds is a link to that table.  One it does not hold says **Missing** with "Not in this library" and a link to open the release on VPS.  A release the spreadsheet has dropped reads "A table the spreadsheet no longer lists".

At the right of a row are its buttons:

| Button | What it does |
|---|---|
| Padlock | On the default only.  Hover says "Lock to this table".  Locking says "Locked to {table}".  A locked default shows "Unlock: VPinFE picks the newest" instead, and unlocking says "Unlocked", or "Unlocked. {game} now plays {table}." when the newest was a different table.  A game with one table has nothing to lock. |
| Link | Opens the release picker, below.  Its tooltip is "Which release this is".  It is dimmed with "Match the game to VPS first, then its releases can be named" while the game has no match. |
| Play | Starts this table, whichever the default is.  Its tooltip is **Play This Table**.  It is dimmed while the file is gone.  A failure says "Could not launch" with the reason. |
| Copy | Only on a table that plays from a place outside the game folder.  Asks "Copy this table into the game?", and its detail says "It is copied, not moved - whatever else uses that file keeps it. Afterwards this game plays its own copy and no longer needs the place it came from."  The button is **Copy it in**, and it says "Copied in". |
| Forget | Only on a table that is gone, has no file, or plays from outside the folder.  Asks "Forget this table?" and names the table.  If other tables were made from it, it adds "Made from it: {names}".  The detail depends on the case.  A table gone from the folder says "Its record goes; no file is deleted, because there is none. Put the .vpx back and refresh and it returns as a new table."  One with no file says "Its record goes. It never had a file, so nothing on disk changes."  One played from elsewhere says "Its record goes. The file stays where it is."  It says "Table forgotten" afterwards. |

**Add Table…**, under the rows, opens the source picker described in [Adding-Tables](Adding-Tables).  Its tooltip says "Opens the source picker, to add another table to this game".  When the new table becomes the default because it is the newest, the Console says "Added {table} to {game}, which now plays it." with **Keep {table}**, which locks the game to the one it played before.  Otherwise it says "Added {table} to {game}".  The new row is marked for a few seconds.

#### Which release this is

The link opens a list of the builds VPS holds for this game.  Above it the dialog shows your file's name and what the file says about itself, "This file says {version} · {authors}", or "This file records no version or author to compare" for a file that carries neither.  Each build is a row with its picture, its version, its format, its makers and how long ago VPS updated it.  A mod sits under the build it is based on.  Pick one to match the table to it.  The one it is matched to carries a tick.  **Clear** takes the match back.  VPS lists nothing for a game that is not matched, and the list says "VPS lists no tables for this game", or "Could not read VPS" with the reason when the read fails.

### Table

At the top, a block lists what is wrong with this table, one line each:

- "The place this table lives is not reachable".  A table kept on a drive or share that is away.
- "Nothing on this device can play it".  No launcher here can run it.
- A line that says the file is not on disk, with **Forget** beside it.
- "The file it was made from is gone".  A patch whose base has been removed.
- "ROM {rom} is not installed", with **Add** beside it.
- "VPS lists {theirs}, newer than this file's {ours}", with a link headed "Get {version}" that opens the release.

An empty block means nothing is wrong.

- **VPS Match** shows what the table is matched to.  A table with no match shows **Not matched** and **Match to VPS...**, and [Games](Games) covers how a match is picked.
- **Table File** lists the **Filename**, **Version**, **Author** and a **Hash** of the file.  A table in a location outside your library folders shows its **Path** and whether it is reachable now, and a drive or share that is away is a reason to wait, not to forget it.
- **Features** shows what the table's script uses, one chip for each of nFozzy, Fleep, SSF, LUT, Scorbit, FastFlips and FlexDMD.  A green chip means the script uses it, and a grey one means it does not.  A table nothing has read yet says **Not parsed yet**.
- **Yours** has a **Table Rating** of 0 to 5 stars and **Tags** of its own, apart from the game's.
- **Launch** answers whether it will run.  **Will run** reads **Ready** when the file is on disk and any ROM it names is installed, and **Blocked** when it is not.  **Unknown** appears where the table has not been read yet.  Under it, **Table File** reads **Present** or **Missing**, **ROM** names the ROM with **Installed** or **Not installed**, **Hidden** is a switch, and **Launcher** names the program with a link to **Settings**.  **Play This Table** starts this one table, whichever the game's default is.

### Settings

**Launcher** is a picker of the launchers this install has, and it starts on the one that plays the table.  A table that picked its own shows a dot and a clear button, and clearing it goes back to the default.  [Launchers](Launchers) covers adding one.  **Clear NVRAM on Exit** removes the machine's NVRAM file each time the table exits, and [Players-and-High-Scores](Players-and-High-Scores) says how scores are read.

Below, a heading such as **Visual Pinball X for This Table** holds the settings of the program that plays it.  Settings are layered, and a value comes from **All Tables**, from the game or from the table's own settings file, whichever is most specific.  A blue dot marks one this table sets itself, and the restore button beside it clears it.  A setting that comes from the game says **This Game**.

- **Add a Setting** offers one the table has not set, to give it a value of its own.
- **Show Every Setting** opens the whole list in a dialog, with **Search settings** and **Changed**, which keeps only what differs from the program's default.
- **Move to All Tables**, next to a setting this table sets itself, makes its value the default for every table on that launcher.  [Changing-Many-Tables](Changing-Many-Tables) describes it.
- **Camera** is adjusted in Visual Pinball while the table runs, from its menu's Point Of View page.  This page shows what was saved, and **Reset** clears it.

Settings are read-only while a table is playing, because the program rewrites its settings file when the table exits and a change made now would be lost.

## Jobs people do here

To find tables with a newer version, choose the **Updates** view.  Open a row, read the block at the top of **Table**, and follow the link to the release.  [Adding-Tables](Adding-Tables) covers adding it.

To keep a game on an older table, choose **Make Default** on it, then **Lock to this table**.

To see which tables lack a ROM, choose **Launch**, filter **ROM State** to **Not installed** and read **ROM**.

To find every table that uses FlexDMD, choose **Features** and filter the FlexDMD column to **In the script**.

To find tables you changed settings for, filter **Settings** to **Has Settings of Its Own**.

To find tables whose file went missing, filter **Missing** to **Missing**.  Select them and use **Forget** once you are sure they are not coming back.

To patch a table's script, use **Extract Script**, edit the `.vbs` beside the table, and run it.  **Delete Script** puts the table back on the script inside its `.vpx`.

To make a table run under Standalone, press **Check Scripts**.  If the notice says a fix is published, press **Show** to see which tables, then **Fetch**.  Each fix is written as a `.vbs` beside its table.

To see which tables have a published fix after you have checked, open Overview and click **Table Script Fixes**, or press **Show** on the notice.

To hide a table you never play, use **Hide**.  It stays on disk and **Unhide** brings it back.

To look at a library by something of your own, arrange the columns and filters and save them with **Save As…**.

## When something looks wrong

- **Blocked** with the ROM named.  The ROM is not installed.  Use **Add** beside it, or open **Assets**, and it becomes **Ready** once the file is there.
- **Unknown** on **ROM State**.  Set a Visual Pinball X under [Setup](Setup) so VPinFE can look for the ROM.
- **Make Default** is not offered.  The table is hidden or its file is gone, and the panel says which.
- **Make Default** is dimmed with "One at a time".  More than one row is ticked, and a game has one default.
- **Forget** is not offered.  The table's file is in its game folder, and a record that has its file comes back at the next scan.  Use **Hide** to keep it out of the frontend.
- _Unlock_ or **Lock to this table** is missing.  They are on the default table only, and a game with one table has nothing to lock.
- **Delete Script** or **Extract Script** is missing.  Delete is offered where a table runs its own `.vbs`, and extract where it does not.
- A column you expect is missing.  Open the columns menu and tick it, or choose a view that includes it.
- **Check Scripts** says "The index could not be reached, so nothing has been checked".  The Console could not get the community's list.  Check the connection and press it again.
- **Check Scripts** says "Nothing published matches your tables" and you expected a fix.  A table is matched on the script it runs, and one nothing has read yet is not counted in the "checked".  A table that already runs a `.vbs` is counted in "already run one" and left alone.
- The notice or the **Table Script Fixes** row is gone.  A fetch began, which clears the answer, or the Console was reloaded in the browser.  Press **Check Scripts** again.
- **Script Fix** is blank on every row.  The column is filled from the last check, so press **Check Scripts**.
- **Show** says "Those tables are gone from the library".  The folders the index named are not in the library any more.  Press **Check Scripts** again.
- **Update** is blank everywhere.  The tables are not matched to the spreadsheet.  Match them from [Games](Games).
- A view you chose did not change the grid.  It was saved with a column this library no longer has.

## Changing many at once

Select several tables and the panel changes them together, with **Undo**.  See [Changing-Many-Tables](Changing-Many-Tables).
