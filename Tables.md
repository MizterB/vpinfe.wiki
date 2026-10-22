# Tables

A _table_ is one Visual Pinball file for a game, usually a `.vpx` in the game's folder.  Open **Tables** in the [Manager](The-Manager) when the question is about that file:

- Which table a game starts
- Whether a newer version is out
- Whether the ROM is installed
- Which launcher, the program that starts a table, plays it
- Whether the community has a script fix for it

A game with a desktop build and a VR build has two rows here and one on [Games](Games), so use Games for anything about the game itself, such as its rating, its match or its media.

![the Tables page with a table selected and its Table section open](images/tables-page.png)

The panel opens on **Table File**.  **Table** is the first column of every view, and stays on screen when you scroll right.  With no tables yet, the page says tables will appear once a folder is added and links to the Folders page, which [Your-Game-Library](Your-Game-Library) covers.

## Views

**View** picks the columns, and each view carries a one-line description.  The columns menu, sorting, filtering, pinning and your own saved views are the same on every grid in the Manager, and [Grids-and-Panels](Grids-and-Panels) describes them.

| View | Answers | Columns after **Table** |
|---|---|---|
| **Table File** | The file itself, and which table a game offers | **Default Table**, **Hidden**, **File** |
| **Launch** | What each table needs to run, and whether it is offered | **ROM**, **ROM State**, **Launcher**, **Settings**, **Default Table**, **Hidden**, **Missing**, **File** |
| **Features** | What each table's script uses | One column each for nFozzy, Fleep, SSF, LUT, Scorbit, FastFlips and FlexDMD |
| **Updates** | Tables with a newer version out on VPS | **Version**, **On VPS**, **Default Table**, **Hidden**, **File**, filtered to **Newer on VPS** |
| **Ratings** | Your rating of each game and of its tables, with their tags | **Game Rating**, **Table Rating**, **Tags** |
| **Assets** | Which files a table has of its own, and which it takes from the game | **ROM**, **ROM State**, and a column for each kind of file a table can hold |

### The columns

The columns menu groups them as **Game**, **Table**, **In this library**, **Assets** and **Features**.  Hover a header for what it means.

- **Table** is the game's name and picture, with the table under it: its version and author, or its file name when it has neither.  Drag a row from here onto a collection to add the table to it.
- **Game Rating** and **Table Rating** are stars you set in the cell.  The game's rating is shared by all its tables and the table's is its own.
- **Version** is the author's.  **On VPS** is the version the spreadsheet lists for the release the table is matched to, blank when it is not matched.  **Update** reads **Newer on VPS** when the spreadsheet lists a newer one, and its filter offers **Newer on VPS** and **None known**.  **Mod of** names what the release is a mod of, as the spreadsheet records it.
- **ROM** is the PinMAME ROM the table uses.  **ROM State** is **Installed**, **Not installed** or **Unknown**.  **Unknown** means VPinFE cannot check, which needs a Visual Pinball X chosen in [Setup](Setup).  A table that names no ROM is blank.
- **Launcher** is the program that plays the file.  A dot beside the name means this table chose its launcher rather than following the default, and an amber dot means the one it chose is switched off.
- **Settings** counts what the table's settings file changes, such as "2 of its own" or "1 from This Game".  Its filter keeps **Has Settings of Its Own**, **Point of View**, **From This Game** or **Same as All Tables**, and **Own Settings** shows them as chips.  A click on either opens the panel at **Settings**.
- **Default Table** reads **Automatic** on the table the frontend plays because it is the newest you added, and **Locked** on one you chose.  A game with one table is blank.
- **Hidden** is checked where the frontend does not offer the table, and **Missing** where the file is not on disk.
- **Script Fix** reads **Has a Fix** where the community has a script fix for the table.  It is blank until the daily check has run, and is under **Table** in the columns menu.
- **File** is the table file, last and widest.

The **Assets** view has a column for each kind of file a table can hold of its own: **B2S**, **Table INI**, **Table Script**, **Point of View** and **Score View Layout**.  Only the kinds your library collects are listed.  A solid mark is a file named for this table, a hollow mark is one the whole game shares, and no mark means none.  The filter offers **This table**, **This game**, **Stand-in** and **Missing**.  [Media](Media) explains those four words, and [Assets](Assets) what each kind is.

The **Features** view shows what each script uses, the add-ons and libraries a table's author can build in.  A cell reads **In the script** or **Not used**, and **Not parsed yet** until the scan reaches that table.

Rearrange the columns and filters and keep the result as a view of your own with **Save As…**, which [Grids-and-Panels](Grids-and-Panels) covers.

## Lines above the grid

Up to three notices can show above the grid.

- The metadata line, the same as on [Games](Games).  It names the games VPinFE could not read or write and the games on an older format, and **Show** opens [Overview](Overview), where **Needs You** lists them.
- "{count} games have no table".  A game with no table has no row here, because this grid lists files.  **Show** opens [Games](Games) on **No Tables**, and a game added from [Discovery](Discovery) starts there.
- The script fix notice, below.

