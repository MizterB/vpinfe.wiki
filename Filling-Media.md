# Filling Media

A game looks bare until it has its pictures, videos and backglass, and you want every slot filled without doing it a file at a time.  You do it from [Games](Games) or [Media](Media) in the [Manager](The-Manager), VPinFE's library and settings pages.  VPinFE can download most of it from the sources listed on **Settings > Library > Media**, asking them in the order shown and taking each file from the first that has it, make some from files you already have, and record the rest from a table running.  [Media](Media) explains what each kind is and where it lives.

Pick the route by how much you have to fill:

| You want to... | Use | It needs |
|---|---|---|
| Fill the gaps in many games at once, or in one game with several | [**Download Missing Media…**](#fill-many-games-or-one) | Games matched to the Virtual Pinball Spreadsheet, or a backglass file |
| Fix one slot, because the automatic pick is wrong or you have your own file | [The source picker](#choose-one-yourself), opened by clicking the slot | Nothing |
| Make videos and pictures that do not exist anywhere | [**Record Media…**](#record-it) | A device that can record, and FFmpeg, the free program VPinFE uses to record and convert video |
| Have new games filled as they arrive | [One setting](#fill-new-games-on-their-own) on **Settings > Library > Automatic** | The game matched |

The routes mix freely.  Most people run **Download Missing Media…** once over the whole library, turn on the automatic setting, and use the source picker for the few pictures they dislike.

Further down: [Wheel style and picture size](#wheel-style-and-picture-size) and [When something looks wrong](#when-something-looks-wrong).

## Fill many games, or one

Select the games on [Games](Games) and choose **Download Missing Media…** from the menu.  A single game's panel has the same button under its Media section.  On [Media](Media), select rows and choose it there, and it asks about exactly the rows that have no file.  On [Overview](Overview), the **No Playfield** and **No Backglass** rows under **Needs You** each carry **Download Media**, which asks about that one kind.

The dialog counts what it found before it does anything.  Its title names the source when one is on, and reads **Download Missing Media** when several are.  Each kind has a row with a check box and two counts:

- "12 missing" is how many of the games have no file of that kind.
- "9 available" is how many of those some source has something for.
If no source has any of what is missing, a notice says "No source has any of the missing media" and the dialog does not open.  If a source has none of one kind, that kind shows 0 available.

A kind with something available starts checked, unless you cleared it last time, since VPinFE remembers your answer for each kind in this browser.  A kind with nothing available cannot be checked.  The button at the foot shows the total of what is checked, and cannot be pressed while nothing is.

Quiet lines under the rows say what will not happen.  A game that is not matched to the Virtual Pinball Spreadsheet (VPS) has nothing to look up, so match it first as [Games](Games) describes and ask again.  Backglass pictures are made from the game's own backglass file, not downloaded, so the dialog offers them even when no online source is on.  A source that did not answer is named.

![the Download Missing Media dialog with a count missing and available for each kind](images/filling-get-missing.png)

### What it does, and how long it takes

**Download Missing Media…** only fills empty slots, and only for games that are matched or have a backglass file.  It never replaces a file you have, and it never guesses a match.

It runs as a job, a task VPinFE works through in the background.  The footer shows it while it works and [Jobs](Jobs) lists it with how many games were filled, unmatched and failed.  Only one fill runs at a time, and a second request waits until the first is done.

It fills one game at a time, so the time depends on your connection.  A few games take seconds.  A whole library of a few hundred takes a while, and the usual advice is to start it, leave the Manager open or closed as you like, and come back.  Closing VPinFE stops the run.  Whatever was downloaded stays, and asking again continues with what is still empty.

If a source is away, the fill skips it, reports it, and fills what it can from the rest.  When it ends, a notice says how many files arrived, such as "Downloaded 3 files", or how many could not be downloaded, or that no media was found.  If some downloads failed, ask again later for the rest.  If the whole job failed, the reason is under the message.

From the Media page the dialog is shorter, a question with **Download Media**.  From Overview it asks about that one kind, and says how many of the games have something available.

### When it will not start

The Manager says why in a notice instead of opening the dialog:

- No online sources are switched on, and no game has a backglass file.  Turn a source on under **Settings > Library > Media**, which [Library Settings](Settings-Library) covers, or make backglass pictures from backglass files.
- No source has media of that kind for these games.  Sources are searched by the game's VPS match, so this almost always means the games are unmatched.
- Nothing selected is missing, from the Media page, when the rows you chose all have files.
- The check itself failed, and the reason is given.

## Fill new games on their own

<!-- confirm: media sources is not merged yet (feature/media-sources-finish).  Check this wording against what lands, and the extension pages' own words once their panels are updated. -->
Turn on **Get Media for New Games** on **Settings > Library > Automatic**.  Each new game then gets what it is missing once it is matched, from the sources in their order, and a backglass picture made from its backglass file.  It never replaces a file, and a game already in the library still needs **Download Missing Media…**.  [Library Settings](Settings-Library#automatic) covers it.

## Where media comes from

<!-- confirm: media sources is not merged yet, and the media thread is still changing the extensions' labels.  Check this wording against what lands. -->
The **Sources** block at the top of **Settings > Library > Media** lists every place VPinFE can get media.  All three below come with VPinFE.

- VPinMediaDB supplies the community catalog's pictures and videos: backglasses, Score Views, playfields, wheels, cabinet art, flyers and more.  It is on from the first run and sends nothing about your games.  A game needs a VPS match, because the catalog files its art under the VPS ID, and a game without one shows no catalog files.  The catalog carries backglasses, Score Views and playfields at two sizes, and the Online tab offers both, largest first.  **Download Missing Media…** on its page under **System > Extensions** fills the games already in the library.
- VPXMedia supplies wheels, logos, flyers, sounds and more.  It stays off until you enter a key: sign in on VPXMedia, choose API key at the top, and paste the key into Setup or into the **Key** field on its page, where **Get a Key** opens the site.  A key VPXMedia does not accept is not kept, and the line under the field says so.  Entering one turns the source on and puts it first, and **Clear** beside the field stops using VPXMedia until another key is entered.  A saved key that VPXMedia later turns away is asked about once, and a row under **Needs You** on [Overview](Overview) and on its page asks for a new one.  VPinFE never asks for your VPXMedia password.  A game needs a VPS match to have anything from it, and a game marked Private is never looked up.  **Download Missing Media…**, in the **Media** section of its page, fills the games already in the library.
- **Media Folders** reads media you already keep in folders: a PinUP Popper media folder, a PinballX or PinballY media folder, a tables folder that has media beside each game, or a folder of files named for the game.  Add one with **Add a Folder** on its page.  Each folder's row says which kind VPinFE found and for how many games, and has **Change Folder…**, **Remove** and **Refresh**.  VPinFE reads a folder again each day and when you choose **Refresh**.  A folder that has gone shows **Folder Not Found** and offers nothing until it is back.  Your folders are never changed: the file you use is copied into the game, so it takes its space twice.  A file belongs to a game when its name is the game's folder name, or when its folder in a tables folder carries the game's VPS ID.  A file found only by another form of the game's name, such as its title, shows on a tab named for this device in Add and Replace as a **Name Match** and is never used unless you pick it.  Media Folders never flags a newer version of a file.  **Copy Missing Media…** on its page fills the games already in the library.  The first folder you add puts Media Folders first in the order, so a file you already have is used before one is fetched.

Drag a source by its handle to move it, or use **Move Up** and **Move Down** in the menu on its row.  The switch turns a source off.  A source that cannot be used says why on its row: **Needs Setup**, **Needs a Key**, **Can't Reach**, **No folders yet** or **Folder Not Found**.  **Enter a Key** takes you to the place for a key, and **Open in Extensions** in the row's menu opens the source's own page.  When a source is not installed, **More Sources** shows it on the Extensions page.

### Choosing on VPXMedia

VPXMedia is the one source where you pick the files on its website.  **Choose on VPXMedia**, in the Media section of its page, opens the site.  VPXMedia needs a list of your tables to show you, so the first time, and whenever VPXMedia holds no list from you, a window titled Send your games to VPXMedia shows what the list holds and **Send** sends it: your library's name, each table's folder and file names and VPS ids, and each media file's name, size and fingerprint.  It sends no files and never a private game.  The window then closes and a notice says **Games sent**.  If sending fails, the window stays open and a notice gives the reason.  Once a list has been sent, every press of **Choose on VPXMedia** opens the site as it is, with no window.  <!-- confirm: Choose opens the site with no dialog; the send window only when VPXMedia holds no list -->  **Library Name** says what VPXMedia calls your library, and starts as the name of the device.  A game marked Private is never in the list.  A library of more than 5,000 tables, or a list over 5 MB, sends nothing and says so, and a table with more than 200 media files, or a folder name VPXMedia cannot take, is left out and named under **Not sent** in the job.

Choose what you want on the site and press Send to cabinet there.  A sync then downloads your choices as one job, **Sync with VPXMedia** in [Jobs](Jobs).  When it ends, a notice says what happened, such as "2 added, 1 replaced", with **Undo** on it, and **Undo** beside **Last sync** puts the whole run back and says **Undone**.  A file you chose to replace is copied into [Backups](Backups) first, and a file that has changed or been filled since the list was made is left as it is, and the job says so.  Nothing is replaced that you did not choose and send.  **Sync Now** asks VPXMedia once whether you have sent your choices, and changes nothing if you have not.  **Sync Automatically** does the same **Hourly**, **Daily**, **Weekly** or **Monthly**, and a library has to have sent a list before a schedule can be chosen: picking one first shows the same window, and Cancel puts the choice back.  A sync that finds nothing is not listed in [Jobs](Jobs).  A key VPXMedia turns away stops the schedule until the key is replaced.

Games added after the list was sent are not on VPXMedia.  While some wait, a line under **Choose on VPXMedia** reads **Add N New Games to VPXMedia**, and its help says that choices you have not finished on VPXMedia may be lost.  The button sends the list again with them and a notice says how many games were added.  It leaves **Last sync** and the schedule alone, and it never downloads or replaces a file.  If you have already pressed Send to cabinet on the site, the games are not added and a notice says **Games not added yet**, so run **Sync Now** first to download your choices and then add the games.  <!-- confirm: the new-games line and its notices against what the media thread builds -->

### Newer versions and Undo

VPinFE never replaces a file on its own.  When a source has a newer version of a file it placed, the game appears under **Updates for Your Games** on [Discovery](Discovery).  **Update** takes that game's newer files and **Update All** takes every game's.  If a source says nearly all its files changed at once, which is unusual, **Update All** asks first.

A fill or an update is one job, and **Undo** on the finished job in [Jobs](Jobs) removes the files it added and puts back the files it replaced from [Backups](Backups).  A file that has changed since is left where it is.

### Beside other tools

VPinFE can share a folder with another tool that fills media, such as VPinOS's VPXMedia app, another frontend or your own copying.  It never replaces or removes a file another tool put there.  A file it placed that another tool then changed is left alone, and VPinFE stops calling it the source's.

## Choose one yourself

Use the source picker when the automatic pick is wrong, when a game has no match, or when you prefer another picture.  Every file of a game has one, and it opens the same way from wherever you are:

- On the Media page, select a row and choose **Add…**, **Replace…** or **Add or Replace…**, depending on whether the rows you selected all have files, none do, or a mix.  With several rows it walks through each in turn.
- On a game's panel, click the slot.
- On a collection or a player, the same dialog serves their picture.

The title names the kind and the game, such as "Choose a Wheel for “Attack from Mars”".  A collection's reads "Choose a Picture for" and its name.

### Current and New

Tabs run across the top, the list or settings of the open tab sit on the left, and **Current** and **New** sit on the right, so you can see what you are replacing and what it will become before anything is written.  **Current** is the file in the slot now, or says so when the slot is empty.  **New** stays empty until you pick something.

A click on a file only picks it.  **New** shows it, captioned with the name it will be saved under, which is the name the slot gives plus the extension of the file you picked.  Nothing is written until you press the button at the foot, which is named for the kind, such as "Use This Wheel".  **Cancel** closes the dialog and leaves your media as it was.  **Enlarge** shows either picture at full size.

When the slot already holds something, a line under the pair says "The current one goes to Backups".  Whatever is replaced is copied into [Backups](Backups) first, with the reason **Replace**, so you can restore it, and that holds for a file you upload, a file you pick from a source, and a download.  The two pictures side by side are the question, so there is no separate confirmation.

### Applies To

When the file could belong to the whole game or to one table, an **Applies To** row under the pair offers **Game** and **This Table**, both in view.  A table's own file wins over the game's shared one, so choose **This Table** for a picture that is only right for that table, and **Game** when every table of the game should use it.  The caption under **New** follows the choice.  The row is left out for a page after the first of a multi-page kind, where there is only one place it can go.

### The tabs

They are ordered by distance from you, closest first, and each loads only when you open it.

| Tab | What it offers |
|---|---|
| **Backglass Asset** | The picture made from the game's backglass file, noted where the grill has been cut away.  A game with a `.directb2s` and a `.b2spro` gets one candidate from each, or one where the two give the same picture.  Only on kinds that can use it. |
| **Its Games** | Media from one of the games the slot belongs to, for a slot shared by a group, such as a manufacturer's logo.  When none of them has a picture, it says so. |
| **This Device** | Files on the device you are using.  Drop one, or use **Choose a File** under **New**.  A path box that you can edit, an up button and a filter let you walk the folders.  When you are on another device, the tab is **On** and the name of the device VPinFE runs on, so it is clear whose files they are, and a file that already serves the slot is tagged as such. |
| [**Online**](#the-online-tab) | What every online source has for this game. |
| **Without a File** | For a table that has no file and starts from an ID. |
| [**Record**](#record-it) | Record this kind from the table running, on a device that can. |

A drop anywhere on the dialog gives **New** a file, and a file you upload and never use is given back.  The picker takes one file at a time, and says which extensions the kind accepts.

The folder browser opens in the folder the last file of this kind came from.  **Places** lists it first as **Last Used**, then **Downloads**.  A folder that is gone, such as an unplugged drive, opens at the game's folder and says why.

### The Online tab

The tab opens on the files found for the game.  Under a heading naming the kind, such as "Wheels For", it shows the game it matched with, and **Wrong game?** at the right.  Press that to open **Find a Match**, where you type a name, a maker or a year and choose **Match to This** on the right game.  If nothing matches, it says so.  A game with no match shows what VPinFE thinks it is, with **Match** beside it, and the files below wait for a match.

Each row shows a picture, the source and the size, and a row from VPinMediaDB carries the file name it offers, so **New** has its extension.  Click one and **New** shows it, ready for the button at the foot.  A source that only gives you a page, with no file to take, shows a link to it and asks you to choose the file you saved.

On a media slot the tab asks VPinMediaDB and every other source you switched on under **Settings > Library > Media**.  On any other slot, such as a table or a ROM, it asks only the sources an extension adds, and shows what each one offers, with a note or a link under it when the source has one.

A game with no VPS ID has nothing to look up, and the tab says so, and suggests searching another game to take media from one that has one.  When no source is on, it says so, and when a source has nothing for the game, it names the source.

![the source picker on a wheel slot, with the Online tab showing files from VPinMediaDB](images/filling-source-picker.png)

The **Record** tab has a header with **Record** and its estimate, and the recording settings sit in a panel of their own that scrolls inside, so the scrollbar never covers the content.

### When it saves

A notice says what was saved and where it came from, and for which tables when it belongs to some.  If the saved file does not show in the view you are looking at, the notice says so, which is your cue to switch views.  The picture on screen changes to the new one.

A failure notice gives the reason.  Most of the time it is a folder VPinFE cannot write to, or a device that is not answering.

### A game that starts from an ID

A game that starts from an ID needs a launcher that plays from one.  When none exists, **Without a File** says no launcher here plays from an ID yet and offers **Add a Launcher…**, which leaves the dialog and opens [Launchers](Launchers).  Give the game an ID, such as `mm_109c`.  It is only checked when you play.

## Record it

Some media only exists once you make it: a playfield video, or a picture of a table in play.  **Record Media…** records them from the table running on a device that can record.  It is in the menu on [Games](Games) and [Media](Media), on the panel of a game and of a table, as a **Record** tab in the source picker, and on the frontend's Main Menu and [The Remote](The-Remote).  From the Media page it checks the kinds of the rows you selected, and only the missing ones when any are missing.

Where the device cannot record at all, the button is gray and hovering says why.  "When recording will not start", below, has the reasons and what fixes each.

Recording runs a real table in real time, so it is the slowest route here.  Allow a minute or two for each game, and start a big batch when you will not be playing.  The dialog's **Estimate** gives the figure for your selection.

### The dialog

The title says what it is about: one game by name, several games, or the missing media of several.

| Section | What it shows |
|---|---|
| The kinds | A check box for each kind, a screen at a time, with a screen's picture and video side by side: **Playfield** and **Playfield Video**, then **Playfield Full Single Screen** and its video, **Backglass**, **Score View**, **Topper** and **Table Audio**.  They start ticked as **What to Record** says.  For one game each shows what its slot holds now: **Yours**, a source, or **Missing**.  For many games it counts them, how many are missing and how many have one.  A kind this device cannot record is gray, with the reason beside it, and where several kinds have the same reason it is said once above them.  **Table Audio** is left out where the recorder in use records no sound. |
| **Existing Files** | What to do about files already there, below. |
| A summary line | What the choice will do, such as how many it fills, how many it asks about and how many of yours it replaces.  Nothing is said about replacing where nothing is replaced. |
| **Estimate** | How long it will take, in minutes |
| **Recording** | Who records and for how long, such as "Visual Pinball, 30 seconds", with **Recording Settings** beside it.  Over many tables it says how many will be recorded from the screen where Visual Pinball cannot record them. |

If a table is already running on the device, a notice says a table is running on this device and **Record** is gray.  When nothing would be recorded, the summary says so.  **Record** says how many files it will make, such as **Record 6**.

**Existing Files** has four choices:

| Choice | What happens |
|---|---|
| **Missing Only** | Records only what is missing |
| **Choose After Recording** | Records everything checked, and you choose which to use |
| **Replace All** | Records everything checked, and replaces what is there, kept in Backups first |
| **Replace Downloaded Media** | Also replaces what VPinFE downloaded, and leaves your own files |

Most people leave **Existing Files** on **Missing Only**.

The kinds start as **What to Record** in the Recording settings says.  A tick you change here is for this recording only.

When the choice would replace files, **Record** asks first.  The question lists what is replaced and says the old files are kept in [Backups](Backups).  The button is **Record and Replace**.

### The recording settings

**Recording Settings**, beside **Recording**, opens the same settings as **Settings > Hardware > Recording** inside the dialog, and **Back to Record Media** returns to it with your ticks kept.  A change there is the device's own, saved as you make it, so nothing is saved from the dialog itself.  The defaults suit most setups, and the page shows only the settings the recorder you chose uses.

**Record With** chooses who films the screens.

| Choice | What it does |
|---|---|
| **Screen Recording** | VPinFE records each screen of the table running, in turn.  It works with any launcher on a device that can record. |
| **Visual Pinball** | Visual Pinball 10.9 draws each screen itself, all at once, as the table plays on this device.  It is faster, and it records no sound. |

Where Visual Pinball cannot record a table, such as one a launcher other than Visual Pinball plays, **Screen Recording** takes it, and the dialog and the result say so.  Where a table shows nothing on a screen, the result says so for that screen, and a table whose score view is switched off gets a black image for it.  Visual Pinball 10.8 cannot show the Real DMD by itself, so recording it there records the whole screen, and the row says so.

**What to Record** has a row for each screen, **Playfield**, **Playfield FSS**, **Backglass**, **Score View** and **Topper**, set to **Image and Video**, **Image Only**, **Video Only** or **Nothing**.  Each starts on **Image and Video**, except **Playfield FSS**, which starts on **Nothing**.  With no screen set as the topper, a topper is recorded only with **Record With** on **Visual Pinball**, and the page says so.  A playfield is filed under the view the table plays in: **Playfield**, **Playfield FSS** or **Playfield Desktop**.

| Setting | What it does |
|---|---|
| **Sound** | Record the table's sound as a file of its own, with Screen Recording.  Where this device cannot record sound, **Sound** and **Sound From** are switched off and a line under **Sound** says why |
| **Sound From** | A sound source by name, otherwise this device's own sound |
| **Save As** | What a Score View recording is saved as: **Score View**, **Full DMD** or **Real DMD**.  [Media](Media#the-kinds) describes each |
| **Wait** | Seconds after the table has started before recording begins.  The default is 30 |
| **Length** | Seconds of each screen to record.  The default is 30 |
| **Frame Rate** | 30 or 60 |
| **Size** | **Screen's Own**, the default, or **1920 on the Long Side** |
| **Video Format** | **Automatic**, **H.264** or **VP9**.  Automatic records a format this device's frontend can play. |
| **Playfield Orientation** | Which way round the playfield is stored: **Upright**, **Bottom at Left** or **Bottom at Right** |
| **Record Command** | The command that records each screen |
| **Encode Command** | Turns each recording into the stored file |

Under **Video Format**, a line says what Automatic records on this device, H.264, or VP9 where the device's browser cannot play H.264.

Leave the two commands alone unless a recording fails.  If you do edit one, a list under it names what the command can contain, each in braces, and the field says what it cannot run.

**Reset to Default** appears under a command you have changed and restores VPinFE's own.

### What happens when you press Record

The dialog closes and the recording runs as a job.  For one game, the Manager shows the estimate and then says what happened.  For many, the job line shows the game's name and how far along the run is, and the Manager reports at the end.

When it ends, the Manager says how many files were recorded and saved.  If some failed, it says how many, with why under it, and if nothing was made it says so, with why.  A run of many games says how many were recorded and how many are waiting for a decision, because some recordings are kept for you to choose from.  A run that stops partway says how far it got.  It paused with a reason under it, or stopped because VPinFE closed during the run.

A failure line names the kinds and the reason, such as nothing coming from the backglass screen.

### Review

With **Choose After Recording**, and wherever a recording would displace a file, nothing is placed until you decide.  **Review** opens each game's recordings, a game at a time, each beside the file its slot holds now.

- **Current** shows what is there, and whose it is.  A slot that holds nothing says so.
- **New recording** shows the recording and its size, with two buttons beneath it.
- **Use This** puts the new recording in the slot, replacing what is there.  If that replaces files it asks first, naming them, and the one it replaces is kept in [Backups](Backups).  The slot then reads **Used**.
- **Discard** throws the new recording away.  The slot then reads **Discarded**.

For many games, a bar shows where you are.  **Next** appears once every file on a page is decided, **Skip** before that, which leaves the page waiting, and **Done** on the last page.  **Stop** ends the review for now, and anything not yet decided stays waiting.  If you close with some undecided, the Manager says how many recordings are still waiting, with **Review** to go back.

Recordings that wait show on the slot itself too, with **Review** and **Discard** beside them.  On **Settings > Hardware > Recording**, a block headed **Waiting for a Decision** lists them, five at a time, with **Review** and **Discard All**.  **Discard All** asks first, and says they are deleted from this device and nothing in the library changes.

### When recording will not start

On **Settings > Hardware > Recording** a block at the top says why this device cannot record, and what to do.  The common reasons:

| Message | What to do |
|---|---|
| "Needs" and a tool name | A program is missing.  A link to the **Tools** page appears where VPinFE can download it itself, and **FFmpeg Path** on that page says where it looks. |
| "FFmpeg here can't record the screen" | This FFmpeg has no screen input.  Point **FFmpeg Path** at another one. |
| "FFmpeg here can't write" and a format | This FFmpeg has no encoder for H.264, VP9 or MP3.  Choose another **Video Format**, or point **FFmpeg Path** at another FFmpeg. |
| "macOS hasn't allowed VPinFE to record the screen" | Allow it in System Settings, Privacy & Security, then restart VPinFE |
| "Needs a loopback audio device" | Recording sound needs a device that carries what the table plays |
| "No sound server is running" | Recording sound needs one |
| "No desktop session to record" | VPinFE runs without a desktop session |
| "This desktop gives VPinFE no way to record its screens" | The desktop has no supported route |
| "No screen is set as playfield" | A window has no screen assigned.  [Screens](Screens) covers assigning them. |
| "Can't tell which screen is the playfield" | The screens could not be matched to the windows |

On a desktop that asks once which screens VPinFE may record, a block says so, with **Choose Screens** beside it.  It asks first.  The desktop then asks on the device's own screen, so someone has to be at the VPinFE device to answer.  Afterwards the Manager says how many screens the desktop lets VPinFE record without asking, in amber when it is fewer than all.

While recording, the usual failures are:

- "The table was closed before its recording finished".
- "Nothing came from the backglass screen".
- "The backglass screen showed only one color".  The table showed nothing on it.
- "Nothing to hear during attract".
- "Couldn't be written".
- "Would not start".
- "The device is nearly out of space".
- "Someone started a table to play".  A run of many stops when a table is launched on the device.

### Testing the commands

Under the commands on **Settings > Hardware > Recording**, **Test** records 3 seconds of the playfield screen with no table running, to check the commands work.  It shows a picture with its size and frame rate, or what failed: the Record Command recorded nothing, or the Encode Command wrote nothing.

## Wheel style and picture size

The wheel style, which playfield picture and size VPinFE holds, and which kinds of media it collects are settings on **Settings > Library > Media**.  Where it looks online is **Settings > Library > Discovery**.  [Library Settings](Settings-Library) covers each.  A picture or video at the wrong angle can be turned from [Media](Media#rotate).

## When something looks wrong

- **Download Missing Media... says nothing is available.**  The games are probably **Unmatched**.  Match them on [Games](Games).
- "No media found".  The sources have nothing for these games.  Open the slot, choose **Online** and use **Change Match**.
- A source "could not be reached".  The device may be offline, or the source is away.  The fill reports it and fills the rest, so ask again later.
- Downloaded media does not show.  The notice says when the saved file is not what the view is showing.  Switch to the other view.
- **Record** is gray.  Hover for the reason.  Usually FFmpeg is missing, or a table is running.
- A recording failed.  The message under "Couldn't record" names the reason, as listed above.  Run **Test** on the Recording page to check the commands.
- A wheel does not change after choosing **Wheel Set**.  A game without that set keeps its own wheel.

## Less common cases

- The braces in a command stand for:
  - The screen to read
  - The file to write
  - The length
  - The screen's size and position
  - Its name, such as DP-1
  - Which window it is
  - The FFmpeg this device found
