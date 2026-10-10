# Overview

Overview is the front page of the Console.  It shows the game you played last, or the one that is running, the games before it, what needs you, how big the library is and what media it holds, and the latest jobs.  It is the page the Console opens on when it has no page of yours to go back to, and the page to open after a change to the library, because what stops a game running or looking right is listed here as a row with a count, and a click on the row opens the games it counted.

<!-- SCREENSHOT overview.png | the Overview page with the Last Played card on top, Recently Played under it, Needs You and Library Metadata on the left and Library and Recent Jobs on the right -->

The page reads top to bottom: the card for the game last played or playing now, a card for each job that is running, the **Recently Played** strip, then two columns.  The left column holds **Needs You** and **Library Metadata**.  The right column holds **Library** and **Recent Jobs**.  Where the page has room the columns sit side by side, and where it does not - a narrow window, or the page squeezed by an open panel - the right column sits below the left.  The subtitle under the title reads "What needs you, and what has been happening".

Overview is one of the four features on **Settings > VPinFE > This Device**, and a new install has it on.  [Settings-This-Device](Settings-This-Device) describes the switch.

## Last Played and Playing Now

The card at the top is about one game.  While nothing is running its caption reads **Last Played** and the card shows the game played most recently.  While a table is running the caption reads **Playing Now** and the card shows that game.

- The name opens [Games](Games) on that game.
- The line under it gives the manufacturer and year, then when it was last played, or how long it has been running, "12 min so far", then the number of plays and the time played.
- **Top Score** shows the initials and the score of the best entry the machine holds for the game, where it holds one.
- The picture behind the card is the game's backglass, or its playfield where it has no backglass.  A game with neither gets a plain card.
- While a table is running the card has a **Quit Table** button.  Hovering says "Close the table that is running".  If the table cannot be closed, a message says so with the reason.

The card is live.  It checks every few seconds while the page is open, so a game that starts or ends is drawn without a reload, and the time so far counts up as the minutes pass.  A fresh install with nothing played has no card.

## Now

A job that is running gets a **Now** card under the game, one per job.  It shows the job's name, a progress bar and the message the job last gave.  **Open in Jobs** takes you to [Jobs](Jobs).  Hovering it says "Every job and what it did".  The card goes when the job ends, and a job that ends shows in **Recent Jobs** below.

## Recently Played

A strip of the next four games played before the one on the card, each with its wheel image, its name and when it was last played.  A click opens [Games](Games) on that game.  A game with no wheel image shows a plain icon in its place.

Where the install knows more than one Player, a picker at the top of the strip chooses whose plays the top of the page reads, the card on top as well as the strip.  With one Player there is no picker, and the strip, with its picker, is not drawn at all when there are no games beyond the one on the card.  [Players](Players) describes who a Player is.

## Needs You

**Needs You** is a card of rows.  Each row has an icon, a name, a count in its own unit, and sometimes a fix at its end.  A row draws only while it has something to say, so a short list is a good sign.  Counts are never added together, because a game, a table, a folder and a recording are different things, and a click on a row has to open exactly what it counted.

The rows are in the order of what leaving them costs.  The icon's color says the same thing: red for something that stops play, amber for something missing, blue for something ready for you, and grey for tidy-up.

| Row | What it counts | A click opens |
|---|---|---|
| **Missing ROM** | Tables that declare a ROM which is not installed, in tables | [Tables](Tables), on the tables whose **ROM State** is **Not installed** |
| **No Working Launcher** | No count.  Appears when this device runs the frontend and the launcher it would use has no program set, or none that can start a table | [Launchers](Launchers) |
| **Unreadable Folder** | Game folders whose metadata file cannot be read, in folders | The **Library Metadata** card on this page, scrolled into view |
| **Unmatched** | Games with no Virtual Pinball Spreadsheet match, in games | [Games](Games), on the games whose **VPS Match** is unmatched |
| **No Playfield** | Games with no playfield picture, in games | [Games](Games), on the games whose **Playfield** is **Missing** |
| **No Backglass** | Games with no backglass picture, in games | [Games](Games), on the games whose **Backglass** is **Missing** |
| **No Media** | Games with no file of any kind you collect, in games | [Games](Games), with every collected kind set to **Missing** |
| **Media Fill Had Errors** | No count.  Appears when the last media fill ended Failed or Done with errors | [Jobs](Jobs), filtered to that run |
| "VPinFE {version} Is Out" | No count.  Appears when a newer VPinFE is published | [About](About) |
| **Newer on VPS** | Tables with a newer release on the Virtual Pinball Spreadsheet, in tables | [Tables](Tables), on the tables whose **Update** is **Newer on VPS** |
| **Table Script Fixes** | Tables the community has published a script fix for, in tables.  It is there only after somebody has pressed **Check Scripts** on [Tables](Tables) | [Tables](Tables), on the tables whose **Script Fix** is **Has a Fix** |
| **Recordings to Review** | Recordings waiting to be kept or discarded, in recordings | A review of them, on this page |
| **No Year** | Games with no year, in games | [Games](Games), on the games whose **Year** is blank |
| **Could Not Check Everything** | No count.  Appears when something the page reads could not be read | Reads it again |

