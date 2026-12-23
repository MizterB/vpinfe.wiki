# Collections

Collections are how you get a Williams list or a kids' list onto the wheel, the list of games you scroll through in the frontend, the part of VPinFE you play on.

A _collection_ is a named group of games that the frontend offers as a list to browse.  **Collections** is where you make one, from the games of one maker, the ones your family likes or the ones you have not tried yet.

It is the first tab of **Collections & Tags**, under **Library** in the left menu of the [Manager](The-Manager).  Which collections the frontend offers, in what order, and which one it opens on is yours to say.

![the Collections page with a smart collection open on its Games section](images/collections-page.png)

## Smart or hand-picked

| Kind | How it fills |
|---|---|
| **Smart** | By rules.  A game is in it when it matches, so a new game joins on its own. |
| **Hand-picked** | By you.  It holds only the games you add. |

Choose Smart when "which games belong?" has a description for an answer, such as everything by one maker before 1990.  Choose hand-picked when it is a decision, such as the games you want on for a party.

A smart collection can still be adjusted manually.  A game you add is kept even if no rule matches it, and a game you remove stays out even if one does.  An added game carries a **Manually added** mark, and the games you removed are in their own group, **Manually removed**, where each has a **Restore** button.

The choice is not final.  **Convert to Hand-Picked** freezes a smart collection as it stands, and taking every rule away from one makes it hand-picked.  Adding a rule to a hand-picked collection starts the other way.

## The grid

The grid has a row for each collection.  **Search collections** filters as you type, and the plus button makes a collection.  The checkbox on a row selects it, so one action reaches several.

**All Games** is the first row and is always there.  It is the whole library, marked with a home icon when the frontend opens on it.  It has no checkbox, and it cannot be renamed or deleted, and it has no rules or hand-picked games.  Like the others it has a **Description**, **Show in Menu**, **Open On**, **Page By** and a **Wheel** picture, and it can be moved in the order of collections.

| View | What it shows | Columns |
|---|---|---|
| **Everything** | Every collection, as the frontend shows it | **Name**, **Kind**, **Games**, **Order** |
| **Needs Attention** | Collections with games removed, hidden or missing | **Name**, **Kind**, **Games**, **Manually Added**, **Rule Matched**, **Manually Removed**, **Missing**, **Hidden** |

The bar, the columns menu, the sort and filter controls and your own views work as [Grids and Panels](Grids-and-Panels) describes.  The columns menu can show any of the twelve columns below in either view.

| Column | What it shows |
|---|---|
| **Name** | What the collection is called, here and in the frontend's menus |
| **Kind** | **Smart** or **Hand-picked** |
| **Games** | How many games the frontend shows.  A smart collection held back by a limit reads "5 of 7", the games shown and the games that matched, and one with games missing says how many, as "3 missing" |
| **Manually Added** | Games you added manually |
| **Rule Matched** | Games its rules add |
| **Manually Removed** | Games you removed manually |
| **Order** | The order the frontend shows its games in, as "Last Played · Newest first" |
| **Limit** | At most this many games |
| **Missing** | Games it names that the library no longer has |
| **Hidden** | Games whose table is hidden, so the frontend leaves them out |
| **In Menu** | Whether it is offered in the frontend's collection menu |
| **Needs Attention** | Whether it has games removed, hidden or missing |

### Putting them in order

Sorting by a column is for looking.  The order the frontend lists collections in is its own, and you set it by dragging a row, or by **Move Up**, **Move Down** and **Move to Top** in the row's menu.  While the grid is sorted by a column you cannot rearrange it, so clear the sort first.  Sorting never changes the frontend's order.

### Row actions

A row's menu acts on that collection, or on every collection you selected.

- **Rename** asks for a new name.  With several selected it walks through them one by one.
- **Duplicate** makes a copy named after the original with "copy" added, and a number when that name is taken.
- **Convert to Hand-Picked** keeps the games the collection shows now and stops it updating.
- **Move Up**, **Move Down** and **Move to Top** set the frontend's order.
- **Delete** asks first, and the games stay in the library.  If the frontend opens on that collection, it will open on All Games instead.

