# Importing a Library

If your tables are in PinballX, PinballY or PinUP Popper, VPinFE can read that library and make a game folder for each table, with the media, ROMs and play history that go with it.  It also takes a plain folder of tables.

You come here once, when you move to VPinFE, or again when you want to bring over a second library.  The import asks a few questions, shows you exactly what it will do, and only then starts.  Most of the questions have an answer already chosen from what it found, so a first import is mostly a matter of reading each page and pressing the forward button.

<!-- SCREENSHOT importing-start.png | the first page, Import a Library, with Coming From and Folder -->

## Where to start it

- From the Tables step of [Setup](Setup), under **In another frontend**.
- From **Import a Library** on **Settings > Library > Folders**, beside **Add a Folder**.  When a device has no folders yet, the button is there in the notice that says so.

**Import a Library** is shown only when the Library Importer extension is available and the install has the Library feature.  [Extensions](Extensions) says what each extension is.

Each page opens with what the import found already chosen.  A page with nothing to ask is skipped, so you may see fewer than nine.

## Before you start

- The program's own folder is what VPinFE reads.  For PinballX or PinballY, that is the folder holding `Databases`.  For Popper, it is the folder holding `PUPDatabase.db`.
- A library on another computer works if you can reach its folder, such as across a network share.  The old computer's paths are read as the ones on your share, and the summary says "Reading {recorded} as {local}" when it has done that.
- From PinballX, PinballY or Popper, your tables are not changed, because the import copies them by default.  A folder of tables you point at gets a folder made for each loose table where it lies.
- Matching games to the Virtual Pinball Spreadsheet needs the catalog.  Without it the import still runs, and every game comes in unmatched: see [Games](Games).

## The pages

1. **Import a Library**.  Under **Coming From**, choose PinballX / PinballY, PinUP Popper or **No frontend**, then the **Folder**.  With **No frontend**, the **Folder** here is not used and the next page asks where your tables are instead.  A folder that does not look like the source you chose is refused with "That does not look like {source}", and one that cannot be reached with "That folder is not reachable from here".
2. _Reading it as_ your source.  VPinFE shows where each kind of thing lives: **Tables**, **Media**, **ROMs**, **Sound and Color**, **Music**, **PUP Packs**, **Saved Scores** and **Play History**.  Most are worked out from the source and say so.  Anything left empty is not imported.  A frontend with more than one system adds a **Systems** list, so you can leave some out.
3. **Tables**.  Every table found, with **Filter by name** and the chips **New**, **In VPinFE** and one for tables hidden in the source.  **Select All** and **Select None** act on the rows shown, and a count says how many are ticked.  A game already in VPinFE is left alone unless you tick it, and then it is only given what it is missing, never replaced.  Its row says how it was recognized, "Same folder", "Same VPS entry" or "Same table file", and what ticking it would add, such as "adds 2 tables, its ROM and its play history".
4. **Match games to VPS**.  The page says what a match is: VPS, the Virtual Pinball Spreadsheet, is the community's database of tables, and a game that matches an entry gets its proper name, media and update notices.  **Games to Match** lists the games VPinFE could not settle on its own, each with the reason, "Two entries" or "IPDB says another entry" or none, and the entry it would offer.  **Change...** picks another entry, and _Show All_ and **Hide the Settled** bring the settled rows in and out.  A game you leave is still imported, as **Not matched**, and you can match it afterwards from [Games](Games).
5. **Names and details**.  Asked only when the spreadsheet would name a matched game differently from your source.  Choose whether matched games take their folder names, title, maker, year and type **From VPS**, or keep the names your source has.  **Choose which** keeps yours for the fields you tick under **Keep Yours For**, each with how many differ.  Details you keep are saved as your own edits, so they show over the spreadsheet's.
6. **Media**.  Asked when the source has pictures.  The page lists the kinds of picture your games come with, with how many of each, and every one of them comes across.  Wheel images are either wheels or logos, and the old frontends do not tell them apart, so **Your Wheel Images Are** asks, with the one VPinFE thinks it sees marked.  It shows a few of yours to help: a wheel is the picture a theme scrolls through to pick a game, and a logo is the game's title as a picture.  If you say **Logos**, **Wheel Set** is set to Logos so a theme keeps showing them.  **Get Missing Media** fills gaps from VPinMediaDB afterwards and never replaces yours, and only works for games matched to the spreadsheet.  **Manufacturer Logos** adds a logo for each maker the folder has not got.
7. **ROMs and more**.  A switch for each thing found, with the number of games it comes with: **ROMs**, **High Scores and Game Settings**, **Sound and Color Sets**, **Music** and **PUP Packs**.  A thing the source does not have is not listed.  The page says how many tables need a ROM that is not there.
8. **A folder for each table**.  Asked when there are table files to carry.  Choose **Copy them** or **Move them**.  Copying leaves your folder as it is.  Moving leaves no second copy, so whatever else opens those tables will no longer find them, and for a frontend the page says "After moving, {source} won't find these tables".  **Library Folder** is where VPinFE keeps your games, with a folder for each table, and it is asked for whether you copy or move.  It starts with a suggested folder, says "VPinFE creates it" when the folder is new, and shows the space needed and what is free.  A moved table is not forced into your source's folder.  A library folder you point at needs no copy: its loose tables each get a folder where they lie.
9. **This is what will happen**.  The summary, with what comes across and what is left behind.