## Which table does a game play?

A game with several tables offers one to the frontend.  VPinFE picks the newest you added and marks it **Automatic**.  Choose **Make Default** on another to change it, and **Lock to this table** to stop a newer one you add later from taking over.**Unlock: VPinFE picks the newest** hands it back.

Right-click a row for the menu, or select rows and use the menu in the foot.  The heading names the game and table.

| Action | What it does |
|---|---|
| **Make Default** | Makes this the table the game offers.  Not offered on a hidden table or one whose file is missing, and the panel gives the reason.  Gray with "One at a time" when several rows are selected. |
| **Lock to this table** | On the default of a game with more than one table.  Keeps a table you add later from taking its place. |
| **Unlock: VPinFE picks the newest** | On a locked default.  The game follows the newest table again. |
| **Hide** and **Unhide** | Leaves the table out of the frontend, collections and [the Remote](The-Remote), or offers it again.  The file stays on disk.  Hiding the default hands the game to another table, and hiding the last one takes the game out of the frontend.  Both have **Undo**. |
| **Extract Script** | Saves the table's script as a `.vbs` beside it, which the table then runs, so you can patch it. |
| **Delete Script** | Removes that `.vbs`, after asking, and the table reverts to the script inside its `.vpx`.  Anything the file held, a patch or an edit, is deleted with it. |
| **Reset Play Record** | Clears this table's plays and keeps its rating and tags.  The game's own record is untouched, and **Reset game's play record** clears that instead. |
| **Replace Table File...** | Swaps this table's file for another and keeps its plays, rating and collections.  It asks for the new file, then shows what it will do, as [Adding-Tables](Adding-Tables#replace-or-keep-both) describes.  The old file goes to [Backups](Backups) with the reason **Replace**, and **Undo** swaps it back.  Only a table kept in the game's folder can be replaced, and a table played from elsewhere says so.  One at a time, and refused while the game is running. |
| **Delete from Disk...** | Deletes the table's file, after asking "Delete “{label}” from Disk?".  Its own files go with it and shared ones stay.  The question says what the game does next: it plays its next table, with collections that named this one playing the game's default, or, for the last table, the game keeps its media and settings with no table to play.  A table made from this one is named first.  A copy goes to [Backups](Backups) with the reason **Delete**, and **Undo** puts the table back.  Only a table kept in the game's folder, one at a time, and refused while the game is running. |
| **Forget** | Drops the record of a table the game folder does not hold: one with no file, one that is only an ID, or one whose file lives outside the folder.  It never deletes a file, and putting a missing `.vpx` back returns it as a new table. |
| **Record Media...** | Records pictures and videos from the table running.  [Filling-Media](Filling-Media) covers it. |
| **Add to Collection** | Puts the table in the collection you pick. |

A table that plays from outside the game folder can be copied in from its row in the panel, which asks first and copies rather than moves.

## Is there a newer version?

Choose **Updates**.  Every row is a table the spreadsheet lists a newer version of.  Open one and the first block in **Table** says "VPS lists {theirs}, up from {ours} when this table was tied".  **Update...** beside it opens "Get {theirs}", with a link to the release's page.  Download the file there and drop it on the dialog or choose it on your device, and [Adding-Tables](Adding-Tables#replace-or-keep-both) shows what the swap will do before it happens.  The table keeps its plays, rating and collections, and the old file is kept in [Backups](Backups).  A table kept outside the game's folder has a link to the release's page in place of **Update...**.  **Update** stays blank for a table that is not matched to the spreadsheet, so a blank everywhere means the games are unmatched.  Match them on [Games](Games).

## Script fixes

The community publishes script fixes that let a table run under Standalone, which is Visual Pinball Standalone, the build that runs on Linux and macOS.  A fix is a `.vbs` the launcher runs in place of the script inside the table, the same kind of file **Extract Script** makes.  VPinFE matches a fix to the script a table really runs and not to its name, so you are only offered a fix that fits.

Once a day, in the background, VPinFE asks the community index whether it has fixes for your tables and keeps the answer.  This page reads the kept answer and goes online for nothing.  The check has a switch of its own under **Settings > Library > Discovery**, and with it off nothing is offered.  It checks one table of each game, the one the game starts.  A table whose script nothing has read yet has nothing to match and is not counted as checked.  If the index cannot be reached, or no table has been read yet, the last answer stands and VPinFE tries again within the hour.

When the check finds fixes, a notice shows above the grid, such as "3 of 40 can take a published fix: Attack from Mars, Medieval Madness, Twilight Zone", with **Show** and **Download**.  It names the first three, then "and more".  With none found there is no notice.

**Show** opens Tables on the tables with a fix, one row per game.  Clear the **Script Fix** filter to see the whole list again.  **Download** asks "Download fixes for 3 tables?" first, then runs as a job named **Table Script Fixes** in [Jobs](Jobs).  It downloads for the games the check offered and no others, saves each fix as a `.vbs` beside its table, and leaves a table that already has one alone.  A game whose folder cannot be written is skipped, and the job says so.

