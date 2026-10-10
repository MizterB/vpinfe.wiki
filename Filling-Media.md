# Filling Media

A game looks bare until it has its pictures, videos and backglass.  VPinFE can get most of them for you, draw some from files you already have, and record the rest from a table running.  [Media](Media) explains what each kind is, whose file it is and where it lives.  This page is how to get one into every slot, by every route there is.

There are four routes, and they mix freely:

| Route | Best for | What it needs |
|---|---|---|
| **Get Missing Media...** | Many games at once, or one game with several gaps | The game matched to the Virtual Pinball Spreadsheet, or a backglass file |
| The source picker on a slot | One slot, when the automatic pick is wrong or you have your own file | Nothing |
| **Record** | Videos and pictures that do not exist anywhere else | A machine that can record, and FFmpeg |
| Automatic, in Settings | New games, without being asked | The game matched |

## Get Missing Media

### Where it is

- On [Games](Games), select games and choose **Get Missing Media...** from the menu.  A game's own panel has the same button for that one game, under its Media section.
- On [Media](Media), select rows and choose **Get Missing Media...**.  It offers only rows that have no file, and it asks about exactly those.
- On the [Overview](Overview) page, under **Needs You**, the rows **No Playfield** and **No Backglass** each carry **Get Media**.  It asks about that one kind for those games.

### The dialog

From Games it opens a dialog headed "Get missing media from" and the name of the source, when exactly one online source is on and no game offers a backglass file.  With several sources, or a backglass file in the mix, the heading is simply **Get Missing Media**.  Under it, a line says how many games it is about ("1 game", "12 games"), or names the one game.

Each kind is a row with a tick box, and two counts beside it:

| Count | Meaning |
|---|---|
| "12 missing" | How many of these games have no file of this kind |
| "9 available" | How many of those a source has something for |
| "none missing" | Every game already has one, so there is nothing to get |
| "none available" | Some are missing, but no source has this kind for them |

A kind with nothing available cannot be ticked.  A kind with something available starts ticked, except where you unticked it last time: VPinFE remembers your answer for each kind in this browser.  The button at the foot says _Get_ and the total of what is ticked, "Get 14", and it is disabled while nothing is ticked.

Below the rows, quiet lines say what will not happen:

- "1 backglass picture is drawn from its game's backglass file", or the same with a count and "pictures".  These come from the game's own backglass file, not online, and the dialog offers them even when no online source is on.
- "1 is not matched to VPS, so nothing can be looked up for it", or with a count, "so nothing can be looked up for those".  For one game it reads "This game is not matched to VPS, so nothing can be looked up for it".  Match them first, as [Games](Games) describes, and ask again.
- A source name followed by "could not be reached" when an online source did not answer.

<!-- SCREENSHOT filling-get-missing.png | the Get Missing Media dialog with a count missing and available for each kind -->

### What it does

Press _Get_ and the fetch runs as a job.  The footer shows it while it runs, and [Jobs](Jobs) lists it with a line such as "6 games, 5 filled, 1 unmatched, 0 failed".  Pictures and videos come from the sources you have switched on, and a backglass picture is drawn from the game's backglass file.  When it ends the Console says:

| Message | Meaning |
|---|---|
| "Got 14 files" | All went well (a green notice) |
| "Got 14 files, 2 failed" | Some downloads failed (an amber notice) |
| "Could not get 2 files" | Nothing arrived and some failed |
| "No media found" | Nothing came back for these games |
| "Could not get media" | The job itself failed, with the reason under it |
| A source name and "could not be reached" | The source did not answer and nothing else happened |
| The first message, then the source names and "could not be reached" | Part of it worked and a source was away |

When something was placed, the page reads the files again.

Two things it never does:

- It never replaces a file you have.  Only empty slots are filled.
- It never guesses a match.

From the Media page the same dialog is shorter.  It asks "Get media for 3 missing files?" and offers **Get Media**.  For a kind from the Overview page, it asks "Get Playfield media for 12 games?" or, where fewer have something on offer, "Get Playfield media for 9 of 12 games?".

### When it will not start

The Console tells you why, in a notice, instead of opening anything:

- "No online sources are switched on, and no game has a backglass file".  Turn a source on, below, or draw backglass pictures from backglass files.
- "No source has playfield media for these games".  Sources are searched by the game's VPS match, so this usually means the games are unmatched or the sources do not carry that kind.
- "Nothing selected is missing", from the Media page, when the rows you chose all have files.
- "Could not read what is missing" followed by the reason, when the check itself failed.

