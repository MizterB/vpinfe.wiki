# Grids and Panels

Learn one page of the Manager, VPinFE's library and settings pages, and you know most of them.  Every page under **Library** in the left menu has the same shape: a list on the left, called the grid, and a panel on the right that answers for whatever you selected.

![the Games page with numbered marks on the menu down the left (1), the grid (2), the panel (3) and the panel sections (4)](images/manager-tour.png)

The grid has one row per thing.  The panel shows the row you selected, and what it offers changes with the page.  Select several rows and the panel is about all of them.

## Reading and arranging the grid

- _Sort_ by clicking a column header.  Click again to reverse.
- _Filter_ with the funnel on a header.  A column of a few values, such as **Manufacturer** or **Type**, gives you a list to check.  A column of text or numbers gives you a condition and a value, from the table below.  Filters on several columns combine.
- _State columns_ answer one question about each row, such as whether a ROM is installed or a game is matched, and every grid draws them the same way.
  - A green tick means in place, a question mark means VPinFE does not know yet, and anything else is a word.
  - Amber is something VPinFE needs you to fix, red is something that stops play, and grey is a choice you made or a gap that costs nothing.
  - A blank cell means the question does not apply to that row.
  - Hover a header to read what each state means, and open the funnel to check the states you want, each with how many rows hold it and a last row for the blanks, such as **No ROM** or **Not Set**.
  - Rows sort from most in place to least.
- _Search_ above the grid narrows the rows by the words their columns show, across every column.  A name that starts with the words you typed comes before one that only contains them, and the maker and year under a name are searched too.
- _Pin_ a column so it stays on screen while you scroll sideways.  Right-click a header for **Pin Left**, or **Unpin** when it is already pinned, and for **Hide Column**.
- _Move and resize_ by dragging a header, or its edge.

The conditions a filter offers depend on what the column holds:

| Column holds | Conditions |
|---|---|
| Text | **Contains**, **Does not contain**, **Equals**, **Does not equal**, **Starts with**, **Ends with**, **Blank**, **Not blank** |
| Numbers | **Equals**, **Does not equal**, **Greater than**, **Less than**, **Between**, **Blank**, **Not blank** |

**Year** sorts and filters as a number in every grid, with games that have no year shown blank and last.

The count above the grid says how many rows there are and how many are selected.  A filter on a column is shown in that column's header, so a chip for it, worded from the column, shows only where no visible header shows that filter: the column is hidden, a link brought the filter, the screen is a mobile device's, or the list is squeezed beside a panel.  Pressing a chip clears the filter.  A row that is missing may be filtered or searched out, and the count tells you so.  When a filter or a search leaves nothing, the grid says **Nothing matches** and offers **Clear Filters**, which also clears the search box.

## Views

<!-- confirm: the new toolbar (save filters as part of views) is not merged yet.  Check this wording against what lands. -->
**View** picks a set of columns, a sort and filters.  Each page offers views of its own, and the page says what they are.  A few views, such as **Duplicates**, carry a one-line description under the picker.  Change the columns, the sort or a filter and the view shows as changed, with a **Save** button and a **Revert** icon beside the picker.  Neither is there while the view is as saved.

- **Save** keeps the columns, sort and filters as they are now, at once, and says so with **Undo** to take it back.
- On a built-in view the button reads **Save As…**, because a built-in view can't be written over.  It asks for a name and what the view is for, and a name that one of your own views already has asks before replacing it.
- **Revert** returns to the saved view, and also offers **Undo**.
- Pick another view while this one is changed and a notice says "Discarded changes to" and its name, with **Undo** to bring them back.

The three dots beside the view's name open a menu for a view of yours: **Name and Description…** and **Delete View**.  Deleting offers **Undo**.  A built-in view has no such menu, and while one of yours is changed the menu offers **Save As…** in place of **Delete View**.  **Columns**, on the right with **Search**, only shows and hides columns, grouped as the page groups them.  How the picture beside each name looks is set under **Settings**, as [Manager Settings](Settings-Manager) describes.

Your arrangement is remembered for each view.  A view saved with a column your library no longer has leaves the grid unchanged and says so.

## Acting on rows

Three places hold the same actions, so use whichever is nearest:

- _Right-click a row._  The row is selected and a menu opens, headed with its name.  Right-click inside a selection and the action applies to every selected row.
- _The menu above the grid._  The count, **Reload** and the page's own Add button, which says what it adds, sit in the title row.  The bar under it holds **View** on the left and **Search** and **Columns** on the right.  Once you check rows the count shows how many are selected, with a menu for them.  **Clear Selection** is at the bottom of it.  **Reload** is an icon that shows its word when you hover, and on a mobile device and beside an open panel **Columns** is an icon too.  <!-- confirm: the new toolbar (save filters as part of views) is not merged yet.  Check this wording against what lands. -->
- _The menu in the panel._  The three dots at the top of the panel.

An action that can only act on one row, such as **Play**, is gray with "One at a time" while several are selected.  The actions come with the page, so [Games](Games), [Tables](Tables), [Media](Media), [Assets](Assets), [Collections](Collections), [Tags](Tags) and [Discovery](Discovery) each list theirs.

The panel also carries buttons for the actions its page uses most, beside the menu, and each does what the same entry in the menu does.

## Selecting several rows

Check the boxes in the first column, and the panel is about all of the checked rows.  A setting that differs between the rows reads **Varies**.  A change applies to every row you selected, and **Undo** is beside the notice that says it was done.  [Changing Many Tables](Changing-Many-Tables) walks through it.

A search or filter that hides part of a selection still counts it, and says so.

## The panel

- The arrows at the top step to the previous or next row, in the order the grid shows.  They are gone while the panel is about ticked rows, which have no next row to step to.
- The expand button gives the panel the whole window, and shrinks the left menu until you leave.  Double-clicking a row does the same, and double-clicking the panel's header gives the window back.  The choice is remembered, and a game's panel shows two columns while it has the window.  On a mobile device the panel is one column.
- The button beside it hides the panel.  The icon for the workbench shows it again.
- The panel's sections run down its left side, such as **Game**, **Media** and **Guides**.  The address carries the section, so a reload or a bookmark comes back to the same one.

## Less common cases

- A library with more than 300 different values in a column falls back to a text filter for that column.