A step that takes longer than a second, such as reading a large source or matching games to the spreadsheet, shows a bar and a line about what it is doing just above the buttons.  The line says "Working" until the step reports more, and then says what it is on, with "({done} of {total})" after it when it knows the total.  The forward button is dimmed until the step is done.  **Back** and **Cancel** stay available.

<!-- SCREENSHOT importing-tables.png | the Tables page with the chips and a filter -->

## The summary

The last page is the whole import in rows, so read it before pressing the button:

- **Reads As** and **Folder**: what it took your source to be, and where.
- A row for each kind of thing, with the folder it will read from or "not being imported", and **Missing ROMs** where tables need one that is not there.
- **VPS Matching**, or **Not Matched to VPS** with how many were not found, could be two entries, or where IPDB says another.
- **Already Here** says how many existing games are given what they are missing and how many are left alone, and **Left Out** how many new ones you did not tick.
- **How** and **Going Into**: copied, moved or put in a folder where they lie, and where to.  **Space Needed** shows the room, and the import will not start when there is not enough: "Needs {size}, but only {free} is free on {where}".
- **What Comes Across** counts **Games**, **Tables**, **Media Files**, **Backglasses and Settings**, **Games with Play History** and **Matched to VPS**.
- **Left Behind**: pictures and videos VPinFE has no place for, such as pictures and videos.

Under the rows are notes on what the import found while reading, such as a file it could not parse, an encoding it had to guess, or "Not imported, because this device does not play them: {systems}".  They do not stop the import.

The button says what it will do: **Copy N tables**, **Move N tables**, **Put N tables in folders**, **Use this folder** or **Import N games**.  When there is nothing left to import it says "Nothing left to import" and the button cannot be pressed.

<!-- SCREENSHOT importing-summary.png | the This is what will happen page -->

## After you press the button

The import runs as a job, and you can leave the page.  The foot of the rail names the game it is on, as "Game {number} of {count}: {name}", and [Jobs](Jobs) shows the same with "Made {made}, filled {filled}, failed {failed}".  **Stop** ends it after the game it is on.  What it has made so far stays, and the job says "stopped with {left} left".

When it ends, a notice says "Import finished", "Import finished - did not come across: {count}" or "Import stopped", with **View report**.  A [Games](Games) or [Tables](Tables) list you have open shows the new games at that point, without a reload, as long as nothing is open in the panel, no row is ticked and the search box is empty.  Otherwise it keeps what you are doing, and **Reload from Disk** brings the new games in.

## The report

The report opens from that notice, from **View Report** on the job in [Jobs](Jobs), and from the line beside **Import a Library** on the Folders page, which reads "{program}, {count} to look at" until everything is settled and "{program}, imported {when}" after.  **Open in Its Own Tab** keeps it beside the Console while you work through it.

It is a to-do list, in the order you would work down it:

- **Needs a Look**.  **Not Imported** lists games that failed, with the reason, **See the Log**, and **Try These Again**, which starts a second import with just those ticked.  **Need a ROM** lists tables whose ROM is not there, with **Add the ROM**.  **Not Matched to VPS** has **Match**, and **Nothing for the Wheel** has **Add a Wheel**.  Each link opens that game at the right place.  When you fix one, its row keeps a tick, **Added** or **Matched**, and moves down, so the list shortens without losing your place.
- **Good to Know**.  **Already in VPinFE, Left Alone** has **Open** and **Add What These Are Missing**.  **DMD Positioned on Its Own** lists games whose DMD sits at a place of its own, with **Displays**.
- **Left Behind** repeats what the summary said.
- **Imported** counts what came across, with **Show All {count} in Tables** to see every game it made.

A group longer than a few rows names the first and ends with "{count} more", which opens the rest in [Tables](Tables).  [Filling-Media](Filling-Media) covers anything still missing.

## Running it again

An import can be run again.  Games already in VPinFE are left alone unless ticked, so a second run adds the new ones and fills gaps in the old without changing what you have set.

## Jobs people do here

To bring over a PinballX library, choose PinballX / PinballY, point **Folder** at the folder with `Databases`, and read each page.  Press the button when the summary looks right.

To keep your own game names, choose **As in {source}** on the names page, or **Choose which** and tick the fields you want to keep.

To import only a few tables, press **Select None** on the Tables page, then tick the ones you want.

To fix up what the import could not, open the report and work down **Needs a Look**.

## When something looks wrong

- **Import a Library** is missing.  The Library Importer extension is not running, or the install has no Library feature.  See [Extensions](Extensions).
- "Nothing this build can read is in that folder".  The folder is not one a supported frontend uses.  Pick the one holding `Databases` or `PUPDatabase.db`.
- Tables found but no media.  The folder for media on the second page is empty or wrong.  Point it at the right folder.
- Every game is **Not matched**.  The catalog may not be available, or matching may be off: the summary says "Switched off, so no game is matched" or "VPS is not available, so no game is matched".
- The summary says "Needs {size}, but only {free} is free on {where}".  Choose a **Library Folder** with room.
- A table lands without its ROM.  The report lists it under **Need a ROM**, and **Add the ROM** opens where to put it.
