# The Frontend

The frontend is what you see on the VPinFE device while you choose a game: a wheel of your games on the playfield screen, with the backglass and the other screens following it.  Everything on it can be done from a keyboard, a controller or a button board, and [Controls](Controls) says which key is which.

![the playfield window on the wheel, with the backglass beside it](images/frontend-wheel.png)

The frontend needs the **Frontend** feature, which is switched on under **Features** on **Settings > VPinFE > This Device**.  A theme makes the wheel, so how it looks and moves depends on the theme you chose under **Themes**.  The menus below are VPinFE's own and most themes use them.

## Picking a game

- **Previous** and **Next** move one game along the wheel.  Keep one down and the wheel keeps going, and while it travels it shows the letter, year or rating it is passing, whichever the wheel is sorted by, and its place in the list, such as "12 of 340".  A theme can restyle that marker or turn it off.
- **Page Previous** and **Page Next** jump.  **Behaviors** under **Frontend** in Settings decides how far, with **Page By** and **Games per Page**.
- **Select** starts the game on the wheel.
- **Back** closes a menu.  On the wheel, a tap of **Back** opens your collections: **All Games** first, then the others in the order you set.  **Select** goes into one, and **Back** returns to where you were.  The topper, backglass and score view show the theme's backgrounds for the collections while they are up, or dim the selected game, depending on **Other Screens While Choosing Collections** under [Settings > Frontend > Presentation](Settings-Frontend#presentation).  **Quit** closes VPinFE, and so does holding **Back**.

**Page By** has two answers.  **Letter, Year or Rating** jumps to the next letter, year or rating, following however the wheel is sorted.  **Number of Games** moves by **Games per Page** games.  Some orders have no letters, years or ratings to jump between: Date Added, Last Played, Play Count, Play Time and a collection's own order.  On those the wheel moves by **Games per Page** whichever you chose.  A collection can set its own **Page By** on [Collections](Collections).

**Open On** and **Select the Last Table Played** in the same page decide where the wheel starts.  **Open On** names the collection the wheel opens on, **All Games** when it is blank, **Collections** to start on the list of collections, or **Last Collection** for the one you were on when you last used it, and it takes effect when VPinFE restarts.  **Select the Last Table Played** is on at first and puts the wheel on the table you last played.  Where that table is not in the collection the wheel opens on, it starts at the first game.

## Starting a game

**Select** launches the table the wheel is sitting on.  In a collection that names a particular table it is that one, and otherwise the game's default table.  [Tables](Tables) explains which that is.  From then on:

- The frontend's windows stay up behind the table while it runs, and buttons do nothing in the frontend until it exits, so a flipper press does not move the wheel behind the game.
- When it exits the wheel is ready for your buttons at once, and shows the play, how long it lasted and any new high score straight away.
- A game started from [The Remote](The-Remote) does the same.
- A table that cannot start leaves the wheel where it is, and the reason is in [Logs](Logs).

## Behaviors

**Settings > Frontend > Behaviors** holds the choices, and [Settings Reference](Settings-Reference) lists each with its default.  Each one says when it takes effect, and a change shows on the screens once the frontend windows reopen, as the last section says.  Startup and Exit:

| Group | Setting | At first |
|---|---|---|
| Startup | **Open On** | **All Games** |
| Startup | **Select the Last Table Played** | On |
| Startup | **Splash Screen** | Off |
| Exit | **Ask Before Quitting or Powering Off** | Off |
| Exit | **Hide Quit from the Main Menu** | Off |

**Splash Screen** plays a short video as the windows open.  Only the main window, the playfield on most themes, makes sound.  The others are muted, so a video on the backglass never plays over it.

## The Main Menu

**Menu** opens it over the wheel.  **Back** closes it.  VPinFE draws the main menu, the collection menu, the tutorial and the sign-in card itself, in one look in every theme: framed and large on a cabinet, a plain card on a mobile device.  A theme can restyle them, and **Menu Look** on [Themes](Themes) switches that off.  **Quit** and **Shutdown** ask inside the menu, and the question you get from holding **Back** looks the same.

