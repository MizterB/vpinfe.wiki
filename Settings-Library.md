# Library Settings

The **Library** group in [Settings](Settings) is where you tell VPinFE where your games are and what it may do with them on its own, such as downloading missing media or checking for problems.  A count on [Overview](Overview) that reports something you do not keep, such as ROMs in an all-EM library, wanting VPinFE to stop downloading media (or start), a library that changes on disk and a game that is no longer in the grid all lead here.

| Page | What it says |
|---|---|
| **Folders** | Where the games are |
| **Media** | Which kinds of media you collect, and where they come from |
| **Assets** | Which kinds of supporting file you collect |
| **Audit** | What the library is checked for |
| **Automatic** | Which jobs run on their own |
| **Metadata** | Whether your games' info files are healthy |

![Settings > Library > Media with the Kinds switches and the Online Sources list](images/settings-library-media.png)

The kinds and online sources on **Media**, and the lists on **Assets** and **Audit**, all work alike.  Each is a list of switches.  A switch on means the library collects or checks it, and every one starts on, including any kind or check added in a newer VPinFE.  Turning one off saves at once.  If a switch cannot be saved, a notification says so with the reason beneath it.

## Folders

**Folders** lists where this device finds your games.  [Your-Game-Library](Your-Game-Library) walks through what a game folder holds and how to add, order and remove a folder.  This section covers the rest.

The list is headed **Library Folders**.  Under each path a line says what it holds:

- "{count} games", "One game" for a single game folder, or "No games" for an empty one.  A folder that cannot be reached shows no count, because zero would say its games are missing when they are only unreachable.
- "on {server}" when the folder is on another device's share.
- "{count} duplicates" when it repeats games from a folder above it.  Select the count to open "Duplicates in " followed by the path, which lists each repeat.  **Make It Its Own Game** in that dialog keeps a copy as a game of its own.

A row that is not **Ready** carries a chip, and hovering it gives the reason.

| Chip | What it says |
|---|---|
| **Read-only** | Scores and table settings may not be kept |
| **Not connected**, **Not found**, **Not answering** | What the disk reported |

Open the page again after you plug a drive in or remount a share.

The **More** menu on a row holds **Put New Games Here**, **Change Folder...**, **Move Up**, **Move Down** and **Remove**.  The chip **New games go here** marks the folder.  Hover it for where a game you add is created.

With more than one folder, a line under the list reads "When two folders hold the same game, the higher one is used", so put the copy you want to win first.

The buttons under the list are **Add a Folder** and, when the Library Importer extension is running, **Import a Library**.

**Add a Folder** opens a dialog with a **Folder** field.  VPinFE reads the path as you type and says whether it is a folder of games or one game, and whether new games will go there.  **Change Folder...** opens the same dialog on the row, with a **Contains** choice so you can correct the guess.

**Remove** asks nothing and offers undo.  The notification says how many games left the library and that nothing on disk was touched.

**Ask Where a New Game Goes** appears only when more than one folder can take a game.  On, adding a game asks which folder.  Off, it goes to the folder marked **New games go here**.  Choosing **Put New Games Here** turns the asking off, and turning it on again removes the chip.

Under the folders, a **Logos** group holds **Manufacturer Logos Folder**.  Put one image per manufacturer in it, named for the manufacturer.  A change waits for a restart, so a **Restart needed** tag shows beside it.

## Media

**Media** is the longest page, in five groups.

### Playfield Media

- **Playfield Media** says which playfield picture this library holds.  **Standard** means `table.png`.  **Full Single Screen** means `fss.png`, for captures made in Visual Pinball's Full Single Screen mode.  Pick **Full Single Screen** only if that is how you capture your tables.  The **Playfield** slot then reads `fss.png`, and the playfield video is not offered from the online source.  It takes effect when the windows reopen.
- **Playfield Resolution** is **4K** or **1K**, and sets which size of playfield picture is downloaded from the online source.  It covers the **Playfield FSS** picture too.  The default is **4K**.
- **Playfield Video Resolution** is **4K** or **1K**, and sets which size of video is downloaded.  The default is **1K**, because a video is much larger than a picture.  Backglass and DMD videos are downloaded at this size too.

Neither resolution changes a file that is already there.  They set what a download asks for.