The plus button asks for a **Name**, and **Create** makes it hand-picked and empty.  It is selected straight away, so you can fill it.

## The panel

Select a collection to open it in the panel.  The header names it and says whether it is smart or hand-picked, and how many games it shows.  The arrows in the header step to the previous and next collection in the grid.  The panel has two sections, **Details** and **Games**.

### Details

**This Collection** holds the **Name** and a **Description**.  The part headed _In the frontend_ holds what the frontend does with it:

- **Show in Menu** puts it in the frontend's list of collections.  Off keeps it out of that menu, and the collection still exists.
- **Open On** says whether the frontend opens on this collection.  **Use This Collection** makes this one the opening collection and **Use All Games** restores the default.  The same setting is in Settings, where it can also be **Collections** or **Last Collection**, and a change takes effect when VPinFE restarts.
- **Page By** overrides the paging setting for this collection only.  It follows the setting until you choose.  **Letter, Year or Rating** jumps to the next letter, year or rating, and **Number of Games** moves by **Games per Page**.

**Wheel** is the picture the frontend shows when it offers the collection.  With none of its own, the Manager shows one made from the wheels of the games in it and says **From its games**, and the frontend writes the collection's name instead.  **All Games** has no picture until you add one.  **Add** puts a picture of your own in its place.

### Games

**Games** holds the rules, the order and the list.  **Show in Games**, under the count, opens [Games](Games) filtered to this collection, where the rest of the grid's tools apply.

## Rules

A smart collection's rules are rows, and a game must satisfy all of them.  A sentence under the rows says what they mean in words, such as "Every game where manufacturer is “Williams”, plus 2 you added, minus 1 you removed".  A collection with no complete rule says "Add a rule to choose games".

**Add a Rule** offers the fields a rule can be about: **Letter**, **Game Theme**, **Type**, **Manufacturer**, **Year**, **Rating**, **Tags**, **Favorite** and **Played**.  A field that already has a row is not offered again, and a field is not offered when the library has no values for it, so a library with no tags has no **Tags**.  The close button at the end of a row takes the rule away.

| Field | Asks |
|---|---|
| **Letter** | **Starts with**, one or more letters |
| **Game Theme**, **Type**, **Manufacturer**, **Tags** | **Is any of** and **Is none of**, from the values the library has |
| **Year** | **Between**, **Before**, **After**, **Is any of** and **Is none of** |
| **Rating** | **At least** and **Is exactly**, in half-star steps from ½ to 5.  **Is exactly** 4½ finds only games rated 4½, and **At least** 3½ finds 3½ and higher |
| **Favorite**, **Played** | **Yes** or **No**.  A **Played** of **No** means you have never played it |

### Start from

An empty collection offers two ways to fill it: **Add Games** to pick them yourself, or **Add a Rule** to have it fill itself.  Under them, **Start from** offers ready-made rules, each a starting point you can change before saving:

- **Recently Played**: **Played** is **Yes**, ordered by **Last Played**, newest first, with **Show at most** set to 20.
- **Favorites**: **Favorite** is **Yes**.
- **Never Played**: **Played** is **No**.
- **Top Rated**: **Rating** is **At least** 4, ordered by **Rating**, highest first.
- **A Manufacturer…**: a **Manufacturer** rule for you to fill.
- One for each list that a source like [Community](Community) has imported, named for the list.  It asks for the tag that list puts on its tables.  A list that has tagged nothing yet is offered too, and fills the collection when it does.

### A draft until you save

A change to the rules is a draft.  The frontend keeps showing the saved rules while the panel shows a bar at the foot with **Not saved**, how many games match, and how many would join or leave, such as "6 games match · 2 join · 1 leaves".  **Save Rules** applies the draft and **Cancel** drops it.  Read the match count before you save.  A draft that finds nothing says so.

Saving with every rule taken away opens **Remove Rules**, because a collection with no rules is hand-picked.  It asks what to keep: the games it found, or only the ones you added (or none, if you added none).

