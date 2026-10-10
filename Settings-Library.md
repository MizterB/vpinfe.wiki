# Library Settings

The **Library** group in [Settings](Settings) is where you say what your library is made of and what VPinFE may do to it without being asked.  It has five pages: **Folders** says where the games are, **Media** and **Assets** say which kinds of file you collect, **Audit** says what the library is checked for, and **Automatic** says which jobs run on their own.

Come here when a count on [Overview](Overview) reports something you do not keep, such as ROMs in an all-EM library, when you want VPinFE to stop fetching media or to start, or when you want it to re-read a library that changes on disk.  Each page is below, with every control on it.

<!-- SCREENSHOT settings-library-media.png | Settings > Library > Media with the Kinds switches and the Online Sources list -->

The pages are there when this device curates a library, and **Folders** is also there on a device that plays games.  If **Library** is missing from the left of Settings, turn on the feature of that name under **Features** on **This Device**, as [Settings-This-Device](Settings-This-Device) describes.

The kinds and online sources on **Media**, and the lists on **Assets** and **Audit**, work the same way, so it is said once here.  Each is a list of switches.  A switch on means the library collects or checks it, and every one starts on.  Turning one off saves at once, with no Save button.  What is stored is the list of what is off, which has two consequences:

- A kind or check that VPinFE gains in a later version arrives on, because nothing in your list names it.
- The choice is kept for this install.

If a switch cannot be saved, a notification says "Could not save that" with the reason beneath it.  If the page cannot read the settings at all, it says "Could not read the settings" and shows the reason under it.

## Folders

**Folders** lists where this device finds your games.  The walk-through, with what a game folder holds and how a folder is added, ordered and removed, is on [Your-Game-Library](Your-Game-Library).  This section covers what that page does not.

The list is headed **Library Folders**.  Under each path a line says what it holds:

- "{count} games", or "One game" for a single game folder, or "No games" for an empty one.  A folder that cannot be reached shows no count, because a count of zero would say its games are not there when they are only away.
- "on {server}" when the folder is on another device's share.
- "{count} duplicates" when it repeats games from a folder above it.  The count is a link, and it opens "Duplicates in " followed by the path in curly quotes, listing each repeat.  **Make It Its Own Game** in that dialog keeps a copy as a game of its own.  If the list cannot be read, the dialog says "Could not read the duplicates here".

A row that is not **Ready** carries a chip, and hovering it gives the reason.  **Read-only** says "Scores and table settings may not be kept".  **Not connected**, **Not found** and **Not answering** give what the disk reported.  The chip is read again each time the page draws.

The **More** menu on a row holds **Put New Games Here**, **Change Folder...**, **Move Up**, **Move Down** and **Remove**.  **Put New Games Here** is offered only on a folder of games that is not already the one, and a single game folder cannot take new games.  The chip **New games go here** marks the folder.  Hovering it says "Where a game you add is created", and when the folder is read-only or away it adds "While it is read-only, adding a game asks where it goes" or "Until it can be reached, adding a game asks where it goes".

Two lines appear under the list when they apply.  With more than one folder it reads "When two folders hold the same game, the higher one is used".  When no folder can take a new game, because they are all single game folders or none is reachable, it reads "None of these can take a new game".

The buttons under the list are **Add a Folder** and, when the Library Importer extension is running, **Import a Library**.  Hovering them says "Add a folder of games, or one game folder" and "Import the library another program kept".  After an import, a line names the program and when: "{program}, imported {when}".  Before one, it names the program and how much there is to look at.

**Add a Folder** opens a dialog with a **Folder** field.  VPinFE reads the path as you type and decides whether it is a folder of games or one game, and says which: "A folder for each game", "One game", or, when this is the first folder to take new games, "A folder for each game, and where new games will go".  An empty field says "Name a folder".  **Change Folder...** opens the same dialog on the row, with a **Contains** choice so you can correct the guess.

**Remove** asks nothing and offers undo.  The notification reads "Removed {path}. Its {count} games left the library, and nothing on disk was touched", or "Removed {path}. Nothing on disk was touched" for a folder that was not reachable.