## Automatically

Two settings on **Settings > Library > Automatic** do this without being asked:

- **Get Media for New Games** fetches what a new game is missing, once it is matched, and draws a backglass picture from its backglass file.  It never replaces any.  A game already in the library needs **Get Missing Media...**.
- **Update Downloaded Media** decides when VPinMediaDB may replace media VPinFE downloaded for you.  Media you added or changed is never touched.

[Settings](Settings) covers the rest of that page.

## Choose one yourself

Use the source picker when the automatic pick is wrong, when a game has no match, or when you simply prefer another picture.  Every file of a game has one, and it opens the same way from wherever you are:

- On the Media page, select a row and choose **Add...**, **Replace...** or **Add or Replace...**.  The word depends on the rows you selected: all have files, none do, or a mix.  With several rows it walks through each in turn.
- On a game's panel, click the slot.
- On a collection or a player, the same dialog serves their picture.

The dialog's title names the kind and what it is for: "{kind} for this game", "{kind} for this table", "{kind} for this collection" or "{kind} for this player".

### Save it as

Above the tabs, a "Save it as" row says where the file will be saved.  Each choice is a radio row with a badge, **This table** or **All tables**, and the base file name it will have.  A table's own file wins over the game's shared one, so choose **This table** for a table-specific picture and **All tables** when every table of the game should use it.  A choice that would displace files says "Replaces 1 file already there", or with a count "Replaces 3 files already there".  The row is not shown for a page after the first of a multi-page kind, where there is only one place it can go.

Under the tabs a hint says "The extension follows the file you choose", and once you have chosen, "Saved as" and the extension. 

If something is already there, a question comes first.  "Replace the Playfield that is there?" says "Replaced files are deleted, not kept.", with **Replace** to go on.

### The tabs

They are ordered by distance from you, closest first.  Each loads only when you open it.

| Tab | What it offers |
|---|---|
| **Upload** | A file from the computer you are using.  "Drop a file here", or **Choose a File**, which opens your computer's file picker. |
| **Backglass File** | The picture the game's backglass file draws, as one candidate, with "Grill cut" noted where the grill has been cut away.  Only on kinds that can use it. |
| **Its Games** | Art from one of the games this slot belongs to, for a slot that belongs to a group, such as a manufacturer's logo.  It says "None of its games has a wheel" when there is none. |
| The machine's name | A folder browser on the computer VPinFE runs on, for files that are not on yours.  A file that already serves the slot is tagged "Already the Wheel". |
| **Online** | What every online source has for this game. |
| **Without a File** | For a table that has no file and starts from an ID. |
| **Record** | Record this kind from the table running, on a device that can.  Only where recording is possible. |

**Upload** rejects a file with "{kind} takes" and the extensions that kind accepts, "One file at a time" when several were dropped, or "Nothing was dropped" when the drop held nothing.

The machine tab says "Nothing here to use as Wheel" for a folder with nothing the slot can use.

**Online** is headed "Found online" or "Found online for {game}".  Each row shows a picture, the source and the size.  Click one and the Console says "Fetching from VPinMediaDB..." and then "Wheel saved from VPinMediaDB".  Below, **Search another game** opens holding the game's name.  Type another and press Enter to find any game VPS knows, which fixes a wrong match or borrows art from a mod's parent.  If it finds nothing it says "No game by that name in VPSdb".  A game without a VPS ID has nothing to look up, and the tab says "This game has no VPS ID, so there is nothing to look up. Search above to take media from a game that has one."  When no source is on, it says "No online sources are switched on", and when a source has nothing for the game, "Nothing in VPinMediaDB".

<!-- SCREENSHOT filling-source-picker.png | the source picker on a wheel slot, with the Online tab showing files from VPinMediaDB -->

### When it saves

The notice says what happened: "Wheel saved", "Wheel saved from VPinMediaDB", or "Saved as .png".  It adds "for every table in this game" or "for {table}" for a picture that belongs to one.  If the saved file does not show in the view you are looking at, the notice adds "not what this view is showing", so you know to switch.  The picture on screen refreshes itself.

### When it fails

