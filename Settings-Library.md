# Library Settings

The **Library** group in [Settings](Settings) is where you tell VPinFE where your games are, what to keep track of, and what it may do with them on its own, such as downloading missing media or checking for problems.  A count on [Overview](Overview) that reports something you do not keep, such as ROMs in an all-EM library, wanting VPinFE to stop downloading media (or start), a library that changes on disk and a game that is no longer in the grid all lead here.

| Page | What it says |
|---|---|
| [**Folders**](#folders) | Where the games are |
| [**Media**](#media) | Where media comes from, which kinds of media you collect, and which playfield and wheel pictures you use |
| [**Assets**](#assets) | Which kinds of supporting file you collect |
| [**Checks**](#checks) | What the library is checked for |
| [**Automatic**](#automatic) | Which jobs run on their own |
| [**Discovery**](#discovery) | What Home shows, and how often VPinFE looks online |

![Settings > Library > Media with the Playfield Media, Kinds and Wheels groups](images/settings-library-media.png)

The sources and kinds on **Media**, and the lists on **Assets** and **Checks**, all work alike.  Each is a list of switches.  A switch on means the library collects, checks or uses it, and every one starts on, including any kind or check added in a newer VPinFE.  Turning one off saves at once, and the part of the page that reads it follows in place.  If a switch cannot be saved, a notification says so with the reason beneath it.

## Folders

**Folders** lists where this device finds your games.  [Your Game Library](Your-Game-Library) walks through what a game folder holds and how to add, order and remove a folder.  This section covers the rest.

The list is headed **Library Folders**.  Under each path a line says what it holds:

- "{count} games", "One game" for a single game folder, or "No games" for an empty one.  A folder that cannot be reached shows no count, because zero would say its games are missing when they are only unreachable.
- "on {server}" when the folder is on another device's share.
- "{count} duplicates" when it repeats games from a folder above it.  Select the count to open "Duplicates in " followed by the path, which lists each repeat.  **Make It Its Own Game** in that dialog keeps a copy as a game of its own.

A row that is not **Ready** carries a chip, and hovering it gives the reason.

| Chip | What it says |
|---|---|
| **Read-only** | Scores and table settings may not be kept |
| **Not connected**, **Not found**, **Not answering** | What the disk reported |
| **No permission** | The folder is there but VPinFE is not allowed to read it |

Open the page again after you plug a drive in or remount a share.

<!-- confirm: unreadable library folders is not merged yet (PR 257).  Check this wording against what lands. -->
A folder that is there but that VPinFE is not allowed to read, such as a network share or an external drive on a Mac that has not been allowed under Files and Folders, shows **No permission**.  The Manager still opens with the rest of the library, and a line over the page names each folder that cannot be read, once for each cause.  It says, for example, "macOS hasn't allowed VPinFE to read" and the folder's path, with **Open Privacy & Security** on a Mac, or "Library folder" and its path "can't be found", "isn't connected" or "isn't answering" with **Try Again**.  **Try Again** asks the folders once more without reading the whole library again, and the line goes away by itself when the folder answers.  A folder on another device says to allow it on that device.

The **More** menu on a row holds **Put New Games Here**, **Change Folder…**, **Move Up**, **Move Down** and **Remove**.  The chip **New games go here** marks the folder.  Hover it for where a game you add is created.

With more than one folder, a line under the list reads **When two folders hold the same game, the higher one is used**, so put the copy you want to win first.

The buttons under the list are **Add a Folder** and, when the Library Importer extension is running, **Import a Library**.

**Add a Folder** opens a dialog with a **Folder** field.  VPinFE reads the path as you type and says whether it is a folder of games or one game, and whether new games will go there.  **Change Folder…** opens the same dialog on the row, with a **Contains** choice so you can correct the guess.

**Remove** asks nothing and offers undo.  The notification says how many games left the library and that nothing on disk was touched.

**Ask Where a New Game Goes** appears only when more than one folder can take a game.  On, adding a game asks which folder.  Off, it goes to the folder marked **New games go here**.  Choosing **Put New Games Here** turns the asking off, and turning it on again removes the chip.

Under the folders, a **Logos** group holds **Manufacturer Logos Folder**.  Put one image per manufacturer in it, named for the manufacturer.  A change waits for a restart, so a **Restart needed** tag shows beside it.

## Media

**Media** is where you say where media comes from and which pictures and videos the library holds.  It has four groups.

<!-- confirm: media sources is not merged yet (feature/media-sources-finish).  Check this wording against what lands. -->
### Sources

The **Sources** block is first on the page.  It lists every place VPinFE can get media: VPinMediaDB, which is on from the first run, and the sources that extensions add, such as VPXMedia and Media Folders.  A game takes each file from the first source in the list that has it, so drag a source by its handle, or use **Move Up** and **Move Down** in its menu, to change the order.  The switch turns a source off, and media you already hold is untouched.  With every source off no download goes online, and [Filling Media](Filling-Media) says no online sources are switched on, though a backglass picture can still be made from a game's own `.directb2s` file.

A source that cannot be used says why on its row, with **Needs Setup**, **Needs a Key**, **Can't Reach**, **No folders yet** or **Folder Not Found**.  Clicking a row opens that source's page on Extensions, where its key and folders are set.  [Where media comes from](Filling-Media#where-media-comes-from) describes each source.

The kinds follow under **Kinds**.

### Playfield Media

- **Playfield Media** says which playfield this device plays: **Standard**, **Full Single Screen** or **Desktop**.  Each has its own kinds, **Playfield**, **Playfield FSS** and **Playfield Desktop** with a video of each, and each its own slot, so choosing one renames nothing and a download fills every one.
  - **Standard** plays the standard playfield, and the Full Single Screen one when a table has no standard one.
  - **Full Single Screen** plays its video, then its image, and then the standard playfield.
  - **Desktop** plays the Desktop playfield, and then the standard one.
  - Pick **Full Single Screen** or **Desktop** only if that is how this device shows the table.  It takes effect when the windows reopen.
- **Playfield Resolution** is **4K** or **1K**, and sets which size of playfield image is downloaded from the online source.  It covers the **Playfield FSS** image too.  The default is **4K**.
- **Playfield Video Resolution** is **4K** or **1K**, and sets which size of video is downloaded.  The default is **1K**, because a video is much larger than an image.  Backglass and Score View videos are downloaded at this size too.

Neither resolution changes a file that is already there.  They set what a download asks for.

### Kinds

There is one switch for each kind of media, named as in [The kinds](Media#the-kinds) on the Media page.  Together they are **Media Kinds to Show**.

<!-- confirm: game panel (lane A) is not merged yet.  Check this wording against what lands. -->
A library set up from new starts without the kinds most libraries never use: **Playfield FSS** and the desktop playfields, the DMDs, **Topper**, **Loading**, **Audio Launch** and **Rule Sheet**.  A library that already exists keeps every kind it shows today.  Adding a file of a kind that is off turns the kind on, and so does **Add Other Media** when a file is saved.

Turn a kind off when your setup has no screen for it.  A setup with no topper, for one, has no use for the topper kinds.  With a kind off:

- It leaves the [Media](Media) grid and the media columns on [Games](Games) and [Tables](Tables).
- It leaves the bars of the Library card on [Overview](Overview), so a library with no toppers does not read as incomplete.  When no game holds a kind, the card offers **Hide These Kinds**, which switches those kinds off here.
- [Filling Media](Filling-Media) and **Download Media for New Games** stop downloading it.
- The checks about it go quiet.  **Games With No Playfield** and **Games With No Backglass** are not reported once their kind is off, and **Games With No Media** counts only the kinds that are on.

No file is deleted, and the frontend still has them: a theme that asks for one gets it.  Turn the kind back on and everything is counted again.  A file dropped onto a game for a kind that is off is turned away with "Switched off in Settings".

Beside each switch is the name VPinFE gives a new file of that kind, such as `(Wheel)` or `(Backglass)`.  Hover it for the whole line.  A video of a kind takes the name of that kind's picture, and **Playfield FSS**, **Cab**, **Logo** and **Rule Sheet** are marked as having no name in Visual Pinball's own layout, so another frontend may not show a file named that way.

**Flyer** and **Instruction Card** have two names to choose from, **Flyer Name** and **Instruction Card Name**, set in a picker beside their switches:

| Kind | Choice | Meaning |
|---|---|---|
| **Flyer** | **(GameInfo)** | Visual Pinball's name, so other frontends find the file.  This is the one to begin with, and the one we recommend |
| **Flyer** | **(Flyer)** | VPinFE's name.  Clearer in a folder, but other frontends may miss it |
| **Instruction Card** | **(GameHelp)** | Visual Pinball's name, so other frontends find the file.  This is the one to begin with, and the one we recommend |
| **Instruction Card** | **(InstructionCard)** | VPinFE's name.  Clearer in a folder, but other frontends may miss it |

The choice names only new files.  A file already in a place keeps its own name when you **Replace…** it or add a page, and VPinFE reads either name, so nothing you have stops showing.  Media downloaded from the online source is named the same way, and one already there is refreshed under the name it has.

### Wheels

**Wheel Set** chooses an alternate wheel style, kept in a folder under `medias/wheels/` in the game's folder.  The choices are **Each game's own wheel**, **Logos in place of wheels**, and one for each style folder VPinFE finds.  A game without the style you pick keeps its own wheel, and a theme can override the choice.  It takes effect when the windows reopen.

The most disk the Manager's small pictures may use is **Thumbnail Cache Limit**, under **Settings > VPinFE > Manager**, as [Manager Settings](Settings-Manager) describes.

## Assets

**Assets** is the same list for supporting files.  A game folder holds more than pictures: a ROM, sound packs, a script, a point of view.  Turn a kind off if your library does not keep it, and VPinFE stops showing and counting it.

The switches fall into three groups, by where the files show.  The table itself has no switch, because a game without one has nothing to play.

| Where it shows | Switches |
|---|---|
| A row on [Assets](Assets), found by the table's name | **Backglass**, **B2S Pro Backglass**, **Table INI**, **Table Script**, **Score View Layout**, **Point of View**, **Nixie Layout** |
| A row on [Assets](Assets) for the folder as a whole | **PUP Pack**, **Serum Color**, **VNI/PAL Color**, **AltSound**, **Music**, **DMD Folder** |
| A column on [Games](Games) and in a game's own panel | **ROM**, **Table Patch**, **Author's Notes**, **Metadata**, **Media** |

With a kind off, it leaves:

- the [Assets](Assets) page, rows and column both,
- the asset columns on [Games](Games) and [Tables](Tables),
- the Assets block of a table's panel and the count in its header.

Nothing is deleted.  The files stay, and the API still serves them, so a theme or a launcher that reads one is unaffected.

## Checks

Each switch is a check that looks for a gap across the library, and a check left on reports every game or table it finds a gap in.  The checks are what **Needs You** on [Overview](Overview) lists, and turning one off stops it being counted and listed.  All ten start on.  They sit in four groups, named for where the gap is.

| Group | Check | What it tests |
|---|---|---|
| Game Folders | **Unreadable Folders** | A game folder's info file cannot be read.  Overview lists each folder with what went wrong. |
| Game Folders | **Games With No Tables** | A game has no table file.  "Drop a table file on the game, or search for one on Virtual Pinball Spreadsheet". |
| Game Folders | **Older Format** | A game's info file was written by an older VPinFE.  Overview offers **Upgrade** beside it. |
| Matching | **Unmatched Games** | A game has no Virtual Pinball Spreadsheet match, so "its data is not applied to these games". |
| Matching | **Tables With No VPS Release Matched** | A table of a game on the Virtual Pinball Spreadsheet has no release picked, so VPinFE cannot tell when it is updated. |
| Matching | **Games With No Year** | A game has no year, so sorting and filtering by year place it arbitrarily. |
| Media | **Games With No Playfield** | A game has no playfield picture, so the frontend has nothing to show on the playfield screen.  **Download Media** is beside it. |
| Media | **Games With No Backglass** | A game has no backglass picture, so that screen is empty.  **Download Media** is beside it. |
| Media | **Games With No Media** | A game has none of the kinds you collect.  The folder may be empty. |
| Tables | **Missing ROMs** | A table declares a ROM that PinMAME does not find.  "The table will not boot: PinMAME has nothing to load". |

On Overview the rows run in order of what they cost you: a table that cannot start first, then what is missing, then tidy-up.  A check you turned off has no row and is not counted anywhere.  Turning off a media kind removes the checks that need it.

**Stop Checking** on a row of [Overview](Overview) does the same as turning that check off here.  The row then waits under _Dismissed_, marked **Not Checked**, and **Check Again** there turns the switch back on.  Two rows about the info files have no switch here: **Could Not Save** and **Written by a Newer VPinFE**.  The rows about this device, such as **No Working Launcher**, are not on this page either.  They are under **Overview** on **Settings > VPinFE > Manager**, as [Manager Settings](Settings-Manager) describes.

**PinMAME Folder** sits under the list of folders.  A table that has no `pinmame/roms` folder of its own reads its ROMs, scores and PinMAME settings from this one shared folder, so they live in one place that every device playing the library can reach.  A table with a `pinmame` folder of its own keeps using it.  Setting the folder moves nothing.  **New ROMs Go In** picks where a ROM you add or import goes, **Each game's folder** or **The PinMAME Folder**, and a game with a folder of its own keeps its ROMs there either way.  [Games](Games) moves a game's files between the two.  Under the field a line says how many ROMs the folder holds.  Where VPX already reads a folder, a line offers **Use the folder VPX already reads**.  A device that reaches the folder at another path is offered **Use that path**.  When the folder cannot be reached, a table says it cannot tell whether it has its ROM, in place of **Missing ROM**.

Every game folder holds an info file: the game's id, its spreadsheet match, your rating and how often you have played it.  **Upgrade** on the **Older Format** row asks **Upgrade every game to the current format?** and says **Each game's metadata file is copied first, so this can be undone**.  Confirm, and it runs as a job under [Jobs](Jobs) and ends with "Upgraded {count} games".  The copies it made are on the Backups page, if you want to restore one, as [Backups](Backups) describes.

VPinFE does not repair a folder that cannot be read, since it would have to guess what the file meant to say.  Open or replace the file in the folder named, and the game returns when the library is read again.

## Automatic

**Automatic** is what VPinFE does without being asked.  Four are choices and three are switches, and none of them removes a game.  Most libraries leave them as they are.

| Setting | Default | What it does |
|---|---|---|
| **Reload** | **Never** | Reloads every game folder on this schedule, so games added or removed outside VPinFE show up on their own.  The choices are **Never**, **Hourly**, **Every 6 Hours** and **Daily**. |
| **Match New Games** | on | When you add a game, finds it on the Virtual Pinball Spreadsheet by its folder name and fills in its title, maker, year, type and themes. |
| **Update Game Details** | off | When a newer spreadsheet downloads, copies its changes to the title, maker, year, type, themes and guides of your matched games. |
| **Get Media for New Games** | on | When you add a game, gets the media it is missing from your sources once it is matched, and takes its backglass picture from its backglass file.  Never replaces your media. |
| **Delete Pictures Older Than** | **Never** | Once a day, deletes the pictures you took that are older than this: **1 Month**, **3 Months**, **6 Months** or **1 Year**.  Never deletes a kept picture. |
| **Pictures Kept per Game** | **All** | Once a day, deletes a game's oldest pictures beyond this many: **1**, **3**, **5** or **10**.  A kept picture does not count toward the limit. |
| **Keep Jobs For** | **1 Month** | How far back [Jobs](Jobs) reaches: **1 Week**, **1 Month**, **3 Months** or **1 Year**.  Older jobs are removed. |

### Reading the library

**Reload** is how often the library is read from disk again.  It also reads media and assets, not just tables.  The library is read at startup either way.  A read walks every game folder, so a short interval is slow over a network share.  It takes effect after VPinFE restarts.  Each read shows as a **Scan the Library** under [Jobs](Jobs).

### Matching and media

- **Match New Games** matches a game VPinFE has not seen before to the spreadsheet, from its folder name.
  - Leave it on: the spreadsheet match is what lets media, game details and release lists work for a game.
  - It runs at startup, on each library read and when a game is added, and a game still waiting is tried again.
  - It never overrides a match you made or a "no match" you declared.  Off, a game stays unmatched until you match it yourself.
- **Get Media for New Games** gets the media a new game is missing from the sources you have on under **Media**, in their order, once the game is matched, and makes it from its own backglass file straight away.
  - It fills empty slots only and never replaces a file, and it covers only the kinds you collect.
  - It runs as a media fill that you can follow under [Jobs](Jobs).
  - Turn it off if you curate your own media, or want nothing downloaded without you asking.  For games already here, use **Download Missing Media…** on [Media](Media).

### Pictures

The two pictures settings are off to begin with.  They run when VPinFE starts and then once a day, and show in [Jobs](Jobs) as **Delete Old Pictures** only when they deleted something.  [Pictures](Pictures) says what a kept picture is.

### Game details

**Update Game Details** is off by default, and nothing is copied while it is.  On, VPinFE copies title, maker, year, type, themes and guides onto every matched game, writing only fields that differ.  It does this whenever the spreadsheet on this device is not the one it last copied from, which includes the first time.  A game with no match is skipped.

## Discovery

**Discovery** decides what the Home tab of [Discovery](Discovery) shows, and how often VPinFE looks online for the Virtual Pinball Spreadsheet.  The page has two groups: **Updates** and **Home Shelves**.

![Settings > Library > Discovery with the Home Shelves list, one shelf switched off, Reset showing and a shelf's Move menu open](images/settings-library-discovery.png)

### Updates

**Show Updates** puts the number of your games with an update beside Discovery in the left menu, and shows the Updates shelf and the notices on a game.  It is on to begin with.

### Home Shelves

**Home Shelves** is the list of shelves on the Home tab of [Discovery](Discovery), in the order Home shows them.  Each row has the shelf's name, a line saying what it holds, a drag handle, a button with a menu, and a switch.

- The switch is named for its shelf.  Turn it off and Home stops showing that shelf.  Turn it on and the shelf returns to its place in the list.
- The order here is the order on Home, top to bottom.  Drag a row by its handle to move its shelf.  To do it from the keyboard, press Space on the handle and use the arrow keys.
- The button's menu has **Move Up** and **Move Down**, for moving a shelf without dragging.
- Every change is saved as you make it, and Home shows it when you next open it, with no restart.
- **Reset** appears once the list differs from the way Home starts, and puts every shelf back on, in the order Home starts with.

If you switch every shelf off, Home says **Every shelf is off**, and **Choose Shelves** brings you back to this list.  [Discovery](Discovery) describes what each shelf holds.

### The spreadsheet

**Virtual Pinball Spreadsheet** is how often to download the latest copy.  Matching, game details and new releases all read it.  The choices are **Never**, **Daily**, **Weekly** and **Monthly**, and the default is **Daily**.  Daily is every day, Weekly every 7 days and Monthly every 30.  VPinFE looks for a due download when it starts and then every hour, so the interval is when a download can start and not an exact time.

Under it, "Last Checked" says when VPinFE last asked, such as "23 hours ago", or "never".  Hover it for the date and time.  **Check Now** asks straight away, then says **VPSdb updated** if the file changed or **Already up to date**.  If it fails it says **Could not check**.  This is about the spreadsheet only.

## When something looks wrong

- A count on [Overview](Overview) went down after a change here.  A kind or a check you turned off is not counted.  Turn it back on.
- A file is in the game's folder but not on the page.  Its kind is off under **Media** or **Assets**.
- Nothing is downloaded for a new game.  **Match New Games** may be off, the game may be unmatched, no source may be on under **Media**, or the kind may be off.  A game with no match and no backglass file has nothing to look up.
- A shelf is missing from Home.  It is switched off under **Home Shelves**, or it has nothing to show, since Home leaves out a shelf that is empty.
- "Last Checked" keeps saying never.  The schedule is **Never**, or the first download has not happened.  Press **Check Now**.  If it says **Could not check**, the spreadsheet host cannot be reached from this device.
- Details did not change after **Update Game Details** was turned on.  The game is unmatched, its fields already agree with the spreadsheet, or the spreadsheet has not changed since the last copy.
- A folder shows **Not connected** or **Not answering**.  A share dropped.  Adding a game asks where it goes until it is back.
- A folder shows **No permission**.  On a Mac, allow VPinFE under Files and Folders in Privacy & Security, then press **Try Again**.
- A change has not taken effect.  Look for **Restart needed** or **Frontend restart needed** beside it.
- A page is missing from Settings.  The pages are there when this device curates a library, and **Folders** is also there on a device that only plays games.  Turn on the **Library** feature under **Features** on **This Device**, as [This Device](Settings-This-Device) describes.

## Less common cases

- On **Folders**:
  - **Put New Games Here** is offered on a folder of games that is not already the one, and a single game folder cannot take new games.  While the folder is read-only or away, adding a game asks where it goes instead.
  - When no folder can take a new game, because they are all single game folders or none is reachable, a line under the list reads **None of these can take a new game**.
  - Beside **Import a Library**, a line names the program and how much there is to review, and after an import it names the program and when.
  - With no folder at all the page says **No folders yet** and asks for the one your games are in.
- On **Media** and **Assets**:
  - **ROM** off hides the ROM column and the count, but **Missing ROMs** still reports a table that will not launch, because that check is about a game not starting and not about what you collect.
- On **Checks**:
  - **Missing ROMs** counts nothing where VPinFE cannot tell, such as with no Visual Pinball X set under [Setup](Setup): the ROM is unknown and not counted.
  - When every check is off, or all are clear, [Overview](Overview) says **Nothing needs you**, and a **Choose Checks** button opens this page.
  - If some games could not be upgraded, **Upgrade** says **Upgraded {done} of {total} games** and the **Could Not Save** row names the folders, with the reason.  A game whose file could not be written still works, but its changes last only until VPinFE restarts.  Make the folder writable and run **Upgrade** again.
  - **Written by a Newer VPinFE** shows only when it is true: some games were saved by a later VPinFE.  This build reads what it understands and leaves the rest alone.
- On **Automatic**:
  - **Get Media for New Games** stops if you turn the switch off while it runs.
  - A read that comes due while the library is busy is skipped and the next one runs on time.
- On **Discovery**:
  - With **Never** on **Virtual Pinball Spreadsheet**, VPinFE still downloads one if there is none on disk at all, so matching has something to read, and does not update it afterwards.
  - **Update Game Details** follows the spreadsheet changing and not the clock: it runs at the next hourly wake after a new spreadsheet arrives.
