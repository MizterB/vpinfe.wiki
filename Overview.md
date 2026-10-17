# Overview

You open Overview to see what you played last, to put it on again, or to find out what is standing between you and a library that just works.  It is the front page of the Manager, and the first place in the left menu.  Each row that needs you has a count, and a click on the row opens the games it counted, so after a change to the library this is the page to check.

![the Overview page with the Last Played card on top, Recently Played under it, Needs You over Recent Jobs on the left and Library on the right](images/overview.png)

Overview is one of the four features on **Settings > VPinFE > This Device**, and a new install has it on.  [Settings-This-Device](Settings-This-Device) describes the switch.

## The game you played last

The card at the top is about one game.  Its caption reads **Last Played** while nothing is running, and **Playing Now** while a table is.

- The name opens that game in [Games](Games).
- The line under the name gives the manufacturer and year, then when it was last played (or how long it has been running, "12 min so far"), then the number of plays and the time played.
- **Top Score** shows the initials and score of the best entry the machine holds for the game, if it holds one.
- Behind the card is the game's backglass, or its playfield if it has no backglass.
- While a table is running there is a **Quit Table** button.

The card keeps itself current, so a game that starts or ends appears without a reload.

A job that is running gets a **Now** card under the game, one per job, with its name, a progress bar and the last message it gave.  **Open in Jobs** takes you to [Jobs](Jobs).  The card is removed when the job ends, and the job moves to **Recent Jobs**.

## Recently Played

A single row of square tiles, up to eight, each showing the game's wheel image (its logo in the frontend), its name on up to two lines and when it was last played.  A click opens that game in [Games](Games).  A game with no wheel image gets a plain icon.

The row holds the games before the one on the card.  With more than one Player on this install, a picker at the top of the row chooses whose plays the whole top of the page reads, the card as well as the row.  [Players](Players) says who a Player is.

## Needs You

Each row has an icon, a name and a count in its own unit: games, tables, folders or recordings.  A row only appears while it has something to say, so a short list is a good sign.

Rows come in the order of what leaving them costs, and the icon's color says the same: red for something that stops play, amber for something missing, blue for something ready for you, and gray for tidy-up.

| Row | What it counts | A click opens |
|---|---|---|
| **Missing ROM** | Tables that declare a ROM which is not installed | [Tables](Tables), on the tables whose **ROM State** is **Not installed** |
| **No Working Launcher** | No count.  Shows when this device runs the frontend and the launcher it would use has no program set, or none that can start a table | [Launchers](Launchers) |
| **Unreadable Folder** | Game folders whose metadata file cannot be read | **Settings > Library > Metadata** |
| **Unmatched** | Games with no Virtual Pinball Spreadsheet match | [Games](Games), on the games whose **VPS Match** is unmatched |
| **No Tables** | Games with no table, such as ones added from [Discovery](Discovery), or whose last table was removed | [Games](Games), on the **No Tables** view |
| **No Playfield** | Games with no playfield picture | [Games](Games), on the games whose **Playfield** is **Missing** |
| **No Backglass** | Games with no backglass picture | [Games](Games), on the games whose **Backglass** is **Missing** |
| **No Media** | Games with no file of any kind you collect | [Games](Games), with every collected kind set to **Missing** |
| **Media Fill Had Errors** | No count.  Shows when the last media fill ended Failed or Done with errors | [Jobs](Jobs), filtered to that run |
| **VPinFE {version} Is Out** | No count.  Shows when a newer VPinFE is published | [About](About) |
| **Newer on VPS** | Tables with a newer release on the Virtual Pinball Spreadsheet | [Tables](Tables), on the tables whose **Update** is **Newer on VPS** |
| **Table Script Fixes** | Tables the community has published a script fix for | [Tables](Tables), on the tables whose **Script Fix** is **Has a Fix** |
| **Recordings to Review** | Recordings waiting to be kept or discarded | The review, on this page |
| **{name} isn't running** | No count.  Shows for a theme or an extension that did not come with VPinFE and waits for you to accept it | [Themes](Themes) for a theme, and the extension's page under **Settings > Extensions** for an extension.  [Extensions](Extensions) explains accepting |
| **“{program}” wants to make a change** | No count.  Shows while a program with a token waits for you to approve one change | Approve or decline it here.  [Scripts-and-Other-Programs](Scripts-and-Other-Programs) shows how |
| **No Year** | Games with no year | [Games](Games), on the games whose **Year** is blank |
| **Could Not Check Everything** | No count.  Shows when something the page reads could not be read | Reads it again |

