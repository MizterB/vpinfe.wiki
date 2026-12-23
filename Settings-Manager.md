# Manager Settings

The Manager is VPinFE's library and settings pages.  You can switch it between light and dark, make the pictures in its lists bigger or turn them off, and get dates in the order you read them.  These settings are the Manager's own on this device and do not change what the frontend, the part you play on, shows.  Find them in [Settings](Settings), under **VPinFE**.

![Settings > VPinFE > Manager with Appearance, Thumbnails, Dates and Times, Measurements and Overview](images/settings-manager.png)

A change is saved as you make it and takes effect at once.  Nothing on this page waits for a restart.

## Appearance

**Appearance** is four tiles, each a miniature of the Manager in that scheme.

| Tile | What it is |
|---|---|
| **System** | Follows your device: light when the device is set to light, dark when it is set to dark.  A new install starts here. |
| **Synthwave** | The classic look: a dark purple Manager with a glow and a backdrop behind the page.  |
| **Dark** | A neutral dark Manager, with no purple, no glow and no backdrop. |
| **Light** | A light Manager. |

The tile in use has an edge around it.  Pick another and the Manager repaints in place.  A tile is a choice and not a preview, so picking the earlier one again restores it.  The scheme applies to [The Remote](The-Remote) too.  The frontend is not affected, since its look belongs to the theme.

## Thumbnails

These five settings decide the picture beside a name in the Manager's lists, and the disk the small pictures may use: [Games](Games), [Tables](Tables), [Media](Media), [Assets](Assets) and [Collections](Collections).  [Players](Players) shows a person's picture as a circle at the height set here, whatever the shape says.  **Thumbnail Settings…** in the columns menu of a list opens this group.

### Show

Which picture goes beside a name: **None**, **Wheel**, **Backglass**, **Playfield** or **Logo**.  It starts on **Wheel**.  **None** takes the pictures away, and each row shows its glyph in their place.  Turn it off for the most games on one screen.

### Shape

**Automatic** puts a wheel in a square, since a wheel is round, and every other kind in a wide frame.  **Square** and **Wide** force one shape for everything.  A backglass in a square frame is cropped, so leave it on **Automatic** unless you want that.

### Height

A taller row shows a bigger picture and fits fewer games on a screen.  Open [Tables](Tables) and switch between them to see the difference.

| Height | Row | Picture |
|---|---|---|
| **Small** | 56 pixels | 40 pixels |
| **Medium** | 64 pixels | 48 pixels |
| **Large** | 88 pixels | 72 pixels |

### Frame

A switch, on at first.  On, each picture is on a dark tile of its own.  Off, the picture sits straight on the row.  You want it on with the **Light** look, where a pale wheel or a white backglass would vanish otherwise.

### Thumbnail Cache Limit

The most disk the cache of resized pictures may use.  The box shows MB, so the number is in megabytes.  The default is 500.  Past that number, VPinFE deletes the thumbnails shown least recently, oldest first, until it fits.  A deleted thumbnail is made again the next time something asks for it, so a trim costs a moment and loses nothing.  The pictures in your game folders are never touched.  A change applies the next time a thumbnail is made.  A 0, or a number that is not whole, means no limit.

## Dates and Times

### Date Format

How a day is written, wherever the Manager shows one.  Each choice is written with the same sample date so the shape is plain.

| Choice | Reads as |
|---|---|
| **22 Sep 2026 (Language)** | The language's own way, with the month spelled as a short word.  The default. |
| **2026-09-22 (ISO)** | Year, month, day. |
| **09/22/2026 (MM/DD/YYYY)** | Month first. |
| **22/09/2026 (DD/MM/YYYY)** | Day first, with slashes. |
| **22.09.2026 (DD.MM.YYYY)** | Day first, with dots. |
| **2026/09/22 (YYYY/MM/DD)** | Year first, with slashes. |

The sample is always 22 September 2026, not today.  Only the first choice uses words, and they follow the Manager's language.  The other five are digits and read the same in every language.  ISO sorts as text, which helps if you paste dates somewhere else.

### Time Format

**14:05 (24-hour)** is the default.  The other is **2:05 PM (12-hour)**.

### Relative Dates

A switch, on at first.  On, a moment less than 30 days old says how long ago it was: "Just now", "5 minutes ago", "3 hours ago" or "2 days ago".  Older than that, it is a date.  **Date Format** does not change this, so "2 days ago" reads the same in every format.  Off, every moment is a date, even one from a minute ago.

