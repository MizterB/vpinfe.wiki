# Discovery

You open Discovery when you want to know whether a machine you have heard about is in your library, and if it is, which files you hold for it and which you are still missing.  It lists every game the Virtual Pinball Spreadsheet (VPS) knows, one row each, and sets your library against that list.  It is in the rail after **Tags**, under Library.

![the Discovery page with a game selected on its Files tab](images/discovery-page.png)

Every other page in Library starts from what you already have.  This one starts from the catalog, so it is the place to look for a game you do not own yet, or for the backglass, ROM or PUP Pack a game you do own is still waiting on.

## Compare your library with VPS

When you open Discovery, the list is VPS's, and nothing says which games you own.  The line above the grid reads **Not compared yet**, and the **In Library** column and the file cells are blank.

1. Press **Compare with VPS** on that line.  The refresh button in the foot does the same.
2. VPinFE checks your library against the catalog as a job, also named **Compare with VPS**.  [Jobs](Jobs) shows it running.
3. When it ends, the grid fills in, and the foot says when the library was last compared.

The result is a snapshot.  Press **Compare with VPS** again after you add or remove files by hand.  Adding a game from this page updates that row on its own.

Only a game that is matched to VPS can be found in the catalog.  When some of yours are not matched, a line above the grid says so ("5 of your games aren't matched to VPS") and a click on it opens [Games](Games) on them.  Match those first, and they stop counting as missing.  [Games](Games) covers how a match is made.

## The grid

Each game is a row with its picture, its name, and the manufacturer and year under the name.  Search games narrows the list by name, manufacturer, type or theme.  The foot reads "{count} games, {held} in your library" once the library has been compared.

Sorting, filtering, the columns menu and the row menus work as [Grids-and-Panels](Grids-and-Panels) describes.  Three views, picked with **View**:

| View | What it shows |
|---|---|
| **Everything** | Every game VPS lists, with **In Library** and a cell for each kind of file, ending in **Anything Missing**.  The page opens here. |
| **Not in Library** | The games VPS lists that your library does not have. |
| **Missing Files** | Games you do have where VPS lists more files than you hold. |

**In Library** is yes or no, and the filter offers both.  Each kind of file has a column: **Table**, **Backglass**, **ROM**, **PUP Pack**, **Serum or VNI**, **AltSound**, **Point of View**, **Rule Sheet**, **Wheel** and **Topper**.  A cell reads **Have** where your library holds a file of that kind for the game, **Missing** where VPS lists one and you hold none, and stays blank where VPS lists none, so a blank is nothing to chase.  **Anything Missing** reads **Missing** when any kind in the row does.

Only the kinds your library collects get a column.  Switch kinds off or on under **Settings > Library**, which [Settings-Library](Settings-Library) covers, and a kind you do not collect never counts toward a gap.

**Manufacturer**, **Year**, **Type** and **Game Themes** are in the columns menu and off in every view, since the name's second line already carries the maker and year.  **Manufacturer** and **Type** filter by checkbox.  A catalog with more than 300 different values in one of them falls back to a text filter for that column.  **Year** sorts and filters as a number.

## The pane

Select a game and the pane on the right opens with two tabs, **Game** and **Files**.

**Game** shows the game's picture from VPS, with **View on VPS** to open its entry.  Under it:

- A library that has been compared shows either **In Library** with **Open in Games**, or **Not in your library** with an **Add to Library** button.
- For a game you hold, a line says how much of it you have, such as "Have 3 of 5 file kinds".
- **Details** gives the **Manufacturer**, **Year**, **Type** (Solid State, Electro-Mechanical or Pure Mechanical) and **Game Themes**.

**Files** lists what VPS holds for the game, with a band for each kind and the number of records in it.  Once the library has been compared, a game you own is split under **Missing** and **Have**.  A game you do not own, or one not compared yet, lists everything under **On VPS**.

- A record shows its version, up to two authors, the date VPS updated it and a link to the entry.  A table also shows its features.
- A check mark beside a record means you hold that file.  A file you hold that VPS does not list appears first, by its own name.
- A band shows the newest five records and **{count} More** opens the rest.  A record you hold is never hidden in that rest.

A game that VPS lists no files for says **VPS lists no files for this game**.

## Adding a game you do not have

Select a game that reads **No** under **In Library** and choose **Add to Library**, from its right-click menu, from the menu in the foot, or from the button in the pane.  The result is a game with no tables.  It is named the way an import names a game, and it is matched to the VPS entry you picked, so the maker, year, type and themes are filled in from the start.  Nothing is downloaded by the add itself.

- With several games selected, or with a selection a search or filter partly hides, VPinFE asks first: **Add 3 games to your library**, with "Each becomes a game with no tables" and the names.
- If your library has more than one **Library Folder**, you are asked **Where should this game go?**  Pick one and press **Use This**.  Check **Always use this one, do not ask again** to stop being asked.  With only one folder, nothing is asked.
- The console says **Added 1 game** or the count, and each game that could not be made says **Could not add {name}** with the reason, without stopping the rest.

If **Add to Library** is gray, hover it.  It says **Compare with VPS first** until the library has been compared, and **Already in your library** when every game you selected is already there.

If **Get Media for New Games** is on, the media fill is asked for the new game straight away.  [Settings-Library](Settings-Library) covers the switch and [Filling-Media](Filling-Media) the fill.  A game added this way is in the **No Tables** view on [Games](Games), counted by the **No Tables** row on [Overview](Overview) and by the line above [Tables](Tables), until you give it a table.  Drop a table file on the game, or use **Add Table…** in its panel, and [Adding-Tables](Adding-Tables) takes it from there.  Add the same machine by uploading a table later and it meets this folder instead of making a second one.