A whole row is the target, not just its name, and **Enter** opens it from the keyboard.  Hover a name for a sentence on what the row means.

### The fixes at the end of a row

Some rows have a small download icon at the end.  A click on the icon does the fix and does not open the grid.

- **Download Media** appears beside **No Playfield** and **No Backglass**.  It asks first, "Download Playfield media for 12 games?", or "Download Playfield media for 9 of 12 games?" when only some have media available, and says how many games are not matched and cannot be looked up.  Confirm with **Download Media**.  It downloads that one kind for those games, as [Filling-Media](Filling-Media) describes, and the page counts again when it ends.
- **Download** appears beside **Table Script Fixes**.  It asks "Download fixes for 3 tables?" and runs as a job in [Jobs](Jobs), as [Tables](Tables) describes.
- The update row has an icon that downloads the new version and restarts VPinFE, on builds that can replace themselves.  It asks which install it will replace first.

### Dismissing a row

A gap you do not mind does not have to stay on the list.  Each row has a menu at its end, **Options for this row**, and a right click anywhere on the row opens the same menu.

- **Dismiss** sets the row aside over everything it counts now.  It returns when something new is added to what it counted, and the menu says when under the entry, for example "Returns when another game has no playfield".  On the update row the entry reads **Skip This Version**, and the row returns when a newer version is out.
- **Stop Checking** turns the check off, so the row stays away whatever the library holds.

Both say what they did, with **Undo** beside it.

When a dismissed row has something new, it returns with a chip, "3 New".  A click on the chip opens the grid on just those games.  On the rows with **Download Media**, the menu also offers it for only the new ones.

Dismissals belong to this install, and so does a stop on a row about the install.  A stop on a row about the library stays with the library, because it is the same switch as the one on **Settings > Library > Audit**.  [Settings-Library](Settings-Library) lists those, and [Settings-Manager](Settings-Manager) lists the others, under **Overview** on **Settings > VPinFE > Manager**.

Everything you dismiss is in a collapsed block under the card, **Dismissed (3)**, with the number of rows in it.  Open it and each row has a chip for how it got there: **Dismissed**, **Skipped** for an update, or **Not Checked** for a stopped check.  **Show Again** shows a dismissed row again, and **Check Again** turns a stopped check back on.  **Could Not Check Everything** cannot be dismissed, because it is the page saying it does not know.

When nothing needs you, the card says "Nothing needs you", with a **Choose Checks** button that opens **Settings > Library > Audit**.  That is the answer whether the library is clean, every row is dismissed, or every check is off, so the Dismissed block and **Choose Checks** are how you tell which.

### Recordings to Review

A recording that has been made but not decided on waits on the device.  A click on the row opens the review, one game at a time, each recording beside the file its slot holds now, with **Use This** and **Discard**.  [Filling-Media](Filling-Media) describes the review.  When it closes, the page counts again.

### Could Not Check Everything

If the page cannot tell whether an update is out, what recordings are waiting or how the last media fill went, it says so and names which, instead of reporting that nothing is there.  The other rows still show.  A click tries again.

## Library

The card opens with two figures, **Games** and **Tables**.  A game is one entry in the library, and a table is one of the files a game can run, so a game can have several.  A click on either opens [Games](Games) or [Tables](Tables).

Under **Games That Have** is a line for each kind of media you collect, with a bar and "N of M": the games that have a file of that kind, out of all games, fewest first.  A bar that is not full opens [Games](Games) on the games without that kind.  A kind every game has opens nothing.  Only the kinds you collect appear, so a kind switched off under **Kinds** on **Settings > Library > Media** is not counted as a gap.

