# Tags

A _tag_ is your own word for grouping games, such as "Needs a rebuild" or "Kids".  **Tags** lists the words you have used and how many games carry each one.  It is where you rename a tag everywhere at once, join two spellings of the same word, give a tag a color and a description, and clear out the ones nobody uses.

Most people come here with one of three questions: "why are there two of these?", "what is this tag on?" or "how do I get rid of the old ones?"  Each is answered below.

Tag a game from its **Yours** group, in the **Game** section on [Games](Games), or a table from [Tables](Tables).  A smart collection can match on tags with the **Tags** rule, and [Collections](Collections) covers it.  Tags and collections differ in that a tag is a label on a game, and a collection is a list you browse.

<!-- SCREENSHOT tags-page.png | the Tags page with a tag open in the panel -->

## Why a page for them

Entering a tag does not fold case, because a word you meant to be different should stay different.  So "sci-fi" and "Sci-Fi" can both exist, and a collection that matches one misses the other.  Spaces are tidied: leading and trailing spaces are dropped and a run of spaces becomes one, so "sci  fi " is "sci fi".  This page finds the pairs that differ only in case or spacing and joins them.

A tag is stored in two places.  Each game, and each table that carries tags of its own, holds the tags you gave it.  The tag's description and color are kept apart from the games, so a tag can have a color before any game has it.  Renaming, merging and deleting here change both together.

## The page

The title is "Tags" and the line under it reads "Your own words for grouping games".  The list is on the left and the panel for the selected tag is on the right.  Until you choose a row the panel says "Select a tag".

### The bar

- **View** picks which rows the list shows.  The views are below.
- The button beside it is the columns menu.  It saves a view of your own, hides and shows columns and sets how the picture beside each name is drawn, exactly as it does on [Tables](Tables).
- **Search tags** narrows any view as you type, across the columns that are showing.
- The line under the bar carries the view's own description, and beside it the count.  It reads "{count} tags" while nothing is hiding any, "{shown} of {count} tags" when the view, a filter or the search leaves some out, and "{picked} of {shown} selected" while rows are ticked.
- The menu beside the count, "Actions for the selected tags", appears when rows are ticked and acts on all of them.  Its last entry is **Clear Selection**.
- **New tag...** is the button at the end of the bar.  It writes a tag down before any game has it.

### The views

| View | What it shows |
|---|---|
| **Everything** | "Every tag, carried or only written down" |
| **Two Spellings** | "One word spelled more than one way, side by side - merge them into one" |
| **Unused** | "On no game and no table - never used, or left behind" |

All three show the same five columns.  **Two Spellings** lists the pairs next to each other, ordered by the word they share and then by how many games carry each.

### The columns

| Column | What it holds | Tooltip |
|---|---|---|
| **Tag** | The tag, drawn as a chip in the color it wears.  Pinned to the left. | "Renaming this renames it everywhere" |
| **Description** | What the tag is for. | "What the tag is for" |
| **Games** | How many games carry it. | "Games carrying this tag" |
| **Tables** | How many tables carry it of their own, apart from their game's. | "Tables carrying this tag of their own" |
| **From** | Filled only when an extension puts the tag on, and named by the extension and its list. | "The extension list that puts it on" |
| **Unused** | Whether the tag is on no game and no table.  Filter by **Unused** or **In use**. | "On no game and no table - never used, or left behind" |
| **Two Spellings** | Whether another tag is the same word.  Filter by **Two Spellings** or **One spelling**. | "Another tag is the same word in different case or spacing" |
| **Spelled As** | The word with case and spacing set aside, which is the key two spellings share. | "The word ignoring case and spacing" |

The last three are there to filter and sort by and are hidden in every view until you show them from the columns menu.  The columns menu and the header menus work as they do on [Tables](Tables), so a view of your own can show them.

Click a header to sort and use the funnel to filter, as on every list.  A tag from an extension has no row menu, as the section on extensions below explains.

### A page with no tags

When there are no tags, the list is replaced by a line that reads "No tags yet. Tag a game under Yours in its Game section, or use New tag."

## Spelled twice

