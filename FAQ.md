# FAQ

Quick answers to the questions people ask in their first week with VPinFE, each with a link to the page that covers it in full.  If your question is about something that stopped working, [Troubleshooting](Troubleshooting) is the place to start, and if it is about a particular switch or field, [Settings](Settings) says what every page of settings is for.

<!-- SCREENSHOT faq-console-home.png | the Console on a desktop install, showing the rail of pages the answers below refer to -->

## About VPinFE

### What is VPinFE?

It is a frontend for Visual Pinball X, plus a Console in your browser for looking after the library behind it.  The frontend is where you pick a game and play.  The Console is where you match games to the Virtual Pinball Spreadsheet, fill in artwork, build collections and set the machine up.  See [Why-VPinFE](Why-VPinFE).

### Is it free?

Yes.  VPinFE is open source under the MIT license, and the releases are free to download and use.  See [Installation](Installation).

### Does it replace Visual Pinball?

No.  VPinFE starts Visual Pinball to play a table, so you need Visual Pinball 10.8.0 or a recent 10.8.1 prerelease installed, and VPinFE does not install it for you.  [Setup](Setup) asks which Visual Pinball to run.  See [Installation](Installation).

### Which operating systems does it run on?

Linux (Intel and ARM), Windows, and macOS on Apple silicon.  Each release comes as a zip for every platform, with no installer to run.  See [Installation](Installation).

### Do I need a cabinet?

No.  A desktop with one screen, a keyboard and a folder of tables is enough to use everything that matters.  The same install grows into a cabinet as you add a backglass, a score screen, a topper, flipper buttons, DOF and a real DMD.  See [Why-VPinFE](Why-VPinFE).

### What is the difference between Desktop and Cabinet in Setup?

**Desktop** is for one screen with a keyboard and mouse.  **Cabinet** is for two or more screens and flipper buttons, and it is what Setup suggests when it finds two or more screens.  You can run Setup again whenever you like.  See [Setup](Setup).

### Does it need the internet?

Playing a table does not.  Matching games to the Virtual Pinball Spreadsheet, fetching media from VPinMediaDB, checking for a newer release and the frontend's Tutorial screen do.  If a source cannot be reached, the job says so and carries on with the rest.  See [Filling-Media](Filling-Media).

### Can I run it with no frontend windows?

Yes.  Start it with `--headless` and it runs the Console and its services only, which suits a computer that manages the library or a machine you reach from elsewhere.  See [Command-Line-Options](Command-Line-Options).

### Does the Console ask me to sign in?

No.  Anyone who can open its address can use it, so keep it on a network you trust.  To make it answer only the computer it runs on, set **HTTP Address** to 127.0.0.1 under **Settings > VPinFE > Network**.  See [Settings-Network](Settings-Network).

### Can it play something other than Visual Pinball tables?

A launcher is the program that plays a table, and Visual Pinball X has one of its own.  A generic launcher runs any other program, and you can make several and give each table the one it needs.  See [Launchers](Launchers).

## Games and tables

### What is the difference between a game and a table?

A game is one real machine, such as Medieval Madness, and it lives in one folder.  A table is a `.vpx` file that Visual Pinball plays, and one game can hold several, such as a desktop build and a VR build.  See [Your-Game-Library](Your-Game-Library).

### Can I use my existing tables folder?

Yes.  Add the folder under **Settings > Library > Folders** and VPinFE reads it where it lies, on this disk or on a share.  A game folder holding only a `.vpx` is enough to work.  See [Your-Game-Library](Your-Game-Library).

### Do my folders have to be named a particular way?

A folder named like "Name (Maker Year)" is what other tools expect and what the Virtual Pinball Spreadsheet match works from, but a folder with a single table in it works under any name.  The dialog for a new game offers to name the folder from the match.  See [Your-Game-Library](Your-Game-Library).

### I use PinballX, PinballY or PinUP Popper.  Can I bring my library?

Yes.  The importer reads that program's folder and makes a game folder for each table, with its media, ROMs and play history.  It copies by default, so your original library is left as it is.  See [Importing-a-Library](Importing-a-Library).

### How do I add a table?

Drop the `.vpx`, or the zip it came in, on the Console.  Dropped on the empty space of a grid it makes a new game, and dropped on a game's row it joins that game.  VPinFE shows you a plan and writes nothing until you press **Import**.  See [Adding-Tables](Adding-Tables).