A whole row is the target, not just its name, and **Enter** opens it from the keyboard.  Hovering the name says in a sentence what the row means:

- **Missing ROM**: "The table will not boot: PinMAME has nothing to load".
- **No Working Launcher**: "No launcher on this device can play Visual Pinball tables".
- **Unreadable Folder**: "A game folder's metadata file cannot be read".
- **Unmatched**: "No Virtual Pinball Spreadsheet match, so its data does not reach these games".
- **No Playfield**: "The frontend has nothing to show on the playfield screen for these games".
- **No Backglass**: "The backglass screen will sit empty for these games".
- **No Media**: "No media of any kind. The folder may be empty".
- **Media Fill Had Errors**: "The last media fill ended with errors. Opens that run in Jobs".
- The update row: "A newer VPinFE is published. Opens About".  Where the version is not known the row reads **A Newer VPinFE Is Out**.
- **Newer on VPS**: "A newer release of these tables is on the Virtual Pinball Spreadsheet".
- **Table Script Fixes**: "The community has published script fixes for these tables".
- **Recordings to Review**: "Recorded media is waiting to be kept or discarded".
- **No Year**: "Sorting and filtering by year will place these games arbitrarily".

**Missing ROM** counts only tables where VPinFE can tell.  With no Visual Pinball X set under [Setup](Setup), the ROM is unknown rather than missing, so a whole library is not reported broken.

**Table Script Fixes** is quiet until somebody has asked.  Nothing is requested from the community's index until you press **Check Scripts** on [Tables](Tables), because that is a request to another server, so a library with fixes waiting shows no row until then.  The row is also quiet when the index could not be reached.  [Tables](Tables) describes the check.

### The fixes at the end of a row

- **Get Media** is a download icon beside **No Playfield** and **No Backglass**.  Hovering says "Asks, then gets this media for these games, online or from their backglass files".  It asks first, "Get Playfield media for 12 games?", or "Get Playfield media for 9 of 12 games?" where only some have something on offer, and says how many of the games are not matched and cannot be looked up.  Confirm with **Get Media**.  It fetches that one kind for those games, as [Filling-Media](Filling-Media) describes, and the page counts again when it ends.  If no online source is switched on and no game has a backglass file, it says so and asks nothing.
- **Fetch** is a download icon beside **Table Script Fixes**.  Hovering says "Asks, then fetches each fix as a .vbs beside its table".  It asks "Fetch fixes for 3 tables?" and runs as a job in [Jobs](Jobs), as [Tables](Tables) describes.
- The update row has an icon that downloads the new version and restarts VPinFE: "Downloads this version, then restarts VPinFE to use it".  It is offered only where this build can replace itself.  It asks which install it will replace, by name, and says "The new version is downloaded first, then VPinFE restarts with it".  If a table is running it adds "{name} is being played there and will be closed", and the button reads **Stop the table and update**.  Where this build cannot replace itself, the row still says an update is out and a click opens [About](About).

A click on the fix does the fix and does not open the grid.

### Setting a row aside

A row you do not want to hear about can be set aside in two ways.  Each row has a menu at its end, **Options for this row**, and a right click anywhere on the row opens the same menu.

- **Dismiss** sets the row aside over everything it counts now.  The row goes, and it comes back when something new joins what it counted.  The menu says when, under the entry: "Comes back when another game has no playfield", "Comes back when another table has a newer release", and so on for each row.  On the update row the entry reads **Skip This Version** and the row comes back when a newer version is out.
- **Stop Checking** turns the check off.  The row does not come back, whatever the library holds.