When two spellings of a word exist, a card appears above the list headed "These look like the same tag", with the note "Merging turns these spellings into the most-used one".  Each row lists the spellings with their counts, such as "sci-fi (14) · Sci-Fi (3)", and has a **Merge** button.  The most-used spelling is the one that is kept, and when two have the same count the one that sorts first wins.  Tags that an extension supplies are never on the card.

Press **Merge** and a confirm asks "Merge into “sci-fi”?"  It says "Every game carrying one of the others is retagged. This cannot be undone." and lists each spelling that goes, with its count, such as "Sci-Fi - 3 games".  **Merge** confirms.  Enter does not, because this is a change that cannot be taken back.

Afterward a notice reads "Merged into sci-fi - 3 games changed".  The count is the number of games whose tags changed.  The card disappears when no pair is left.

The **Two Spellings** view shows the same pairs in the list, side by side.

## Adding a tag

**New tag...** opens **Add a New Tag** with three fields.

- **Tag**, the word.
- **Description**, two lines to type in, for what the tag is for.
- **Color**, the swatches described below.

**Add** writes it and **Cancel** leaves.  Enter presses **Add**.  An empty name is refused with "Give it a name", and a name that is already a tag is refused with "Already a tag".  The check is on the tidied name and keeps case, so "Sci-Fi" is accepted beside "sci-fi" and the **Two Spellings** view will show the pair.

A tag written down this way shows 0 **Games** and is in the **Unused** view until you use it.  Writing tags down first is useful for settling on a vocabulary before you start, because the picker on a game offers the words that exist.

## The panel

Select a tag.  The title is the tag, and under it is how widely it is used: "On 12 games", or "On 2 tables" when no game carries it but tables do, or "Not on any game yet".  The panel has two sections.

### Details

- **Tag**, which you can type over to rename it everywhere.  A different name renames it.  The same name, or an empty one, changes nothing.  If the name you type is already a tag, a confirm asks whether to merge, as above.  A tag an extension supplies shows its name as plain text, because it cannot be renamed.
- **From**, one for each extension list that puts the tag on.  It links to the list, titled like "{extension}: {title}".  Beneath it, it says "Read" with how long ago, "Last good read" with how long ago when the latest read failed, or "Not read yet".  Only a tag from an extension has this.
- **Description**, two lines to type in, for what the tag is for.  It also shows as a tooltip on the tag's chip wherever it is drawn.
- **Color**, a row of round swatches.  The first, "Automatic - from its name", gives the tag a color worked out from its name, so one tag always wears the same color, and it shows the color it would wear.  Then come Amber, Blue, Gray, Green, Orange, Pink, Purple, Red and Teal.  The tag's current choice has a ring around it, and hovering a swatch says its name.  Picking one saves at once.

### Games

The section is headed "Games ({count})" with how many games carry the tag.  It lists them by name, each with its picture when pictures are shown and a line saying what it holds, and selecting a game goes to it on [Games](Games).  A tag that is on tables of their own adds a **Tables** group beneath, and selecting one goes to it on [Tables](Tables).  Games that carry the tag because an extension put it there are listed too.  A tag on none says "Not on any game yet".

A tag that is gone from the library, for example one deleted from another window, leaves the panel saying "No longer in this library".

## The menu

A tag's row menu, the panel's menu and the menu for a selection hold the same verbs, except that the panel's has no **Rename…**, because there you rename by typing in **Tag**.  Right-click a row to open its menu.  Right-click one of several ticked rows and the menu acts on all of them, and says "{count} tags" in its heading.

### Rename…

**Rename this tag** asks for the new name in a field labelled **Tag**, with the note "Every game carrying it is retagged".  **Rename** confirms, and Enter does too.  Every game and every table carrying the tag is retagged, and the description and color come with it.

If the name you give is already a tag, a confirm asks "Merge into “{into}”?" with the same warning as above.  Say yes and the two become one.  The kept tag keeps its own description and color.  If it has no entry of its own, it takes the renamed tag's.  Say no and nothing changes.

