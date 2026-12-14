# Tags

A _tag_ is your own word for grouping games, such as "Needs a rebuild" or "Kids".  Open **Tags** when you want to rename a tag everywhere at once, join two spellings of the same word, give a tag a color and a description, or clear out the ones nobody uses.  The list shows every word you have used and how many games carry each.  **Tags** is under **Library** in the left menu of the [Manager](The-Manager).

You tag a game from the **Yours** group of the **Game** section of its panel on [Games](Games), or a table from [Tables](Tables).  A smart collection can match on tags with the **Tags** rule, and [Collections](Collections) covers it.  A tag is a label on a game, and a collection is a list you browse.

![the Tags page with a tag open in the panel](images/tags-page.png)

## Two spellings of one word

Tags are case sensitive, so sci-fi and Sci-Fi are two tags, and a collection that matches one misses the other.  Spaces are tidied: leading and trailing spaces are dropped and a run of spaces becomes one.  This page finds the pairs that differ only in case or spacing and joins them.

When a pair exists, a card appears above the list headed "These look like the same tag".  Each row lists the spellings with their counts, such as "sci-fi (14) · Sci-Fi (3)", and has a **Merge** button.  The most-used spelling is the one that is kept, and when two have the same count the one that sorts first wins.

Press **Merge** and a confirm lists each spelling that is removed, with its count.  **Merge** confirms, and Enter does not, because this cannot be undone.  The notice afterward gives the number of games whose tags changed, and the card is removed when no pair is left.

The **Two Spellings** view shows the same pairs side by side in the list.  Tags that an [extension](Extensions) supplies are never on the card.

## The page

Until you choose a row the panel says "Select a tag".  With no tags at all, the list says "No tags yet. Tag a game under Yours in its Game section, or use New tag."

### The bar

- **View** picks which rows the list shows.
- The button beside it is the columns menu.  It saves a view of your own, hides and shows columns, and sets how the picture beside each name looks, as [Grids and Panels](Grids-and-Panels) describes.
- **Search tags** narrows any view as you type, across the columns that are showing.
- The line under the bar gives the view's description and the count.  The count shows how many tags are showing, or how many are selected.
- The menu beside the count, "Actions for the selected tags", appears once rows are checked and acts on all of them.  Its last entry is **Clear Selection**.
- **New tag…** is at the end of the bar.

### The views

