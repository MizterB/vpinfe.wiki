# Console Settings

This is where you choose how the Console looks and how it writes things down: the color scheme, the pictures beside names in lists, how a date and a time are written, whether a length is in centimeters or inches, and which Overview rows stay quiet.  It is a page of [Settings](Settings), under **VPinFE**, and its title is "Console".

Most people come here for one of three things: to switch to a light or dark Console, to make the pictures in the lists bigger or turn them off, or to get dates in the order they read them.  Each is answered below.

<!-- SCREENSHOT settings-console.png | Settings > VPinFE > Console with Look, Thumbnails, Dates and Times, Measurements and Overview -->

The page note reads "How the Console looks on this device".  A change is saved as you make it and takes effect at once.  Nothing here waits for a restart, so the page has no "Restart needed" chip and no line about one.

The page has five headings: **Appearance**, **Thumbnails**, **Dates and Times**, **Measurements** and **Overview**.  These are the Console's own settings.  They do not change what the frontend shows.

## Appearance

**Look** is "How the Console and remote look".  It is four tiles, each a miniature of the Console in that scheme.

| Tile | Its line | What it does |
|---|---|---|
| **System** | "Follows this computer" | Light when the computer is set to light and dark when it is set to dark.  Its miniature is drawn in two halves.  A new install starts here. |
| **Synthwave** | "The classic look" | A dark purple Console with a glow and a backdrop behind the page.  An existing install that has no choice saved uses it. |
| **Dark** | none | A neutral dark Console: no purple, no glow and no backdrop. |
| **Light** | none | A light Console. |

The tile in use has an edge around it.  Pick another and the Console repaints in place, with no reload and no restart.  The same scheme applies to [The-Remote](The-Remote), which is why the line says "Console and remote".

A tile is a choice, not a preview.  There is nothing to confirm, and picking the earlier one again puts it back.

The frontend is not affected.  Its look belongs to the theme.

## Thumbnails

The four settings here decide the picture beside a name in the Console's lists.  The lists are [Games](Games), [Tables](Tables), [Media](Media), [Assets](Assets) and [Collections](Collections).  [Players](Players) draws a person's picture too, but always as a circle on its own ground, at the height set here.

**Thumbnail Settings…** in the columns menu of a list opens this group.

### Show

"The picture beside a game, table or collection's name in the Console's lists".  The choices are **None**, **Wheel**, **Backglass**, **Playfield** and **Logo**.  It starts on **Wheel**.

- **None** takes the pictures away.  Each row shows its glyph in place of the picture.
- **Wheel**, **Backglass**, **Playfield** and **Logo** draw that kind of media for the row's game.

A kind the library does not collect, hidden under **Media Kinds to Hide** on the **Media** page of Settings, is not offered, unless it is the one chosen now.  If the kind in use is hidden, the lists draw no pictures until you choose another.  A row that has no picture of the kind, or whose picture fails to load, shows its glyph instead.

### Shape

"Automatic draws wheels square and the rest wide".  The choices are **Automatic**, **Square** and **Wide**.

**Automatic** draws a wheel in a square, since a wheel is round art, and every other kind in a wide frame, since a backglass, a playfield and a logo are not.  **Square** and **Wide** force one shape for everything.  A person's picture is a circle whatever this says.

### Height

"Taller grid rows show bigger pictures and fit fewer on a screen".  The choices are **Small**, **Medium** and **Large**.

| Choice | A row is | The picture is |
|---|---|---|
| **Small** | 56 px tall | 40 px |
| **Medium** | 64 px tall | 48 px |
| **Large** | 88 px tall | 72 px |

The row grows with the picture, so **Large** shows fewer games on one screen than **Small**.  Open [Tables](Tables) and switch between them to see it.  A panel's list, such as the games in a collection beside the grid, always uses the smallest height, so a narrow panel is not crowded.

### Frame

A switch, on at first.  "A dark tile behind each picture keeps light pictures readable in the light theme".  On, each picture sits on a dark tile of its own.  Off, the picture is drawn straight onto the row.

The frame matters on the **Light** look, where a pale wheel or a white backglass would otherwise vanish.

## Dates and Times

### Date Format

"How a day is written, wherever the Console shows one".  A choice, written with the same date so the shape is plain.

| Choice | Reads as |
|---|---|
| **22 Sep 2026 (Language)** | The language's own way, with the month spelled as a short word.  It is the default. |
| **2026-09-22 (ISO)** | Year, month, day. |
| **09/22/2026 (MM/DD/YYYY)** | Month first. |
| **22/09/2026 (DD/MM/YYYY)** | Day first, with slashes. |
| **22.09.2026 (DD.MM.YYYY)** | Day first, with dots. |
| **2026/09/22 (YYYY/MM/DD)** | Year first, with slashes. |

The sample is always 22 September 2026, so it does not show today's date.  Only the first choice uses words, and those words follow the Console's language.  The other five are digits and separators, and they read the same in every language.

### Time Format

"How a time of day is written, where the Console shows one".  The choices are **14:05 (24-hour)**, which is the default, and **2:05 PM (12-hour)**.

### Relative Dates

A switch, on at first.  "Anything from the last month says how long ago it was, whatever the format".

