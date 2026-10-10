# Collections

A _collection_ is a named group of games that the frontend offers as a list to browse, such as Williams, 1990s or Favorites.  **Collections** is where you make them, fill them, put them in order and decide what the frontend does with them.

You come here to give your library shapes that suit how you play: the games from one maker, the ones your family likes, the ones you have not tried yet.  Each collection is a list in the frontend, and which ones appear, in what order and with what first is yours to say.

<!-- SCREENSHOT collections-page.png | the Collections page with a smart collection open on its Games section -->

## Two kinds

| Kind | How it fills |
|---|---|
| **Smart** | By rules.  A game is in it when it matches, so a new game joins on its own. |
| **Hand-picked** | By you.  It holds only the games you add. |

Choose Smart when the answer to "which games belong?" is a description, such as everything by one maker before 1990.  Choose hand-picked when it is a decision, such as the games you want on for a party.

A smart collection can also be adjusted by hand.  A game you add is kept even if no rule matches it, and a game you remove stays out even if one does.  The panel keeps the two apart: an added game carries a **Manually added** mark, and the games you took out sit in their own group, **Manually removed**, where each has a **Put Back** button.

Hand-picked and smart are not a one-way choice.  **Convert to Hand-Picked** freezes a smart collection as it stands, and taking every rule away from a smart collection makes it hand-picked.  Adding a rule to a hand-picked one starts the other way.

## The grid

The grid has a row for each collection.  **Search collections** filters as you type, and the count under the bar reads "N collections", or "X of N collections" while the search hides some.  The plus button makes a collection, and the checkbox on a row selects it, so that one action reaches several.

**All Games** is the first row and is always there.  It is the whole library, shown with a home mark when the frontend opens on it.  It has no checkbox and no menu and cannot be moved, since it is not a collection anyone stores.  Its panel holds only **Open On**, where **Use All Games** puts the frontend's opening collection back.

### Views

| View | What it shows | Columns |
|---|---|---|
| **Everything** | Every collection, as the frontend shows it | **Name**, **Kind**, **Games**, **Order** |
| **Needs Attention** | Collections with games removed, hidden or missing | **Name**, **Kind**, **Manually Added**, **Rule Matched**, **Manually Removed**, **Missing**, **Hidden** |

The bar, the columns menu, the sort and filter controls and your own views work the way they do on [Tables](Tables), so that page has the full account.  The columns menu can show any of the twelve columns below in either view.

### The columns

Hover a column's heading for what it counts.

| Column | What it shows |
|---|---|
| **Name** | What the collection is called, here and in the frontend's menus |
| **Kind** | **Smart** or **Hand-picked** |
| **Games** | How many games the frontend shows.  A smart collection held back by a limit reads "5 of 7", the games shown and the games that matched.  A collection with games missing says how many, as "3 missing". |
| **Manually Added** | Games you added by hand |
| **Rule Matched** | Games its rules add |
| **Manually Removed** | Games you removed by hand |
| **Order** | The order the frontend shows its games in, as "Last Played · Newest first" |
| **Limit** | At most this many games |
| **Missing** | Games it names that the library no longer has |
| **Hidden** | Games whose table is hidden, so the frontend leaves them out |
| **In Menu** | Whether it is offered in the frontend's collection menu |
| **Needs Attention** | Whether it has games removed, hidden or missing |

### Sorting and arranging

Sorting by a column is for looking.  The order the frontend lists collections in is its own, and you set it by dragging a row, or by **Move Up**, **Move Down** and **Move to Top** in the row's menu.  While the grid is sorted by a column the arrangement is locked, and the grid says "Sorted by {column} - clear the sort to arrange".  The frontend's order is untouched by sorting.

### Row actions

A row's menu acts on that collection, or on every collection you selected.  The menu is titled "Actions for the selected collections" when more than one is selected.

- **Rename** asks for a new name and answers "Renamed to ..." .  With several selected it walks through them one by one and answers "N collections renamed".
- **Duplicate** makes a copy named "{name} copy", or "{name} copy 2" and so on when that name is taken, and answers "N collections duplicated".
- **Convert to Hand-Picked** asks "Convert ... to hand-picked?" and explains that it keeps the games it shows now and stops updating.  It answers "... is hand-picked now".
- **Move Up**, **Move Down** and **Move to Top** set the frontend's order.
- **Delete** asks "Delete ...?" and says "The games stay in the library."  Deleting the collection the frontend opens on adds that the frontend will open on All Games instead.

