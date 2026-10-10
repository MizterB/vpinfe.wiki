# Community

An extension can bring a list from a community service into the Console.  VPinFE ships one, VPinPlay, whose list shows what its players rate, play and install.  It appears under **Community** in the rail, named for the extension.  With no extension that offers a list, the group is not there.

<!-- SCREENSHOT community-page.png | the VPinPlay list on the Top Rated view with a game open in the panel -->

## The list

One row per game the service knows, with its **Game** (the manufacturer and year under it), **Rating**, **Ratings**, **Plays**, **Hours Played**, **Players** and **Last Played**.  The service calls a game a table.  Here it is a game, the same as everywhere else in the Console.

**In Library** says whether you have that game: **In your library** or **Not in your library**.  The game's name links to it in the Console when you have it.  When you have a different version of what the service lists, it says "Different version - you have" and the version, because ratings are per version.

| View | What it shows |
|---|---|
| **Top Rated** | What the service's players rate highest |
| **Most Played** | What they start most often |
| **Most Time Played** | What they spend longest on |
| **Recently Played** | What was played last, anywhere |
| **Most Installed** | What the most players have |
| **In Your Library** | Only what you have |

Each list is for browsing and for finding what to play next.  Say you want a good game to play next: open **Top Rated**, then look for the rows you have.

**Search** finds a game by name.  The count at the foot says "N rows", or "X of N rows" while something is hiding some.  The column menu changes which columns show, and the extension decides what is available.

### When it was read

Under the toolbar, a line says how long ago the list was read: "Read 5 minutes ago".  The refresh button beside it, which says "Read the list again from" the service's name, reads it again.  The list is read when you open the page, and kept.

If the service cannot be reached, you still get the last list that worked, and the line reads "Last good read" with how long ago.  Hovering it shows the reason.  A refresh that fails says "Could not read" the service's name, with the reason.  If it has never worked, the line says "Not read yet" and the list is empty.

### When the extension is off

A list is drawn only while its extension runs.  If the extension is switched off or stops while the page is open, the refresh button is replaced by a mark that says **Off** or **Stopped**.  "{name} is not running: {reason}" says why above the list, and hovering **Stopped** gives the reason too.  Fix it on the extension's page under [Extensions](Extensions).

## Making a collection

**Make a Collection** in the toolbar creates a collection from the view you are on and opens it.  The collection is ordered by that view's ranking, and its **Order** reads like "VPinPlay: Top Rated", the extension's list and the view.  It is a collection like any other, as [Collections](Collections) describes: you can rename it, add rules, cap it with **Show at most** or move it in the menu.

Once a collection exists for a view, the button becomes **Open Collection**, with the collection's name on hover, so pressing it twice does not make two.  Each ranked view has its own.  If the name is taken, the new one is named with a number after it.

The ranking follows the service.  Open the collection next week and its order has moved with the ratings.  If the extension is not running, the order reads "{extension}, not running" in the menu.

## Sharing your plays

The line under the toolbar says who is sharing, and why nobody is:

- _Sharing as_ and the initials of each player who is.
- _Not sharing - Share is off_.
- _Not sharing - needs initials_.
- _Not sharing - no player has a VPinPlay account_.

The line links to [Players](Players), where it is set.  The page menu has **Open VPinPlay**, which opens the service's site, and **Settings**.  **Send Now** appears while a sharing account has games waiting, and **Your Page** appears once the owner has a user ID.

Sharing is set per player, on [Players](Players).  A player's VPinPlay section holds their user ID, the switch that turns sharing on and the card that signs them in on another device.  Turning it on asks first, and says exactly what is sent: the ID and the player's initials, the games they play from now on and when and how long, and their ratings and high scores.  Nothing is sent for a player who has not switched it on.

**Send Now** on a player sends the games still waiting.  Its page under **Settings** has **Enabled**, to switch the extension off, and **Server**, where blank uses VPinPlay's own.  The same page lists what the extension can reach.

## Jobs people do here

To find a game to play next, open **Top Rated**, filter **In Library** to **In your library** and sort by **Rating**.

To get a standing list of the best-rated games you own, open **Top Rated** and press **Make a Collection**.  The frontend can then offer it.

To share your plays, set a user ID on your player under [Players](Players) and turn **Share** on.

To stop sharing, turn **Share** off for that player.  What was already sent stays with the service.

## When something looks wrong

- There is no **Community** in the rail.  No running extension offers a list, so it is not drawn.  Check [Extensions](Extensions).
- The page says **Stopped** or **Off**.  The extension is not running.  Read the reason above the list.
- "Last good read".  The service could not be reached, and this is the list from the last time it could.
- A game you own shows "Different version".  The service lists another version than the one you have, and the note says which one you hold.
- Nothing is being sent for a player.  Read the line under the toolbar, which says why.
