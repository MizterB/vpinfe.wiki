# Several Tables of One Game

If you have two tables of the same machine, such as an original and a remake, you can keep them together or apart, and you choose what the frontend shows.

There are three ways to set it up:

- _One game, shown once._  This is how VPinFE starts out.
- _One game, every table shown._  The frontend lists each table on its own.
- _Separate games._  Each table is a game of its own.

![the Games page on the Duplicates view, with the menu of a game that shares a VPS entry open on Not a Duplicate](images/separate-games-duplicates.png)

## One game, shown once

VPinFE keeps tables of the same machine together as one game, with the tables inside it.  The frontend shows the game once and plays the table you chose for it.  [Tables](Tables#which-table-does-a-game-play) shows how to choose.  To see all of a game's tables, open it on [Games](Games) and look at **Tables**.

Each table can have images and videos of its own if you want them to differ.  [Filling Media](Filling-Media#applies-to) shows how.  A table with none of its own plays the game's.

## One game, every table shown

If you want to pick the exact table in the frontend, show every table:

1. Open **Settings > Frontend > Behaviors**.
2. Under **Navigation**, set **Tables in the Frontend** to **Every Table**.

The frontend now lists each table on its own, with its own images and videos.  Set it back to **One per Game** to show each game once again.

![Settings > Frontend > Behaviors, Navigation, with Tables in the Frontend set to One per Game](images/separate-games-tables-setting.png)

- A table you hid stays out of the frontend.
- **Games per Page** now counts tables.
- Some older themes always show each game once.  If nothing changes, the theme is the reason.

The change applies the next time the frontend's windows open.

## Separate games

You may prefer each table as a game of its own, the way some other frontends keep them.  Each game then has its own folder, details and media.

When two games match the same table on VPS, VPinFE flags them in case one is a mistake.  On [Games](Games), the **VPS Entry** column reads **Shared**.  [Discovery](Discovery#library-health) lists them under **Duplicates**.  If you meant to keep them apart, tell VPinFE:

1. On [Games](Games), open the **View** drop-down and choose **Duplicates**.
2. Select the game, or several games, and open the menu.  A right-click works too.
3. Choose **Not a Duplicate**, or **Not Duplicates** when you selected several.

The games leave the **Duplicates** view, and **Shared** goes away.  To change your mind, choose **Flag as a Duplicate** from the same menu.

Images and videos you download from VPinMediaDB are for the machine, so two games of one machine get the same ones.

## Which one to choose

| You want | Choose |
|---|---|
| One entry per machine in the frontend, with a choice of table behind it | One game, shown once |
| Each table listed in the frontend, without splitting your library | One game, every table shown |
| Each table fully apart, with its own folder, details and match | Separate games |

The first two keep one place for the machine's details and updates, so they are the easiest to look after.

## Importing and adding tables

- _Importing a library._  If VPinFE finds games to rename or join, [Importing a Library](Importing-a-Library) asks on its **Names and Details** page.  **VPS Names** puts tables of the same machine into one game.  **Names as They Are** keeps each folder as its own game and marks them **Not Duplicates**, so nothing is flagged.  When you import from another frontend, that choice carries that frontend's name instead.
- _Adding a table._  Drop a table whose file name is exactly a game's folder name and it joins that game.  If the game has no table, it takes it.  If it has one, VPinFE asks whether to replace it or keep both.  Any other table becomes a new game.  When you drop tables for several games at once, each game keeps its own name and its own answer to Replace or Keep Both.  See [Adding Tables](Adding-Tables).
