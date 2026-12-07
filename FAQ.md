# FAQ

If something has stopped working, start with [Troubleshooting](Troubleshooting), and if you are asking what a switch or field does, [Settings](Settings) says what every page of settings is for.

| Section | Questions about |
|---|---|
| [About VPinFE](#about-vpinfe) | What it is, cost, systems, a cabinet, the internet |
| [Games and tables](#games-and-tables) | Your folders, adding and hiding tables, collections and tags |
| [Media](#media) | Where it comes from, filling gaps, recording |
| [Playing](#playing) | Starting a table, a mobile device, scores, themes |
| [Controls and screens](#controls-and-screens) | Keys, flipper buttons, a backglass or topper |
| [The Manager](#the-manager) | Opening it, Overview, what is running |
| [Settings](#settings) | Saving, ports, files, language |
| [Several devices](#several-devices) | More than one device, power off or restart |
| [Cabinet hardware](#cabinet-hardware) | DOF, real DMDs, screens |
| [Backups and moving](#backups-and-moving) | Backing up, a new device |

![the Manager on a desktop install, showing the left menu of pages the answers below refer to](images/faq-manager-home.png)

## About VPinFE

### What is VPinFE?

It is much more than a frontend.  It is the center of your virtual pinball experience: it manages your tables, their media, your collections, your players and your hardware, and it is still a great place to browse your games and start the one you want.  The frontend is where you pick a game and play.  The Manager, which opens in your browser, is where you match games to the Virtual Pinball Spreadsheet, fill in media, build collections and set VPinFE up.  [Why VPinFE](Why-VPinFE) says more.

### Is it free?

Yes.  VPinFE is open source under the MIT license, and the releases are free to download and use.

### Does it replace Visual Pinball?

No.  VPinFE starts Visual Pinball to play a table, so you need Visual Pinball 10.8.0, a recent 10.8.1 prerelease or 10.9 installed, and VPinFE does not install it for you.  [Setup](Setup) asks which Visual Pinball to run.

### Which operating systems does it run on?

Linux (Intel and ARM), Windows, and macOS on Apple silicon.  Each release comes as a zip for every platform, with no installer to run.  [Installation](Installation) has the downloads.

### Do I need a cabinet?

No.  A desktop with one screen, a keyboard and a folder of tables is enough to use everything that matters.  The same install grows into a cabinet as you add a backglass, a score screen, a topper, flipper buttons, DOF and a real DMD.

### What is the difference between Desktop and Cabinet in Setup?

**Desktop** is for a desk, on one screen or several.  **Cabinet** is for a pinball cabinet played with flipper buttons.  Setup picks Desktop for you when it finds one screen, and asks when it finds two or more.  You can run [Setup](Setup) again whenever you like, or press **Presets** on [Screens](Screens#presets).

### Does it need the internet?

Playing a table does not.  Matching games to the Virtual Pinball Spreadsheet, downloading media from VPinMediaDB, checking for a newer release and the frontend's Tutorial screen do.  If a source cannot be reached, the job says so and carries on with the rest.

### Can I run it with no frontend windows?

Yes.  Start it with `--headless` and it runs the Manager and its services only, which suits a device that manages the library or one you reach from elsewhere.  [Command Line Options](Command-Line-Options) lists the options.

### Does the Manager ask me to sign in?

Not on the VPinFE device.  Another device signs in once, with a code that shows on the VPinFE device's screen, and there is no password to set.  To make VPinFE answer only the device it runs on, set **Reachable From** to This Device Only under **Settings > VPinFE > Network**.  [Signing In](Signing-In) explains the code, and [Security](Security) has the whole picture.

### Can I reach VPinFE when I am not at home?

Yes, through a VPN such as Tailscale, which keeps VPinFE closed to the internet.  [From Another Network](From-Another-Network) walks through it.

### Can it play something other than Visual Pinball tables?

A launcher is the program that plays a table, and Visual Pinball X has one of its own.  A generic launcher runs any other program, and you can make several and give each table the one it needs.  [Launchers](Launchers) covers them.

## Games and tables

### What is the difference between a game and a table?

A game is one real machine, such as Medieval Madness, and it lives in one folder.  A table is a `.vpx` file that Visual Pinball plays, and one game can hold several, such as a desktop version and a VR version.

### Can I use my existing tables folder?

Yes.  Add the folder under **Settings > Library > Folders** and VPinFE reads it in place, on this disk or on a share.  A game folder holding only a `.vpx` is enough to work.

### Do my folders have to be named a particular way?

A folder named like "Name (Maker Year)" is what other tools expect and what the Virtual Pinball Spreadsheet match works from, but a folder with a single table in it works under any name.  The dialog for a new game offers to name the folder from the match.

### I use PinballX, PinballY or PinUP Popper.  Can I import my library?

Yes.  The importer reads that program's folder and makes a game folder for each table, with its media, ROMs and play history.  It copies by default, so your original library is left as it is.  [Importing a Library](Importing-a-Library) walks through it.

### How do I add a table?

Drop the `.vpx`, or the zip it came in, on the Manager.  Dropped on the empty space of a grid it makes a new game, and dropped on a game's row it joins that game.  VPinFE shows you a plan and writes nothing until you press **Import**.  [Adding Tables](Adding-Tables) covers each way in.

### Can I put a table in the folder myself?

Yes.  Copy the game folder into your library folder and VPinFE finds it on its next read.  **Reload from Disk** reads it at once.

### Does VPinFE change my files?

The file it keeps in each game's folder for itself is the game's metadata, which is plain text you can open in any editor.  It writes other files there for work you start or have switched on, such as downloading media, recording a video, importing a table or saving a file in the editor.  Before it makes a change it cannot easily undo, such as an edit, an import over a file or a theme update, it keeps a copy.  It never replaces media you added, and hiding a table leaves the file on disk.  [Backups](Backups) lists the copies.

### Where does VPinFE keep what it knows about a game?

In the game's own folder, in its info file.  A file VPinFE cannot read shows under **Needs You** on [Overview](Overview), from the **Unreadable Folders** check under **Settings > Library > Checks**.  There is no database to export from, so a game moved to another device takes what VPinFE knew about it along.

### What is Unmatched?

It means the game is not yet matched to an entry on the Virtual Pinball Spreadsheet.  A match is what fills the maker, year, type, themes and media.  **Auto-Match** tries again from the folder names, and **Match to VPS…** lets you pick the entry yourself.  A match you picked stays when matching runs again.  [Games](Games) is where you match manually.

### Can I change many tables at once?

Yes.  Select the rows you want, change the launcher, a tag, a rating or whether they are hidden, and the change is written to all of them.  One press of **Undo** restores them all.  [Changing Many Tables](Changing-Many-Tables) has the steps.

### How do I hide a table without deleting it?

Hide it on [Tables](Tables).  The file stays on disk, and the frontend leaves the table out.

### What are collections and tags?

A collection is a list the frontend offers to browse, such as Williams or 1990s.  A smart collection fills by rules and a hand-picked one holds the games you add.  A tag is your own word on a game, and a smart collection can match on tags.  [Collections](Collections) and [Tags](Tags) cover them.

## Media

### Where does media come from?

From VPinMediaDB for games matched to the Virtual Pinball Spreadsheet, from files you drop in, from a table's backglass file, and from recordings VPinFE makes of a table running.  The routes mix freely.  [Filling Media](Filling-Media) covers each route.

### Will a download replace my own pictures and videos?

No.  A download leaves a file of yours alone.

### How do I fill in the missing media?

Select games on [Games](Games) and choose **Download Missing Media…**.  It downloads what each game lacks and only works for games that are matched, or that have a backglass file.  A first fill of a big library takes a while, so start it and leave it.  To keep new games filled without asking, turn on **Download Media for New Games** under **Settings > Library > Automatic**.  [Filling Media](Filling-Media) has the rest.

### Can I record my own videos?

Yes.  **Record** captures a table as it runs, using the length, frame rate, size and format on **Settings > Hardware > Recording**.  It needs a device that can record, and FFmpeg.

### Do I need a .directb2s backglass file?

No.  A game with just its table works, and a game with a `.directb2s` or a `.b2spro` file beside it gets a backglass picture made from that file where it has none.  With both, the `.directb2s` is used unless you pick the other.

### Can I choose which kinds of media I collect?

Yes.  Switch off the kinds you do not want under **Kinds** on **Settings > Library > Media**.  A kind that is off is no longer shown or counted, and its files stay where they are.

### What do "This table", "All tables", "Stand-in" and "Missing" mean?

They say whose file fills a slot.  **This table** is a file named for one table, **All tables** is a file the whole game shares, **Stand-in** means something else is filling the slot, and **Missing** means nothing is.  [Media](Media) shows them on the page.

### Which browser does the frontend need?

On a Mac the frontend is drawn by WebKit, which comes with macOS, so Chrome is not needed there.  Elsewhere, the slim build uses the Google Chrome already on your device, and the full build carries a Chromium of its own.  Most shared videos are H.264, and both Chrome and the full build's Chromium play them.  The slim build is the smaller download, so most installs run it.  **Settings > Frontend > Browser** shows what the browser can play, and its **Browser Program** field shows which browser it is.  [Installation](Installation) compares the two builds.

## Playing

### How do I start a table?

Pick the game in the frontend's list, the wheel, and select it.  A keyboard, a controller or a button board does everything on the frontend, and [Controls](Controls) says which key is which.

### Can I play from my mobile device?

Two different things share that question.  The Remote is a page in your mobile device's browser that picks and starts a game on VPinFE and works the wheel.  Playing the table on the device itself is VPX Mobile.  [The Remote](The-Remote) and [Playing on a Mobile Device](Playing-on-a-Mobile-Device) cover the two.

### How do I open the Remote?

Scan the **Remote** QR code on the frontend's Main Menu, or type the Manager's address followed by `/remote` in a browser on the same network.  It needs no app.

### Can several people have their own scores?

Yes.  Each person is a player, and a score goes to the player whose initials it carries, whoever was up.  The next game's plays, time and rating count for whoever is up.  [Players and High Scores](Players-and-High-Scores) explains how a score finds its player.

### How are high scores read?

When a table with a ROM ends, VPinFE reads the machine's high score table from its NVRAM file, using a community map of where each machine keeps its scores.  It reads before the game and after, so it knows which entries are new.

### What if a visitor wants to play?

Add them as a guest.  A guest is forgotten when VPinFE closes, along with what they played, and joining makes them the only one up.  **Add Guest** on [Players](Players) offers **Use a Card** and **Just Initials**.

### Are my plays shared with anyone?

Not unless a player turns it on.  Sharing with VPinPlay is off until that player's **Share** switch is turned on, and a game marked **Private** is never sent to a community service.

### Can I change how the frontend looks?

Yes.  A theme decides how the frontend looks and what it shows, and [Themes](Themes) installs one, makes it the one playing and keeps it up to date.

## Controls and screens

### How do I change the keys?

Open **Settings > Hardware > Input**, click a row and press the key or gamepad button that should do it.  A row can have as many keys as you like.  Changes take effect when the frontend windows reopen.  [Controls](Controls) has the full list.

### Do flipper buttons work?

Yes.  A button board appears to the device as a keyboard or a controller, so a cabinet's flipper and start buttons are mapped like any other key.  The keys a table uses while it plays belong to Visual Pinball and live on its launcher.

### How do I set up a backglass, a score screen or a topper?

Open **Settings > Hardware > Displays**.  It shows the parts a screen can serve, such as the playfield and the backglass, beside the screens the device has, and you drag each screen onto the part that uses it.  A part with no screen gets no window.  On a desktop with one screen there is nothing to set.  [Screens](Screens) covers the page.

## The Manager

### How do I open the Manager?

The terminal prints its address when VPinFE starts.  It answers on port 8001, so `http://localhost:8001` works on the VPinFE device, and any other device on your network can use its address instead and sign in once with a code that shows on the VPinFE device.  [Signing In](Signing-In) covers it.

### Do I need to turn on every part of the Manager?

No.  Four switches under **Features** on **Settings > VPinFE > This Device** decide what a device is for: **Library**, **Frontend**, **Device Management** and **Overview**.  A new install has all four on.  Each adds its pages to the left menu and takes them away when it is off.

### What is Overview?

The front page: the game last played or playing now, the games before it, what needs you, the library's size and media, and the latest jobs.  Each row under **Needs You** has a count, and a click on it opens the games it counted.  It is on in a new install and is the page the Manager opens on when it has no page of yours to go back to.  An install that chose its own features keeps them, so switch **Overview** on under **Features** if it is missing.

### Where do I see what is running in the background?

On [Jobs](Jobs), which lists what has run on this device and how each went, and opens the report of any job that kept one.  An import, a media fill and a library scan all appear there.

## Settings

### Where is the Save button?

There is none.  A change saves as you make it: a text field when you leave it or press Enter, a choice when you pick it, and a switch when you flip it.

### What do Restart needed and Frontend restart needed mean?

The setting is saved but has not taken effect yet.  **Restart needed** waits for VPinFE to restart, and **Frontend restart needed** waits for the Frontend to restart.  The tag goes when the change has taken effect, or when you change the setting back.

### Which ports does VPinFE use?

The Manager, the Remote, the API, and the themes and table media the frontend's windows load answer on 8001 on every interface.  The windows talk to VPinFE over 8002, which answers the VPinFE device only.  [Network](Settings-Network) has each setting.

### Can I keep all of VPinFE's settings in one folder of my choice?

Yes.  Start VPinFE with `--configdir` and a folder, or set the `VPINFE_CONFIG_DIR` environment variable.  If you set both, the environment variable wins.  It is also a safe way to try VPinFE without touching your real settings.  [Command Line Options](Command-Line-Options) has the details.

### Where does VPinFE keep its files?

In four folders, each where your operating system keeps that kind of file.  **About** in the Manager shows the exact paths on your device, and your games are not in any of them.  [File Locations](File-Locations) lists each folder.

### How do I change the language?

Pick **Language** on **Settings > VPinFE > This Device**.  The choices are **Auto**, which follows the operating system, and **English**.  Your library's own words, such as table names, are never translated.

## Several devices

### Can I run VPinFE on more than one device?

Yes.  Each device runs its own copy of VPinFE and the copies find each other on the network.  A common arrangement is one device that plays and another that manages.  [Several Devices](Several-Devices) explains how they fit together.

### Can a device use a library held on another device?

Yes.  Choose the other install under **Library** on **Settings > VPinFE > Network** and the device reads its game list from it.  The game files are not copied, so each game the device plays must also be on its own disk, in a folder listed under **Folders**.  The device signs in to the install holding the library once, with the code that shows on that install's screen.

### How do I see my other devices?

Switch on **Device Management** and open [Devices](Devices).  It lists every install on the network and the mobile devices running VPX Mobile, with their state and version, and lets you update or restart one without walking over.

### Can I power off or restart the VPinFE device from another device?

Yes.  The Manager's power menu can close VPinFE, restart it, or ask the operating system to power off or reboot.  [Shutdown and Reboot](Shutdown-and-Reboot) lists each way.

## Cabinet hardware

### What is DOF, and do I need it?

DOF is the Direct Output Framework, which drives solenoids, shakers and lights from a table.  It is off until you switch it on, and nothing needs doing unless you have that hardware.  Visual Pinball's plugin does the work during play, and VPinFE uses DOF to light the cabinet while you scroll the wheel.  [DOF and Real DMD](DOF-and-Real-DMD) covers the setup.

### Which real DMDs does it support?

PIN2DMD, Pixelcade and ZeDMD.  Turn on **DMD panel** in Setup or under the Real DMD section of **Settings > Hardware > Displays** and choose which panel you have.

### Do I need four screens?

No.  VPinFE shows the frontend on up to four, the playfield, backglass, score view and topper, and leaves any you do not have unused.

## Backups and moving

Moving up from an earlier release is covered on [Upgrading](Upgrading).

### How do I back up my setup?

On [Backups](Backups), choose **Back Up Now…** and pick **What** to keep: **All games**, **VPinFE's records**, a launcher's settings file, or **Everything**.  A backup never holds your tables or media, so it stays small, and you copy those folders as you would any large folder.  [Backing Up and Moving](Backing-Up-and-Moving) has the whole routine.

### How do I move to a new device?

Install VPinFE there, copy your library folders across, bring over an **Everything** backup, add the folders under **Settings > Library > Folders**, and choose **Restore…**.  The new device is a new install with an identity of its own.

### Where do the backups go?

Into the config folder at first.  Set **Backups Folder** on **Settings > VPinFE > Backups** to put them on another disk or a share, and VPinFE asks whether to move the ones already made.
