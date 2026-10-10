# Themes

A _theme_ is how the frontend looks and what it shows.  **Themes** lists every theme you have or could have, with a picture of each, and installs one, makes it the one playing and keeps it up to date.

Most people open it for one of three reasons: to try another look, to take an update, or to add a theme from somewhere else.  Each is a few clicks, and each is below.

<!-- SCREENSHOT themes-page.png | the Themes page with an installed theme open in the panel -->

## The grid

Each row shows the theme's picture, its name with the author and version beneath, and its **Status**.  The columns **Last Updated**, **Made For**, **Author**, **List** and **Repository** can be added from the column menu.

| Status | What it means |
|---|---|
| **Active** | The frontend is playing it |
| **Installed** | On this computer and not in use |
| **Not installed** | Offered by a list and not downloaded |
| **Update available** | A newer version is out |

The view narrows the list: all of them, only the active one, those **Installed** (which includes the active one and any waiting on an update) or those **Available** to install.  **Search themes** filters as you type, and the count says "N themes", or "N of M themes" when something is hiding some.  The active theme comes first.

The refresh button beside the count is **Check for updates**.  It asks every source again at once.  Without pressing it, VPinFE checks on its own as often as **Check Sources** under **Settings > Frontend > Themes** says: **Daily**, **Weekly**, **Monthly** or **Never**.

## Getting one

Select a theme that is not installed and press **Install**.  A notice says "Downloading {key}..." while it fetches, then "{key} installed".  **Update** replaces an installed theme with the newer version in the same way.  Select several and the menu does them together, one after another.  If one fails, you are told why and the rest go on.

**Make Active** chooses the theme the frontend plays.  Nothing restarts.  It says "{name} plays when the frontend next starts", and the frontend picks it up the next time it opens.  Only one theme is active at a time.

**Uninstall** deletes an unused theme's files and any settings you gave it, after asking.  It can be installed again from here, though the settings you gave it are gone.  You cannot uninstall the active theme: "{key} is the active theme. Make another one active first."  A default theme VPinFE needs stays installed too.

A theme can ask for a newer VPinFE than the one you run, and then it is refused with "{key} needs VPinFE {needs}, and this is {running}".  A host that limits downloads is reported as "The host is limiting downloads - try again later".  Try again later.

## The panel

The panel for a theme shows:

- A large picture, which **Enlarge** opens full size, and what the theme says it is.
- **Status**, with the one action it is waiting on beside it: **Install**, **Update** or **Make Active**.
- **Version**, **Author** and **Last Updated**, which is when the author last changed the release you would get.
- **Made For**: **Cabinet**, **Desktop** or **Cabinet or desktop**, as the author says.
- **List** and **Repository**, which link to where the theme is published.  A theme no source offers shows **Repository** as none, with "No source offers this theme, so it gets no updates".
- **Backups**, when copies exist, with **Restore...** to bring back an earlier version of the theme.  VPinFE keeps one before each update, so a bad update can be reversed.  See [Backups](Backups).
- **New in This Version**, for a theme that is not installed or has an update waiting, when its author wrote what changed.

An installed theme that has options of its own adds a **Settings** section.  The options are the author's, so what is there depends on the theme.  Each is a switch, a number, a choice, a line of text, a longer text or a block of JSON.  A line under each says what it does, and what answer it expects, such as "Expected: a number between 0 and 100".  They save as you change them.  JSON that does not parse is said and not saved, and a number outside its range is refused with the range.

## Where themes come from

A theme comes from a _source_: a list of themes, or a single theme, given by its address.  VPinFE ships with the **VPinFE Theme List**.  A theme runs inside VPinFE, so add sources you trust.

**Add Theme** in the toolbar, and **Add Source** on the settings page, ask for the **Address** of another.  As you paste it, VPinFE checks it.  It tells you what it found, either "A list of N themes" or "One theme" with its name and version, and anything wrong with it, such as **Not answering**, **Not found**, **Not a theme**, **Some unreadable** or **Needs a newer VPinFE**.  **Add** is enabled only for an address that can be added.  **Name** is optional and starts as what the source is called.  Two lines help you decide:

- "Installed when VPinFE starts: {names}" for a source whose themes are put in place on their own.  This is true only of the VPinFE Theme List.
- "Nothing is installed until you choose it on the Themes page" for every other source.

Sources are kept in one list, in order, under **Settings > Frontend > Themes**.  A source that is one theme's repository comes before any list, so a single theme outranks a list that offers the same theme.  The lists come after, most trusted first.  Drag a row or use **Move Up** and **Move Down** to reorder the lists.  When two lists offer the same theme, the one higher up supplies it, and the lower one says it has "N of these themes ... offered by a source above".

Each source can be renamed and removed.  Removing a list says "Removed {name}. Its installed themes stay, and update only from another source".  Removing a single theme says it stays installed and gets no updates.  If the VPinFE Theme List is removed, **Add the VPinFE Theme List** puts it back.

When a source cannot be read, the Themes page says so above the grid, "N theme sources could not be read", with **Review in Settings**.  The themes it offered are not listed until it answers again.

[For-Theme-Authors](For-Theme-Authors) covers building and publishing one.

## Jobs people do here

To try another look, find it in the list, select it and press **Install**, then **Make Active**, and restart the frontend.

To keep themes current, press **Check for updates**, filter the status to **Update available**, select them all and press **Update**.

To add a theme a friend published, copy its repository address, press **Add Theme**, paste it, and **Add**.  It then appears in the list, not yet installed.

To go back to the one you had, **Make Active** on it.  It is still installed unless you uninstalled it.

## When something looks wrong

- The list is empty.  There are no sources, or none answered.  The page offers **Add Source**, or **Add the VPinFE Theme List** when there are none.
- A new theme did not change anything.  **Make Active** applies from the next time the frontend starts.
- **Uninstall** is missing.  The theme is active, and cannot be uninstalled.
- A theme has no updates.  No source offers it, which its panel says.
- An update broke something.  Restore the earlier version from the panel's **Backups**.
