# Frontend Settings

Come here when the frontend opens on the wrong collection, when a screen should show a picture where it shows a video, when the quit option should not be there, or when you want a new source for themes.  The **Frontend** group in [Settings](Settings) sets what each screen shows, how the frontend moves, and which theme runs.  [The-Frontend](The-Frontend) shows what each setting changes on screen.

![Settings > Frontend > Behaviors with its four groups of settings](images/settings-frontend-behaviors.png)

Every setting on these pages saves as you change it.  Several take effect only when the frontend windows reopen or VPinFE restarts, and once you have changed one it carries a **Reopen needed** or **Restart needed** tag, as [Settings](Settings) describes.  A page that this device will not let you change says "Read-only on this device" at the top.

## Presentation

These settings choose what the frontend shows on each screen.  A theme can ignore a setting it has no use for, so a choice here is a request that a theme honors when it can.  All but **Real DMD Media Priority** take effect when the windows reopen.

- **Cabinet Mode** presents VPinFE for playing standing at a cabinet: larger text and targets, and no controls that need a mouse.  Turn it off on a desktop or laptop and on for a cabinet played with flipper buttons.  It does not rotate anything.  The picture is turned by **Playfield Media Rotation**, and the screen's own orientation is set on **Displays**, where Cabinet Mode also shows the playfield turn arrows ([Screens](Screens)).  [Setup](Setup) asks how you play and sets this switch for you, preselecting Cabinet when the device has two or more screens.  Changing the switch here alone leaves what Setup wrote for Visual Pinball alone.
- **Playfield Media Rotation** turns playfield media so it fills the screen: **Auto**, **0°**, **90°**, **180°** or **270°**.  **Auto** turns the picture by 0 or 90 degrees to suit the way the playfield screen is oriented.  The other four are fixed turns, for media recorded the other way up.
- **Playfield Media Priority**, **Backglass Media Priority** and **Score View Media Priority** each choose **Video** or **Image** for that screen.  The default is **Video**.  Choose **Image** on a device that struggles to play video, and it will show the picture instead.
- **Real DMD Media Priority** chooses **Color** or **Standard** art for the Real DMD.  The default is **Color**.  If the game has only the other kind, that is used.  It has no tag, because it does not wait for anything.

## Behaviors

The settings are in four groups.

### Navigation

- **Page By** is what a page jump moves by, **Sort Order** or **Fixed Count**.  With **Sort Order**, a page jump goes to the next letter or year, whichever the list is sorted by, and falls back to a count for an order with no groups.  With **Fixed Count**, it jumps **Paging Size** games.  Paging wraps around from the end to the start, and a collection can set its own paging.
- **Paging Size** is how many games a **Fixed Count** jump moves.  The default is 10.  It never moves more than half the list.

### Startup

- **Open On** is the collection shown first.  Its choices are **Last Collection**, **All Games** and each collection by name.  It takes effect after VPinFE restarts.  Until a collection has been shown, **Last Collection** opens on the whole library.  If the collection is renamed, **Open On** follows the new name.  If it is deleted, **Open On** goes back to **All Games**.
- **Restore Last Table** reopens on the table you last launched.  It is on by default, and it takes effect when the windows reopen.  Each device remembers its own, so a cabinet and a laptop do not share.  If the setting is off, nothing has been saved, or the table is not in the collection it opens on, the frontend opens on the first game.
- **Enable Splash Screen** shows a splash screen while the frontend starts.  It is off by default and takes effect when the windows reopen.

### Exit

- **Confirm Before Exit** asks before it quits VPinFE or powers off this device.  Closing the frontend never asks.  It is off by default.
- **Hide Quit from the Main Menu** removes **Quit** from the main menu.  It is off by default.

### Audio

- **Mute Frontend Audio** silences the frontend's own sound.  It is off by default and takes effect when the windows reopen.  Only the main window plays sound, and the others are always muted, so this switch silences the one that remains.  A theme can mute and unmute while it runs.  It does not touch the sound of a table, which is Visual Pinball's.

## Themes