### Where you see them

Open [Themes](Themes) and read the **Last Updated** column: a theme updated yesterday says "1 day ago", and one updated months ago says a date.  Hover a cell for the exact local date and time.

The same settings write dates in:

- the **Created** column of [Backups](Backups)
- the **Last seen** column of [Devices](Devices)
- the "Last played" line in a game's panel
- when a file was last changed, in a media or asset panel

Any "how long ago" line gives the date and time in full when you hover it.

## Measurements

**Units** is **Automatic**, **Centimeters (cm)** or **Inches (in)**.  **Automatic** reads the country this device is set to, and the menu shows what it picked, as **Automatic (Metric)** or **Automatic (Imperial)**.  The United States, Liberia and Myanmar get inches and everywhere else gets centimeters.  The other two stay put whatever the country.

The Manager writes a length in two places.

- **Screen Size** on a Visual Pinball launcher's **Displays** page, as two number fields.  [Screens](Screens) describes the page.
- The size of the playfield screen in [Setup](Setup), under "Your playfield screen", where the screen's reported size is offered when it differs from the size already chosen.

Both have a centimeters-or-inches switch beside the numbers, and it writes this same setting.

## Links

**Open Links In** is **A New Tab Each Time** or **One Tab I Keep Using**.  It covers every link in the Manager that goes to another website.  **A New Tab Each Time** opens each one in a new tab, which is how it worked before.  **One Tab I Keep Using** sends each link to the tab the last one opened in, so a run of links does not leave a pile of tabs.

Your browser decides whether a new tab appears as a tab or a window.  A middle click and a click held with Shift, Ctrl or Command are left to the browser, and so is a link to another page of the Manager.

## Overview

**Overview** has one switch for each row of **Needs You** on [Overview](Overview) that is about this install and not the library: **No Working Launcher**, **Media Fill Had Errors**, **A Newer VPinFE Is Available** and **Recordings to Review**.  All four start on.

Turn one off and Overview stops looking for it, so the row is not shown and does not count.  That is the same as **Stop Checking** on the row itself.  The row then waits under _Dismissed_ on Overview, where **Check Again** turns it back on.

Checks about the library, such as **Missing ROMs** and **Games With No Year**, are not here.  They are on the **Checks** page of [Library Settings](Settings-Library).  [Settings Reference](Settings-Reference) lists this setting as **Rows to Hide**.

## Quick answers

- For a light or dark Manager, pick **Light** or **Dark** under **Appearance**.  Pick **System** to follow the device from then on.
- For bigger pictures, set **Height** to **Large**.  For more games on a screen, set it to **Small**, or set **Show** to **None**.
- To show backglasses instead of wheels, set **Show** to **Backglass**.
- To always see a date and never "3 days ago", turn **Relative Dates** off.
- To use a 12-hour clock, pick **2:05 PM (12-hour)**.
- To enter a screen size in inches, set **Units** to **Inches (in)**.
- To keep links to other websites in one tab, set **Open Links In** to **One Tab I Keep Using**.

## When something looks wrong

- A list shows no pictures.  **Show** is **None**, or the kind it names is switched off under **Kinds** on the **Media** page of [Library Settings](Settings-Library), or the games have no media of that kind.
- A picture is cut off or too small.  Try **Shape** on **Automatic**.
- A light wheel is hard to see.  Turn **Frame** on.
- A date reads the wrong way round.  Check **Date Format**.  "03/04/2026" is the 4th of March or the 3rd of April depending on it.
- A date says "2 days ago" and not a date.  **Relative Dates** is on and the moment is less than a month old.  Hover it for the exact time.
- A length is in the wrong unit.  **Units** is on **Automatic** and your device's country measures the other way.  Pick one.
- A row on Overview is missing and you did not set it aside.  Its switch under **Overview** here, or on the **Checks** page for a library check, is off.

## Less common cases

- A thumbnail kind the library does not collect is not offered, unless it is the one chosen now, and the lists show no pictures until you choose another.  A row with no picture of the kind, or whose picture fails to load, shows its glyph instead.
- A list inside a panel, such as the games in a collection beside the grid, always uses the smallest height so a narrow panel is not crowded.
- A moment in the future, which only a wrong clock can produce, is written as its date and time.
- [Backups](Backups) never goes relative, since a backup is told from the next by the second.
- A size is kept in centimeters whichever unit you type in, because Visual Pinball keeps it that way, so a size typed in inches is stored as the centimeters it equals.