### Can I put a table in the folder myself?

Yes.  Copy the game folder into your library folder and VPinFE finds it on its next read.  **Reload from Disk** reads it at once.  See [Adding-Tables](Adding-Tables).

### Does VPinFE change my files?

The file it keeps in each game's folder for itself is the `.info`, which is plain JSON you can open in any editor.  It writes other files there for work you start or have switched on, such as fetching media, recording a video, importing a table or saving a file in the editor.  Before it upgrades a file, edits one, imports over one, resets or restores one, turns a picture or video, or updates a theme, it keeps a copy, and every copy is listed on Backups.  It never replaces media you added, and hiding a table leaves the file on disk.  See [Backups](Backups).

### Where does VPinFE keep what it knows about a game?

In the game's own folder, in the `.info` file.  There is no database to export from, so a game moved to another computer takes what VPinFE knew about it along.  See [Your-Game-Library](Your-Game-Library).

### What is Unmatched?

It means the game is not yet matched to an entry on the Virtual Pinball Spreadsheet.  A match is what fills the maker, year, type, themes and media.  **Auto-Match** tries again from the folder names, and **Match to VPS...** lets you pick the entry yourself.  A match you picked stays when matching runs again.  See [Games](Games).

### Can I change many tables at once?

Yes.  Tick the rows you want, change the launcher, a tag, a rating or whether they are hidden, and the change is written to all of them.  One press of **Undo** puts them all back.  See [Changing-Many-Tables](Changing-Many-Tables).

### How do I hide a table without deleting it?

Hide it on [Tables](Tables).  The file stays on disk, and the frontend leaves the table out.  See [Tables](Tables).

### What are collections and tags?

A collection is a list the frontend offers to browse, such as Williams or 1990s.  A smart collection fills by rules and a hand-picked one holds the games you add.  A tag is your own word on a game, and a smart collection can match on tags.  See [Collections](Collections) and [Tags](Tags).

## Media

### Where does media come from?

From VPinMediaDB for games matched to the Virtual Pinball Spreadsheet, from files you drop in, from a table's backglass file, and from recordings VPinFE makes of a table running.  The routes mix freely.  See [Filling-Media](Filling-Media).

### Will a download replace my own pictures and videos?

No.  A media refresh leaves a file of yours alone.  See [Filling-Media](Filling-Media).

### How do I fill in the missing artwork?

Select games on [Games](Games) and choose **Get Missing Media...**.  It fetches what each game lacks and only works for games that are matched, or that have a backglass file.  To keep new games filled without asking, turn on **Get Media for New Games** under **Settings > Library > Automatic**.  See [Filling-Media](Filling-Media).

### Can I record my own videos?

Yes.  **Record** captures a table as it runs, using the length, frame rate, size and format on **Settings > Hardware > Recording**.  It needs a machine that can record, and FFmpeg.  See [Filling-Media](Filling-Media).

### Do I need a .directb2s backglass file?

No.  A game with just its table works, and a game with a `.directb2s` file beside it gets a backglass picture drawn from that file where it has none.  See [Assets](Assets).

### Can I choose which kinds of media I collect?

Yes.  Switch off the kinds you do not want under **Kinds** on **Settings > Library > Media**.  A kind that is off is no longer shown or counted, and its files stay where they are.  See [Media](Media).

### What do "This table", "All tables", "Stand-in" and "Missing" mean?

They say whose file fills a slot.  **This table** is a file named for one table, **All tables** is a file the whole game shares, **Stand-in** means something else is filling the slot, and **Missing** means nothing is.  See [Media](Media).

### Which browser does the frontend need?

The slim build uses the Google Chrome already on your computer, and the full build carries a Chromium of its own.  Most shared videos are H.264, and Chrome plays them.  **Settings > Frontend > Browser** shows what the browser can play, and its **Browser Program** field shows which browser it is.  See [Installation](Installation).

## Playing

### How do I start a table?

Pick the game on the wheel and select it.  The keyboard or the cabinet's buttons do everything on the frontend, and [Controls](Controls) says which key is which.  See [The-Frontend](The-Frontend).

### Can I play from my mobile device?