| View | What it shows |
|---|---|
| **Everything** | Every tag, carried or only written down |
| [**Two Spellings**](#two-spellings-of-one-word) | One word spelled more than one way, side by side, with **Spelled As** beside the tag.  Ordered by the word they share, then by how many games carry each |
| **Unused** | Tags on no game and no table, because they were never used or are no longer used |

### The columns

| Column | What it holds |
|---|---|
| **Tag** | The tag, as a chip in its color.  Pinned to the left |
| **Description** | What the tag is for |
| **Games** | How many games carry it |
| **Tables** | How many tables carry it of their own, apart from their game's |
| **From** | Filled only when an extension puts the tag on, and named by the extension and its list |
| **Unused** | Whether the tag is on no game and no table.  Filter by **Unused** or **In Use** |
| **Two Spellings** | Whether another tag is the same word.  Filter by **Two Spellings** or **One Spelling** |
| **Spelled As** | The word with case and spacing set aside, which is the form two spellings share |

**Unused** and **Two Spellings** are there to filter and sort by, and are hidden until you show them from the columns menu.  **Spelled As** shows in the **Two Spellings** view and is otherwise hidden.  Click a header to sort and use the funnel to filter, as on every list.

## Adding a tag

**New tag…** opens **Add a New Tag** with a **Tag**, a **Description** and a **Color**.  **Add** writes it, and Enter presses **Add**.  An empty name is not accepted, and neither is a name that is already a tag.  The check keeps case, so Sci-Fi is accepted beside sci-fi, and the **Two Spellings** view will show the pair.

A tag written down this way has 0 **Games** and is in **Unused** until a game gets it.  Writing the words down first is a good way to settle on a vocabulary before you start tagging, because the picker on a game offers the words that exist.

## The panel

Select a tag.  The title is the tag, and under it is how widely it is used: "On 12 games", "On 2 tables" when no game carries it but tables do, or "Not on any game yet".  The panel has two sections.

### Details

- **Tag**, which you can type over to rename it everywhere.  If the name you type is already a tag, a confirm asks whether to merge.  An extension's tag shows its name as plain text, because it cannot be renamed.
- **From**, for a tag an extension puts on, one line for each list that does it, linking to the list.  Beneath it, it says when the list was last read, "Last good read" when the latest read failed, or "Not read yet".
- **Description**, two lines to type in.  It also shows as a tooltip on the tag's chip wherever the chip appears.
- **Color**, a row of round swatches.  The first, "Automatic - from its name", gives the tag a color worked out from its name, so one tag always wears the same color.  Then come Amber, Blue, Gray, Green, Orange, Pink, Purple, Red and Teal.  Picking one saves at once.

### Games

The section is headed "Games ({count})" with how many games carry the tag.  It lists them by name, and selecting one goes to it on [Games](Games).  A tag that is on tables of their own adds a **Tables** group beneath, and selecting one goes to it on [Tables](Tables).  Games that carry the tag because an extension put it there are listed too.

A tag that is no longer in the library, for example one deleted from another window, leaves the panel saying "No longer in this library".

## Renaming, merging and deleting

A tag's row menu, the panel's menu and the menu for a selection offer the same actions, except that the panel has no **Rename…**, because there you rename by typing in **Tag**.  Right-click a row to open its menu.  Right-click one of several checked rows and the menu acts on all of them.

Renaming, merging and deleting change every game and table that carries the tag.  A rename keeps the tag's description and color, and deleting removes them.

**Rename…** asks for the new name in a field labelled **Tag**, and **Rename** or Enter confirms.  If the name you give is already a tag, a confirm asks "Merge into “{into}”?"  Say yes and the two become one, and the kept tag keeps its own description and color, or takes the renamed tag's if it had none.  Say no and nothing changes.

If you checked several tags, each gets its own dialog in turn, headed "2 of 5" and so on, with **Skip** and **Stop** in place of Cancel.  **Skip** leaves that tag as it was and goes on, and **Stop** ends the run.  Tags already done stay done.

**Merge Into** offers every other tag alphabetically.  Pick one and every game carrying any of the checked tags carries that one instead.  One confirm lists each tag that is deleted with its count, however many you checked, and it cannot be undone.  Afterward the panel follows to the tag you merged into.

**Delete** removes the tag with its description and color, and every game and table that carries it loses it.  The confirm says how many games it is on.  Enter does not confirm it, since this one cannot be undone.

### Tags from extensions

A tag that an extension puts on a game is not yours to change.  It has no row menu, and it is left out of every selection: check it along with others and the menu acts on the others.  Its **Description** and **Color** can be set.  To change which games carry it, change the list on the extension's page.  See [Extensions](Extensions) and [Community](Community).

## When a write is blocked

A rename, merge or delete changes every game it touches, or none of them.  If any of those games is in a folder that cannot be written to, nothing is changed and a notice names the games.  Fix the folder's permissions, or reconnect the drive, and try again.

## Tags elsewhere

- On [Games](Games), **Tags** in the **Yours** group of the **Game** section takes the game's own tags.
  - The picker offers the tags that exist, in their colors, as you type, and a word nothing has used yet is added on Enter.
  - Tags that an extension put on the game appear beside yours with a mark, and hovering one says where it came from.
- On [Tables](Tables), **Yours** has **Tags** of its own, on every table whether its game has one table or several.  The game's tags show beside them as **Game tags**, and adding or removing a table never moves a tag from one to the other.
- With several rows checked, **Tags** in the panel gives or takes a tag for all of them at once.  [Changing Many Tables](Changing-Many-Tables) has it.
- A smart collection's **Tags** rule offers **Is any of** and **Is none of**, from the tags the library has.

## Small things that confuse

- _A tag has no menu._  An extension supplies it, and only its list can change it.
- _A rename asks whether to merge._  The name is already a tag.  Say yes to merge, or choose another name.
- _A game lost a tag._  Deleting a tag removes it from every game, and **Merge Into** keeps only the tag you chose.
- _A pair keeps appearing on the card._  The two differ in case or spacing.  Merge them, or rename one to something else.
- _The count is smaller than you expected._  **Games** counts games, and tags a table carries of its own are in **Tables**.