Both say what they did, "No Year dismissed" or "Stopped checking No Year", with **Undo** beside it.

When a dismissed row has something new, it draws again with a **New** chip, "3 New".  Hovering the chip says "Opens only what came in since you dismissed this", and a click opens the grid on just those.  A row that opens a step instead of a grid, **Unreadable Folder** or **Recordings to Review**, has no **New** chip.  On the rows with **Get Media**, the menu also offers it for just the new ones, "Get Media for the 3 New".

Dismissing is kept on this install, and so is a stop on a row about the install.  A stop on a row about the library is kept with the library, because it is the same switch as the one on **Settings > Library > Audit**.  [Settings-Library](Settings-Library) lists those, and [Settings-Console](Settings-Console) lists the others, under **Overview** on **Settings > VPinFE > Console**.

#### Set Aside

Rows you have set aside wait in a collapsed block under the card, **Set Aside (3)**, with the number of rows in it.  Open it to see each one with a chip saying how it was set aside: **Dismissed**, **Skipped** for an update, or **Not Checked** for a check you stopped.  Hovering **Not Checked** says "Not being looked for. Check Again turns it back on".

- **Show Again** puts a dismissed row back among the rows that need you: "Put this back among the rows that need you".
- **Check Again** turns a stopped check back on: "Turn this check back on".

**Could Not Check Everything** cannot be set aside, because it is the page saying it does not know.

### Recordings to Review

A recording that has been made but not yet decided on waits on the device.  A click opens the review, one game at a time, each recording beside the file its slot holds now, with **Use This** and **Discard**.  [Filling-Media](Filling-Media) describes the review.  When it closes, the page counts again.

### Could Not Check Everything

Three things on this page come from somewhere other than the library: whether an update is out, the recordings waiting, and the last media fill.  If one cannot be read, the page does not report that nothing is there.  It draws **Could Not Check Everything**, and hovering says "Could not read whether an update is out, so nothing is said about it here. Click to try again", naming each thing that failed: "whether an update is out", "the recordings waiting" or "the last media fill", joined by commas.  An update check that could not be made counts as a failure of the first.  A click reads them again and draws the page afresh.

A failed read for one of these never hides the rest.  The other rows still draw.

### When nothing needs you

The card says "Nothing needs you" with a tick, and a **Choose Checks** button.  Hovering it says "Opens Settings, Library, Audit, where each check can be turned off".  It is the same answer whether the library is clean, every row is set aside, or every check is off, so **Choose Checks** and the block of rows set aside are how you tell which.

## Library Metadata

Every game folder holds a `.info` file, the record of its id, its match, your rating and your plays.  This card checks the files themselves.  It always draws, so "everything is current" can be checked and not inferred.

- **Format** says "Every game is on the current format", or how many were written by an older build, "3 were written by an older build and can be brought forward".  **Upgrade** brings them forward after asking "Bring every game onto the current format?" with "Each game's metadata file is copied first, so this can be undone".  [Backups](Backups) can put each file back.  It says "Upgrade under way" and then "Upgraded 3 games".  If some folders could not be written, it says "Upgraded 2 of 3 games" or "Could not upgrade 3 games", and a failed run says "The upgrade failed" with the reason.  A folder that could not be written is listed under the row with the reason, up to four and then "...and 2 more", and the row says "1 could not be written, so its changes last until VPinFE restarts".
- **Readable** says "Every folder's metadata could be read", or "1 could not be read, so that game is not in your library", or "4 could not be read, so those games are not in your library".  Each folder is listed with why.  Nothing here repairs it, because the fix is in the file.  The **Unreadable Folder** row above scrolls here.
- **Newer than this build** appears only when it is true, for files written by a later version: "3 were written by a later version of VPinFE. This build reads what it understands and leaves the rest alone."

The same warning shows above the [Games](Games) and [Tables](Tables) grids whenever something here needs you, for example "2 games are not in your library" or "3 games are on an older format", with a **Show** that opens these rows in a dialog headed **Library Metadata**.

## Library

The card opens with two figures, **Games** and **Tables**, each the size of the library in its own unit.  A game is one entry in the library and a table is one of the files a game can run, so a game can have several.  A click on either opens [Games](Games) or [Tables](Tables).

