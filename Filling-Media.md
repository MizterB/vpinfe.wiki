# Filling Media

A game looks bare until it has its pictures, videos and backglass, and you want every slot filled without doing it a file at a time.  VPinFE can fetch most of it from online sources, make some from files you already have, and record the rest from a table running.  [Media](Media) explains what each kind is and where it lives.

Pick the route by how much you have to fill:

| You want to... | Use | It needs |
|---|---|---|
| Fill the gaps in many games at once, or in one game with several | **Get Missing Media...** | Games matched to the Virtual Pinball Spreadsheet, or a backglass file |
| Fix one slot, because the automatic pick is wrong or you have your own file | The source picker, opened by clicking the slot | Nothing |
| Make videos and pictures that do not exist anywhere | **Record Media...** | A machine that can record, and FFmpeg |
| Have new games filled as they arrive | Two settings on **Settings > Library > Automatic** | The game matched |

The routes mix freely.  Most people run **Get Missing Media...** once over the whole library, turn on the automatic setting, and use the source picker for the few pictures they dislike.

## Fill many games, or one

Select the games on [Games](Games) and choose **Get Missing Media...** from the menu.  A single game's panel has the same button under its Media section.  On [Media](Media), select rows and choose it there, and it asks about exactly the rows that have no file.  On [Overview](Overview), the **No Playfield** and **No Backglass** rows under **Needs You** each carry **Get Media**, which asks about that one kind.

The dialog counts what it found before it does anything.  Each kind has a row with a check box and two counts:

- "12 missing" is how many of the games have no file of that kind.
- "9 available" is how many of those some source has something for.
- "none missing" means every game already has one.
- "none available" means some are missing but no source carries that kind for them.

A kind with something available starts checked, unless you cleared it last time, since VPinFE remembers your answer for each kind in this browser.  A kind with nothing available cannot be checked.  The button at the foot reads "Get 14", the total of what is checked, and cannot be pressed while nothing is.

Quiet lines under the rows say what will not happen.  A game that is not matched to VPS has nothing to look up, so match it first as [Games](Games) describes and ask again.  Backglass pictures are made from the game's own backglass file, not fetched online, so the dialog offers them even when no online source is on.  A source that did not answer is named with "could not be reached".

![the Get Missing Media dialog with a count missing and available for each kind](images/filling-get-missing.png)

### What it does, and how long it takes

**Get Missing Media...** only fills empty slots, and only for games that are matched or have a backglass file.  It never replaces a file you have, and it never guesses a match.

It runs as a job.  The footer shows it while it works and [Jobs](Jobs) lists it with a line such as "6 games, 5 filled, 1 unmatched, 0 failed".  Only one fill runs at a time, and a second request waits until the first is done.

The fill takes one game at a time and downloads one file at a time, so the time is the download time.  A few games take seconds.  A whole library of a few hundred takes a while, and the usual advice is to start it, leave the Console open or closed as you like, and come back.  Closing VPinFE stops the run.  Whatever was fetched stays, and asking again carries on with what is still empty.

If a source is away, the fill skips it, reports it, and fills what it can from the rest.  When it ends, the Console says one of these:

| Message | What it means |
|---|---|
| "Got 14 files" | All went well |
| "Got 14 files, 2 failed" | Some downloads failed, so ask again later for the rest |
| "Could not get 2 files" | Nothing arrived and some failed |
| "No media found" | The sources had nothing for these games |
| "Could not get media" | The job itself failed, with the reason under it |

When something was placed, the page reads the files again so they show.

From the Media page the dialog is shorter: "Get media for 3 missing files?" with **Get Media**.  From Overview it asks "Get Playfield media for 12 games?" or, where fewer have something on offer, "Get Playfield media for 9 of 12 games?".

### When it will not start

The Console says why in a notice instead of opening the dialog:

- "No online sources are switched on, and no game has a backglass file".  Turn a source on under **Online Sources**, below, or make backglass pictures from backglass files.
- "No source has playfield media for these games".  Sources are searched by the game's VPS match, so this almost always means the games are unmatched.
- "Nothing selected is missing", from the Media page, when the rows you chose all have files.
- "Could not read what is missing", with the reason, when the check itself failed.

## Fill new games on their own

Two settings on **Settings > Library > Automatic** do it without being asked:

- **Get Media for New Games** fetches what a new game is missing once it is matched, and makes a backglass picture from its backglass file.  It never replaces any.  A game already in the library still needs **Get Missing Media...**.
- **Update Downloaded Media** decides when VPinMediaDB may replace media VPinFE downloaded for you.  Media you added or changed is never touched.

