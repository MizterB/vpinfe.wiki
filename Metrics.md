# Metrics

**Metrics** shows what this device is doing right now: how busy the processor and the graphics card are, how much memory is in use, which programs are using the most, and how full the disks are.  Look here when a table stutters, the cabinet feels slow or a disk fills.  It is also where you find out whether a scan, a media fill or a launch is what made the load climb.

Most people come here with one of three questions: "is this machine struggling?", "what is eating the processor?" or "where did my disk space go?"  Each is answered below.

<!-- SCREENSHOT metrics-page.png | the Metrics page -->

## The page

The title is "Metrics" and the line under it reads "What this device is doing right now".  It reports on the device that runs VPinFE, and not on the one holding the browser.  Open it from a laptop and it shows the cabinet's readings.

Nothing on the page is a control.  There is no search, no view picker and no panel.  The tiles sit in a grid that fills the width and wraps on a narrow screen, and every number on them moves on its own.

The page refreshes every two seconds.  The Processor, Memory and Graphics Processor tiles draw a history of the last ten minutes.  The readings are kept in memory for about an hour while VPinFE runs and are gone when it restarts, and the graphs only reach back ten minutes.  Nothing is measured while no one is reading it, so the history is made of the times someone was looking.  Leave it open while you play and it has something to show afterward.

## The tiles

A Processor, Memory or Graphics Processor tile has a title, a large percentage, a small history beneath it and up to two lines of detail.  A tile with no reading shows a dash instead of the percentage.

### Processor

**Processor** shows how busy the whole processor is.  The detail line gives its temperature, where the computer reports one, then the load average, written like "load 1.2, 1.1, 0.9" for the last one, five and fifteen minutes.  Temperature is read on Linux and only where the computer has a sensor for it.  Windows has no load average, so that part is left out there and the line stays empty when nothing else is known.

### Memory

**Memory** shows the share of memory in use, with the detail line "{used} of {total}", such as "9.8 GB of 16 GB".

### Graphics Processor

A computer with a graphics card has a **Graphics Processor** tile for each card.  A computer with two shows two, and never an average, because an average of two cards describes neither of them.  The card's name sits under the title and the number beside it is labelled **Busy**.

Two detail lines follow, and a reading the source cannot supply is left out of them.

- The first holds what the card holds: "Memory" with how much is in use of how much it has, and its temperature.  A card that shares the computer's memory says "Memory {used} in use" because it has no total of its own, and a card that only reports a share says "Memory" with a percentage.
- The second holds what it draws: power, clock speed and fan, such as "45 W, 1800 MHz, fan 40%".  A fan reads in percent when the card reports that and in rpm when it reports that instead.

Hover the name to see the whole name, which the tile may cut, and "Read by" with the source that took the reading: Linux, macOS, nvidia-smi, nvtop or Windows.

A card VPinFE cannot read still gets a tile, with words where the numbers would be.  The words say why, and when a tool would fix it, a link beneath goes to the matching row under **Tools** in [Settings](Settings).  The reasons include:

- "No graphics card found", when the computer reports none.
- "Graphics cards are not read on {system}", for a system VPinFE has no reader for.
- "This card cannot be read", for a card the system lists but gives no figures for.
- "{tool} is not installed", "{tool} is installed but can't be used", "{tool} failed", "{tool} timed out" and "{tool} returned nothing", when the reading depends on nvidia-smi or nvtop and it does not answer.

A line under the reason carries any further detail the tool gave.

### What's Busy

**What's Busy** lists the five programs using the most of the processor, busiest first.  Each shows its name, its share and the memory it holds.  The processes of one app bundle or one name count once.  VPinFE's own process is listed as "VPinFE".

On Linux and macOS a share counts a full core as 100, so a busy program that uses several cores can read well over 100.  On Windows it is a share of the whole machine, as in Task Manager.  A process owned by another user that the system will not let VPinFE read is left out.  The tile says "collecting" until it has measured, because the first reading of a program is always zero.

### Free Space

**Free Space** has one tile for each disk VPinFE writes to.  Three kinds of place are watched: your library folders, the configuration folder and the cache folder.  Places on the same disk share a tile, so one disk that holds all three shows one tile, not three.

The title of a tile says what is on that disk.  It reads **Library**, **Configuration** and **Cache**, joined with commas when a disk holds more than one, such as "Library, Configuration".  When you have several library folders and a disk holds just one of them, the title names it: "Library, {name}", so two disks do not both read **Library**.  Hover the title to see the path, and every other watched path on the same disk.

Under the title is a bar and a line such as "62% full - 148 GB free".  A disk that cannot be read says "cannot be read" in red.  A network share that has gone away shows up this way.

## Colors

A reading turns amber at 75% and red at 90%.  The number and the bars in its history take the color, so a climb toward the limit can be seen coming.

## The history

The tiles that draw a history show bars for the last ten minutes, one for each stretch of time, oldest on the left.  Until there are two readings a tile says "collecting" in place of the bars.

A thin line through the bars is a _mark_, and it shows where something started.  Hover it to read what it was and when.  Two kinds are marked.

- A job starting, such as a library scan, a media fill, an import or a recording, named by what it is or by the title it was given.  See [Jobs](Jobs).
- A table launching, which reads "Launched {name}" with the game's title.  A game marked private reads "Table launched" with no name, because whoever has the Console open is not necessarily meant to see what is being played.

A mark reads like "Launched {name}, {time}", with the time it happened.  The page draws the 24 newest marks that fall inside the window.  A bulk run can start many jobs close together, and the oldest of them drop off the page first.

## When a reading is missing

A computer VPinFE cannot measure shows a note in place of the processor, memory, program and disk tiles.  The Graphics Processor tiles stay, because they are read by other means.

- When the part VPinFE uses to read the processor and memory is not installed, the note says "psutil is not installed, so this device cannot report its processor or memory".
- For any other device that cannot report, it says "This device cannot report its readings."

If the readings fail while the page is open, the note says "Could not read this device", with the reason beneath it.  The page tries again on the next refresh, so a passing failure clears itself.

On Linux and Windows an NVIDIA card needs nvidia-smi, and on Linux nvtop reads cards VPinFE cannot read itself.  The row to set is under **Tools** in [Settings](Settings), and the link on the tile goes straight to it.

## Jobs people do here

To find what makes a table stutter, open **Metrics** on another device, start the table from there or from [The-Remote](The-Remote), and watch **Processor**, **Graphics Processor** and **Memory** while it plays.  A mark shows when it launched.

To see whether a scan or a media fill is what slowed things, start it and read the marks.  A job's mark sits on the same bars as the climb.

To see why a disk is full, read **Free Space**, and find the tile whose title names the folder.

To find out which program is using the processor with nothing running, read **What's Busy**.  Something other than VPinFE may be the answer.

## When something looks wrong

- Every tile says "collecting".  The page was just opened.  Wait a few readings.
- A history is short after a restart.  The readings are kept in memory and VPinFE starts a new set each time it runs.
- "Could not read this device".  VPinFE could not ask the computer for its figures.  Open [Logs](Logs) for the reason.
- The numbers are high with no table running.  Read **What's Busy**.  Something other than VPinFE is using the processor.
- A disk tile says "cannot be read".  The folder is gone or its drive is not there.  Check that a network share is mounted, and the folder's path in [Settings](Settings).
- A mark has no game name.  The game is private.
- A card shows a note and no number.  Read the reason on the tile and follow its link under **Tools** in [Settings](Settings).
- There is no processor temperature.  Only Linux reports it, and only where the computer has a sensor.