| Message | What it means |
|---|---|
| "Could not place it" | The file could not be written into the game's folder.  The reason is under it. |
| "Could not import it" | A file could not be imported.  The reason is under it. |
| "Could not fetch it" | A download failed. |
| "Could not check that slot" | The Console could not ask what the slot already holds. |
| "Could not reach the media sources" | The online list could not be read. |
| "Could not search" | The VPS search failed. |
| "Could not use that image" | The backglass picture could not be drawn. |
| "Could not read that folder" | The folder tab could not list the folder. |
| "Could not read {machine}" | The machine tab could not reach the computer it is named for. |
| "Could not read its games" | **Its Games** could not list them. |

A launcher that plays by ID needs a launcher to exist.  When none does, **Without a File** says "No launcher here plays from an ID yet" and offers **Add a Launcher…**, which leaves the dialog and opens Launchers.  Give it an ID such as `mm_109c`, which is only checked when you play.

## Record it

Some media only exists once you make it: a playfield video, or a picture of a table in play.  **Record Media...** records them from the table running on a machine that can record.  It is in the menu on [Games](Games) and [Media](Media), on the panel of a game and of a table, as a **Record** tab in the source picker, and on the frontend's Main Menu and [The-Remote](The-Remote).  From the Media page it ticks the kinds of the rows you selected, and only the missing ones when any are missing.

It is offered only where the machine can record at all.  Where it cannot, the button is disabled and hovering says why.  The reasons, and what fixes each, are in "When recording will not start" below.

### The dialog

The title says what it is about: "Record Media for 1 Game", "Record Missing Media for 4 Games", "Record Media for" and a game's name, or a game and table.

| Section | What it shows |
|---|---|
| **Media** | A tick for each kind: **Playfield**, **Playfield Video**, **Backglass**, **Backglass Video**, **DMD**, **DMD Video**, **Topper**, **Topper Video** and **Audio**.  For one game each shows what its slot holds now: **Yours**, a source, or **Missing**.  For many games it counts them: "3 missing, 2 have one".  A kind this device cannot record is dimmed, with the reason beside it. |
| **Existing Files** | What to do about files already there, below. |
| A summary line | What the choice will do: "Fills 3 - asks about 1", "Fills 3 - replaces 2 of yours", "Fills none - replaces none". |
| **Estimate** | How long it will take, such as "About 2 min" |
| The settings | The Recording settings, for this recording only, below. |

If a table is already running on the device, a notice says "A table is running on this device" and **Record** is disabled.  When nothing would be recorded, the summary says "Nothing to record".

**Existing Files** has four choices:

| Choice | What happens |
|---|---|
| **Fill Empty Slots** | Records only what is missing |
| **Choose After Recording** | Records everything ticked, and you choose which to use |
| **Replace All** | Records everything ticked, and deletes what it replaces |
| **Replace Downloaded Media** | Also replaces what VPinFE downloaded, and leaves your own files |

The kinds you tick are remembered in this browser.

When the choice would delete files, **Record** asks first.  The question is "Replace 3 files?" with "Each is deleted when its recording is placed" and a list: for one game each file and whose it is; for many, how many come from each source and how many are yours.  The button is **Record and Replace**.

At the foot, **Save as Device Defaults** keeps the settings you changed here as the device's own ("Saved as this device's defaults").  It is disabled while you have changed none.

### The recording settings

The dialog carries the same settings as **Settings > Hardware > Recording**.  Changing one here changes it for this recording only.  Under a changed setting, a quiet line names the device's value ("Device default: 30").

| Setting | What it does |
|---|---|
| **Wait** | Seconds after the table has started before recording begins |
| **Length** | Seconds of each screen to record |
| **Picture At** | Seconds into the recording that each picture is taken |
| **Frame Rate** | 30 or 60 |
| **Size** | **1920 on the Long Side**, or **Screen's Own** |
| **Quality** | **Standard**, or **High**, which is sharper in larger files |
| **Video Format** | **Automatic**, **H.264** or **VP9**.  Automatic records a format this device's frontend can play. |
| **Playfield Orientation** | Which way round the playfield is stored: **Upright**, **Bottom at Left** or **Bottom at Right** |
| **Sound** | Record the table's sound as a file of its own |
| **Sound From** | A sound source by name, otherwise "This device's sound" |
| **Record Command** | The command that records each screen |
| **Encode Command** | Turns each recording into the stored file |