**Ask Where a New Game Goes** appears only when more than one folder can take a game.  On, adding a game asks which folder.  Off, it goes to the folder marked **New games go here**.  Choosing **Put New Games Here** turns the asking off, and turning it on again removes the chip.  With one folder there is nothing to choose, so the switch is not drawn.

Under the folders, a **Logos** group holds **Manufacturer Logos Folder**: put one image per manufacturer in it, named for the manufacturer.  It takes effect after VPinFE restarts, so a **Restart needed** tag shows beside it once you change it.

With no folder at all the page says "No folders yet" and, under it, "Add the folder your games are in, or a new one for the games you add".  If the list cannot be read, it says "Could not read the library folders".

## Media

**Media** is the longest of the five, in five groups.

### Playfield Media

- **Playfield Media** says which playfield picture this library holds.  **Standard** means `table.png`.  **Full Single Screen** means `fss.png`, for captures made in Visual Pinball's Full Single Screen mode.  With **Full Single Screen**, the **Playfield** slot reads `fss.png`, and the playfield video is not offered from the online source.  It takes effect when the windows reopen.
- **Playfield Resolution** is **4K** or **1K**, and sets which size of playfield picture is fetched from the online source.  It applies to the playfield picture, and to the **Playfield FSS** picture when that is the one.  The default is **4K**.
- **Playfield Video Resolution** is **4K** or **1K**, and sets which size of video is fetched.  The default is **1K**, because a video is much larger than a picture.  Backglass and DMD videos are fetched at this size too.

Neither resolution changes a file that is already there.  They govern what a fetch asks for.

### Kinds

The note under **Kinds** reads "Turning one off stops it being shown or counted. Its files stay where they are."  There is one switch for each kind of media: **Audio**, **Backglass**, **Backglass Video**, **Cab**, **DMD**, **DMD Video**, **Flyer**, **Instruction Card**, **Launch Audio**, **Loading Video**, **Logo**, **Playfield**, **Playfield FSS**, **Playfield Video**, **Real DMD**, **Real DMD Color**, **Real DMD Color Video**, **Real DMD Video**, **Rule Sheet**, **Topper**, **Topper Video** and **Wheel**.

What turning a kind off does:

- It leaves the [Media](Media) grid and the media columns on [Games](Games) and [Tables](Tables).
- It leaves the bars of the Library card on [Overview](Overview), so a library that has no toppers does not read as incomplete.  When a kind has no game holding it, the card offers **Hide These Kinds**, which switches those kinds off here.
- It stops [Filling-Media](Filling-Media) and **Get Media for New Games** fetching it.
- It drops out of the checks that are about it: **No Playfield** and **No Backglass** are not reported once their kind is off, and **No Media** counts only the kinds that are on.

What it does not do: delete a file, or hide the file from the frontend.  The files stay in the game's folder, and a theme that asks for one still gets it.  Turn the kind back on and everything is counted again.

### Online Sources

The note reads "Which online sources are searched for media. All of them, until you turn one off."  One source is listed, VPinMediaDB.  Turn it off and no fetch goes online: [Filling-Media](Filling-Media) says "No online sources are switched on" and a backglass can still be taken from a game's own `.directb2s` file.  Media you already hold is untouched.

### Wheels

**Wheel Set** chooses an alternate wheel style, kept in a folder under `medias/wheels/` in the game's folder.  The choices are **Each game's own wheel**, **Logos in place of wheels**, and one for each style folder VPinFE finds.  A game without the style you pick keeps its own wheel, and a theme can override the choice.  It takes effect when the windows reopen.

### Other

**Thumbnail Cache Max (MB)** is the most the cache of resized pictures may hold, in megabytes.  The default is 500.  Whenever VPinFE makes a new thumbnail, it checks the cache and, if it is over the number, deletes the thumbnails shown least recently, oldest first, until it fits.  A thumbnail is made again the next time something asks for it, so a trim costs a moment and loses nothing.  The pictures in your game folders are never touched.  A change takes hold the next time a thumbnail is made.  0 means no limit, and so does a number that is not a whole number.

When a setting waits, the tag beside it says **Reopen needed** or **Restart needed**, as [Settings](Settings) describes.

## Assets