- On, a moment less than 30 days old is written as how long ago it was: "Just now", "5 minutes ago", "3 hours ago" or "2 days ago".  Older than that, it is written as a date.  _Whatever the format_ means that **Date Format** does not change this: "2 days ago" is "2 days ago" in every format.
- Off, every moment is a date, even one from a minute ago.

A moment in the future, which can only come from a clock that is wrong, is written as its date and time instead of "Just now".

### Where you can see them

Open [Themes](Themes) and read the **Last Updated** column.  A theme updated yesterday says "1 day ago", and one updated months ago says a date such as "15 Aug 2026".  Hover a cell and the exact local date and time is shown.  Change **Date Format** to **2026-09-22 (ISO)** and the older ones become "2026-08-15", while "1 day ago" stays as it is.  Turn **Relative Dates** off and it becomes a date too.

The same settings write, among other places:

- The **Taken** column of [Backups](Backups), a date and a time to the second, such as "9 Oct 2026 13:48:25".  With **Time Format** on 12-hour it is "9 Oct 2026 1:48:25 PM".  A backup is told apart from the next by the second, so this column never goes relative.
- The **Last seen** column of [Devices](Devices).
- The "Last played" line in a game's panel, and when a file was last changed in a media or asset panel.
- How long ago a build on VPS was updated, in the list of builds on [Tables](Tables).
- The hover on any "how long ago" line, which is always the date and time in full.

## Measurements

**Units** is "How the Console writes a length.  By default this computer's country decides".  The choices are **By region**, **Centimeters (cm)** and **Inches (in)**.

**By region** reads the country this computer is set to.  The United States, Liberia and Myanmar get inches and everywhere else gets centimeters.  The other two choices stay put whatever the country.

A length is shown to a tenth of a unit.  Neither [Games](Games) nor [Tables](Tables) shows a length.  The Console writes one in two places:

- **Screen Size** on a Visual Pinball launcher's **Displays** page, as a pair of number fields joined by a multiplication sign, with "Long side" and "Short side" on hover.  [Screens](Screens) describes the page.
- The size of the playfield screen in [Setup](Setup), under "Your playfield screen", where the screen's reported size is offered as "From the screen: {size} {unit}" when it differs from the size already chosen.

Both have a centimeters-or-inches switch beside the numbers.  It writes this same setting, so changing it there changes it here.  The value is kept in centimeters whichever you type in, because Visual Pinball keeps it that way.  A size typed in inches is stored as the centimeters it equals.

## Overview

The note under **Overview** reads "What Overview looks for on this device. A row left on reports whatever it finds."  There is one switch for each row of **Needs You** on [Overview](Overview) that is about this install and not about the library: **No Working Launcher**, **Media Fill Had Errors**, **A Newer VPinFE Is Out** and **Recordings to Review**.  All four start on.

Turn one off and Overview stops looking for it.  The row is not drawn and does not count.  It is the same as **Stop Checking** on the row itself, and a row stopped there is switched off here.  The row waits under _Set Aside_ on Overview, where **Check Again** turns it back on.

The checks about the library, such as **Missing ROM** and **No Year**, are not here.  They belong to the library and are on the Audit page of [Settings-Library](Settings-Library).  A stop made here is kept for this install only.  [Settings-Reference](Settings-Reference) lists the setting as **Rows to Hide**, `console.hidden_overview`.

## Jobs people do here

To switch to a light or dark Console, pick **Light** or **Dark** under **Look**.  Pick **System** to follow the computer from then on.

To make the pictures bigger, set **Height** to **Large**.  To see more games on a screen, set it to **Small**, or set **Show** to **None**.

To show backglasses instead of wheels, set **Show** to **Backglass**.  **Shape** can stay on **Automatic**, which draws them wide.

To read dates your way, pick a **Date Format**.  **2026-09-22 (ISO)** sorts as text, which helps if you paste dates somewhere else.

To always see a date and never "3 days ago", turn **Relative Dates** off.

To use a 12-hour clock, pick **2:05 PM (12-hour)**.

To enter a screen size in inches, set **Units** to **Inches (in)**.

To stop a row on Overview that you do not care about, such as **Recordings to Review**, turn it off under **Overview**.  Use **Check Again** on Overview, or turn it back on here, when you want it back.

## When something looks wrong

- A list shows no pictures.  **Show** is **None**, or the kind it names is hidden under **Media Kinds to Hide**, or the games have no media of that kind.  Each row shows its glyph in that case.
- A picture is cut off or too small.  Try **Shape**.  A backglass in a square frame is cropped, and **Automatic** avoids it.
- A light wheel is hard to see.  Turn **Frame** on.
- A date reads the wrong way round.  Check **Date Format**.  "03/04/2026" is the 4th of March or the 3rd of April depending on it.
- A date says "2 days ago" and not a date.  **Relative Dates** is on and the moment is less than a month old.  Hover it for the exact time.
- A length is in the wrong unit.  **Units** is **By region**, and the country this computer is set to measures the other way.  Pick one.
- A row on Overview is missing and you did not set it aside.  Its switch under **Overview** here, or on the Audit page for a library check, is off.  Turn it on.