### Kinds

There is one switch for each kind of media, named as in [The kinds](Media#the-kinds) on the Media page.

Turn a kind off when your setup has no screen for it.  A setup with no topper, for one, has no use for the topper kinds.  With a kind off:

- It leaves the [Media](Media) grid and the media columns on [Games](Games) and [Tables](Tables).
- It leaves the bars of the Library card on [Overview](Overview), so a library with no toppers does not read as incomplete.  When no game holds a kind, the card offers **Hide These Kinds**, which switches those kinds off here.
- [Filling-Media](Filling-Media) and **Download Media for New Games** stop downloading it.
- The checks about it go quiet.  **No Playfield** and **No Backglass** are not reported once their kind is off, and **No Media** counts only the kinds that are on.

No file is deleted, and the frontend still has them: a theme that asks for one gets it.  Turn the kind back on and everything is counted again.

### Online Sources

All the online sources are searched for media until you turn one off.  One source is listed, VPinMediaDB.  Turn it off and no download goes online.  [Filling-Media](Filling-Media) then says no online sources are switched on, though a backglass picture can still be made from a game's own `.directb2s` file.  Media you already hold is untouched.

### Wheels

**Wheel Set** chooses an alternate wheel style, kept in a folder under `medias/wheels/` in the game's folder.  The choices are **Each game's own wheel**, **Logos in place of wheels**, and one for each style folder VPinFE finds.  A game without the style you pick keeps its own wheel, and a theme can override the choice.  It takes effect when the windows reopen.

### Other

**Thumbnail Cache Max (MB)** is the most disk the cache of resized pictures may use, in megabytes.  The default is 500.  Past that number, VPinFE deletes the thumbnails shown least recently, oldest first, until it fits.  A deleted thumbnail is made again the next time something asks for it, so a trim costs a moment and loses nothing.  The pictures in your game folders are never touched.  A change applies the next time a thumbnail is made.

## Assets

**Assets** is the same list for supporting files.  A game folder holds more than pictures: a ROM, sound packs, a script, a point of view.  Turn a kind off if your library does not keep it, and VPinFE stops showing and counting it.

The switches fall into three groups, by where the files show.  The table itself has no switch, because a game without one has nothing to play.

| Where it shows | Switches |
|---|---|
| A row on [Assets](Assets), found by the table's name | **Backglass**, **Table INI**, **Table Script**, **Score View Layout**, **Point of View** |
| A row on [Assets](Assets) for the folder as a whole | **PUP Pack**, **Serum Color**, **VNI/PAL Color**, **AltSound**, **Music** |
| A column on [Games](Games) and in a game's own panel | **ROM**, **Table Patch**, **Author's Notes**, **Metadata**, **Media** |

With a kind off, it leaves:

- the [Assets](Assets) page, rows and column both,
- the asset columns on [Games](Games) and [Tables](Tables),
- the Assets block of a table's panel and the count in its header.

Nothing is deleted.  The files stay, and the API still serves them, so a theme or a launcher that reads one is unaffected.

## Audit

Each switch is a check that looks for a gap across the library, and a check left on reports every game or table it finds a gap in.  Turning one off stops it being counted and reported.  All ten start on.

| Check | What it tests | Where it shows |
|---|---|---|
| **Missing ROM** | A table declares a ROM that PinMAME does not find.  "The table will not boot: PinMAME has nothing to load". | **Needs You** on [Overview](Overview), counted in tables.  It opens [Tables](Tables) on the ones affected. |
| **Unmatched** | A game has no Virtual Pinball Spreadsheet match, so "its data does not reach these games". | **Needs You**, counted in games.  It opens [Games](Games) on them. |
| **No Tables** | A game has no table file.  "Drop a table file on the game, or search for one on Virtual Pinball Spreadsheet". | **Needs You**, counted in games.  It opens [Games](Games) on the games with no table. |
| **No Playfield** | A game has no playfield picture, so the frontend has nothing to show on the playfield screen. | **Needs You**, with **Download Media** beside it. |
| **No Backglass** | A game has no backglass picture, so that screen is empty. | **Needs You**, with **Download Media** beside it. |
| **No Media** | A game has none of the kinds you collect.  The folder may be empty. | **Needs You**, counted in games. |
| **No Year** | A game has no year, so sorting and filtering by year place it arbitrarily. | **Needs You**, the last of the rows about games. |
| **Unreadable Folder** | A game folder's info file cannot be read. | **Needs You**, counted in folders.  It opens **Library > Metadata**, below. |
| **Newer on VPS** | "A newer release of these tables is on the Virtual Pinball Spreadsheet". | **Needs You**, counted in tables.  It opens [Tables](Tables) on them. |
| **Table Script Fixes** | "The community has published script fixes for these tables". | **Needs You**, counted in tables, with a **Download** button beside it.  It opens [Tables](Tables) on them. |

On Overview the rows run in order of what they cost you: a table that cannot start first, then what is missing, then tidy-up.  A check you turned off has no row and is not counted anywhere.  Turning off a media kind removes the checks that need it.

**Stop Checking** on a row of [Overview](Overview) does the same as turning that check off here.  The row then waits under _Dismissed_, marked **Not Checked**, and **Check Again** there turns the switch back on.  The rows about this device, such as **No Working Launcher**, are not on this page.  They are under **Overview** on **Settings > VPinFE > Manager**, as [Settings-Manager](Settings-Manager) describes.

## Automatic

**Automatic** is what VPinFE does without being asked.  Two are schedules, three are switches and one is a number of minutes.  None of them removes a game.  All three switches start on, and most libraries leave them that way.

A schedule is **Never**, **Daily**, **Weekly** or **Monthly**.  **Never** means no check.  Daily is every day, Weekly every 7 days and Monthly every 30.  VPinFE looks for a due schedule when it starts and then every hour, so the interval is when a check can start and not an exact time.

### The spreadsheet

**Download Spreadsheet** is how often to download the Virtual Pinball Spreadsheet, the catalog every match and every release list reads.  The default is **Daily**.

At the foot of the page, "Last Checked" says when it last asked, such as "23 hours ago", or "never".  Hover it for the date and time.  **Check Now** asks straight away, then says "VPSdb updated" if the file changed or "Already up to date".  If it fails it says "Could not check".  This is about the spreadsheet only, not the other settings on the page.

### Matching and media

- **Match New Games** matches a game VPinFE has not seen before to the spreadsheet, from its folder name.  Leave it on: the spreadsheet match is what lets media, game details and release lists work for a game.  It runs at startup, on each library read and when a game is added, and a game still waiting is tried again.  It never overrides a match you made or a "no match" you declared.  Off, a game stays unmatched until you match it yourself.
- **Download Media for New Games** downloads the media a new game is missing from the online sources you have on, once the game is matched, and makes it from its own backglass file straight away.  It fills empty slots only and never replaces a file, and it covers only the kinds you collect.  It runs as a media fill that you can follow under [Jobs](Jobs).  Turn it off if you curate your own media, or want nothing downloaded without you asking.  For games already here, use **Download Missing Media...** on [Media](Media).
- **Update Downloaded Media** compares, once a day, the media VPinFE downloaded with what VPinMediaDB now holds, and replaces what has changed.  "Media you added or changed is never touched."  Turn it off if you want a picture you were happy with to stay as it is.

### Game details

**Update Game Details** is a schedule, **Never** by default.  With **Never**, nothing is copied.  With any other choice, VPinFE copies name, year, type, themes and guides onto every matched game, writing only fields that differ.  It does this whenever the spreadsheet on this device is not the one it last copied from, which includes the first time.  A game with no match is skipped.

### Reading the library

**Re-Read the Library Every** is a number of minutes between reads of the library from disk.  It also reads media and assets, not just tables.  The default is 0, which never re-reads, and the library is read at startup either way.  A read walks every game folder, so a short interval is slow over a network share.  It takes effect after VPinFE restarts.  Each read shows as a **Library scan** under [Jobs](Jobs).

## Metadata

Every game folder holds an info file: the game's id, its spreadsheet match, your rating and how often you have played it.  **Metadata** says whether they can be read and are on the current format.

![Settings > Library > Metadata with the format and unreadable-folder checks](images/settings-library-metadata.png)

There are two rows, each with a check mark when all is well and a warning when it is not.

| Row | What it says |
|---|---|
| **Format** | Whether every game is on the current format.  When some are not, it says "{count} were written by an older build and can be upgraded" and offers **Upgrade**. |
| **Readable** | Whether every folder's info file could be read.  When one cannot, it says "1 could not be read, so that game is not in your library", or the same for several, and names each folder with what went wrong. |

**Upgrade** asks "Bring every game onto the current format?" and says "Each game's metadata file is copied first, so this can be undone".  Confirm, and it runs as a job under [Jobs](Jobs) and ends with "Upgraded {count} games".  The copies it made are on the Backups page, if you want to restore one, as [Backups](Backups) describes.

VPinFE does not repair a folder that cannot be read, since it would have to guess what the file meant to say.  Open or replace the file in the folder named, and the game returns when the library is read again.

You usually arrive here from somewhere else.  The line above the [Games](Games) grid says "{count} games are not in your library" or "{count} games are on an older format" when there is something to fix, with a **Show** button that opens this page.  The **Unreadable Folder** row on Overview opens it too.

## When something looks wrong

- A count on [Overview](Overview) went down after a change here.  A kind or a check you turned off is not counted.  Turn it back on.
- A file is in the game's folder but not on the page.  Its kind is off under **Media** or **Assets**.
- Nothing is downloaded for a new game.  **Match New Games** may be off, the game may be unmatched, no source may be on, or the kind may be off.  A game with no match and no backglass file has nothing to look up.
- "Last Checked" keeps saying "never".  The schedule is **Never**, or the first download has not happened.  Press **Check Now**.  If it says "Could not check", the spreadsheet host cannot be reached from this device.
- Details did not change after **Update Game Details**.  The game is unmatched, its fields already agree with the spreadsheet, or the spreadsheet has not changed since the last copy.
- A folder shows **Not connected** or **Not answering**.  A share dropped.  Adding a game asks where it goes until it is back.
- A change has not taken effect.  Look for **Restart needed** or **Reopen needed** beside it.
- A page is missing from Settings.  The pages are there when this device curates a library, and **Folders** is also there on a device that only plays games.  Turn on the **Library** feature under **Features** on **This Device**, as [Settings-This-Device](Settings-This-Device) describes.

## Less common cases

- On **Folders**:
  - **Put New Games Here** is offered on a folder of games that is not already the one, and a single game folder cannot take new games.  While the folder is read-only or away, adding a game asks where it goes instead.
  - When no folder can take a new game, because they are all single game folders or none is reachable, a line under the list reads "None of these can take a new game".
  - Beside **Import a Library**, a line names the program and how much there is to review, and after an import it names the program and when.
  - With no folder at all the page says "No folders yet" and asks for the one your games are in.
- On **Media** and **Assets**:
  - **Thumbnail Cache Max (MB)** of 0 means no limit, and so does a number that is not whole.
  - **ROM** off hides the ROM column and the count, but **Missing ROM** still reports a table that will not launch, because that check is about a game not starting and not about what you collect.
- On **Audit**:
  - **Missing ROM** counts nothing where VPinFE cannot tell, such as with no Visual Pinball X set under [Setup](Setup): the ROM is unknown and not counted.
  - When every check is off, or all are clear, [Overview](Overview) says "Nothing needs you", and a **Choose Checks** button opens this page.
- On **Automatic**:
  - A check that is overdue at startup runs then.
  - With **Never** on **Download Spreadsheet**, VPinFE still downloads one if there is none on disk at all, so matching has something to read, and does not update it afterwards.
  - **Download Media for New Games** stops if you turn the switch off while it runs.
  - **Daily**, **Weekly** and **Monthly** on **Update Game Details** all do the same, because the check follows the spreadsheet changing and not the clock: it runs at the next hourly wake after a new spreadsheet arrives.
  - A read that comes due while the library is busy is skipped and the next one runs on time.
- On **Metadata**:
  - If some games could not be written, **Upgrade** says "Upgraded {done} of {total} games" and names the folders beneath the row, with the reason.  A game whose file could not be written still works, but its changes last only until VPinFE restarts.  Make the folder writable and run **Upgrade** again.
  - A third row, **Newer than this build**, shows only when it is true: some games were saved by a later VPinFE.  This build reads what it understands and leaves the rest alone.