**Assets** is the same list for supporting files.  A game folder holds more than pictures: a ROM, sound packs, a script, a point of view.  Turn a kind off if your library does not keep it, and VPinFE stops showing and counting it.

The switches are **AltSound**, **Author's Notes**, **Backglass**, **Media**, **Metadata**, **Music**, **PUP Pack**, **Point of View**, **ROM**, **Score View Layout**, **Serum Color**, **Table INI**, **Table Patch**, **Table Script** and **VNI/PAL Color**.  The table itself has no switch, because a game without one has nothing to play.

A kind that is off leaves:

- the [Assets](Assets) page, where its rows and its column do not appear,
- the asset columns on [Games](Games) and [Tables](Tables),
- the Assets block of a table's panel and the count in its header.

Nothing is deleted.  The files stay, and the API still serves them, so a theme or a launcher that reads one is unaffected.  **ROM** off hides the ROM column and the count, but the check **Missing ROM** still reports a table that will not launch, because that is about a game not starting and not about what you collect.

## Audit

The note reads "What this library is checked for. Turning one off stops it being counted and reported."  Each switch is a check that looks for a gap across the library.  A check left on reports every game or table it finds a gap in.  All nine start on, and they are listed by name.

| Check | What it tests | Where it is counted |
|---|---|---|
| **Missing ROM** | A table declares a ROM that PinMAME does not find.  "The table will not boot: PinMAME has nothing to load".  Where VPinFE cannot tell, such as with no Visual Pinball X set under [Setup](Setup), the ROM is unknown and not counted. | **Needs You** on [Overview](Overview), counted in tables.  It opens [Tables](Tables) on the tables that are affected. |
| **Unmatched** | A game has no Virtual Pinball Spreadsheet match, so "its data does not reach these games". | **Needs You**, counted in games.  It opens [Games](Games) on them. |
| **No Playfield** | A game has no playfield picture.  The frontend has nothing to show on the playfield screen. | **Needs You**, with **Get Media** beside it. |
| **No Backglass** | A game has no backglass picture, so that screen sits empty. | **Needs You**, with **Get Media** beside it. |
| **No Media** | A game has no media of any kind that you collect.  The folder may be empty. | **Needs You**, counted in games. |
| **No Year** | A game has no year, so sorting and filtering by year place it arbitrarily. | **Needs You**, the last of the rows about games. |
| **Unreadable Folder** | A game folder's metadata file cannot be read. | **Needs You**, counted in folders.  It opens the **Library Metadata** card on [Overview](Overview). |
| **Newer on VPS** | "A newer release of these tables is on the Virtual Pinball Spreadsheet". | **Needs You**, counted in tables.  It opens [Tables](Tables) on them. |
| **Table Script Fixes** | "The community has published script fixes for these tables". | **Needs You**, counted in tables, with a fetch beside it.  It opens [Tables](Tables) on them. |

The rows are in the order of what they cost you: a table that cannot start first, then what is missing, then tidy-up.  A check you turned off draws no row and is not counted anywhere on Overview.  Turning off a media kind removes the checks that need it, as above.

**Stop Checking** on a row of [Overview](Overview) does the same as turning that check off here.  The row then waits under _Set Aside_, marked **Not Checked**, and **Check Again** there turns the switch back on.  The rows about this device, such as **No Working Launcher**, are not on this page.  They are under **Overview** on **Settings > VPinFE > Console**, as [Settings-Console](Settings-Console) describes.

When every check is off, or all are clear, [Overview](Overview) says "Nothing needs you", and a **Choose Checks** button opens this page.

## Automatic

**Automatic** is what VPinFE does without being asked.  The note reads "What VPinFE does without asking".  Two are schedules, three are switches and one is a number of minutes.  Every choice says what it touches, and none of them removes a game.

A schedule is **Never**, **Daily**, **Weekly** or **Monthly**.  **Never** means no check.  A Daily check is every day, a Weekly one every 7 days and a Monthly one every 30.  A single background watcher decides when a schedule is due, and it wakes when VPinFE starts and then every hour.  So the interval is when a check can start, not an exact time, and a check that is overdue when VPinFE starts runs then.

### The spreadsheet