A hand-picked collection says it has no rules and holds only the games you add, with **Add a Rule** beside it for when you want one.

## Order and limit

**Order** sets how the list is sorted: **Title**, **Year**, **Rating**, **Date Added**, **Last Played**, **Play Count** or **Play Time**, each with a direction such as "Newest first".  A hand-picked collection can also use **Custom Order**, where you drag games into the sequence you want.  An [extension](Extensions) that ranks tables, such as [Community](Community), can add orders of its own, and a ranked order falls back to title order while its extension is not running.

**Show at most** caps how many games the collection holds, and blank means no cap.  Games past the cap stay in the list under a line that says they are not shown in the frontend, with the limit.  Sorted by **Rating** with a cap of 25, you get a top 25.

## The list

Under the order bar are the collection's games, each with its picture, name, maker and year, and the table it plays with its version and author.

- A game that is not in the library any more shows **Missing**, and one whose table is hidden shows **Hidden**, because the frontend leaves both out.
- Once a collection holds more than eight games, a **Search this collection** box filters the list as you type.
- A hand-picked collection with two or more games can be arranged by dragging the handle on each row, or by pressing Space on it and using the arrow keys.  **Custom Order** has to be the order in use, and the handle is not shown while a find is filtering the list.
- **Remove from this collection** is at the end of a row.  On a smart collection it records the game as removed, so its rule does not find it again, and the game moves to **Manually removed**.  **Restore** there returns it.
- The line with the table is also a menu, **Which Table Plays**.  A game follows **The game's default** table unless you pick _Lock to_ one of its tables, which then stays when the game's default changes and shows **Locked**.
  - **Also Add** puts a second table of the same game in as another row, for a collection that holds two versions of a game.
- **Add Games** is a box you type into.  It lists games from the whole library with their pictures and adds the one you choose.  Added to a smart collection, the game is recorded as an exception to its rules, and the panel says so.

## From a game

**Collections** in the menu on [Games](Games) and [Tables](Tables) puts what you selected in a collection, and takes it out again.  The menu lists the collections you used last under **Recent**.  A check marks one that holds everything you selected, a count such as 2 of 3 marks one that holds only some, and pressing a collection adds what it lacks.  Press a check, which reads **Remove** as you point at it, to take them out.  **More Collections…** opens a list of the rest with **Find a collection** to filter a long one, and **New Collection…** makes one on the spot, starting with what you are adding.

A notice says how many games were added and how many were already in it.

## Making the ones people usually want

- _One maker's games._  Press the plus button, name it, and add a rule on **Manufacturer**, or choose **A Manufacturer…** under **Start from**.
- _A party list._  Make a hand-picked collection, select the games on [Games](Games), choose **Collections** and the collection, then pick **Custom Order** and drag them into the running order.
- _A list that keeps itself_, such as the games you have played lately.  Choose **Recently Played** under **Start from** and **Save Rules**.
- _Freeze a list_ such as Top Rated.  **Convert to Hand-Picked** keeps the games it shows at that moment and stops it following the rules.
- _Change what the frontend opens on._  Open the collection, press **Use This Collection**, then restart VPinFE.
- _Hide a collection without losing it._  Turn **Show in Menu** off.

## When a collection is not what you expect

- _A game is missing from a smart collection._  Read its sentence of rules, since every rule must match.  A game you removed manually stays out and is listed in **Manually removed**.
- _It shows fewer games than its rules match._  **Show at most** is capping it, and the **Games** column reads "N of M".
- _The frontend still opens on the old collection._  **Open On** takes effect when VPinFE restarts.
- _It is in Needs Attention._  Some of its games are removed, hidden or missing.  Select it to see which.
- _Move Up does nothing._  The grid is sorted by a column, so clear the sort first.
- _Add a Rule is gray._  Every field the library can ask already has a row.
- _Custom Order is not in the Order menu._  It is for a collection that holds only the games you add, so a smart collection and a draft with rules do not offer it.
