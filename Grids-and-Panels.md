# Grids and Panels

Most of the Console is one shape: a list on the left, called the grid, and a panel on the right that answers for whatever you selected.  Games, Tables, Media, Assets, Collections, Tags and Discovery all work this way, so this page describes it once, and each of those pages says only what is particular to it.

![the Games page with a row selected and its panel open](images/console-tour.png)

The grid has one row per thing.  The panel shows the row you selected, and what it offers changes with the page.  Select several rows and the panel is about all of them.

## Reading and arranging the grid

- _Sort_ by clicking a column header.  Click again to reverse.
- _Filter_ with the funnel on a header.  A column of a few values, such as **Manufacturer** or **Type**, gives you a list to check.  A column of text or numbers gives you a condition and a value.  Text offers **Contains**, **Does not contain**, **Equals**, **Does not equal**, **Starts with**, **Ends with**, **Blank** and **Not blank**.  Numbers offer **Equals**, **Does not equal**, **Greater than**, **Less than**, **Between**, **Blank** and **Not blank**.  Filters on several columns combine.
- _Search_ above the grid narrows the rows by the words their columns show, across every column.
- _Pin_ a column so it stays on screen while you scroll sideways.  Right-click a header for **Pin Left**, or **Unpin** when it is already pinned, and for **Hide Column**.
- _Move and resize_ by dragging a header, or its edge.

A library with more than 300 different values in a column falls back to a text filter for that column.  **Year** sorts and filters as a number in every grid, with games that have no year shown blank and last.

The count above the grid says how many rows there are and how many are selected.  A row that is missing may be filtered or searched out, and the count tells you so.

## Views

**View**, above the grid, picks a set of columns and often a filter with it.  Each view carries a one-line description under the picker.  Each page offers views of its own, and the page says what they are.

The button beside **View** is the columns menu.  It shows and hides columns, grouped as the page groups them, and it holds what you do to a view:

- **Save As…** keeps the result of your changes as a view of your own.
- **Revert** puts a view back once you have drifted from it.
- **Name and Description…** and **Delete View** change a view of yours.  The built-in views can be neither renamed nor deleted.
- **Thumbnail Settings…** opens the Console setting that decides how the picture in the first column looks.

The Console keeps only what you changed from a built-in view, and keeps the arrangement for each view.  A view saved with a column your library no longer has leaves the grid unchanged and says so.

## Acting on rows

Three places hold the same actions, so use whichever is nearest:

- _Right-click a row._  The row is selected and a menu opens, headed with its name.  Right-click inside a selection and the action applies to every selected row.
- _The menu in the foot._  The foot is the line under **View**.  It shows the count and a reload button, and once you check rows it shows how many are selected, with a menu for them.  **Clear Selection** is at the bottom of it.
- _The menu in the panel._  The three dots at the top of the panel.

An action that can only act on one row, such as **Launch**, is gray with "One at a time" while several are selected.  The actions come with the page, so [Games](Games), [Tables](Tables), [Media](Media), [Assets](Assets), [Collections](Collections), [Tags](Tags) and [Discovery](Discovery) each list theirs.

The panel also carries buttons for the actions its page uses most, beside the menu, and each does what the same entry in the menu does.

## Selecting several rows

Check the boxes in the first column, and the panel is about all of the checked rows.  A setting that differs between the rows reads **Varies**.  A change writes to every selected row, and **Undo** is beside the notice that says it was done.  [Changing-Many-Tables](Changing-Many-Tables) walks through it.

A search or filter that hides part of a selection still counts it, and says so.

## The panel

- The arrows at the top step to the previous or next row, in the order the grid shows.
- The expand button gives the panel the whole window, and shrinks the rail until you leave.
- The button beside it hides the panel.  The icon for the workbench shows it again.
- The panel's sections run down its left side, such as **Game**, **Media** and **Guides**.  The address carries the section, so a reload or a bookmark comes back to the same one.

A link can point at a row that is gone.  One to a game that was removed says "No longer in this library", and one to something VPinFE never had says "Not in this library" or "Not found".  That means the link is out of date, not that the Console is broken.