Under **Video Format**, a line says what Automatic records on this device: "H.264, the community standard", or "VP9 - this device's browser can't play H.264".

The two commands are VPinFE's own for this device until you edit them.  An untouched field keeps up with VPinFE, because it is saved empty while it matches.  Under each, a disclosure reads "Names you can use (15)" for the Record Command and lists the names, each in braces, with a note: "Each is replaced when the command runs. A name not on this list is refused."  The Encode Command lists its own, fewer.  Each name says what it stands for: `{input}` is the screen as the recorder reads it, `{output}` the file to write, `{duration}` the length in seconds, `{width}` and `{height}` the screen's size, `{x}` and `{y}` where the screen starts across and down the desktop, `{screen}` its name such as DP-1, `{window}` which window (playfield, backglass, scoreview or topper), and `{ffmpeg}` the FFmpeg this device found.  The field refuses what cannot run:

| Message | Meaning |
|---|---|
| "Needs {output}" | A command must say where it writes.  The encode command also needs `{input}`. |
| "VPinFE has no {name}" | The name does not exist |
| "{name} belongs in the Encode Command" | The name is for the other command |
| "{name} stands for several arguments, so it has to stand alone" | Names such as `{input}`, `{video_filters}`, `{video_codec}` and `{hwaccel}` stand for a list, so they take an argument to themselves |
| "A quotation mark is never closed" | Close it |

**Reset to Default** appears under a command you have changed.  It puts VPinFE's own back, which keeps up with VPinFE.

### What happens when you press Record

The dialog closes and the recording runs as a job.  For one game, the Console shows "Recording, about 2 min" and then says what happened.  For many, the job line reads "Recording" and the game's name, then "3 of 12", and the Console reports at the end.

| Message | Meaning |
|---|---|
| "Recorded 3 files" | All ticked kinds were made and saved |
| "Recorded 3 files, 1 failed" | Some were made, with why the rest failed under it |
| "Couldn't record" | Nothing was made, with why under it |
| "Recorded 5 games" | A run of many finished |
| "Recorded 5 games, 1 waits for a decision" | Some recordings are kept for you to choose from |
| "Recording paused at 4 of 12" | The run stopped partway, with why under it |
| "Recording stopped at 4 of 12" | VPinFE closed during a run |

A failure line names the kinds and the reason: "Backglass, Backglass Video: Nothing came from the backglass screen".

### Review

With **Choose After Recording**, and wherever a recording would displace a file, nothing is placed until you decide.  **Review** opens each game's recordings, a game at a time, each beside the file its slot holds now.

- **Current** shows what is there, with whose it is.  A slot that holds nothing says "Nothing there yet".
- **New recording** shows the recording and its size, with two buttons beneath it.
- **Use This** puts the new recording in the slot, replacing what is there.  If that deletes files it asks first, as the source picker does.  The slot then reads **Used**.
- **Discard** throws the new recording away.  The slot then reads **Discarded**.

For many games, a bar and "3 of 12" show where you are.  **Next** appears once every file on a page is decided, **Skip** before that, which leaves the page waiting, and **Done** on the last page.  **Stop** ends the review for now: "Anything not yet decided stays waiting.".  When you close with some undecided, the Console says "2 recordings still waiting" with **Review** to go back.

Recordings that wait show on the slot itself too: "Recording waiting" and a size, or "3 recordings waiting" and a size, with **Review** and **Discard** beside it.  On **Settings > Hardware > Recording**, a block headed **Waiting for a Decision** lists them, five at a time, "and 9 more", with **Review** and **Discard All**.  **Discard All** asks "Throw away 12 recordings waiting?" and says "They are deleted from this device. Nothing in the library changes".

### When recording will not start

On **Settings > Hardware > Recording** a block at the top says why this device cannot record, and what to do.  The common reasons:

| Message | What to do |
|---|---|
| "Needs" and a tool name | A program is missing.  A link to the **Tools** page appears where VPinFE can get it itself, and **FFmpeg Path** on that page says where it looks. |
| "FFmpeg here can't record the screen" | This FFmpeg has no screen input |
| "FFmpeg here can't write" and a format | This FFmpeg has no encoder for H.264, VP9 or MP3.  Choose another **Video Format**, or point **FFmpeg Path** at another FFmpeg. |
| "macOS hasn't allowed VPinFE to record the screen" | Allow it in System Settings, Privacy & Security, then restart VPinFE |
| "Needs a loopback audio device" | Recording sound needs a device that carries what the table plays |
| "No sound server is running" | Recording sound needs one |
| "No desktop session to record" | VPinFE runs without a desktop session |
| "This desktop gives VPinFE no way to record its screens" | The desktop has no supported route |
| "No screen is set as playfield" | A window has no screen assigned.  [Screens](Screens) covers assigning them. |
| "Can't tell which screen is the playfield" | The screens could not be matched to the windows |