Two different things share that question.  The Remote is a page in your mobile device's browser that picks and starts a game on VPinFE and works the wheel.  Playing the table on the device itself is VPX Mobile.  See [The-Remote](The-Remote) and [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device).

### How do I open the Remote?

Scan the **Remote** QR code on the frontend's Main Menu, or type the Console's address followed by `/remote` in a browser on the same network.  It needs no app.  See [The-Remote](The-Remote).

### Can several people have their own scores?

Yes.  Each person is a player, and a score goes to the player whose initials it carries, whoever was up.  The next game's plays, time and rating count for whoever is up.  See [Players-and-High-Scores](Players-and-High-Scores).

### How are high scores read?

When a table with a ROM ends, VPinFE reads the machine's high score table from its NVRAM file, using a community map of where each machine keeps its scores.  It reads before the game and after, so it knows which entries are new.  See [Players-and-High-Scores](Players-and-High-Scores).

### What if a visitor wants to play?

Add them as a guest.  A guest is forgotten when VPinFE closes, along with what they played, and joining makes them the only one up.  **Add Guest** on [Players](Players) offers **Use a Card** and **Just Initials**.  See [Players](Players).

### Are my plays shared with anyone?

Not unless a player turns it on.  Sharing with VPinPlay is off until that player's **Share** switch is turned on, and a game marked **Private** is never sent to a community service.  See [Players](Players) and [Community](Community).

### Can I change how the frontend looks?

Yes.  A theme decides how the frontend looks and what it shows, and [Themes](Themes) installs one, makes it the one playing and keeps it up to date.  See [Themes](Themes).

## Controls and screens

### How do I change the keys?

Open **Settings > Hardware > Input**, click a row and press the key or gamepad button that should do it.  A row can have as many keys as you like.  Changes take effect when the frontend windows reopen.  See [Controls](Controls).

### Do flipper buttons work?

Yes.  A button board shows up to the computer as a keyboard or a controller, so a cabinet's flipper and start buttons are mapped like any other key.  The keys a table uses while it plays belong to Visual Pinball and live on its launcher.  See [Controls](Controls).

### How do I set up a backglass, a score screen or a topper?

Open **Settings > Hardware > Displays**.  It draws your cabinet as its parts and the screens the computer has, and you drag each screen onto the part that uses it.  A part with no screen gets no window.  On a desktop with one screen there is nothing to set.  See [Screens](Screens).

## The Console

### How do I open the Console?

The terminal prints its address when VPinFE starts.  It answers on port 8001, so `http://localhost:8001` works on the same computer, and any computer or mobile device on your network can use the computer's address instead.  See [The-Console](The-Console).

### Do I need to turn on every part of the Console?

No.  Four switches under **Features** on **Settings > VPinFE > This Device** decide what a machine is for: **Library**, **Frontend**, **Device Management** and **Overview**.  A new install has all four on.  Each adds its pages to the rail and takes them away when it is off.  See [Settings-This-Device](Settings-This-Device).

### What is Overview?

The front page: the game last played or playing now, the games before it, what needs you, the library's size and media, and the latest jobs.  Each row under **Needs You** has a count, and a click on it opens the games it counted.  It is on in a new install and is the page the Console opens on when it has no page of yours to go back to.  An install that chose its own features keeps them, so switch **Overview** on under **Features** if it is missing.  See [Overview](Overview).

### Where do I see what is running in the background?

On [Jobs](Jobs), which lists what has run on this device and how each went, and opens the report of any job that kept one.  An import, a media fill and a library scan all appear there.  See [Jobs](Jobs).

## Settings

### Where is the Save button?

There is none.  A change saves as you make it: a text field when you leave it or press Enter, a choice when you pick it, and a switch when you flip it.  See [Settings](Settings).

### What do Restart needed and Reopen needed mean?

The setting is saved but has not taken effect yet.  **Restart needed** waits for VPinFE to restart, and **Reopen needed** waits for the frontend windows to reopen.  The tag goes when the change has taken effect, or when you put the setting back.  See [Settings](Settings).

### Which ports does VPinFE use?

The Console, the Remote and the API answer on 8001 on every interface.  The theme server uses 8000 and the WebSocket bridge uses 8002.  The bridge answers this computer only.  The theme server does too by default, and **Theme Server Address** opens it, which the library machine needs when a cabinet reads its library from another machine.  See [Settings-Network](Settings-Network).

