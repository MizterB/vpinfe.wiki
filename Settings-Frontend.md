# Frontend Settings

The **Frontend** group in [Settings](Settings) is how the frontend, the part of VPinFE you play from, looks and behaves, and which theme runs it.  **Presentation** is what each screen shows, **Behaviors** is how the frontend moves and what it opens on, and **Themes** is which theme runs and where VPinFE looks for more.  Two more pages in the group, **Commands** and **Browser**, are on [Settings-Commands](Settings-Commands) and [Settings-Browser](Settings-Browser).

Come here when the frontend opens on the wrong collection, when a screen should show a picture where it shows a video, when the quit option should not be there, or when you want a new theme source.  [The-Frontend](The-Frontend) shows what each of these changes on screen.

<!-- SCREENSHOT settings-frontend-behaviors.png | Settings > Frontend > Behaviors with its four groups of settings -->

Every setting on these pages saves as you change it.  Several take effect only when the frontend windows reopen or VPinFE restarts, and each says which beside it, with the tag **Reopen needed** or **Restart needed** once you have changed it.  [Settings](Settings) describes the tags.  A page that this device will not let you change says "Read-only on this device" at the top.

## Presentation

The note reads "What the frontend shows on each screen. Themes follow these where they can."  A theme can ignore a setting it has no use for, so a choice here is a request that a theme honors when it can.  All but **Real DMD Media Priority** take effect when the windows reopen.

- **Cabinet Mode** is a switch.  It "presents VPinFE for playing standing at a cabinet: larger text and targets, and no controls that need a mouse. It does not rotate anything."  Off is the setting for a desktop or laptop.  On is for a cabinet, played with flipper buttons.  It does not turn the picture: turning is **Playfield Media Rotation**, and the screen's own orientation is set on **Displays**, where Cabinet Mode also shows the playfield turn arrows ([Screens](Screens)).  [Setup](Setup) asks "how you play" and sets this switch for you, with Cabinet preselected when the device has two or more screens.  Changing the switch here alone leaves what Setup wrote for Visual Pinball alone.
- **Playfield Media Rotation** is how far to turn playfield media so it fills the screen: **Auto**, **0°**, **90°**, **180°** or **270°**.  **Auto** turns the picture by 0 or 90 degrees so that it fits the way the playfield screen is oriented.  The other four are fixed turns, for media recorded the other way up.
- **Playfield Media Priority**, **Backglass Media Priority** and **Score View Media Priority** choose **Video** or **Image** for that screen.  The default is **Video**.  **Video** prefers a video for that screen, and **Image** prefers the picture.  Choose **Image** on a device that struggles to play video.
- **Real DMD Media Priority** chooses **Color** or **Standard** for the Real DMD.  The default is **Color**.  **Color** prefers the color art and **Standard** prefers the standard art.  If the game has only the other, that is used.  It has no tag, because it does not wait for anything.

## Behaviors

The settings are in four groups.

### Navigation

- **Page By** is what a page jump moves by, **Sort Order** or **Fixed Count**.  With **Sort Order**, a page jump goes to the next letter or year, whichever the list is sorted by, and falls back to a count for an order that has no groups.  With **Fixed Count**, it jumps **Paging Size** games.  Paging wraps around from the end to the start, and a collection can set its own paging.
- **Paging Size** is how many games a **Fixed Count** jump moves.  The default is 10.  It never moves more than half the list.

### Startup

- **Open On** is the collection shown first, or **Last Collection** for the one shown last.  Its choices are **Last Collection**, **All Games** and each collection by name.  It takes effect after VPinFE restarts.  Until a collection has been shown, **Last Collection** opens on the whole library.  If the collection is renamed, **Open On** follows the new name.  If it is deleted, **Open On** goes back to **All Games**.  A name that matches no collection writes a warning to the log and opens on **All Games**.
- **Restore Last Table** reopens on the table you last launched.  It is on by default.  The table is remembered for each device, so a cabinet and a laptop remember their own.  If the setting is off, nothing has been saved, or the table is not in the collection it opens on, the frontend opens on the first game.  It takes effect when the windows reopen.
- **Enable Splash Screen** shows a splash screen while the frontend starts.  It is off by default and takes effect when the windows reopen.

### Exit

- **Confirm Before Exit** asks before it quits VPinFE or powers off this device.  "Closing the frontend never asks."  It is off by default.
- **Hide Quit from the Main Menu** removes **Quit** from the main menu.  It is off by default.

### Audio

- **Mute Frontend Audio** silences the frontend's own sound.  It is off by default and takes effect when the windows reopen.  Only the main window plays sound, and the others are always muted, so this switch silences the one that remains.  A theme can mute and unmute while it runs.  It does not touch the sound of a table, which is Visual Pinball's.

## Themes