[Settings](Settings) covers the rest of that page.

## Choose one yourself

Use the source picker when the automatic pick is wrong, when a game has no match, or when you prefer another picture.  Every file of a game has one, and it opens the same way from wherever you are:

- On the Media page, select a row and choose **Add...**, **Replace...** or **Add or Replace...**, depending on whether the rows you selected all have files, none do, or a mix.  With several rows it walks through each in turn.
- On a game's panel, click the slot.
- On a collection or a player, the same dialog serves their picture.

The title names the kind and what it is for, such as "{kind} for this game" or "{kind} for this collection".

### Save it as

Above the tabs, a "Save it as" row says where the file will be saved.  Each choice has a badge, **This table** or **All tables**, and the file name it will have.  A table's own file wins over the game's shared one, so choose **This table** for a picture that is only right for that table, and **All tables** when every table of the game should use it.  A choice that would displace files says "Replaces 1 file already there", or the same with a count.  The row is left out for a page after the first of a multi-page kind, where there is only one place it can go.

The file keeps the extension of what you choose.  If something is already in the slot, "Replace the Playfield that is there?" comes first, with the warning "Replaced files are deleted, not kept.", and **Replace** to go on.

### The tabs

They are ordered by distance from you, closest first, and each loads only when you open it.

| Tab | What it offers |
|---|---|
| **Upload** | A file from the computer you are using.  Drop it, or use **Choose a File**. |
| **Backglass File** | The picture made from the game's backglass file, as one candidate, with "Grill cut" noted where the grill has been cut away.  Only on kinds that can use it. |
| **Its Games** | Art from one of the games the slot belongs to, for a slot shared by a group, such as a manufacturer's logo. |
| The machine's name | A folder browser on the computer VPinFE runs on, for files that are not on yours.  A file that already serves the slot is tagged "Already the Wheel". |
| **Online** | What every online source has for this game. |
| **Without a File** | For a table that has no file and starts from an ID. |
| **Record** | Record this kind from the table running, on a device that can. |

**Upload** turns a file away with "One file at a time" when several were dropped, or says which extensions the kind takes.

### The Online tab

The tab opens on the files found for the game, headed "Found online".  Each row shows a picture, the source and the size.  Click one and the Console says "Fetching from VPinMediaDB..." and then "Wheel saved from VPinMediaDB".

When the files found are for the wrong game, or the game has no match, press **Search Another Game** under the files.  The view that opens takes the whole dialog and holds the game's name.  Edit it and press Enter to find any game VPS knows.  That fixes a wrong match, and it is also how you borrow art from a mod's parent table.  "No game by that name in VPSdb" means nothing matched.

Pick a result and the dialog goes back to the files, headed "Found online for" and that game's name, with **Back To {name}** under the files to return to the game you are filling.  **Back** leaves the search without choosing.