On a desktop that asks once which screens VPinFE may record, a block says so, with **Choose Screens** beside it.  It asks first: "Choose screens?" with "Choose every screen VPinFE records".  The desktop then asks on the device's own screen, so someone has to be there to answer.  Afterwards the Console says the desktop lets VPinFE record "3 of 3 screens without asking", in amber when it is fewer.

While recording the usual failures are:

- "The table was closed before its recording finished".
- "Nothing came from the backglass screen".
- "The backglass screen showed only one color".  The table showed nothing on it.
- "Nothing to hear during attract".
- "Couldn't be written".
- "Would not start".
- "{device} is nearly out of space".
- "Someone started a table to play".  A run of many stops when a table is launched on the device.

### Testing the commands

Under the commands on **Settings > Hardware > Recording**, **Test** records 3 s of the playfield screen with no table running, to check the commands work.  It shows a picture, its size and rate ("1920 × 1080 at 60 fps, 120 frames"), or what failed: "The Record Command recorded nothing" or "The Encode Command wrote nothing".

## Wheels in another style

Under **Settings > Library > Media**, **Wheel Set** picks an alternate wheel style, kept in a folder under `medias/wheels/` in each game's folder.  A game without that set keeps its own wheel.  The choices are "Each game's own wheel" and **Logos in place of wheels**, which swaps every wheel for the game's logo.  A theme can override it.

## Fitting the screens

Also on **Settings > Library > Media**:

- **Playfield Media** is **Standard**, for table.png, or **Full Single Screen**, for fss.png and captures made in Visual Pinball's Full Single Screen mode.
- **Playfield Resolution** and **Playfield Video Resolution** each choose 4K or 1K.
- **Thumbnail Cache Max (MB)** is the most the thumbnail cache may use, 500 to start with.  When a new thumbnail would take it over, the ones shown least recently are deleted, and made again if asked for.  0 means no limit.
- **Manufacturer Logos Folder** is where one image per manufacturer lives, named for the manufacturer.
- **Kinds** lists the kinds VPinFE looks for.  Turn one off and it stops being shown or counted.  Its files stay where they are.
- **Online Sources** lists where it looks.  All of them are searched until you turn one off.

A picture or video at the wrong angle can be turned from the Media page with **Turn and Keep Copies** or **Turn Without Copies**.

## Jobs people do here

- _Fill a whole new library._  Match it on [Games](Games), turn on **Get Media for New Games**, then use **Get Missing Media...** on all games once for what was already there.
- **Replace one wrong picture.**  Click its slot, choose **Online**, pick another, and confirm the replacement.
- **Use your own artwork for one table.**  Choose **Upload**, set "Save it as" to **This table**.
- **Use one logo for every table of a game.**  Set "Save it as" to **All tables**.
- **Make a video of every table.**  Select the games, **Record Media...**, tick the video kinds, choose **Fill Empty Slots**.
- _Re-record a bad one._  Open the game, **Record Media...**, tick that kind, choose **Choose After Recording** and compare the two in **Review**.
- **Draw backglass pictures from backglass files.**  Use **Get Missing Media...** and tick Backglass, which needs no online source.

## When something looks wrong

- **Get Missing Media... says nothing is available.**  The games are probably **Unmatched**.  Match them on [Games](Games).
- _"No media found"._  The sources have nothing for these games.  Try the **Online** tab with **Search another game**.
- _A source "could not be reached"._  The machine may be offline, or the source is away.  The fill reports it and fills the rest.
- _Fetched media does not show._  The notice says when the saved file is not what the view is showing.  Switch to the other view.
- _Record is disabled._  Hover for the reason.  Usually FFmpeg is missing, or a table is running.
- **A recording failed.**  The message under "Couldn't record" names the reason, as listed above.  Run **Test** on the Recording page to check the commands.
- _A wheel does not change after choosing Wheel Set._  A game without that set keeps its own wheel.