Under **Games That Have** is a line for each kind of media you collect, with a bar and "N of M": the games that have a file of that kind, out of all games, fewest first.  A line whose bar is not full opens [Games](Games) on the games without that kind, and hovering says "3 of 40 games have Topper. Click to show the 37 without."  A kind every game has says "All 40 games have Topper" and does not open anything.  Only the kinds you collect appear, so a kind switched off under **Kinds** on **Settings > Library > Media** is not a gap.

Kinds that no game has are folded into one line instead of a row of empty bars: "No game has these 4: Topper, Wheel and more", naming the first two.  Hovering it names them all.  **Hide These Kinds** stops collecting them, "Stops collecting these kinds; Settings can switch them back on", and opens **Settings > Library > Media**, where each can be switched back on.  Use it when a kind is one you will never have, so it stops showing as empty.

## Recent Jobs

The last five jobs that ran on this device, newest first.  Each row has an icon for how it went, the job's name, a line of detail, and how long ago it started.  A job that is running shows a progress bar.  A row opens [Jobs](Jobs), filtered to that job's name, and hovering says how it went, followed by "Click to show it in Jobs".  **All Jobs** opens every job that has run here.

A fresh install says "Nothing has run yet".  If the jobs cannot be read the card says "Could not read the jobs".

## Jobs people do here

- _See what you played last, or put it on again._  Open Overview.  The card on top names the game, and a click on the name opens it in [Games](Games).  The strip under it holds the next four.
- _Close a table that is running._  Press **Quit Table** on the card on top.
- _Tidy a new library._  Work down **Needs You**.  Install the ROMs on **Missing ROM**, match the games on **Unmatched**, fetch the missing pictures with **Get Media**, and fill in the years from the **No Year** row on [Games](Games).
- _Check the library is healthy before a backup._  Read **Library Metadata**.  Both rows should be ticked and **Newer than this build** should not be there.
- _See which kind of media is thin._  Read **Games That Have** under **Library**.  The fewest are first, and a click on a bar opens the games without it.
- _Make a table run under Standalone._  Press **Check Scripts** on [Tables](Tables), then **Fetch** on the **Table Script Fixes** row.
- _Stop being told about a gap you do not mind._  Open the menu at the end of its row and choose **Dismiss** to hear about it only when more joins it, or **Stop Checking** to turn the check off.  **Choose Checks** opens **Settings > Library > Audit** when nothing is left to set aside.
- _Bring a row back._  Open the block of rows set aside and press **Show Again** or **Check Again**.
- _Settle the recordings._  Click **Recordings to Review** and decide each one.

## When something looks wrong

- _A row says 0 or is missing and you know the gap is there._  The row may be set aside, so open the block of rows set aside and look for it.  Otherwise the check may be off under **Settings > Library > Audit**.  **No Playfield**, **No Backglass** and **No Media** also hide while their kinds are not collected under **Settings > Library > Media**.
- _A dismissed row has not come back._  It comes back only when something joins what it counted, and the menu entry says what.  A row you dismissed because of a gap that is still the same gap stays away.
- _**Missing ROM** is not there and you know a ROM is missing._  VPinFE cannot check, so set a Visual Pinball X under [Setup](Setup).
- _**Table Script Fixes** is not there and you know a fix is published._  The row waits for **Check Scripts** on [Tables](Tables), so press it there.  If the index could not be reached, the row stays away until a later check reaches it.
- _**Could Not Check Everything** will not go._  The thing it names could not be reached, for example an install with no network cannot ask whether an update is out.  A click tries again, and the row stays while the read keeps failing.
- _**Media Fill Had Errors** stays after you have looked._  It follows the last media fill.  It clears once a later fill ends without errors, or starts running.  [Jobs](Jobs) shows that run.
- _The top of the page shows another Player's games._  With more than one Player, the picker on **Recently Played** chooses whose plays the card on top and the strip read.
- _A count does not match the grid you open._  What the page says of updates, recordings and the last media fill is read at most every 30 seconds.  Wait for the 30 seconds to pass and open the page again, or click **Could Not Check Everything** if it is there.
- _The page is missing from the rail._  The **Overview** feature is off, under **Settings > VPinFE > This Device**.