The note reads "Which theme the frontend runs, and where it looks for more".  [Themes](Themes) covers installing a theme, choosing it and updating it.  This page is for the choice that stays and for where VPinFE looks.

- **Active Theme** is the theme the frontend runs.  Beside it are its author and version, and the link **Change on the Themes Page**, which opens [Themes](Themes).  The choice is made there, where you see what a theme looks like, and not here.  It takes effect after VPinFE restarts.
- **Sources** lists where VPinFE looks for themes.  A source is the address of a _theme list_, which offers many themes, or of a single theme's repository.  Single themes come first in the list and the lists after them, and where two sources offer the same theme, the one nearer the top is used.  Each row shows its name, then a detail line such as "12 themes" with the repository, or the version, or "Pinned to {ref}" for a source fixed to one release.  A row has a state chip only when something is wrong.
- **Check Sources** is how often VPinFE reads the sources again for new themes and updates: **Never**, **Daily**, **Weekly** or **Monthly**.  "How often to check for new themes and updates".  The default is **Daily**.  A scheduled check refreshes what each source offers and installs nothing.  A check that is overdue when VPinFE starts runs then.
- "Last Checked" says when the sources were last read, such as "19 hours ago", and **Check Now** reads them again at once, instead of waiting for the next automatic check.

At startup, VPinFE installs, and updates when a newer version exists, the themes the VPinFE Theme List marks as installed by default.  A theme from any other source is installed only when you choose it on [Themes](Themes).

### A source's row

- Drag a row to reorder it among the sources of its own kind, or open its menu and choose **Move Up** or **Move Down**.
- **Rename** changes the name shown, and saves with "Could not save the name" if it cannot.
- **Remove** takes the source out.  The notification says what stays: for a list, "Removed {name}. Its installed themes stay, and update only from another source"; for a single theme, "Removed {name}. It stays installed, and gets no updates".  The removal can be undone.

A row's chip says what is wrong with it:

| Chip | What it means |
|---|---|
| **Not checked** | It has not been read, and "Checked on the next read". |
| **Not answering** | The address did not respond. |
| **Not found** | "Nothing at this address. Check it, or remove it". |
| **Not a theme** | The address answers but is no theme or list: "No manifest.json here", "No themes in this file", or a manifest.json with missing fields or a type that is not desktop, cab or both. |
| **Some unreadable** | A list was read but some of its entries could not be: "Could not read {names}: {reason}". |
| **Needs a newer VPinFE** | Every release needs a newer VPinFE than this one, shown as "Needs VPinFE {needs}" when the version is known. |
| **Not used** | "{name} is also added above, and that one is used". |

Under the rows, a line may say "{count} of these themes are offered by a source above, so those stay as they are".  With no sources the list says "No sources".

### Add Source

**Add Source** opens **Add Theme Source**, with an **Address** field and a **Name** field.  The dialog warns "A theme runs inside VPinFE, so add sources you trust".  Paste an address and the dialog reads it as you pause, saying "Checking..." and then what it found: "A list of {count} themes", "One theme", "Installed when VPinFE starts: {names}", "Nothing is installed until you choose it on the Themes page", or "{names} is also offered by a list. This one will be used instead".  An address it cannot use is refused where it stands: "Paste the address of a theme or of a theme list", "Already added", or one of the chips above.

If you removed the stock list, **Add the VPinFE Theme List** puts it back.

### The foot of the page

**Check Now** says "Checking sources..." while it reads.  If it cannot read the sources, the page says "Could not read the theme sources", and if the check fails it says "Could not check".

## Jobs people do here

To open on the whole library every time, set **Open On** to **All Games**, then restart.

To start where you left off, set **Open On** to **Last Collection**, and leave **Restore Last Table** on.

To take **Quit** off the main menu, turn on **Hide Quit from the Main Menu**.

To stop being asked before you quit, turn off **Confirm Before Exit**.

To make a slow device play less, set the media priorities to **Image**.

To use a theme from somewhere else, add its address with **Add Source**, then install it on [Themes](Themes).

To look for a new release of a theme now, press **Check Now**.

## When something looks wrong

- A change has not happened.  Look for **Reopen needed** or **Restart needed** beside it.
- The frontend opens on **All Games** and not the collection chosen.  The collection was deleted.  Choose another under **Open On**.
- A screen shows a picture and not a video.  Its media priority is **Image**, or the game has no video, or the kind of media is off under **Media** in [Settings-Library](Settings-Library).
- A source shows a chip.  Hover it for the reason.  **Not found** and **Not answering** are usually the address or the network, and **Not a theme** means the address is not a theme or a list.
- "Last Checked" does not move.  **Check Sources** is **Never**, or the check fails and the page says "Could not check".
- A theme you added is not installed.  Only themes the VPinFE Theme List marks for it are installed on their own.  Choose the rest on [Themes](Themes).