**Download Spreadsheet** is how often to fetch the Virtual Pinball Spreadsheet, the catalog every match and every release list reads.  "Matching and release lists read this copy."  The default is **Daily**.  With **Never**, VPinFE still downloads one if there is none on disk at all, so that matching has something to read, and does not update it afterwards.

At the foot of the page, "Last Checked" says when it was last asked, such as "23 hours ago", or "never" when it has not been.  Hovering it gives the date and time.  **Check Now** asks straight away and does not wait for the schedule.  It says "Checking VPSdb..." and then "VPSdb updated" if the file changed, or "Already up to date".  If it fails it says "Could not check", and if the page cannot read the state it says "Could not read the sync state".  Both refer to the spreadsheet only, and not to the other settings on the page.

### Matching and media

- **Match New Games** is a switch.  When VPinFE finds a game it has not matched, it matches it to the spreadsheet from its folder name.  It runs at startup, on each library read, and when a game is added, and a game still waiting for a match is tried again.  It never overrides a match you made or a "no match" you declared, and it leaves games that already have one alone.  Off, a game stays unmatched until you match it yourself.
- **Get Media for New Games** is a switch.  It fetches the media a new game is missing, from the online sources you have on, once the game is matched, and from its own backglass file straight away.  It fills empty slots only and never replaces a file.  It covers only the kinds you collect.  It runs as a media fill that you can follow under [Jobs](Jobs), and it stops if you turn the switch off while it runs.  For games already here, use **Get Missing Media...** on [Media](Media).
- **Update Downloaded Media** is a switch.  Once a day, VPinFE compares the media it downloaded with what VPinMediaDB now holds and replaces what has changed.  "Media you added or changed is never touched."  Off, nothing is replaced.

### Game details

**Update Game Details** is a schedule, **Never** by default.  With **Never**, nothing is copied.  With any other choice, VPinFE copies name, year, type, themes and guides onto every matched game, writing only fields that differ, whenever the spreadsheet on this device is not the one it last copied from.  That includes the first time.  **Daily**, **Weekly** and **Monthly** all do the same, because the check follows the spreadsheet changing and not the clock: it runs at the next hourly wake after a new spreadsheet arrives.  A game with no match is skipped.

### Reading the library

**Re-Read the Library Every** is a number of minutes between reads of the library from disk.  It picks up media and assets, not just tables.  The default is 0, which never re-reads, and the library is read at startup either way.  A read walks every game folder, so a short interval is slow over a network share.  A read that comes due while the library is busy is skipped and the next one runs on time.  It takes effect after VPinFE restarts.  Each read is a **Library scan** under [Jobs](Jobs).

## Jobs people do here

To stop counting a kind you do not keep, turn it off under **Media** or **Assets**.  Its files stay.

To stop being told about a gap you do not mind, turn the check off under **Audit**.

To have VPinFE fetch media for the games you add, turn on **Get Media for New Games**, and leave **Match New Games** on so it has a match to look up.

To keep names and years in step with the spreadsheet, choose any schedule but **Never** for **Update Game Details**.

To pick up a change another program made to the library folder, set **Re-Read the Library Every** to a number of minutes, then restart.

To refresh the spreadsheet now, press **Check Now** on **Automatic**.

## When something looks wrong

- A count on [Overview](Overview) went down after a change here.  A kind or a check you turned off is not counted.  Turn it back on.
- A file is in the game's folder but not on the page.  Its kind is off under **Media** or **Assets**.
- Nothing is fetched for a new game.  **Match New Games** may be off, the game may be unmatched, no source may be on, or the kind may be off.  A game with no match and no backglass file has nothing to look up.
- "Last Checked" keeps saying "never".  The schedule is **Never**, or the first download has not happened.  Press **Check Now**.  If it says "Could not check", the spreadsheet host cannot be reached from this device.
- Details did not change after **Update Game Details**.  The game is unmatched, or its fields already agree with the spreadsheet, or the spreadsheet has not changed since the last copy.
- A folder shows **Not connected** or **Not answering**.  A share dropped.  Adding a game asks where it goes until it is back.
- A change has not taken effect.  Look for **Restart needed** or **Reopen needed** beside it.