### Can I keep all of VPinFE's settings in one folder of my choice?

Yes.  Start VPinFE with `--configdir` and a folder, or set the `VPINFE_CONFIG_DIR` environment variable.  If you set both, the environment variable wins.  It is also a safe way to try VPinFE without touching your real settings.  See [Command-Line-Options](Command-Line-Options).

### Where does VPinFE keep its files?

In four folders, each where your operating system keeps that kind of file.  **About** in the Console shows the exact paths on your machine, and your games are not in any of them.  See [File-Locations](File-Locations).

### How do I change the language?

Pick **Language** on **Settings > VPinFE > This Device**.  The choices are **Auto**, which follows the operating system, and **English**.  Your library's own words, such as table names, are never translated.  See [Settings-This-Device](Settings-This-Device).

## Several machines

### Can I run more than one machine?

Yes.  Each machine runs its own copy of VPinFE and the copies find each other on the network.  A common arrangement is a cabinet that plays and a computer that manages.  See [Several-Machines](Several-Machines).

### Can a cabinet use a library held on another computer?

Yes.  Choose the other install under **Library** on **Settings > VPinFE > Network** and the cabinet reads its game list from it.  The game files are not copied, so each game the cabinet plays must also be on its own disk, in a folder listed under **Folders**.  See [Several-Machines](Several-Machines).

### How do I see my other machines?

Switch on **Device Management** and open [Devices](Devices).  It lists every install on the network and the mobile devices running VPX Mobile, with their state and version, and lets you update or restart one without walking over.  See [Devices](Devices).

### Can I power off or restart the cabinet from another computer?

Yes.  The Console's power menu can close VPinFE, restart it, or ask the operating system to power off or reboot.  See [Shutdown-and-Reboot](Shutdown-and-Reboot).

## Cabinet hardware

### What is DOF, and do I need it?

DOF is the Direct Output Framework, which drives solenoids, shakers and lights from a table.  It is off until you switch it on, and nothing needs doing unless you have that hardware.  Visual Pinball's plugin does the work during play, and VPinFE uses DOF to light the cabinet while you scroll the wheel.  See [DOF-and-Real-DMD](DOF-and-Real-DMD).

### Which real DMDs does it support?

PIN2DMD, Pixelcade and ZeDMD.  Turn on **DMD panel** in Setup or under the Real DMD section of **Settings > Hardware > Displays** and choose which panel you have.  See [DOF-and-Real-DMD](DOF-and-Real-DMD).

### Do I need four screens?

No.  VPinFE shows the frontend on up to four, the playfield, backglass, score view and topper, and leaves any you do not have unused.  See [Screens](Screens).

## Upgrading and backups

### Can I upgrade from an earlier VPinFE?

Yes.  Close the earlier one, update it to its newest release first, then start 3.0.  It reads what you have and upgrades it on the first start, and your games, tables, media and collections stay where they are.  See [Upgrading](Upgrading).

### Can I go back?

Yes, while the copies from the upgrade exist.  **Backups** under **System** offers it, counts what it will put back, and asks before it does.  Pressing **Go back** quits VPinFE and puts each game's metadata and your collections back as the earlier VPinFE kept them.  See [Upgrading](Upgrading).

### What does the What's New window show?

It opens on the first start after an upgrade, with up to three parts: what changed, what it did to your files, and anything an update asks you to do.  Press **What's New** on [About](About) to see it again.  See [Upgrading](Upgrading).

### How do I back up my setup?

On [Backups](Backups), choose **Back Up Now...** and pick **What** to keep: **All games**, **VPinFE's records**, a launcher's settings file, or **Everything**.  A backup never holds your tables or media, so it stays small, and you copy those folders as you would any large folder.  See [Backing-Up-and-Moving](Backing-Up-and-Moving).

### How do I move to a new computer?

Install VPinFE there, copy your library folders across, bring over an **Everything** backup, add the folders under **Settings > Library > Folders**, and choose **Restore...**.  The new computer is a new install with an identity of its own.  See [Backing-Up-and-Moving](Backing-Up-and-Moving).

### Where do the backups go?

Into the config folder at first.  Set **Backups Folder** on **Settings > VPinFE > Backups** to put them on another disk or a share, and VPinFE asks whether to move the ones already taken.  See [Settings-This-Device](Settings-This-Device).