A rename with a different name tells you "Renamed to {said}".  If you ticked several tags, each gets its own dialog in turn.  The dialog says where you are, such as "2 of 5", and has **Skip** and **Stop** in place of Cancel.  **Skip** leaves that tag as it was and goes on to the next, and **Stop** ends the run.  Tags already done stay done.  The notice at the end reads "{count} tags renamed".

### Merge Into

**Merge Into** offers every other tag as a choice, listed alphabetically.  Pick one and every game carrying any of the ticked tags carries that one instead.  A confirm, "Merge into “{into}”?", lists each tag that goes with its count and cannot be undone.  It is one confirm, however many tags are ticked.  Afterward a notice reads "Merged into {into}", and the panel follows to the tag you merged into.  A tag from an extension is not offered.

### Delete

**Delete** removes the tag and its description and color.  Every game and table that carries it loses it.  One tag asks "Delete “{tag}”?" and says "It is on {count} games. Its description and color go too."  Several ask "Delete {count} tags?" and say "Every game carrying one loses it. Their descriptions and colors go too.", with a line for each tag and its count.  **Delete** confirms.  Enter does not, since this one cannot be undone.

Afterward a notice reads "Deleted “{tag}”" or "{count} tags deleted".

### Tags from extensions

A tag that an extension puts on a game is not yours to change.  It has no row menu and no verbs, and it is left out of every selection: tick it along with others and the menu acts on the others.  A rename, merge or delete reaching one anyway is refused with "{tag} is set by an extension and cannot be changed here".  Its **Description** and **Color** can be set.  To change which games carry it, change the list on the extension's page.  See [Extensions](Extensions) and [Community](Community).

## When a write is blocked

A rename, merge or delete rewrites the tags of every game it touches, and it is all or nothing.  If any of those games sits in a folder that cannot be written to, nothing is changed and a notice reads "Could not do that", with a line beneath such as "Nothing was changed: 4 games with this tag cannot be written to (Game A, Game B, Game C +1)".  A single game reads "Nothing was changed: {names} cannot be written to".  Fix the folder's permissions, or reconnect the drive, and try again.

## Tags elsewhere

- On [Games](Games), **Tags** in the **Yours** group of the **Game** section takes the game's own tags.  The picker offers the tags that exist, carried or only written down and in their colors, as you type, and a word nothing has used yet is added on Enter.  Tags that an extension put on the game are drawn beside yours with a mark, and hovering one says "From {source}".
- On [Tables](Tables), **Yours** has **Tags** of its own, apart from the game's.
- With several rows ticked, **Tags** in the panel gives or takes a tag for all of them at once.  [Changing-Many-Tables](Changing-Many-Tables) has it.
- A smart collection's **Tags** rule offers **Is any of** and **Is none of**, from the tags the library has.

## Jobs people do here

To clean up spellings, open **Two Spellings** and press **Merge** on each pair.  The most-used spelling wins.

To clear out leftovers, open **Unused**, select all and choose **Delete**.  Nothing carries them, so nothing else changes.

To change a tag everywhere, rename it.  A game that carried "Kids" carries "Family" afterward, and the tag keeps its color.

To fold several tags into one, tick them and choose **Merge Into**, then the tag to keep.

To see what carries a tag, select it and read **Games**.

To plan a vocabulary, use **New tag...** for each word, give it a color and a description, and tag games afterward.

## When something looks wrong

- A tag has no menu.  An extension supplies it, and only its list can change it.  See [Extensions](Extensions).
- A rename asks whether to merge.  The name is already a tag.  Say yes to merging, or choose another name.
- "Already a tag" in the new tag dialog.  A tag of exactly that spelling exists.  The check keeps case, so a different case is accepted.
- "Could not do that" with "Nothing was changed".  A game it would touch is in a folder that cannot be written.  Nothing was partly done.
- A game lost a tag.  Deleting a tag removes it from every game, and **Merge Into** keeps only the tag you chose.
- A pair keeps appearing on the card.  It is two spellings that differ in case or spacing.  Merge them, or rename one to something else.
- The count on a tag is smaller than expected.  **Games** counts games, and tags a table carries of its own are in **Tables**.
