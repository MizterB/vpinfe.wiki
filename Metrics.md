# Metrics

Open **Metrics** when a table stutters, the machine feels slow or a disk is filling up.  It shows what this device is doing right now: how busy the processor and graphics card are, how much memory is in use, which programs use the most, and how full your disks are.  It also tells you whether a scan, a media fill or a launch is what made the load climb.

![the Metrics page](images/metrics-page.png)

The page reports on the machine that runs VPinFE, not the one holding the browser.  Open it from a laptop and you see the cabinet's readings.  Nothing on it is a control.  The tiles refresh every two seconds, and the Processor, Memory and Graphics Processor tiles show the last ten minutes beneath the number.

Nothing is measured while nobody is looking, so the history is made of the times someone had the page open.  Leave it open while you play and it has something to show afterward.  The readings live in memory and start over when VPinFE restarts.

## The tiles

A tile with no reading shows a dash.

### Processor

**Processor** is how busy the whole processor is.  The detail line gives its temperature where the computer reports one, then the load average for the last one, five and fifteen minutes, written like "load 1.2, 1.1, 0.9".  Temperature is only read on Linux, and only where the computer has a sensor.  Windows has no load average, so that part is left out there.

### Memory

**Memory** is the share of memory in use, with a line such as "9.8 GB of 16 GB".

### Graphics Processor

A computer with a graphics card gets a **Graphics Processor** tile for each card.  Two cards mean two tiles, never an average, since an average of two cards describes neither.  The card's name sits under the title and the number is labeled **Busy**.

Two detail lines follow, and anything the card does not report is left out:

- What the card holds: memory in use of the total, and its temperature.  A card that shares the computer's memory has no total of its own and says "Memory {used} in use".
- What it is using: power, clock speed and fan, such as "45 W, 1800 MHz, fan 40%".

Hover the name to see the whole of it and which source took the reading.

When VPinFE cannot read a card, its tile says why in place of the numbers:

| What it says | When |
|---|---|
| "No graphics card found" | The computer reports none |
| "Graphics cards are not read on {system}" | VPinFE has no reader for that system |
| "This card cannot be read" | The system lists the card and gives no figures for it |
| "{tool} is not installed" | The reading needs nvidia-smi or nvtop and it is missing |

Where a tool would fix it, a link beneath the reason goes to its row under **Tools** in [Settings](Settings).  NVIDIA cards on Linux and Windows are read with nvidia-smi, and on Linux nvtop reads cards VPinFE cannot read itself.  The same tile can also say "{tool} is installed but can't be used", "{tool} failed", "{tool} timed out" or "{tool} returned nothing", with any further detail the tool gave on the line below.

### What's Busy

**What's Busy** lists the five programs using the most processor, busiest first, each with its share and the memory it holds.  One app that runs several processes counts once.  VPinFE itself is listed as "VPinFE".

On Linux and macOS a full core counts as 100, so a program using several cores can read well over 100.  On Windows it is a share of the whole machine, as in Task Manager.  A process owned by another user that the system will not let VPinFE read is left out.  The tile says "collecting" until it has a second reading to compare.

### Free Space

**Free Space** has a tile for each disk VPinFE writes to.  It watches your library folders, the configuration folder and the cache folder, and places on the same disk share a tile.  The title says what is on the disk: **Library**, **Configuration** and **Cache**, joined by commas when a disk holds more than one.  If you have several library folders and a disk holds just one, the title names it, as "Library, {name}".  Hover the title to see the paths.

Under the title a bar and a line such as "62% full - 148 GB free" say how much room is left.  A disk that cannot be read says "cannot be read" in red.  A network share that has gone away shows up this way.

## Colors

A reading turns amber at 75% and red at 90%, and so do the bars in its history, so a climb can be seen coming.

## Marks

A thin line through the bars is a _mark_, and it shows where something started.  Hover it to read what it was and when.  Two kinds are marked:

- A job starting, such as a library scan, a media fill, an import or a recording.  [Jobs](Jobs) lists them.
- A table launching, which reads "Launched {name}" with the game's title.  A private game reads "Table launched" with no name, because whoever has the Console open is not necessarily meant to see what is being played.

The page keeps the 24 newest marks inside the window.  A bulk run can start many jobs close together, and the oldest of them drop off first.  Until there are two readings a tile says "collecting" in place of the bars.

## Finding things

- _A table stutters._  Open **Metrics** on another device, start the table from there or from [The-Remote](The-Remote), and watch **Processor**, **Graphics Processor** and **Memory** while it plays.  A mark shows when it launched.
- _A scan or media fill slowed things down._  Start it and read the marks.  A job's mark sits on the same bars as the climb.
- _A disk is full._  Read **Free Space** and find the tile whose title names the folder.
- _The processor is busy with nothing running._  Read **What's Busy**.  Something other than VPinFE may be the answer.

## When a reading is missing

A computer VPinFE cannot measure shows a note in place of the processor, memory, program and disk tiles.  The Graphics Processor tiles stay, since they are read by other means.  The note says "psutil is not installed, so this device cannot report its processor or memory" when the part that reads those is missing, and "This device cannot report its readings." for any other machine.  If readings fail while the page is open, it says "Could not read this device" with the reason beneath, and tries again on the next refresh.

## When something looks wrong

- Every tile says "collecting".  The page was just opened.  Wait a few readings.
- The history is short after a restart.  VPinFE starts a new set each time it runs.
- "Could not read this device".  Open [Logs](Logs) for the reason.
- The numbers are high with no table running.  Read **What's Busy**.
- A disk tile says "cannot be read".  The folder is gone or its drive is not there.  Check that a network share is mounted, and the folder's path in [Settings](Settings).
- A mark has no game name.  The game is private.
- A card shows a note and no number.  Follow the link on its tile to **Tools** in [Settings](Settings).
- There is no processor temperature.  Only Linux reports it, and only where there is a sensor.