Once the download starts, the notice is hidden.  When the job ends, VPinFE counts the tables again from the index it already holds, so the tables just fixed drop out.  To take a fix for a table that runs its own `.vbs`, use **Delete Script** on it first and wait for the next daily check.  **Delete Script** on a fixed table also undoes the fix.

[Discovery](Discovery) shows the tables with a fix on its **Updates for Your Games** shelf, with **Fetch Script Fix** on each.

## The panel

Select a table and the panel gains **Table** and **Settings** beside the game's own sections.  The header names the game and the table.  The file cards in **Media** and **Assets** are the game's, with the buttons that move a file between the game and its tables, which [Media](Media) describes.

### A game's tables

The block headed **Tables** (**Table** for one) lists each table the game holds.

- A round mark on the left shows which table the game offers.  A filled mark is the one it offers, and hovering says why.  An empty mark on another table is a button: click it to make that table the default.  The mark is gray on a table that cannot be, with the reason.
- After the name, each row shows the version and author, or the file name if those match.
- **Locked** with a padlock appears on a default you chose.  Where VPinFE picked it, the grid says **Automatic**.
- A chip marks each exception and none the ordinary case: **Missing** when the file is not there, **Hidden**, and the launcher's name when it is not the one most of the game's tables use.
- Under the name, in quiet type, is the release it is matched to: version, up to three authors, and what it is a mod of.  A mod of a table the library holds is a link to it.  One it does not hold says **Missing** and links to the release on VPS.

Each row has buttons.  A padlock locks or unlocks the default.  A link opens the release picker, gray until the game is matched to VPS.  **Play This Table** starts this one table whichever is the default.  **Copy it in** and **Forget** appear only on a table that plays from outside the folder or is missing.  **Add Table…** under the rows opens the source picker described in [Adding-Tables](Adding-Tables).  When the new table becomes the default because it is the newest, the Manager offers **Keep {table}**, which locks the game to the one it played before.

The release picker lists the builds VPS holds for the game, with a mod under its base.  Each shows its picture, version, format, makers and how long ago it was updated.  Above it your file's name and what the file says about itself are shown, so you can tell which build you hold.  Pick one to match the table to it, or **Clear** to take the match back.

### Table

At the top, a block lists what is wrong with this table, one line each, and an empty block means nothing is.  The lines are:

- The place the table lives is not reachable.  A table kept on a drive or share that is away.  Wait, do not forget it.
- Nothing on this device can play it.
- The file is not on disk, with **Forget** beside it.
- The file it was made from is missing, for a patch whose base was removed.
- "ROM {rom} is not installed", with **Add** beside it.
- A newer version on VPS, with the link described above.

Below it: **VPS Match** shows what the table is matched to, or **Not matched** with **Match to VPS...**.  **Table File** has the **Filename**, **Version**, **Author** and a **Hash**, and a **Path** for a table outside your library folders.  **Features** has a chip for each add-on, green where the script uses it.  **Yours** has a **Table Rating** and **Tags** of the table's own.  **Launch** answers whether it will run: **Will run** reads **Ready** when the file is on disk and any ROM it names is installed, **Blocked** when not, and **Unknown** before it has been read.

If a table is **Blocked** on a ROM, use **Add** beside it, or open **Assets**, and it becomes **Ready** once the file is there.  If **ROM State** is **Unknown** across the board, set a Visual Pinball X in [Setup](Setup).
### Settings

**Launcher** starts on the one that plays the table.  A table that picked its own shows a dot and a clear button, and clearing it reverts to the default.  [Launchers](Launchers) covers adding one.  **Clear NVRAM on Exit** removes the machine's NVRAM file each time the table exits.

Below, a heading such as **Visual Pinball X for This Table** holds the settings of the program that plays it.  Settings are layered, and a value comes from **All Tables**, from the game or from the table's own settings file, whichever is most specific.  A blue dot marks one this table sets itself and the restore button beside it clears it.

- **Add a Setting** offers one the table has not set.
- A setting the build of Visual Pinball that last saved the settings file does not have is left out of what a table takes from its game.  [Launchers](Launchers) says how VPinFE tells.
- **Show Every Setting** opens the whole list, with **Search settings** and **Changed**, which keeps what differs from the program's default.
- **Move to All Tables** makes a setting's value the default for every table on that launcher.  [Changing-Many-Tables](Changing-Many-Tables) describes it.
- **Camera** is adjusted in Visual Pinball while the table runs.  This page shows what was saved, and **Reset** clears it.

Settings are read-only while a table is playing, because the program rewrites its settings file when the table exits and a change made now would be lost.

## Changing many at once

Select several tables and the panel changes them together, with **Undo**.  See [Changing-Many-Tables](Changing-Many-Tables).
