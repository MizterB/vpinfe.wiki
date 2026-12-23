# Overview

You open Overview to see what you played last, to put it on again, or to find out what is standing between you and a library that just works.  It is the front page of the Manager, and the first place in the left menu.  Each row that needs you has a count, and a click on the row opens the games it counted, so after a change to the library this is the page to check.

![the Overview page with the Last Played card on top, Recently Played under it, Needs You over Recent Jobs on the left and Library on the right](images/overview.png)

Overview is one of the four features on **Settings > VPinFE > This Device**, and a new install has it on.  [This Device](Settings-This-Device) describes the switch.

## The game you played last

The card at the top is about one game.  Its caption reads **Last Played** while nothing is running, and **Playing Now** while a table is.

- The name opens that game in [Games](Games).
- The line under the name gives the manufacturer and year, then when it was last played (or how long it has been running, "12 min so far"), then the number of plays and the time played.
- **Top Score** shows the initials and score of the best entry the machine holds for the game, if it holds one.
- Behind the card is the game's backglass, or its playfield if it has no backglass.
- While a table is running there is a **Quit Table** button.
- When pictures were taken in that play, a line says "{count} pictures from this play" and opens the game at its pictures.  [Pictures](Pictures) covers them.

The card changes by itself when a game starts or ends.

A job that is running gets a **Now** card under the game, one per job, with its name, a progress bar and the last message it gave.  **Open in Jobs** takes you to [Jobs](Jobs).  The card is removed when the job ends, and the job moves to **Recent Jobs**.

## Recently Played

A single row of square tiles, up to eight, each showing the game's wheel image (its logo in the frontend), its name on up to two lines and when it was last played.  A click opens that game in [Games](Games).  A game with no wheel image gets a plain icon.

The row holds the games before the one on the card.  With more than one Player on this install, a picker at the top of the row chooses whose plays the whole top of the page reads, the card as well as the row.  [Players](Players) says who a Player is.

## Needs You

Each row has an icon, a name and a count in its own unit: games, tables, folders or recordings.  A row only appears while it has something to say, so a short list is a good sign.

The rows are under a heading for whoever raised them.  **Library** holds what is wrong with your games, and **This Device** holds what is wrong with the device, such as a launcher that cannot start a table, an update or a recording waiting.  An extension that asks for something has a heading of its own, named for it.  A group with nothing to say has no heading.  The heading with the costliest row comes first.

Inside a heading the rows come in the order of what leaving them costs, and the icon's color says the same: red for something that stops play, amber for something missing, blue for something ready for you, and gray for tidy-up.