The plus button asks for a **Name** and **Create** makes it, hand-picked and empty.  The new collection is selected, so you can fill it straight away.

## The panel

Select a collection to open it in the panel.  The header names it and says what it is, as "SMART · 5 GAMES" or "HAND-PICKED · 3 GAMES".  The panel has two sections, **Details** and **Games**, and the heading of the second carries the count, as in "Games (5)".  The arrows in the header step to the previous and the next collection in the grid.

### Details

**This Collection** holds the **Name** and a **Description**.

_In the frontend_ holds what the frontend does with it:

- **Show in Menu** puts it in the frontend's list of collections.  Off keeps it out of that menu, and the collection still exists.
- **Open On** says whether the frontend opens on this collection.  It reads "All Games" or the name of the collection that is set.  **Use This Collection** makes this one the opening collection and **Use All Games** puts it back.  Open On also exists in Settings, where it can be **Last Collection** as well, and it takes effect when VPinFE restarts.
- **Page By** overrides the paging setting for this collection only.  It reads "Same as Settings" until you choose.  **Sort Order** jumps to the next letter, year or rating, and **Fixed Count** moves by **Paging Size**.

**Wheel** is the picture the frontend shows when it offers the collection.  With none of its own, the wheel is made from the wheels of the games in it, and says **From its games**.  **Add** puts a picture of your own in its place.

### Games

**Games** holds the rules, the order and the list.  The **Show in Games** link under the count opens the [Games](Games) page filtered to this collection, where the rest of the grid's tools apply.

## Rules

A smart collection's rules are rows, and a game must satisfy all of them.  A sentence under the rows says what they mean in words, such as "Every game where manufacturer is “Williams”, plus 2 you added, minus 1 you removed".  A collection with no complete rule reads "Add a rule to choose games".

**Add a Rule** offers the fields a rule can be about: **Letter**, **Game Theme**, **Type**, **Manufacturer**, **Year**, **Rating**, **Tags**, **Favorite** and **Played**.  A field that already has a row is not offered again, and a field is left out when there is nothing in the library for it to ask, so a library with no tags has no **Tags**.

Each field asks in the ways that fit it:

| Field | Asks |
|---|---|
| **Letter** | **Starts with**, one or more letters |
| **Game Theme**, **Type**, **Manufacturer**, **Tags** | **Is any of** and **Is none of**, from the values the library has |
| **Year** | **Between**, **Before**, **After**, **Is any of** and **Is none of** |
| **Rating** | **At least** and **Is exactly**, in stars out of 5 |
| **Favorite**, **Played** | **Yes** or **No**.  A **Played** of **No** is "you have never played it" |

The close button at the end of a row takes the rule away.

### Start from

An empty collection offers two ways to fill it: **Add Games** to pick them by hand, or **Add a Rule** "to have it fill itself".  Under them, **Start from** offers ready-made rules, each a starting point you can still change before saving:

- **Recently played**: **Played** is **Yes**, ordered by **Last Played**, newest first, with **Show at most** set to 20.
- **Favorites**: **Favorite** is **Yes**.
- **Never played**: **Played** is **No**.
- **Top rated**: **Rating** is **At least** 4, ordered by **Rating**, highest first.
- **A manufacturer…**: a **Manufacturer** rule for you to fill.
- One for each list a source like [Community](Community) has brought in, named for the list, which asks for the tag that list puts on its tables.  A list that has tagged nothing yet is offered too, and fills the collection when it does.

### A draft until you save

A change to the rules is a draft.  The frontend keeps showing the saved rules, and the panel shows a bar at the foot with **Not saved**, a line saying how many games match and how many would join or leave, such as "6 games match · 2 join · 1 leaves", and two buttons.  **Save Rules** applies the draft and **Cancel** drops it.  Read "N games match" before you save, since it is the quickest way to catch a rule that is too wide or too narrow.  A draft that finds nothing says "No games match", and one with no rules at all says "No rules".