| Item | What it does |
|---|---|
| **Rating** | Rate the game on the wheel from a half star to five stars, a half star at a time, with **Clear**, **Cancel** and **Save**.  With more than one player up it asks **Whose rating?** first |
| **Player** or **Players** | Choose **Who's Up**.  It appears only when there is more than one player.  [Players and High Scores](Players-and-High-Scores) covers them |
| **Record Media** | Records media for the game on the wheel.  It appears only where this device can record for the game, and its label says whether anything is missing |
| Frontend Audio | Shows whether the frontend's sound is On or Off, and a press switches it |
| **Build Metadata** | Matches games again and downloads media for them, with a progress log.  **Match Every Game Again** re-reads every folder name, and **Download Media** downloads what is missing.  Matches you picked, and media you added, stay as they are.  A game whose details file cannot be saved is skipped and the rest carry on.  The run ends with the games it skipped and why, which is usually a file another program has open or a folder that is read-only. |
| **Shutdown** | Powers off this device.  [Shutdown and Reboot](Shutdown-and-Reboot) covers it |
| **Quit** | Closes VPinFE |

**Ask Before Quitting or Powering Off** asks first before **Quit** or **Shutdown**, and **Hide Quit from the Main Menu** takes **Quit** off the list.  Both are on **Behaviors**.  **When the Frontend Quits** is there too: **Keep VPinFE Running** closes only the screens and leaves the Manager up to open them again.

Beside the menu there are three QR codes, set well apart so a scan cannot catch its neighbour.

- **Manager** shows the Manager's address in text beside its code, so you can open it from a mobile device or type it into a browser.
- **Remote** opens [The Remote](The-Remote) on a mobile device.
- **Join** opens the Remote on its Join screen, for a visitor to play as a guest.

The codes carry the device's IP address where one is usable, which a mobile device can open without help.  The address list shows the device's name followed by `.local` where the device answers to that.  The Manager's panel is missing while VPinFE answers only to this device.

![the Main Menu with the Manager, Remote and Join codes](images/frontend-main-menu.png)

## The Collection Menu

**Collection Menu** opens the list of ways to narrow the wheel:

- **Collections** switches to one of your collections, or **All Games**.
- **Starting Letter**, **Theme**, **Type**, **Manufacturer**, **Year** and **Rating** each narrow the wheel to games that match.  **Rating** moves in half-star steps, and **Rating Mode** says whether a rating means **Exact** or **Or Higher**.
- **Sort By** puts the wheel in order by Title, Year, Date Added, Last Played, Play Count, Play Time or Rating, and **Order By** makes it Ascending or Descending.

The menu shows how many games the wheel now holds.  **Close** puts it away.

### Save as Collection

Once you have narrowed or sorted the wheel, **Save as Collection** appears.  It keeps what you chose as a **Smart** collection that stays up to date as your library changes.

- On a cabinet, one press saves it at once under a name made from your choices, such as **Starting with T, Williams**, and the menu says "Saved as" and the name.  Rename it later on [Collections](Collections).
- On a desktop, **Save as Collection…** asks for a name, with **Save** and **Cancel**.

If the same choices are already a collection, the menu says "Already saved as" and its name.  A name that is taken is refused and the field stays for another try.  Whether you are on a cabinet or a desktop follows the **Cabinet Mode** setting under **Presentation**.

## The tutorial

**Tutorial** shows the Pinball Primer tutorial for the game on the wheel, when VPinFE knows of one.  VPinFE loads the page from Pinball Primer, so it needs the internet.  Up and Left scroll up, Down and Right scroll down, and **Tutorial** or **Back** closes it.  The tutorial opens as a full page that the buttons and the wheel scroll.  When the page cannot be reached, the menu shows a plain page saying so instead.  A game with no tutorial does nothing when you press it.  [Games](Games) lists a game's other guides.

## When the library is not there yet

A library on a drive or a share that is not connected yet leaves the wheel empty.  The frontend shows "Waiting for your tables" with the folders it is waiting on, and checks again until they appear.  The wheel then fills without a restart.  A folder that never appears is one to check on [Setup](Setup).

## When something looks wrong

- Select does nothing.  The table may be blocked, with a missing file or a ROM that is not installed.  [Tables](Tables) says which.
- The wheel opens on the first game, not the last one played.  **Select the Last Table Played** may be off, or that table is not in the collection the wheel opens on.
- **Quit** is not on the Main Menu.  **Hide Quit from the Main Menu** is on.
- There is no sound from the backglass.  Only the main window makes sound.

## Windows come and go

Changes to the playfield screen, the theme or the browser flags show once the frontend windows reopen, and the Manager, VPinFE's library and settings pages, says so beside each one.  The backglass, score view and topper screens wait for VPinFE to restart, as [Screens](Screens) says.  **Restart the Frontend** on [Devices](Devices) does that without stopping VPinFE.  Closing a frontend window yourself ends VPinFE, and it never asks first.