| Row | What it counts | A click opens |
|---|---|---|
| **Missing ROM** | Tables that declare a ROM which is not installed | [Tables](Tables), on the tables whose **ROM State** is **Not installed** |
| **Visual Pinball Cannot Find the ROM** | Games whose own empty `pinmame` folder hides the shared PinMAME Folder from Visual Pinball, which reads that folder instead on this device.  The table will not start.  Its button, **Move to the PinMAME Folder**, moves each game's files into the shared folder | [Games](Games), on the games it names |
| **No Working Launcher** | No count.  Shows when this device runs the frontend and the launcher it would use has no program set, or none that can start a table | [Launchers](Launchers), on the launcher that has no program  <!-- confirm: opening that launcher is in the launchers and Setup change (258), which is not merged yet.  Check this wording against what lands. --> |
| **Unreadable Folder** | Game folders whose metadata file cannot be read | A list of the folders and why each failed, headed **Unreadable Folders** |
| **Could Not Save** | Games whose metadata file could not be written, so what you changed lasts only until VPinFE restarts | A list of the folders and why each failed |
| **Settings Left Behind** | Settings an upgrade left where their program no longer reads them | [Launchers](Launchers#settings-left-behind), on the first launcher that has some |
| **Unmatched** | Games with no Virtual Pinball Spreadsheet match | [Games](Games), on the games whose **VPS Match** is unmatched |
| **No Tables** | Games with no table, such as ones added from [Discovery](Discovery), or whose last table was removed | [Games](Games), on the **No Tables** view |
| **No Playfield** | Games with no playfield picture | [Games](Games), on the games whose **Playfield** is **Missing** |
| **No Backglass** | Games with no backglass picture | [Games](Games), on the games whose **Backglass** is **Missing** |
| **No Media** | Games with no file of any kind you collect | [Games](Games), with every collected kind set to **Missing** |
| **Media Fill Had Errors** | No count.  Shows when the last media fill ended Failed or Done with errors | [Jobs](Jobs), filtered to that run |
| **VPinFE {version} Is Available** | No count.  Shows when a newer VPinFE is published, and reads **A Newer VPinFE Is Available** when the version is not known | [About](About) |
| **Older Format** | Games whose metadata file was written by an older build and can be upgraded | A list of the folders, with **Upgrade** under it |
| **Older Score View Names** | Games whose Score View file is still named `(DMD)`, as earlier betas wrote it | A list of the folders, with **Rename** under it.  It copies each file first, so **Undo** puts it back |
| **Written by a Newer VPinFE** | Games whose metadata file a later VPinFE wrote.  This build reads what it understands and leaves the rest alone | [About](About) |
| [**Recordings to Review**](#recordings-to-review) | Recordings waiting to be kept or discarded | The review, on this page |
| **{name} isn't running** | No count.  Shows for a theme or an extension that did not come with VPinFE and waits for you to trust it | [Themes](Themes) for a theme, and the extension's page under **System > Extensions** for an extension.  [Extensions](Extensions) explains accepting |
| **“{program}” wants to make a change** | No count.  Shows while a program with a token waits for you to approve one change | Approve or decline it here.  [Scripts and Other Programs](Scripts-and-Other-Programs) shows how |
| **No Year** | Games with no year | [Games](Games), on the games whose **Year** is blank |
| [**Could Not Check Everything**](#could-not-check-everything) | No count.  Shows when something the page reads could not be read | Reads it again |

A whole row is the target, not just its name, and **Enter** opens it from the keyboard.  Hover a name for a sentence on what the row means.

### The folder rows

Three rows open a list instead of a grid, because what is wrong is with a folder, and a folder VPinFE cannot read has no game to show.  **Unreadable Folders**, **Could Not Save** and **Older Format** each open a list over the page, with the name of each folder and, where VPinFE knows, why it failed.  Nothing in the list repairs a folder, because the fix is in the file, except **Upgrade** on **Older Format**.  A folder that cannot be read is not in your library.

**Upgrade** brings every game to the current format after asking, and the metadata file of each game is copied first, so [Backups](Backups) can restore it.  It is also at the end of the **Older Format** row.  If some folders cannot be written, they are listed with the reason, and they stay under **Could Not Save**.

The line above the [Games](Games) and [Tables](Tables) grids says the same in a sentence, counts only what this card lists, and **Show** on it opens this page.

### The fixes at the end of a row

Some rows have a small download icon at the end.  A click on the icon does the fix and does not open the grid.

- **Download Media** appears beside **No Playfield** and **No Backglass**.  It asks first, "Download Playfield media for 12 games?", or "Download Playfield media for 9 of 12 games?" when only some have media available, and says how many games are not matched and cannot be looked up.
  - Confirm with **Download Media**.  It downloads that one kind for those games, as [Filling Media](Filling-Media) describes, and the page counts again when it ends.
- The update row has an icon that downloads the new version and restarts VPinFE, on builds that can replace themselves.  It asks which install it will replace first.

### Dismissing a row

A gap you do not mind does not have to stay on the list.  Each row has a menu at its end, **Options for this row**, and a right click anywhere on the row opens the same menu.

- **Dismiss** sets the row aside over everything it counts now.  It returns when something new is added to what it counted, and the menu says when under the entry, for example "Returns when another game has no playfield".  On the update row the entry reads **Skip This Version**, and the row returns when a newer version is out.
- **Stop Checking** turns the check off, so the row stays away whatever the library holds.

Both say what they did, with **Undo** beside it.

When a dismissed row has something new, it returns with a chip, "3 New".  A click on the chip opens the grid on just those games.  On the rows with **Download Media**, the menu also offers it for only the new ones.

Dismissals belong to this install, and so does a stop on a row about the install.  A stop on a row about the library stays with the library, because it is the same switch as the one on **Settings > Library > Checks**.  [Library Settings](Settings-Library) lists those, and [Manager Settings](Settings-Manager) lists the others, under **Overview** on **Settings > VPinFE > Manager**.

Everything you dismiss is in a collapsed block under the card, **Dismissed (3)**, with the number of rows in it.  Open it and each row has a chip for how it got there: **Dismissed**, **Skipped** for an update, or **Not Checked** for a stopped check.  **Show Again** shows a dismissed row again, and **Check Again** turns a stopped check back on.  **Could Not Check Everything** cannot be dismissed, because it is the page saying it does not know.

When nothing needs you, the card says "Nothing needs you", with a **Choose Checks** button that opens **Settings > Library > Checks**.  That is the answer whether the library is clean, every row is dismissed, or every check is off, so the Dismissed block and **Choose Checks** are how you tell which.

### Recordings to Review

A recording that has been made but not decided on waits on the device.  A click on the row opens the review, one game at a time, each recording beside the file its slot holds now, with **Use This** and **Discard**.  [Filling Media](Filling-Media) describes the review.  When it closes, the page counts again.

### Could Not Check Everything

If the page cannot tell whether an update is out, what recordings are waiting or how the last media fill went, it says so and names which, instead of reporting that nothing is there.  The other rows still show.  A click tries again.

## Library

The card opens with two figures, **Games** and **Tables**.  A game is one entry in the library, and a table is one of the files a game can run, so a game can have several.  A click on either opens [Games](Games) or [Tables](Tables).

Under **Games That Have** is a line for each kind of media you collect, with a bar and "N of M": the games that have a file of that kind, out of all games, fewest first.  A bar that is not full opens [Games](Games) on the games without that kind.  A kind every game has opens nothing.  Only the kinds you collect appear, so a kind switched off under **Kinds** on **Settings > Library > Media** is not counted as a gap.

Kinds that no game has are folded into one line, "No game has these 4: Topper, Wheel and more", and hovering it names them all.  **Hide These Kinds** stops collecting them and opens **Settings > Library > Media**, where each can be switched back on.  Press it for a kind you will never have, so it stops showing as empty.

## Recent Jobs

The last five jobs that ran on this device, newest first.  Each row has an icon for how it went, the job's name, a line of detail and how long ago it started, and a job that is running shows a progress bar.  A row opens [Jobs](Jobs), filtered to that job, and **All Jobs** opens every job that has run here.  A fresh install says "Nothing has run yet".

## When a row is not where you expect

- _A gap is real and its row is missing._  The row may be dismissed, so open the Dismissed block and check.  Otherwise the check may be off under **Settings > Library > Checks**.  **No Playfield**, **No Backglass** and **No Media** also do not appear while their kinds are not collected under **Settings > Library > Media**.
- _A dismissed row has not returned._  It returns only when something joins what it counted.  The same gap, unchanged, stays away.
- _Missing ROM never shows._  VPinFE cannot check without a Visual Pinball X, so set one under [Setup](Setup).
- _Could Not Check Everything will not go._  The thing it names cannot be reached, for example an install with no network cannot ask whether an update is out.  The row stays while the read keeps failing.
- _Media Fill Had Errors stays after you looked._  It follows the last media fill, and clears once a later fill ends without errors or starts running.  [Jobs](Jobs) shows that run.
- _The top of the page shows another Player's games._  With more than one Player, the picker on **Recently Played** chooses whose plays it reads.
- _A count does not match the grid._  What the page says of updates, recordings and the last media fill is read at most every 30 seconds, so wait and open the page again.
- _Overview is not in the left menu._  The **Overview** feature is off, under **Settings > VPinFE > This Device**.

## Less common cases

- A game with neither a backglass nor a playfield gets a plain card.  If the table cannot be closed, a message on **Quit Table** gives the reason.  A fresh install with nothing played has no card.
- The **Recently Played** row shows as many tiles as fit the width, so a narrow window shows fewer, not smaller ones.  With one Player there is no picker, and a library where nothing came before the card has no row.
- A game with no table cannot appear on the Tables grid, because that grid lists table files.  So the Tables page carries a line of its own above the grid, "3 games have no table", with a **Show** button that opens the same **No Tables** view.
- **Missing ROM** counts only where VPinFE can tell, which needs a Visual Pinball X set under [Setup](Setup).
- With no online source switched on and no backglass file in any game, **Download Media** says so and asks nothing.
- If a table is running, the update row says that table will be closed, and its button reads **Stop the table and update**.  On a build that cannot replace itself, a click on the row opens [About](About).
- The rows that open a step or a list instead of a grid, **Unreadable Folder**, **Older Format** and **Recordings to Review**, have no "New" chip.
- **Could Not Save** and **Written by a Newer VPinFE** have no menu at the end of the row and cannot be dismissed.  They are facts about the library and not checks you can turn off.
- A game whose metadata file a later VPinFE wrote is read for what this build understands, and the rest of the file is left as it is.  A click on **Written by a Newer VPinFE** opens [About](About).