Saving with every rule taken away opens **Remove Rules**, which asks "Remove the rules from ...?" and what to keep, since a collection with no rules is hand-picked:

- _Keep the N games it found_
- _Keep only the N you added_, or "Keep none of its games" when you added none

A hand-picked collection has no rules and says "No rules - it holds only the games you add", with **Add a Rule** beside it for when you want one.

## Order and limit

**Order** sets how the list is sorted: **Title**, **Year**, **Rating**, **Date Added**, **Last Played**, **Play Count** or **Play Time**, and for each a direction, such as "Newest first".  A hand-picked collection can also use **Custom Order**, where you drag games into the sequence you want.  An extension that ranks tables, such as [Community](Community), can add orders of its own, and a ranked order says "In title order until it runs again" while its extension is not running.

**Show at most** caps how many games the collection holds, and blank means no cap.  Games past the cap stay in the list under a line that says "Not shown in the frontend - limit N".  Sorted by **Rating** with a cap of 25, you get a top 25.

## The list

Under the order bar is the collection's games, each with its picture, its name, the maker and year, and the table it plays with its version and author.

- A game that is not in the library any more shows **Missing**, and one whose table is hidden shows **Hidden**, because the frontend leaves both out.
- Once a collection holds more than eight games a **Find in this collection** box filters the list as you type.
- A hand-picked collection with two or more games can be arranged by dragging the handle on each row, or by pressing Space on it and using the arrow keys.  It needs **Custom Order** to be the order in use, and the handle is not there while a find is filtering the list.
- The button at the end of a row says **Remove from this collection**.  On a smart collection that records a game as removed, so its rule does not find it again, and the game moves to **Manually removed**.  **Put Back** there returns it with "Put back in ..." .
- The line with the table is also a menu, **Which Table Plays**.  A game follows **The game's default** table unless you pick _Lock to_ one of its tables, which then stays when the game's default changes and shows **Locked**.  **Also Add** puts a second table of the same game in as another row, for a collection that holds two versions of a game.  A table already in the collection says "Already in this collection".
- **Add Games** is a box you type into.  It lists games from the whole library with their pictures and adds the one you choose.  Added to a smart collection, a game is recorded as an exception and the panel says so, "Added to ... as an exception to its rules".

## From a game

**Add to Collection** on [Games](Games) adds the games you selected to a collection.  The picker lists collections with **Recent** ones first, **More Collections...** for the rest and **Find a collection** to filter a long list, and says "No collection by that name" when nothing matches.  **New Collection...** makes one on the spot, starting with what you are adding.

The answer says what happened to each game: "Added to ...", "Added N games to ...", "Added 1 game to ..., 2 already in it", or "All N already in ...", since nothing is added twice.  Adding to a smart collection says it is an exception to its rules, and removing a game says "Removed from ...".

## Jobs people do here

To make a list of one maker's games, press the plus button, name it and add a rule on **Manufacturer**, or choose **A manufacturer…** under **Start from**.

To make a party list, make a hand-picked collection, select the games on [Games](Games) and **Add to Collection**.  Pick **Custom Order** and drag them into the running order.

To make a list that keeps itself, such as the games you have played lately, choose **Recently played** under **Start from** and **Save Rules**.

To freeze a smart collection, such as Top rated now, **Convert to Hand-Picked**.  It keeps the games it shows at that moment and stops following the rules.

To change what the frontend opens on, open the collection and press **Use This Collection**, then restart VPinFE.

To hide a collection without losing it, turn **Show in Menu** off.

## When something looks wrong

- A game you expected is missing from a smart collection.  Read its sentence of rules, since every rule must match.  A game you removed by hand stays out, and sits in **Manually removed**.
- A collection shows fewer games than its rules match.  **Show at most** is capping it, and the **Games** column reads "N of M".
- The frontend still opens on the old collection.  **Open On** takes effect when VPinFE restarts.
- A collection is in **Needs Attention**.  Some of its games are removed, hidden or missing.  Select it to see which.
- **Move Up** does nothing.  The grid is sorted by a column, so clear the sort first.
- **Add a Rule** is dimmed.  Every field the library can ask already has a row.
- **Custom Order** is not in the **Order** menu.  It is for a collection that holds only the games you add, so a smart collection and a draft with rules do not offer it.