![the Search Another Game view on a wheel slot, holding the game's name with a few results below](images/filling-search-another-game.png)

A game with no VPS ID has nothing to look up, and the tab says so: "This game has no VPS ID, so there is nothing to look up. Search another game to take media from one that has one."  When no source is on, it says "No online sources are switched on", and when a source has nothing for the game, "Nothing in VPinMediaDB".

![the source picker on a wheel slot, with the Online tab showing files from VPinMediaDB](images/filling-source-picker.png)

### When it saves

The notice says what happened: "Wheel saved", "Wheel saved from VPinMediaDB", or "Saved as .png".  It adds "for every table in this game" or "for {table}" for a picture that belongs to one.  If the saved file does not show in the view you are looking at, the notice adds "not what this view is showing", which is your cue to switch views.  The picture on screen refreshes itself.

A failure notice starts "Could not" and names the step: place it, import it, fetch it, check the slot, reach the media sources, search, use the image, or read a folder, a machine or the games.  The reason is under it.  Most of the time it is a folder VPinFE cannot write to, or a computer that is not answering.

### A game that starts from an ID

A game that starts from an ID needs a launcher that plays from one.  When none exists, **Without a File** says "No launcher here plays from an ID yet" and offers **Add a Launcher…**, which leaves the dialog and opens [Launchers](Launchers).  Give the game an ID, such as `mm_109c`.  It is only checked when you play.

## Record it

Some media only exists once you make it: a playfield video, or a picture of a table in play.  **Record Media...** records them from the table running on a machine that can record.  It is in the menu on [Games](Games) and [Media](Media), on the panel of a game and of a table, as a **Record** tab in the source picker, and on the frontend's Main Menu and [The-Remote](The-Remote).  From the Media page it checks the kinds of the rows you selected, and only the missing ones when any are missing.

Where the machine cannot record at all, the button is gray and hovering says why.  "When recording will not start", below, has the reasons and what fixes each.

Recording runs a real table in real time, so it is the slowest route here.  Allow a minute or two for each game, and start a big batch when you will not be playing.  The dialog's **Estimate** gives the figure for your selection.

### The dialog

The title says what it is about: "Record Media for 1 Game", "Record Missing Media for 4 Games", or "Record Media for" and a game's name.

| Section | What it shows |
|---|---|
| **Media** | A check box for each kind: **Playfield**, **Playfield Video**, **Backglass**, **Backglass Video**, **DMD**, **DMD Video**, **Topper**, **Topper Video** and **Audio**.  For one game each shows what its slot holds now: **Yours**, a source, or **Missing**.  For many games it counts them: "3 missing, 2 have one".  A kind this device cannot record is gray, with the reason beside it. |
| **Existing Files** | What to do about files already there, below. |
| A summary line | What the choice will do, such as "Fills 3 - asks about 1" or "Fills 3 - replaces 2 of yours". |
| **Estimate** | How long it will take, such as "About 2 min" |
| The settings | The Recording settings, for this recording only, below. |

If a table is already running on the device, a notice says "A table is running on this device" and **Record** is gray.  When nothing would be recorded, the summary says "Nothing to record".

**Existing Files** has four choices:

| Choice | What happens |
|---|---|
| **Fill Empty Slots** | Records only what is missing |
| **Choose After Recording** | Records everything checked, and you choose which to use |
| **Replace All** | Records everything checked, and deletes what it replaces |
| **Replace Downloaded Media** | Also replaces what VPinFE downloaded, and leaves your own files |

Most people leave **Existing Files** on **Fill Empty Slots**.

The kinds you check are remembered in this browser.

When the choice would delete files, **Record** asks first.  The question is "Replace 3 files?" with "Each is deleted when its recording is placed" and a list of what goes.  The button is **Record and Replace**.

At the foot, **Save as Device Defaults** keeps the settings you changed here as the device's own.  It is gray until you change a setting.

### The recording settings

The dialog carries the same settings as **Settings > Hardware > Recording**.  Changing one here changes it for this recording only, and a quiet line under a changed setting names the device's value ("Device default: 30").  The defaults suit most cabinets.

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

Leave the two commands alone unless a recording fails.  They are VPinFE's own for this device until you edit them, and an untouched field keeps up with VPinFE.  If you do edit one, a disclosure under it, "Names you can use", lists the names the command can contain, each in braces.  They stand for the screen to read, the file to write, the length, the screen's size and position, its name such as DP-1, which window it is and the FFmpeg this device found.  The field says what it cannot run.

**Reset to Default** appears under a command you have changed and puts VPinFE's own back.

### What happens when you press Record

The dialog closes and the recording runs as a job.  For one game, the Console shows "Recording, about 2 min" and then says what happened.  For many, the job line shows the game's name and "3 of 12", and the Console reports at the end.

| Message | Meaning |
|---|---|
| "Recorded 3 files" | All checked kinds were made and saved |
| "Recorded 3 files, 1 failed" | Some were made, with why the rest failed under it |
| "Couldn't record" | Nothing was made, with why under it |
| "Recorded 5 games" | A run of many finished |
| "Recorded 5 games, 1 waits for a decision" | Some recordings are kept for you to choose from |
| "Recording paused at 4 of 12" | The run stopped partway, with why under it |
| "Recording stopped at 4 of 12" | VPinFE closed during a run |

A failure line names the kinds and the reason: "Backglass, Backglass Video: Nothing came from the backglass screen".

### Review

With **Choose After Recording**, and wherever a recording would displace a file, nothing is placed until you decide.  **Review** opens each game's recordings, a game at a time, each beside the file its slot holds now.

- **Current** shows what is there, and whose it is.  A slot that holds nothing says "Nothing there yet".
- **New recording** shows the recording and its size, with two buttons beneath it.
- **Use This** puts the new recording in the slot, replacing what is there.  If that deletes files it asks first, as the source picker does.  The slot then reads **Used**.
- **Discard** throws the new recording away.  The slot then reads **Discarded**.

For many games, a bar and "3 of 12" show where you are.  **Next** appears once every file on a page is decided, **Skip** before that, which leaves the page waiting, and **Done** on the last page.  **Stop** ends the review for now, and anything not yet decided stays waiting.  If you close with some undecided, the Console says "2 recordings still waiting" with **Review** to go back.

Recordings that wait show on the slot itself too, with **Review** and **Discard** beside them.  On **Settings > Hardware > Recording**, a block headed **Waiting for a Decision** lists them, five at a time, with **Review** and **Discard All**.  **Discard All** asks "Throw away 12 recordings waiting?" and says "They are deleted from this device. Nothing in the library changes".

### When recording will not start

On **Settings > Hardware > Recording** a block at the top says why this device cannot record, and what to do.  The common reasons:

| Message | What to do |
|---|---|
| "Needs" and a tool name | A program is missing.  A link to the **Tools** page appears where VPinFE can get it itself, and **FFmpeg Path** on that page says where it looks. |
| "FFmpeg here can't record the screen" | This FFmpeg has no screen input.  Point **FFmpeg Path** at another one. |
| "FFmpeg here can't write" and a format | This FFmpeg has no encoder for H.264, VP9 or MP3.  Choose another **Video Format**, or point **FFmpeg Path** at another FFmpeg. |
| "macOS hasn't allowed VPinFE to record the screen" | Allow it in System Settings, Privacy & Security, then restart VPinFE |
| "Needs a loopback audio device" | Recording sound needs a device that carries what the table plays |
| "No sound server is running" | Recording sound needs one |
| "No desktop session to record" | VPinFE runs without a desktop session |
| "This desktop gives VPinFE no way to record its screens" | The desktop has no supported route |
| "No screen is set as playfield" | A window has no screen assigned.  [Screens](Screens) covers assigning them. |
| "Can't tell which screen is the playfield" | The screens could not be matched to the windows |

On a desktop that asks once which screens VPinFE may record, a block says so, with **Choose Screens** beside it.  It asks first: "Choose screens?" with "Choose every screen VPinFE records".  The desktop then asks on the device's own screen, so someone has to be at the cabinet to answer.  Afterwards the Console says the desktop lets VPinFE record "3 of 3 screens without asking", in amber when it is fewer.

While recording, the usual failures are:

- "The table was closed before its recording finished".
- "Nothing came from the backglass screen".
- "The backglass screen showed only one color".  The table showed nothing on it.
- "Nothing to hear during attract".
- "Couldn't be written".
- "Would not start".
- "{device} is nearly out of space".
- "Someone started a table to play".  A run of many stops when a table is launched on the device.

### Testing the commands

Under the commands on **Settings > Hardware > Recording**, **Test** records 3 seconds of the playfield screen with no table running, to check the commands work.  It shows a picture, its size and rate ("1920 × 1080 at 60 fps, 120 frames"), or what failed: "The Record Command recorded nothing" or "The Encode Command wrote nothing".

## Wheels in another style

**Wheel Set** under **Settings > Library > Media** picks an alternate wheel style, kept in a wheels folder inside each game's media folder.  A game without that set keeps its own wheel.  The choices are "Each game's own wheel" and **Logos in place of wheels**, which swaps every wheel for the game's logo.  A theme can override it.

## Fitting the screens

Also on **Settings > Library > Media**:

- **Playfield Media** is **Standard** for ordinary playfield pictures, or **Full Single Screen** for those captured in Visual Pinball's Full Single Screen mode.
- **Playfield Resolution** and **Playfield Video Resolution** each choose 4K or 1K.
- **Thumbnail Cache Max (MB)** is the most the thumbnail cache may use, 500 to start with.  When a new thumbnail would take it over, the ones shown least recently are deleted and made again if asked for.  0 means no limit.
- **Manufacturer Logos Folder** is where one image per manufacturer lives, named for the manufacturer.
- **Kinds** lists the kinds VPinFE looks for.  Turn one off and it stops being shown or counted.  Its files stay where they are.
- **Online Sources** lists where it looks.  All of them are searched until you turn one off.

A picture or video at the wrong angle can be turned from the Media page with **Turn and Keep Copies** or **Turn Without Copies**.

## When something looks wrong

- **Get Missing Media... says nothing is available.**  The games are probably **Unmatched**.  Match them on [Games](Games).
- "No media found".  The sources have nothing for these games.  Open the slot, choose **Online** and use **Search Another Game**.
- A source "could not be reached".  The machine may be offline, or the source is away.  The fill reports it and fills the rest, so ask again later.
- Fetched media does not show.  The notice says when the saved file is not what the view is showing.  Switch to the other view.
- **Record** is gray.  Hover for the reason.  Usually FFmpeg is missing, or a table is running.
- A recording failed.  The message under "Couldn't record" names the reason, as listed above.  Run **Test** on the Recording page to check the commands.
- A wheel does not change after choosing **Wheel Set**.  A game without that set keeps its own wheel.