Kinds that no game has are folded into one line, "No game has these 4: Topper, Wheel and more", and hovering it names them all.  **Hide These Kinds** stops collecting them and opens **Settings > Library > Media**, where each can be switched back on.  Press it for a kind you will never have, so it stops showing as empty.

## Is the library readable

Every game folder holds a metadata file with its id, its match, your rating and your plays.  **Settings > Library > Metadata** checks those files, and it always says something, so "everything is current" is something you can read and not assume.  Open it from the **Unreadable Folder** row, or from the **Show** button on the line above the Games grid.

- **Format** says "Every game is on the current format", or how many were written by an older build.  **Upgrade** brings them forward after asking, and each game's metadata file is copied first, so [Backups](Backups) can restore it.
- **Readable** says "Every folder's metadata could be read", or how many could not be, with the folder and the reason for each.  Nothing on the page repairs one, because the fix is in the file.  A folder that cannot be read is not in your library.

The line above the Games grid appears only when something here needs you, for example "2 games are not in your library" or "3 games are on an older format".

## Recent Jobs

The last five jobs that ran on this device, newest first.  Each row has an icon for how it went, the job's name, a line of detail and how long ago it started, and a job that is running shows a progress bar.  A row opens [Jobs](Jobs), filtered to that job, and **All Jobs** opens every job that has run here.  A fresh install says "Nothing has run yet".

## When a row is not where you expect

- _A gap is real and its row is missing._  The row may be dismissed, so open the Dismissed block and check.  Otherwise the check may be off under **Settings > Library > Audit**.  **No Playfield**, **No Backglass** and **No Media** also do not appear while their kinds are not collected under **Settings > Library > Media**.
- _A dismissed row has not returned._  It returns only when something joins what it counted.  The same gap, unchanged, stays away.
- _Missing ROM never shows._  VPinFE cannot check without a Visual Pinball X, so set one under [Setup](Setup).
- _Table Script Fixes never shows._  Press **Check Scripts** on [Tables](Tables) first.
- _Could Not Check Everything will not go._  The thing it names cannot be reached, for example an install with no network cannot ask whether an update is out.  The row stays while the read keeps failing.
- _Media Fill Had Errors stays after you looked._  It follows the last media fill, and clears once a later fill ends without errors or starts running.  [Jobs](Jobs) shows that run.
- _The top of the page shows another Player's games._  With more than one Player, the picker on **Recently Played** chooses whose plays it reads.
- _A count does not match the grid._  What the page says of updates, recordings and the last media fill is read at most every 30 seconds, so wait and open the page again.
- _Overview is not in the left menu._  The **Overview** feature is off, under **Settings > VPinFE > This Device**.

## Less common cases

- A game with neither a backglass nor a playfield gets a plain card.  If the table cannot be closed, a message on **Quit Table** gives the reason.  A fresh install with nothing played has no card.
- The **Recently Played** row shows as many tiles as fit the width, so a narrow window shows fewer, not smaller ones.  With one Player there is no picker, and a library where nothing came before the card has no row.
- A game with no table cannot appear on the Tables grid, because that grid lists table files.  So the Tables page carries a line of its own above the grid, "3 games have no table", with a **Show** button that opens the same **No Tables** view.
- **Missing ROM** counts only where VPinFE can tell, which needs a Visual Pinball X set under [Setup](Setup).  **Table Script Fixes** waits until you press **Check Scripts** on [Tables](Tables), and it stays away if the fix list cannot be reached.
- With no online source switched on and no backglass file in any game, **Download Media** says so and asks nothing.
- If a table is running, the update row says that table will be closed, and its button reads **Stop the table and update**.  On a build that cannot replace itself, a click on the row opens [About](About).
- The two rows that open a step instead of a grid, **Unreadable Folder** and **Recordings to Review**, have no "New" chip.
- If some game folders cannot be written when you **Upgrade** their metadata, they are listed with the reason, and their changes last only until VPinFE restarts.  **Newer than this build** appears on **Metadata** only when some files were written by a later version of VPinFE: this build reads what it understands and leaves the rest alone.
