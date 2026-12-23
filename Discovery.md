# Discovery

You want to know whether a game you have heard about is in your library, and which files you hold for it and which you are missing.  Discovery lists every game the Virtual Pinball Spreadsheet (VPS) knows, and every release of every file kind it lists, and sets your library against them.

It is in the left menu after **Collections & Tags**, under Library.  It opens on **Home**, where each shelf answers one question, such as which of your games has a newer version and which games you do not have yet.

| You want to... | Go to |
|---|---|
| See what needs attention in your library | [Home](#home) |
| Know how VPS and your library are matched | [How your library is compared with VPS](#how-your-library-is-compared-with-vps) |
| Browse every game or release VPS lists | [All Games and Releases](#all-games-and-releases) |
| Find the games of one author, maker or theme | [Search and filters](#search-and-filters) |
| Download, update or import a file | [The pane](#the-pane) |
| Add a game you do not have | [Adding a game you do not have](#adding-a-game-you-do-not-have) |

![the Discovery page on the All Games tab with a game you hold selected, its Table section open beside the list](images/discovery-page.png)

Every other page in Library starts from what you already have.  This one starts from VPS, so it is the place to look for a game you do not own yet, for the newest release of a table, or for the backglass, ROM or PUP Pack a game you do own is still waiting on.

## Home

![the Discovery page on the Home tab, a column of shelves with a row of tiles on each, from New on VPS down to Your Views](images/discovery-home.png)

Home is the tab Discovery opens on.  Each shelf on it answers one question about your library and VPS, with a row of tiles for the answer.  Press a tile to open its game in [the pane](#the-pane), or press **See All** at the right of a shelf's heading to open everything the shelf counts in a grid.  A shelf with nothing to show is left out, so a small library gets a short page.  **New on VPS** and **Your Views** always stay.

| Shelf | The question | A tile | **See All** |
|---|---|---|---|
| **Updates for Your Games** <!-- confirm: Update and Update All are not merged yet (media sources).  Check against what lands. --> | Which of my games has a newer version of something I hold? | The game, with a line for each later version, such as a table going from one version to another.  After two lines it says how many more.  Opens the game's pane, or [Games](Games) for a game matched to no VPS entry.  A game with newer media files names the source in bold and has **Update**, and **Update All** above the tiles takes every game's, with one **Undo** in [Jobs](Jobs).  A source that says nearly all its files changed at once shows a warning row, and **Update All** asks first. | [Games](Games), on the games with an update |
| [**New on VPS**](#new-on-vps) | What did VPS add lately? | One release: its kind, the game, who made it and how long ago, and its version.  **Mod** marks a mod and **Have**, beside the name, a release you hold.  Opens the game's pane. | **Releases**, on the same window and kind |
| **Wanted** | What have I marked as wanted? | A release or a game you marked.  Opens the pane. | A grid of everything on your Wanted list |
| [**Missing from Your Games**](#missing-from-your-games) | Which of my games lacks something VPS lists or a source can supply? | The game, with "{count} on VPS" and "{count} from a source".  A **Take** button fills the empty slot from the source when one has a picture ready.  Opens the pane. | [Games](Games), on the games the kind counts |
| [**Games You Don't Have**](#games-you-dont-have-and-other-versions-of-your-games) | Which games on VPS could I add? | The game, its maker and year, and "Tables by {count} authors".  Opens the pane, where **Add to Library** is. | **All Games**, on a view of the same name |
| [**Other Versions of Your Games**](#games-you-dont-have-and-other-versions-of-your-games) | Do I hold a game with this title made by another maker or in another year? | The game, its maker and year, and the one you hold, such as "You have" followed by its maker and year.  Opens the pane. | **All Games**, on a view of the same name |
| [**Games to Match**](#games-to-match) | Which of my games have no VPS match, and which entry do they look like? | The game, and "Looks like" followed by the entry's maker and year.  Opens the match picker on that game. | [Games](Games), on **Unmatched** |
| [**Library Health**](#library-health) | Which of my games needs a look? | The game, with "{count} of your games" on a duplicate.  Opens the game's pane, or [Games](Games) when VPS lists no such entry. | [Games](Games), on **Duplicates** or **No Tables** |
| [**Opened but Not Imported**](#opened-but-not-imported) | Which game did I open on VPS and not import? | The game, with "You opened its page" and how long ago.  Opens the pane. | None |
| [**Authors You Collect**](#authors-you-collect-and-your-views) | Whose work do I hold most of? | An author, with how many releases of theirs you hold and how many are new.  Opens the author's page. | None |
| [**Your Views**](#authors-you-collect-and-your-views) | Where are the views I saved? | A view, with the tab it opens and how many games it shows.  Opens that view. | None |

**Missing from Your Games**, **Games You Don't Have**, **Other Versions of Your Games**, **Opened but Not Imported** and **Authors You Collect** set your library against VPS, so they stay empty until the library has been compared with it.  The shelves run top to bottom in this order until you change it.  **Settings > Library > Discovery** switches a shelf off and puts the shelves in your order.  [Library Settings](Settings-Library) covers it.  With every shelf off, Home says **Every shelf is off** and **Choose Shelves** opens that page.

### New on VPS

Two drop-downs sit at the right of the heading.  The first sets the window: **Past Week**, **Past 2 Weeks** or **Past Month**.  VPinFE remembers the one you pick.  The second picks what the tiles show: **All**, **Your Games** (releases of games you hold), or one kind such as Tables or Backglasses, each with its count.  A kind with nothing new is not offered.  Only the kinds your library collects appear, as [Library Settings](Settings-Library) describes.

A release VPS re-dated reads with its version and the one it had before.  **See All** opens **Releases** on the window and kind you chose.

### Missing from Your Games

The drop-down lists the kinds your games lack, each with a count.

- From VPS: backglasses, ROMs, points of view, wheels and toppers.
- From a source: media such as playfields, which a source can supply.

Pick one to see its games.  A game appears once on a kind, with how much VPS lists and how much a source offers.

### Games You Don't Have and Other Versions of Your Games

Both list games VPS has a table for in a format your launchers play, the ones the most people made a table for first.  A table you hold that is not matched to its VPS game does not count as one you have, so match your games and they leave the shelf.  **Other Versions of Your Games** is the part of **Games You Don't Have** that shares a title with a game you hold, such as the same name from another maker.  Its **See All** adds an **Have Other Version** column to **All Games**.

### Games to Match

A game is listed when it has no VPS match and VPS has one entry with the same title, listed in its year or the year either side.  A game with no year is not listed.  Press a tile and the match picker opens on that game, as on [Games](Games).  Once you match it, the shelf is read again and the game leaves.  **See All** goes to the **Unmatched** view, which also lists the games with no likely entry.

### Library Health

The drop-down switches between two findings, each with a count.

- **Duplicates** lists a VPS entry that two or more of your games are matched to, until every one of them is marked **Not a Duplicate**.  It says how many are marked **Not Duplicates**.
- **No Tables** lists games with no table file.

Neither needs the library to have been compared.  On [Games](Games), the **Duplicates** view adds a **VPS Entry** column that reads **Shared** where another game of yours is matched to the same entry.

### Opened but Not Imported

A game is listed when you pressed a release's link in its pane, the one that opens the release on its site, in the last 24 hours, and your library has no such game.  The latest comes first.  The game leaves the shelf when you import a file for that release or add the game.

### Authors You Collect and Your Views

**Authors You Collect** lists up to eight authors, the ones whose releases you hold the most of.  Beside the count in your library, "{count} new" counts their releases on **New on VPS** for the window.

**Your Views** has a tile for each view on **All Games** and **Releases**, including the ones that come with VPinFE and the ones you saved.  A **Marks** tile with **Ignored** appears when you have ignored something.  The counts fill in after VPS loads, and a view with filters has none until the library has been compared.

### Marking from a tile

Right-click a tile, or press and hold it, for the choices that fit it, such as **Add to Wanted** and **Ignore Game**.  An ignored game or release is left off Home and the counts there, and search still finds it.  **Stop Ignoring** takes the mark off, from the grid **Ignored** opens.

## How your library is compared with VPS

**All Games** and **Releases** show what your library holds of each game and release by comparing the two, and VPinFE runs that comparison on its own.  It runs when VPinFE starts and again whenever the list it holds from VPS changes.  Nothing on this page starts it.

- While it runs, **Comparing…** shows above the grid, and [Jobs](Jobs) lists it.
- When it ends, the grid fills in.  The foot reads "{count} games, {held} in your library", with "Compared {when}" beside it.
- Before the first comparison, **All Games** is VPS's list and nothing says which games you own.  **In Library**, the file cells and **Matched** are blank, the foot reads "{count} games", and the shelves on Home that need a comparison stay empty.

The result is a snapshot.  Files you add or remove outside this page show at the next comparison, and a game you add from this page updates its row on its own.

VPS's own list is downloaded on a schedule, which **Settings > Library > Discovery** sets, with **Check Now** beside it.  [Library Settings](Settings-Library) covers it.

Only a game that is matched to VPS can be found in VPS.  A table that is not matched to its VPS game does not count as one you have, so the game reads as one you do not have.  Match it on [Games](Games) and it stops counting as missing.  **Games to Match** on Home lists the likeliest ones.

## All Games and Releases

The strip at the top has three tabs: **Home**, **All Games** and **Releases**.  Discovery opens on **Home**, and on **All Games** when a link names a game.

- **All Games** has a row for each game VPS lists, with its picture, its name, and the manufacturer and year under the name.
- **Releases** has a row for each file VPS lists, newest first.  A row is a release, such as one version of a table or one backglass, with its game's name above the manufacturer and year.

Press a row on either tab to open its game in [the pane](#the-pane).  Each tab has its own views, sort and filters, so a view saved on one is not offered on the other.  The foot reads "{count} games, {held} in your library" on **All Games** and "{count} releases" on **Releases**.

Sorting, filtering, the columns menu and the row menus work as [Grids and Panels](Grids-and-Panels) describes.  Every column but **Game** has its own filter, and filters on several columns combine.

## The All Games grid

Two views come with **All Games**, picked with **View**.  A shelf's **See All** on **Home** opens a third, named for the shelf and already filtered.  **Save As…** in the columns menu keeps it.

| View | What it shows |
|---|---|
| **Everything** | Every game VPS lists, with **In Library**, a cell for each kind of file, and **Anything Missing**. |
| **Missing from Your Games** | Games you do have where VPS lists more files than you hold. |

**Everything** shows these columns:

- **Game** is the picture and name, with the manufacturer and year under it.
- **Status** reads **Wanted** or **Ignored** for what you marked and is blank for the rest.  Its filter also offers **None**.
- **In Library** is **Yes** or **No**.
- Each kind of file has a column: **Table**, **Backglass**, **ROM**, **PUP Pack**, **Serum or VNI**, **AltSound**, **Point of View**, **Rule Sheet**, **Wheel** and **Topper**.
  - A cell reads **Matched** where you hold a file of that kind that is matched to a VPS release, **Unmatched** where you hold a file that is matched to none, and **Missing** where VPS lists one and you hold no file.
  - It stays blank where VPS lists none and you hold none, so a blank is nothing to chase.
  - Hover a column's header for what each value means.
- **Anything Missing** reads **Missing** when any kind in the row does.

Only the kinds your library collects get a column.  Switch kinds off or on under **Settings > Library > Media** and **Assets**, which [Library Settings](Settings-Library) covers, and a kind you do not collect never counts toward a gap.

The columns menu holds more, off to begin with in the built-in views:

- **Playable** is **Yes** where VPS lists a table your launchers can play.
- **Matched** is **Yes** where a file you hold is matched to a release VPS lists for the game.
- **Have Other Version** is **Yes** where you have another game with the same title.
- **Table Authors** is how many people are named first on the tables you can play.
- **Manufacturer**, **Year**, **Type** and **Game Themes** are the game's own facts, which the first column already carries.  **Manufacturer** and **Type** filter by checkbox, and **Year** sorts and filters as a number.

![the columns menu on All Games, scrolled to Playable, Matched and Have Other Version](images/discovery-all-games-columns.png)

A view a shelf opens turns on the columns it filters by, so **See All** on **Other Versions of Your Games** shows **Have Other Version**.

A column of a few values filters by a list of checkboxes, each with its count.

![the All Games grid with the filter on In Library open, a checkbox for Yes and one for No, each with its count](images/discovery-all-games-filter.png)

## The Releases grid

**Releases** has one built-in view, **Everything**, newest first.  Its columns are **Game**, **Status**, **Kind**, **Version**, **Authors**, **Added**, **Have**, **Format**, **Features**, **Mod** and **In Library**.

- **Kind** filters by the kinds your library collects.
- **Authors** filters by who made the release.
- **Added** filters to **Past Week**, **Past 2 Weeks** or **Past Month**, or **Any time**.  In a saved view the window moves forward with the days.
- **Have** reads **Have** where your library holds that release and is blank otherwise.  Its filter offers **Have** and **Missing**.
- **Format** filters by the table format, such as VPX.  **Not recorded** is the releases that name none.
- **Mod** marks a release VPS tags as a mod or links to another release.  Its filter offers **Mod** and **Original**.
- **In Library** is **Yes** or **No** for the release's game.

![the Releases grid with the filter on Added open, offering Any time, Past Week, Past 2 Weeks and Past Month](images/discovery-releases.png)

**Have** and **In Library** are blank, and have no filter, until the library has been compared.

## Search and filters

Type in the search box on the tab row.  As you type, a list under it offers what the letters could mean, under **Authors**, **Makers**, **Themes** and **Games**.  An author, a maker or a theme shows how many releases it has, and a game shows its maker and year, so two games of one name can be told apart.  Move with the arrow keys and press Enter, or press a name.

- Choosing a game selects it, and its pane opens.
- Choosing an author, a maker or a theme opens its own page, below.
- Typing without choosing narrows the grid by the words it shows.  On **All Games** that is the name, manufacturer, type and themes.  On **Releases** it adds the authors and the version.

Filters are on the column headers, as the two grids above describe.

### An author, maker or theme

The page for one author, maker or theme opens in place of the grid, with **Back** above it.  It names the author, the maker or the theme, with which of the three it is under the name.  Hover an author's name to see the other names VPS credits them under.

- **Kind** is **All** or one kind of release, each with a count.
- **Show** appears once the library has been compared.  It switches between **Everything**, **Your Games**, **Your Games Without Theirs** (**Your Games Missing Files** on a maker or a theme) and **Not in Your Library**, each with a count.
  - On an author's page, **Your Games Without Theirs** is the games you hold where you hold none of the releases this page lists.
  - On a maker or a theme page, **Your Games Missing Files** is the games you hold that lack a file of the kind, or of any kind under **All**, that VPS lists.
- **Hide Mods** is on an author's page and drops the mods.
- **Playable Only** appears on **Table**, starts on, and keeps the tables in a format your launchers play.  Hover it for the formats.

![the page for one author, with Kind and Show set, Hide Mods and Playable Only, and a tile for each game you hold with a line that says Have](images/discovery-author.png)

A tile is a game, with its manufacturer and year, then how many of those releases VPS lists, such as "1 table".  For a game you hold, a third line says where you stand:

- **Have** where you hold a release this page lists.
- **Missing** where you hold the game and none of the releases this page lists.
- **Have another author's** where the release you hold is someone else's.  Hover it to see whose.
- **Have, author unknown** where the file you hold is not matched to a release, so VPinFE cannot say whose it is.  Match it in the game's pane.

Newest first.  Press a tile to open it in the pane.  **Show {count} More** under the tiles lists further games, and **No games match** says the choices leave nothing.  The search box narrows the tiles by name, manufacturer or year.

**Open in Grid** hands the same question to a grid as filters, so you can sort and filter what the page lists.  An author's goes to **Releases**, and a maker's or a theme's to **All Games**.

## The pane

Select a game and the pane on the right opens.  Its left side is a menu of sections: **Game**, **Table**, then a list under **Assets** and one under **Media**, for each kind your library collects.  A mark at the end of a section's name says where the game stands for that kind once the library has been compared:

- A check means the game has one.
- A dotted ring means VPS lists some and the game has none.
- A short bar means VPS lists none.
- A progress ring, a warning or an error mark means a download for it is under way, needs you or has failed.

Hover a mark to read it.  A game not in your library wears none.

**Game** shows the game's picture from VPS.  Press it to enlarge it.  Under it is a card for where the game stands with your library:

- A game you hold says **In your library**, with a row for each game of yours matched to the entry.  A row has its wheel, its name, and "Played {when}" or "Never played", and a press on it opens the game in [Games](Games).
- A game you do not hold says **Not in your library**, with an **Add to Library** button.

**Details** gives the **Type** (Solid State, Electro-Mechanical or Pure Mechanical) and **Game Themes**, and a **VPS** row with the game's VPS ID and a link to its entry.

The menu at the top of the pane has **Add to Library**, **Add to Wanted** or **Remove from Wanted**, **Ignore Game** or **Stop Ignoring Game**, **Open in Games**, **View on VPS** and **Download What's Missing**.

### A kind's section

![the Wheel section of a game you hold, with a card for the file it has, its Replace, Match to VPS and Remove buttons, and the releases VPS lists below under Online](images/discovery-pane-kind.png)

Each other section has two parts, **Have** and **Online**, each with a count.  A table can have any number of files, so the **Table** section can list several files you have.

- **Have** is a card for each file the game holds: its name and size, then the release it is matched to, such as "Matched to 1.0 · Skully63", with a link to the release on its site.
  - A file matched to no release says "Not matched to VPS".
  - A **Source** line shows only where VPinFE knows a source supplied the file, such as VPinMediaDB.
  - When VPS lists a later version of the release it is matched to, "Newer: {version}" sits beside it.
- The card has **Replace…**, which opens the same dialog as in [Games](Games), **Change Match** (**Match to VPS** while the file is matched to no release), and **Remove**, which asks before it deletes the file.
  - A table has no **Replace…** or **Remove** here, and has **Update** instead where VPS lists a later version of its release.  Delete a table or swap its file from [Tables](Tables).
  - A media file kept under its default name, such as the `wheel.png` VPinMediaDB writes, can be removed too when the game has no file of its own, and the question says every table loses it.
- A kind the game holds nothing of shows a dashed box that says **None** and **Drop a file here**, with **Import a File…**.  Where a kind holds one file, **Replace…** on its card does the same job.
- **Online** is a row for each release VPS lists that the game does not hold: its version, its authors, the date VPS added it, the site it is on, and its features.
  - The release a file you have is matched to is not listed again here.
  - A mod sits straight after the release it is based on, indented one step, and **Previous** and **Next** on the card follow the list in that order.
  - The link at the end of a row opens the release's page on its site.
- Where a long list needs it, a filter box sits above it.

The button at the top right of the pane that gives it the whole window also shows a card beside what you hold, with every file the game holds on the left.  The right card shows the release you pressed, with a larger picture and all of its authors.  The arrows step through the releases, and an author's name opens that author's page.

A media kind also shows the pictures VPinMediaDB and any other source you switched on offers.  Press the download button under one to use it as the game's picture for that kind.  What it replaces is kept in Backups, with the reason **Replace**.  [Filling Media](Filling-Media) covers the rest of the media sources.

Where the releases a source hosts show no picture, **Show Images** above the list reads the ones the source has.  An image that would replace one VPinFE placed shows beside the game's own, with two buttons under it.  **Keep Mine** keeps your image until a newer one is published, and **Ignore Updates** never offers a newer one for this game.  Both are marks, and each offers **Undo**.

### Update a table or use another release

A table card under **Have** with "Newer: {version}" beside its release has **Update**.  It opens "Get {version}", which says **Get the file**: "1. Download it from" the release's site, with a link, then "2. Then import it here".  Drop the file on the dialog or press **Choose a File**, and the plan that follows asks whether to replace the table, as [Adding Tables](Adding-Tables#replace-or-keep-both) describes.  The table keeps its plays, rating and collections, and its old file is kept in [Backups](Backups).  When the swap is done the table is matched to the release you took it from.

On a release under **Online** in the **Table** section, the icon **Use Instead** replaces your table with that release, for when the table you hold is the wrong one.  It opens the same dialog, titled for that release, and replaces the game's default table.  It carries less over, only the backglass, the B2S Pro backglass, score view layout and Nixie layout.  A game with no table kept in its folder says "Only a table kept in the game's folder can be replaced".  [Tables](Tables) has the other ways to swap a file.

### Import a File…

**Import a File…** takes a file you already have for that kind.  It sits in the empty **Have** box, and under the cards of a kind whose files have no **Replace…**.  Choose it on your device, or drop a file on the section.  The file goes through the same plan as a drop on the Manager, and [Adding Tables](Adding-Tables) covers that plan.  When the file replaces a media file, the old one is kept in [Backups](Backups).

A file you drop on a release is matched to it, and the plan says why: "Because you dropped the file on this release".  A file you import after opening a release's page is matched to that one, and the plan says so too.  Use **Match to VPS…** on a file you have when it is not matched.

If the game is not in your library, the first file you import or download adds it, in the folder new games go in.

### Download What's Missing

**Download What's Missing** in the pane's menu asks a source for the newest release of each kind the game lacks.  It lists the kinds, and **Download** starts them.  It is gray when no source can download anything the game lacks.  A source decides what it can offer, so you get a table or a ROM only when a source you switched on lists one.

A release a source can download has a download button at its end, named for the source.  Press it and the file downloads into the game.  A mark on the section says it is under way.  **Stop** at the foot ends the files not yet started.  A failed file has **Try Again** beside it.

## Adding a game you do not have

Select a game that reads **No** under **In Library** and choose **Add to Library**, from its right-click menu, from the menu in the foot, or from the button in the pane.  The result is a game with no tables.  It is named the way an import names a game, and it is matched to the VPS entry you picked, so the maker, year, type and themes are filled in from the start.  Nothing is downloaded by the add itself.

- With several games selected, or with a selection a search or filter partly hides, VPinFE asks first: **Add 3 games to your library**, with "Each becomes a game with no tables" and the names.
- If your library has more than one **Library Folder**, you are asked **Where should this game go?**  Pick one and press **Use This**.  Check **Always use this one, do not ask again** to stop being asked.  With only one folder, nothing is asked.
- VPinFE reports how many were added and lists any it could not add, with the reason, without stopping the rest.

**Add to Library** is gray until the library has been compared with VPS, or when every game you selected is already in your library.  Hover it and it says "Already in your library" when that is the reason.

If **Download Media for New Games** is on, the media fill is asked for the new game straight away.  [Library Settings](Settings-Library) covers the switch and [Filling Media](Filling-Media) the fill.

A game added this way is in the **No Tables** view on [Games](Games), counted by the **No Tables** row on [Overview](Overview) and by the line above [Tables](Tables), until you give it a table.  Drop a table file on the game, or use **Add Table…** in its panel, and [Adding Tables](Adding-Tables) takes it from there.  Add the same game by uploading a table later and it uses this folder instead of making a second one.

## Less common cases

- With no source switched on under **Settings > Library > Discovery**, a media kind lists no pictures to download.  VPS's releases and your own files still show.
- A release whose link VPS marks as not working says so when you hover its link.
- **Download What's Missing** is gray with "Nothing is missing that a source can download" when every kind the game lacks has no source to ask.
- A source that cannot be read says "Could not read what the media sources have", with **Try Again** under it.  A list VPS could not supply says "Could not read the files VPS lists".
- A game VPS lists no files for says "VPS lists no files for this game".
- **Open in Games** in the pane menu is gray until a game of yours holds the entry.  It says "Not in your library" when the library has been compared and none does, and gives no reason before the first comparison.
