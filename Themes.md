# Themes

A _theme_ is how the frontend, the part you play on, looks and what it shows.  Open **Themes** in the [Manager](The-Manager) to try another look, take an update, or add a theme from somewhere else.

![the Themes page with an installed theme open in the panel](images/themes-page.png)

## The grid

Each row shows the theme's picture, its name with the author and version beneath, its **Status**, **Trust**, **Last Updated** and **Made For**.  **Author**, **List** and **Repository** can be added from the column menu.

| Status | What it means |
|---|---|
| **Active** | The frontend is playing it |
| **Installed** | On this device and not in use |
| **Not installed** | Offered by a list and not downloaded |
| **Update available** | A newer version is out |

**Trust** is empty for a theme from the VPinFE Theme List.  A theme from anywhere else shows **Unofficial**, and **Not Trusted** while it is installed and you have not trusted it.  The frontend plays the default theme in place of one that is not trusted.  Hover the chip for the reason.

**View** narrows the list.  **Everything** is every theme, with the active one first.  **Installed** is those on this device, including the active one and any waiting on an update.  **Updates** is the installed themes with a newer version out, and **Available** is the ones you could install.  **Search themes** filters as you type, and the count says "N themes", or "N of M themes" when something is hiding some.

The refresh button beside the count is **Check for Updates**.  It asks every source again at once.  If you do not press it, VPinFE checks on its own as often as **Check Sources** under **Settings > Frontend > Themes** says: **Daily**, **Weekly**, **Monthly** or **Never**.

## Installing a theme

Select a theme that is not installed and press **Install**.  A notice shows while it downloads, then says it is installed.  A theme from outside the VPinFE Theme List asks the first time, in a window headed "Install an Unofficial Theme?", that says where it comes from and that themes can run programs on this device.  **Trust and Install** goes ahead.  **Update** replaces an installed theme with the newer version in the same way.  Select several and the menu does them together, one after another, and if one fails you are told why and the rest go on.

A theme that is installed and not trusted shows **Trust** beside its **Status**.  The window it opens is headed "Trust an Unofficial Theme?", and **Trust** in it lets the theme run.  **Make Active** on such a theme asks the same.

**Make Active** chooses the theme the frontend plays.  Nothing restarts by itself.  The theme plays once VPinFE restarts, and **Restart needed** shows until then.  Only one theme is active at a time.

**Uninstall** deletes an unused theme's files and any settings you gave it, after asking.  You can install it again from here, but the settings are lost.  You cannot uninstall the active theme, and a default theme VPinFE needs stays installed too.

A theme can ask for a newer VPinFE than the one you run, and then it will not install, and says which version it needs and which you have.  A host that limits downloads says "{host} asked VPinFE to wait until {time}", with the host and the time filled in, and the fix is to try again after that.

## The panel

The panel for a theme shows:

- A picture, or a pair side by side when the theme has a layout for the cabinet and one for the desktop, captioned **Cabinet** and **Desktop**.  **Enlarge** opens one full size.  Under it is what the theme says it is.
- **Status**, with the one action it is waiting on beside it: **Install**, **Update** or **Make Active**.
- **Trust**, for a theme that is not from the VPinFE Theme List, with where it comes from beside it.
- **Version**, **Author** and **Last Updated**, which is when the author last changed the release you would get.
- **Made For**: **Cabinet**, **Desktop** or **Cabinet or desktop**, as the author says.
- **List** and **Repository**, which link to where the theme is published.  A theme no source offers shows **Repository** as none, and says it gets no updates.
- **Backups**, when copies exist, with **Restore…** to restore an earlier version of the theme.  VPinFE keeps one before each update, so a bad update can be reversed.  See [Backups](Backups).
- **New in This Version**, for a theme that is not installed or has an update waiting, when its author wrote what changed.

A theme that restyles VPinFE's menus adds **Menu Look** to its settings: **The Theme's Look**, which is the default, or **VPinFE's Look**, which leaves the theme's menu styling off.  An installed theme that has options of its own adds a **Settings** section.  The options are the author's, so what is there depends on the theme.  Each is a switch, a number, a choice, text or a block of JSON, with a line under it saying what it does and what it expects.  They save as you change them.  A number outside its range, or JSON that does not parse, is not saved, and the page says why.

## Where themes come from

A theme comes from a _source_: a list of themes, or a single theme, given by its address.  VPinFE comes with the **VPinFE Theme List**.  A theme runs inside VPinFE, so add sources you trust.

**Add Theme…** in the toolbar, and **Add Source** on the settings page, ask for the **Address** of another.  As you paste it, VPinFE checks it and tells you what it found, either "A list of N themes" or "One theme" with its name and version.  It also names anything wrong with it: **Not answering**, **Not found**, **Not a theme**, **Some unreadable** or **Needs a newer VPinFE**.  **Add** works only for an address that can be added.  **Name** is optional and starts as what the source is called.

The dialog also says what adding does.  The themes from the official VPinFE Theme List are installed when VPinFE starts.  For every other source, nothing is installed until you choose it on the Themes page.

Sources are kept in one list, in order, under **Settings > Frontend > Themes**.  A source that is one theme's repository comes before any list, so a single theme outranks a list that offers the same theme.  Lists come after, most trusted first.  Drag a row, or use **Move Up** and **Move Down**, to reorder them.  When two lists offer the same theme, the one higher up supplies it, and the lower one says how many of its themes are offered by a source above.

Each source can be renamed and removed.  Removing a list leaves its installed themes in place, and they update only from another source.  Removing a single theme leaves it installed with no updates.  If you remove the VPinFE Theme List, **Add the VPinFE Theme List** restores it.

When a source cannot be read, the Themes page says so above the grid, "N theme sources could not be read", with **Review in Settings**.  The themes it offered are not listed until it answers again.

[For Theme Authors](For-Theme-Authors) covers building and publishing one.

## Trying and keeping themes

- _A new look._  Find it in the list, select it, press **Install**, then **Make Active**, and restart VPinFE.
- _Keep themes current._  Press **Check for Updates**, open the **Updates** view, select them all and press **Update**.
- _A theme a friend published._  Copy its repository address, press **Add Theme…**, paste it, and **Add**.  It appears in the list, not yet installed.
- _Back to the one you had._  **Make Active** on it.  It is still installed unless you uninstalled it.

## When a theme does not behave

- _The list is empty._  There are no sources, or none answered.  The page offers **Add Source**, or **Add the VPinFE Theme List** when there are none.
- _A new theme changed nothing._  **Make Active** applies after VPinFE restarts.
- _Uninstall is missing._  The theme is active, and the active theme cannot be uninstalled.  Make another one active first.
- _A theme has no updates._  No source offers it, which its panel says.
- _The frontend plays the default theme._  The one you chose is not trusted.  Its **Trust** reads **Not Trusted**, so choose **Trust** in its panel.
- _An update broke something._  Restore the earlier version from the panel's **Backups**.
