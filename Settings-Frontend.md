# Frontend Settings

The frontend is the part of VPinFE you play on.  The **Frontend** group in [Settings](Settings) shapes it:

- What each screen shows
- How the wheel, the list of games you scroll through, behaves
- Which theme the frontend uses, which sets its whole appearance

Open on a different collection, show a picture where a video plays, take the quit option away or add a source for themes, all from here.  [The Frontend](The-Frontend) shows what each setting changes on screen.

![Settings > Frontend > Behaviors with its groups of settings](images/settings-frontend-behaviors.png)

Every setting on these pages saves as you change it.  Several take effect only when the frontend windows reopen or VPinFE restarts, and once you have changed one it carries a **Frontend restart needed** or **Restart needed** tag, as [Settings](Settings) describes.

## Presentation

These settings choose what the frontend shows on each screen.  A theme may not offer everything here, so a setting that does nothing in your theme is not broken.  All but **Real DMD Media Priority** take effect when the windows reopen.

- **Cabinet Mode** presents VPinFE for playing standing at a cabinet: larger text and targets, and no controls that need a mouse.
  - Turn it off on a desktop or laptop and on for a cabinet played with flipper buttons.
  - It does not rotate anything: the picture is turned by **Playfield Media Rotation**, and the screen's own orientation is set on **Displays** ([Screens](Screens)).
  - [Setup](Setup) asks how you play and sets this switch for you.