[Themes](Themes) covers installing a theme, choosing it and updating it.  This page is for the choice that stays and for where VPinFE looks.

- **Active Theme** is the theme the frontend runs.  Beside it are its author and version, and the link **Change on the Themes Page**, since the choice is made there, where you can see what a theme looks like.  It takes effect after VPinFE restarts, and **Make Active** on the Themes page waits for the same restart.
- **Sources** is where VPinFE looks for themes.  A source is the address of a _theme list_, which offers many themes, or of a single theme's repository.  Single themes come first and the lists after them, and where two sources offer the same theme, the one nearer the top is used.  Each row shows its name and a detail line, such as how many themes a list holds or the version of a single theme.  A row has a state chip only when something is wrong.
- **Check Sources** is how often VPinFE reads the sources again for new themes and updates: **Never**, **Daily**, **Weekly** or **Monthly**.  The default is **Daily**.  A scheduled check refreshes what each source offers and installs nothing.  A check that is overdue when VPinFE starts runs then.
- "Last Checked" says when the sources were last read, and **Check Now** reads them at once instead of waiting.

When VPinFE starts, it installs the themes the VPinFE Theme List marks as installed by default, and updates them when a newer version exists.  A theme from any other source is installed only when you choose it on [Themes](Themes).

### A source's row

- Drag a row to reorder it among the sources of its own kind, or open its menu and choose **Move Up** or **Move Down**.
- **Rename** changes the name shown.
- **Remove** takes the source out, and the notification says what stays.  A removed list leaves its installed themes in place, and they update only from another source.  A removed single theme stays installed and gets no updates.  The removal can be undone.

A row's chip says what is wrong with it.  Hover it for the reason.

| Chip | What it means |
|---|---|
| **Not checked** | It has not been read yet, and will be at the next read. |
| **Not answering** | The address did not respond.  Usually the address or the network. |
| **Not found** | Nothing is at this address.  Check it, or remove it. |
| **Not a theme** | The address answers but is no theme or list, or its manifest is missing fields. |
| **Some unreadable** | A list was read but some of its entries could not be. |
| **Needs a newer VPinFE** | Every release needs a newer VPinFE than this one. |
| **Not used** | The same source is also added above it, and that one is used. |

Under the rows, a line may say that some of these themes are offered by a source above, so those stay as they are.  With no sources, the list says "No sources".

### Add Source

**Add Source** opens **Add Theme Source**, with an **Address** field and a **Name** field.  The dialog warns that a theme runs inside VPinFE, so add sources you trust.  Paste an address and the dialog reads it as you pause, then says what it found: a list and how many themes, or one theme, which themes would be installed when VPinFE starts, or that nothing is installed until you choose it on **Themes**.  An address it cannot use is refused where it stands: it is not the address of a theme or of a list, it is already added, or it gets one of the chips above.

If you removed the stock list, **Add the VPinFE Theme List** puts it back.

## Quick answers

- To open on the whole library every time, set **Open On** to **All Games**, then restart.
- To start where you left off, set **Open On** to **Last Collection**, and leave **Restore Last Table** on.
- To take **Quit** off the main menu, turn on **Hide Quit from the Main Menu**.
- To stop being asked before you quit, turn off **Confirm Before Exit**.
- To make a slow device play less video, set the media priorities to **Image**.
- To use a theme from somewhere else, add its address with **Add Source**, then install it on [Themes](Themes).
- To look for a new release of a theme now, press **Check Now**.

## When something looks wrong

- A change has not happened.  Look for **Reopen needed** or **Restart needed** beside it.
- The frontend opens on **All Games** and not the collection chosen.  The collection was deleted, or its name no longer matches.  Choose another under **Open On**.
- A screen shows a picture and not a video.  Its media priority is **Image**, or the game has no video, or that kind of media is switched off under **Media** in [Settings-Library](Settings-Library).
- A source shows a chip.  Hover it for the reason.
- "Last Checked" does not move.  **Check Sources** is **Never**, or the check fails and the page says it could not check.
- A theme you added is not installed.  Only themes the VPinFE Theme List marks for it are installed on their own.  Choose the rest on [Themes](Themes).
