# Changing Many Tables

A new library often comes in set the way it was before: the wrong launcher, no ratings, no tags.  You want to fix a hundred tables without opening a hundred panels.  Select the ones you want, pick a field, pick a value, and it is written to every selected row at once.  One press of **Undo** puts all of them back.

Typical jobs are giving a batch a tag, moving tables to another launcher, hiding the tables you never play, and setting a launcher's option on everything that uses it.

![the Tables page with several rows checked and the panel headed "12 tables"](images/changing-selection-panel.png)

## Select the rows

Check the box at the left of each row, or the box in the header for every row the list shows.  With the list focused, Space checks or clears the row you are on.  The bar above the list counts them, for example "2 of 168 selected".

A search or filter can hide some of what you checked.  The checks stay and the bar says so: "{count} selected, {hidden} hidden".  A change reaches the hidden ones too, so read that number before you press anything, and clear the filter if you want to see them.

Once two or more rows are checked, the panel is about the selection.  Its header reads "12 tables" or "12 games" and says **Selection**.  Click a row to look at it without losing your checks, and the bar then offers **Show the selection in the panel** to get back.

## Pick a field

Which fields you can change depends on the page:

| Page | Section | Fields |
|---|---|---|
| **Tables** | **Details** | **Table rating**, **Tags**, **Hidden**, **Launcher** and **Clear NVRAM on Exit** |
| **Tables** | **Settings** | The launcher's settings, below |
| **Games** | **Details** | **Game rating**, **Favorite**, **Private** and **Tags** |

A game's name, year, maker and type come from the spreadsheet or its match, so those are changed one game at a time.  The panel's menu is the row's menu and acts on the whole selection.  [Games](Games) lists it.

## Pick a value

Choose a value and it is written to every selected row.  There is no separate Save button.

The panel shows what the selection holds.  When the rows agree, you see the value itself, so a panel with one launcher named means they all use it.  When they differ it says **Varies**, with empty stars or a switch that is off.  Hover **Varies** to see how many rows hold each value, such as how many tables use each launcher.

**Tags** reads two ways:

- A tag every selected row carries is a chip in the field.  Remove it there and it comes off all of them.
- A tag only some carry sits quietly beside the field with its count, such as "37 of 141".  Click it to give it to all, or use its cross to take it away from the ones that have it.

Type in the field to add a tag, or pick one from the list.  Every selected row gets it, and a row that already had it is left as it was.

### Settings across tables

On **Tables**, the **Settings** section works the same way a single table's does.  Its heading reads something like **Visual Pinball X for These Tables**, with "Changes here apply to all 2 selected tables" under it.  It lists each setting any of the tables sets for itself, and **Add a Setting** or **Show Every Setting** adds more.  A setting that differs reads **Varies**.  Change it and all of them get the value.  Its reset clears it from each table that set its own, so they follow the launcher again.

This section needs every selected table on one launcher.  With several launchers the panel lists each with how many tables use it, and a link keeps only those tables.  It is read-only while a table is playing.

**Move to All Tables** sits next to a setting the whole selection holds as one value, where at least one table set it for itself.  It makes that value the launcher's All Tables value and clears it from each selected table that set its own.  It asks first, with a question like "Move 'Cabinet View Mode' to All Tables?", saying how many selected tables stop setting their own and how many others follow All Tables and change with it.  When the selection spans launchers it is gray and says "The selected tables use 2 launchers", because All Tables belongs to one.  Like any change here, it has **Undo**.

## What happens to the rows

The change runs as a job, so a big selection takes a moment, and the panel reads the rows again when it finishes.  A notice then says how many changed, "{count} tables changed" or "{count} games changed".

- A row that already holds the value is skipped.
- A row that could not be saved is reported.  The notice says "{count} were not written" and gives the reason, and every other row was written.
- A table that is playing cannot take a setting change.  Close it first.

## Undo

The notice carries **Undo**.  It puts every row it changed back as it was, including a setting a table set for itself and a setting a table left to follow the launcher.  The Console says "Undone" when it has.  Press it straight away if the change was a mistake.

Undo only reaches the rows that were written.  If it cannot restore some, it says "Could not undo that" with how many, and the rest are restored.

## After an import

The report of an import has an **Imported** line with a link reading "Show All", a count and "in Tables".  It opens **Tables** on the tables that import made.  Check them all, and what they hold as one value shows, what differs reads **Varies**, and a setting can be reset for all at once.  [Importing-a-Library](Importing-a-Library) has the report.

## When something looks wrong

- The panel shows one table, not the selection.  Fewer than two rows are checked, or you clicked a row, which shows that row.  Press **Show the selection in the panel**.
- **Settings** is missing.  The selected tables use different launchers.  Keep one launcher's tables with the link in the panel.
- Everything says **Varies**.  The rows genuinely differ.  Hover it for the split.
- A change reached rows you cannot see.  A search was hiding them, and the bar said "{count} selected, {hidden} hidden".
- "{count} were not written".  Those rows could not be saved, and the reason is in the notice.  The rest were.
- A setting cannot be changed.  A table in the selection is playing.
