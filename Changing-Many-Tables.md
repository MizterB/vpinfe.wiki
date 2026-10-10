# Changing Many Tables

Some tables come in set the way an old cabinet had them: the wrong launcher, no rating, no tags.  Tick the ones you want and change them together.  What you change is written to every ticked row at once, and one press of **Undo** puts all of them back.

You come here when the same change is owed to a lot of rows: giving a hundred tables a tag, moving a batch to another launcher, hiding the tables you never play, or setting a launcher's option on everything that uses it.  Doing that one table at a time is the job this page saves you.

<!-- SCREENSHOT changing-selection-panel.png | the Tables page with several rows ticked and the panel headed "12 tables" -->

## Select

Tick the box at the left of a row, or the box in the header for every row the list shows.  With the list focused, Space ticks or unticks the row you are on.  The bar above the list counts them, for example "2 of 168 selected".

If a search or a filter hides some of what you ticked, the ticks stay and the bar says so: "{count} selected, {hidden} hidden".  A change is written to the hidden ones as well, so read that number before you press anything.  Clear the filter to see them.

At two or more, the panel is about the selection.  Its header reads "12 tables" or "12 games" and says **Selection**.  With one ticked or none, the panel goes back to showing the row you clicked.  Click a row to look at it without losing your ticks, and the count in the bar then offers **Show the selection in the panel**.

## What you can change

| On | Sections | What |
|---|---|---|
| **Tables** | **Details** | **Table rating**, **Tags**, **Hidden**, **Launcher** and **Clear NVRAM on Exit** |
| **Tables** | **Settings** | The launcher's settings, below |
| **Games** | **Details** | **Game rating**, **Favorite**, **Private** and **Tags** |

A game's name, year, maker and type are its own, from the spreadsheet or its match, so they stay one at a time.  The panel's menu is the row's menu, and acts on the whole selection.  [Games](Games) lists it.

## Reading the panel

A value reads as the selection holds it.  When the ticked rows do not agree, the panel says **Varies**, stars draw empty and a switch draws off.  Hover **Varies** to see how many rows hold each value, such as how many tables use each launcher.  A value that every row holds shows as that value, so a panel with one launcher named means they all use it.

**Tags** reads two ways:

- A tag all the ticked rows carry is a chip in the field.  Remove it there and it comes off all of them.
- A tag only some carry is drawn quiet beside the field, with its count, such as "37 of 141".  Click it to give it to all (the tooltip says "Give it to all").  Its cross takes it away from the ones that have it ("Take it from all").

Type in the field to add a tag, or pick one from the list.  It is added to every ticked row, and a row that already had it is left as it was.

## Changing something

Choose a value and it is written to every ticked row.  A change is saved as you make it, with no separate button.  Rows that already hold the value are skipped.

The work runs as a job, so a large selection can take a moment, and the panel reads the rows again when it is done.  A notice then says how many changed, "{count} tables changed" or "{count} games changed".  If some could not be written, the notice says "{count} were not written" and gives the reason, and the rest were written.

## Undo

The notice carries **Undo**.  It puts every row it changed back as it was, including a setting a table set for itself and a setting a table left to follow the launcher.  The Console says "Undone" when it has.

Undo only reaches the rows that were written.  If it cannot restore some, it says "Could not undo that" with how many were not written, and the rest are restored.

## Settings across tables

On **Tables**, **Settings** is the same section a single table has, with a heading such as **Visual Pinball X for These Tables** and the line "Changes here apply to all 2 selected tables".  While it reads, the panel says "Reading the settings of every selected table".  It lists each setting any of the tables sets for itself, and **Add a Setting** or **Show Every Setting** adds more.  A setting that differs reads **Varies**.  Change it and all of them get the value, and its reset clears it from each table that set its own, so they follow the launcher again.

It appears when every ticked table runs on one launcher.  With several, the panel lists each with how many tables use it, and a link keeps only those ticked.

It is read-only while a table is playing.

### Move to All Tables

Next to a setting that the whole selection holds as one value, where at least one table set it for itself, **Move to All Tables** sets that value as the launcher's All Tables value, and clears it from each selected table that set its own.  It asks first, with a question like "Move 'Cabinet View Mode' to All Tables?", saying how many selected tables stop setting their own and how many others follow All Tables and change with it.

It is dimmed with "The selected tables use 2 launchers" when they span launchers, because All Tables belongs to one.  It has **Undo**.

## After an import

Under **Imported** in an import's report, the link that reads "Show All", a count and "in Tables" opens **Tables** on the tables that import made.  Tick them all, and what they hold as one value shows, what differs reads **Varies**, and a setting can be reset for all at once.  [Importing-a-Library](Importing-a-Library) has the report.

## Jobs people do here

To tag a batch, filter **Tables** to the ones you want, tick the box in the header, and add the tag in **Tags**.

To move tables to another launcher, tick them and pick the launcher under **Launcher**.  A table that followed the default now names its own.

To hide the tables you never play, tick them and switch **Hidden** on.

To give everything one setting, tick the tables of a launcher and change it under **Settings**.  Use **Move to All Tables** when most of them already agree.

To undo a bulk change, press **Undo** on its notice straight away.

## When something looks wrong

- The panel shows one table, not the selection.  Fewer than two rows are ticked, or you clicked a row, which shows that row.  Press **Show the selection in the panel**.
- **Settings** is missing.  The ticked tables use different launchers.  Keep only one launcher's tables with the link in the panel.
- Everything says **Varies**.  The rows genuinely differ.  Hover it for the split.
- A change reached rows you cannot see.  A search was hiding them, and the bar said "{count} selected, {hidden} hidden".
- "{count} were not written".  Those rows could not be saved, and the reason is in the notice.  The rest were.
- A setting cannot be changed.  A table in the selection is playing.