- **Playfield Media Rotation** turns playfield media so it fills the screen: **Auto**, **0°**, **90°**, **180°** or **270°**.  **Auto** turns the picture by 0 or 90 degrees to suit the way the playfield screen is oriented.  The other four are fixed turns, for media recorded the other way up.
- **Playfield Media Priority**, **Backglass Media Priority** and **Score View Media Priority** each choose **Video** or **Image** for that screen.  The default is **Video**.  Choose **Image** on a device that struggles to play video, and it will show the image instead.
- **Score View Shows** chooses what the score view window plays on this device: **Score View**, the default, **Full DMD**, **Real DMD** or **Nothing**.
  - **Full DMD** plays the Full DMD file and falls back to the Score View file.
  - **Real DMD** plays only Real DMD files, by **Real DMD Media Priority**, and never falls back to an image.
  - **Nothing** plays no score view media and leaves the files as they are.
  - It changes what plays and no file.  [Media](Media#the-kinds) describes the kinds.
- **Real DMD Media Priority** chooses **Color** or **Standard** media for the Real DMD.  The default is **Color**.  If the game has only the other kind, that is used.
- **Other Screens While Choosing Collections** chooses what the topper, backglass and score view show while the collections are up: **The Theme's Backgrounds**, the default, **The Selected Game, Dimmed**, **The Selected Game** or **Black Screen**.  The playfield is the theme's own page and follows neither this nor the next setting.  A theme that draws its own screens, or one made before VPinFE 3.0, is left alone.
- **When the Theme Has No Background** is what a screen shows when the first setting says **The Theme's Backgrounds** and the theme has none for it: **The Selected Game, Dimmed**, the default, **The Selected Game** or **Black Screen**.

## Behaviors

The settings are in six groups.

### Navigation

- **Page By** is what a page jump moves by.  Paging wraps around from the end to the start, and a collection can set its own paging.
  - **Letter, Year or Rating**: a page jump goes to the next letter, year or rating, whichever the list is sorted by.
  - **Number of Games**: a page jump moves **Games per Page** games whatever the sort.
- **Games per Page** is how many games a **Number of Games** jump moves.  The default is 10.  Under **Every Table** it counts tables.
- **Tables in the Frontend** is whether the frontend shows a game with several tables once, or lists each table.  The default is **One per Game**, each game once with its default table.  **Every Table** lists each table on its own, with its own media.  A theme that does not ask for VPinFE 3.0 or newer shows each game once either way, and the setting applies the next time the frontend's windows open.  [Several Tables of One Game](Several-Tables-of-One-Game) covers it.

### Startup

- **Open On** is the collection shown first.  Its choices are **Last Collection**, **Collections**, **All Games** and each collection by name.  **Collections** starts the frontend on the list of collections.  It takes effect after VPinFE restarts.
- **Select the Last Table Played** reopens on the table you last launched.  It is on by default, and it takes effect when the windows reopen.  Each device remembers its own.
- **Splash Screen** plays the VPinFE intro while the theme loads.  It is off by default and takes effect when the windows reopen.

### Exit

- **When the Frontend Quits** is **Quit VPinFE** or **Keep VPinFE Running**.  **Quit VPinFE** is the default, and it ends VPinFE, so the Manager goes with it and VPinFE has to be started again.  **Keep VPinFE Running** closes only the frontend's screens.  The Manager keeps working and can open the frontend again.  It takes effect at once.  On a device that starts without the frontend, with **Run in the Background** or **Open the Manager** under [This Device](Settings-This-Device#startup), VPinFE keeps running whatever this says, and the page says so.  VPinOS always quits.
- **Ask Before Quitting or Powering Off** asks before it quits VPinFE or powers off this device.  Closing the frontend never asks.  It is off by default.
- **Hide Quit from the Main Menu** removes **Quit** from the main menu.  It is off by default.

### Audio

- **Mute Frontend Audio** silences the frontend's own sound.  It is off by default and takes effect at once, on a frontend that is running.  It does not touch the sound of a table, which is Visual Pinball's.

### Attract Mode

With nobody playing, the wheel moves on its own, and the first button press only stops it.

- **Start After** is how long the buttons must be idle before attract mode begins: **Never**, **30 Seconds**, **1 Minute**, **2 Minutes**, **5 Minutes**, **10 Minutes**, or a number of seconds you type.  The default is 1 Minute.  **Never** turns attract mode off, and the four settings below do nothing while it is chosen.
- **Show Each Game For** is how many seconds the wheel stays on one game before it moves.  The default is 8.
- **Order** is **Random** or **In Order**.  **Random** shows every game once before any repeats, and it is the default.
- **When a Button Is Pressed** is where the wheel goes when attract mode stops: **Return to the Selected Game**, the one selected before it began, or **Stay on the Game Showing**.  The default is **Return to the Selected Game**.
- **Play Game Sound** plays each game's sound as attract mode moves through them.  It is off by default, and it does nothing while **Mute Frontend Audio** is on.

### Launch

These settings shape the moment between choosing a table and seeing it.

- **Loading Screen** chooses what the frontend shows while a table starts.  The choices are **The Table's Loading Video**, **The Table's Loading Image**, **The Table's Playfield Image**, **The Theme's Loading Video**, **The Theme's Loading Image**, **A Video You Choose**, **An Image You Choose**, **Spinner** and **Off**.  The default is **The Table's Loading Video**.
  - The three table choices read each table's own media, and the two theme choices read the theme in use.  The two "You Choose" choices show the same file on every table.  A video or image you choose is kept in VPinFE's settings folder, and the page lists what you have added.  On a portrait playfield the table's playfield picture turns to fill the screen, the way a theme turns it.  A table's own loading video and picture, and files you added, are shown as they were made.
  - **When the Table Has No Loading Video** is what a table without one shows instead.  The default is **The Table's Loading Image**.  A table with neither shows its playfield picture, and then the spinner.  The page says which on the line under the setting.
  - A theme can draw its own loading screen.  The page then says so, and these settings do not apply to it.
- **When the Loading Video Ends** is **Stop on the Last Frame** or **Repeat**.  The default is **Stop on the Last Frame**.
- **Launch Audio** chooses what you hear while a table starts: **The Table's Launch Audio**, **The Theme's Launch Audio**, **A Sound You Choose**, **Off** or **Silence**.  The default is **The Table's Launch Audio**.  It reads **Off while Mute Frontend Audio is on** when that switch is on.
  - **When the Table Has No Launch Audio** is what a table without one plays.  The default is **Silence**.

## Themes

The theme that stays active and the places VPinFE looks for new ones are set here.  Installing, choosing and updating a theme happen on [Themes](Themes).

- **Active Theme** is the theme the frontend runs.  Beside it are its author and version, and the link **Change on the Themes Page**, since the choice is made there, where you can see what a theme looks like.  It takes effect after VPinFE restarts, and **Make Active** on the Themes page waits for the same restart.
- **Sources** is where VPinFE looks for themes.  A source is the address of a _theme list_, which offers many themes, or of a single theme's repository.
  - Single themes come first and the lists after them, and where two sources offer the same theme, the one nearer the top is used.
  - Each row shows its name and a detail line, such as how many themes a list holds or the version of a single theme.  A row has a state chip only when something is wrong.
- **Check Sources** is how often VPinFE reads the sources again for new themes and updates: **Never**, **Daily**, **Weekly** or **Monthly**.  The default is **Daily**.  A scheduled check updates the list of what each source offers and installs nothing.
- "Last Checked" says when the sources were last read, and **Check Now** reads them at once instead of waiting.

When VPinFE starts, it installs the themes the official VPinFE Theme List marks as installed by default, and updates them when a newer version exists.  A theme from any other source is installed only when you choose it on [Themes](Themes).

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
| **Not Used** | The same source is also added above it, and that one is used. |

### Add Source

**Add Source** opens **Add Theme Source**, with an **Address** field and a **Name** field.  The dialog warns that a theme runs inside VPinFE, so add sources you trust.  Paste an address and the dialog reads it as you pause, then says what it found: a list and how many themes, or one theme, which themes would be installed when VPinFE starts, or that nothing is installed until you choose it on **Themes**.

## Quick answers

- To open on the whole library every time, set **Open On** to **All Games**, then restart.
- To start where you left off, set **Open On** to **Last Collection**, and leave **Select the Last Table Played** on.
- To take **Quit** off the main menu, turn on **Hide Quit from the Main Menu**.
- To stop being asked before you quit, turn off **Ask Before Quitting or Powering Off**.
- To make a slow device play less video, set the media priorities to **Image**.
- To use a theme from somewhere else, add its address with **Add Source**, then install it on [Themes](Themes).
- To look for a new release of a theme now, press **Check Now**.

## When something looks wrong

- A change has not happened.  Look for **Frontend restart needed** or **Restart needed** beside it.
- The frontend opens on **All Games** and not the collection chosen.  The collection was deleted, or its name no longer matches.  Choose another under **Open On**.
- A screen shows a picture and not a video.  Its media priority is **Image**, or the game has no video, or that kind of media is switched off under **Media** in [Library Settings](Settings-Library).
- A source shows a chip.  Hover it for the reason.
- "Last Checked" does not move.  **Check Sources** is **Never**, or the check fails and the page says it could not check.
- A theme you added is not installed.  Only themes the official VPinFE Theme List marks for it are installed on their own.  Choose the rest on [Themes](Themes).

## Less common cases

- A page that this device will not let you change says "Read-only on this device" at the top.
- [Setup](Setup) asks "How do you play?" and sets **Cabinet Mode** and Visual Pinball's View Mode together, as the [presets](Screens#presets) do.  Changing **Cabinet Mode** here alone leaves Visual Pinball's View Mode alone.
- With **Letter, Year or Rating**, a page jump falls back to a count for an order with no groups.  **Games per Page** never moves more than half the list.
- Until a collection has been shown, **Last Collection** opens on the whole library.  If the collection is renamed, **Open On** follows the new name.  If it is deleted, **Open On** reverts to **All Games**.
- If **Select the Last Table Played** is off, nothing has been saved, or the table is not in the collection it opens on, the frontend opens on the first game.
- Only the main window plays sound, and the others are always muted, so **Mute Frontend Audio** silences the one that remains.  A theme can mute and unmute while it runs.
- A theme that runs its own attract mode, or one made for an older VPinFE, leaves the attract settings alone, and the page says so above them.
- A check that is overdue when VPinFE starts runs then.
- Under the sources, a line may say that some of these themes are offered by a source above, so those stay as they are.  With no sources, the list says "No sources".
- **Add Source** refuses an address where it stands when it is not the address of a theme or of a list, when it is already added, or when it gets one of the chips above.  If you removed the stock list, **Add the VPinFE Theme List** restores it.
