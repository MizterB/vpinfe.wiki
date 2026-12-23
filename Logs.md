# Logs

Open **Logs** when something did not work and you want to know why, or when a bug report asks for the log.  It shows what VPinFE has been doing, in order, and it is the first tab of **Logs & Metrics**, under **System** in the left menu of the [Manager](The-Manager), on every install.

![the Logs page on Stream, with the file, view and level selectors, Find and the follow button along the top](images/logs-page.png)

If you only want to send a report, pick **VPinFE** in the first selector, choose **Download** from the menu and attach the file.  [About](About) holds the version and paths a report also asks for.

## What you are reading

The page shows the newest 500 records of one file.  A record is one thing that happened, and it has three parts:

- The time it was written, to the second.
- Its level: Debug, Info, Warning, Error or Critical.  Error and Critical records are red and Warning records are amber, so a problem stands out in a long page.
- Where it came from, which is the part of VPinFE that wrote it.  In Visual Pinball's log it is the function and line that wrote it.

The message is under that, in a fixed-width type so the columns line up.  An error's trace, the steps that led to it, stays with its record, so filtering by level never drops half of an error.

The page reads the last 512 KB of the file.  A log that has grown to its full 2 MB is therefore read from its last quarter, and to see all of it you download it.

## The bar

- The first selector picks the file: **VPinFE**, **VPinFE previous**, **VPinFE previous 2** and so on, or **Visual Pinball**.  Hover it to see the path of the file it names.
- The second picks the view, **Stream** or **Digest**.
- The third is **All levels**, which narrows the page to one level.
- **Search this log** keeps only the records that contain what you type.
- The button after those follows the file, or reads it again.
- The menu, with the tooltip **More**, holds the actions on the file.

### The file

VPinFE starts a new log each time it runs, or once a log reaches 2 MB, and keeps the current log and three earlier ones.  **VPinFE** is the current file, **VPinFE previous** the one before it, and **VPinFE previous 2** and **VPinFE previous 3** are older still.  An earlier file is only listed once it exists, so a fresh install offers just **VPinFE**.  To read what happened before a restart, choose an earlier file.

**Visual Pinball** is the log Visual Pinball writes, beside the **Settings File** of the default launcher.  It is listed whenever that launcher names a settings file, and says "Nothing logged yet" until Visual Pinball has written one.  VPinFE only starts the program, so what it said about a table, a missing font or a script error is here and not in the VPinFE log.  **Clear the Log on Launch** on the launcher empties it before each table, so it covers only the last table played.  [Launchers](Launchers) covers both.

If the file you chose is missing, the page returns to **VPinFE**.

### Stream and Digest

**Stream** lists the records in the order they were written, oldest at the top, each with its time, level and source and the whole message under it.  Choose it when order matters or you want a traceback in full.

**Digest** collapses repeats.  A device can write one mistake four thousand times, and a list of four thousand rows hides that it is one.  Each row has a count such as "4012x", the first line of the message, and a line under it, "{source} - first {first}, last {last}".  Records count as the same when they share a source and the first line of their message, so a traceback that differs a little each time is still one mistake.

A row takes the worst level any of its records reached, and its color follows.  The rows are sorted worst level first and then most frequent, so what is wrong with this device is at the top.  Above them a line says how many there are, such as "38 distinct in 500 records".

Digest shows the first line only.  When a row looks interesting, switch to **Stream** and use **Search this log** on that line to see the whole record.

### Levels

**All levels** holds **Debug**, **Info**, **Warning** and **Error**.  A level shows only the records of that level, so **Warning** does not include the errors.  A Critical record has no choice of its own and shows under **All levels**.

### Find

**Search this log** keeps the records whose message or source contains what you type, whatever the case, and looks through the whole message, traceback included.  It applies when you press Enter, not as you type, so clearing the box needs Enter too.  A search covers the whole end of the log, not only what is on screen.

### Following the file

The first button follows the file, so new records arrive as they are written.  The page reads again every two seconds while it follows.  Click it to stop following and read in peace, and again to follow.

The scroll keeps up with new records only while you are at the bottom of a Stream.  Scroll up and it leaves you where you are.

Only a file still being written can be followed, which means the current VPinFE log and Visual Pinball's.  An earlier VPinFE file does not change, so it has a refresh button with the tooltip **Read it again** in place of the follow button.

### The More menu

- **Wrap Lines**, which is checked while it is on, and is on at first.  With wrapping off, a long line keeps to one row and scrolls sideways.
- **Copy Path**, for the path of the file on disk.  It says "Copied", and where the browser refuses it opens the same window About does.  [About](About) describes it.
- **Download**, to save the file.
- **Create Support Package**, which opens the same steps as [Getting Help](Getting-Help).

**Copy Path** and **Download** appear once the page knows which file it is reading.  **Download** saves the whole file under its own name as plain text, not only the 500 records on screen.  A file larger than 32 MB is refused, and a download that fails says "Could not do that" with the reason under it.

## When there is nothing to show

- "Nothing logged yet" means the file is empty or does not exist.  **Visual Pinball** shows it before Visual Pinball has run.
- "Nothing matches" means **Search this log** or **All levels** leaves no record.
- "Could not read the log" means the file could not be read, and the reason is under it.

## How much is written

**Settings > VPinFE > Logging** decides how much VPinFE writes down.  The records themselves are under Logs.

- **Log Verbosity** is Debug, Info, Warning or Error.  It starts on Debug, so a bug report has the detail.  A higher level makes the file grow more slowly, so it holds more time.  It takes effect after VPinFE restarts.
- **Log to Terminal** also prints the records to the terminal VPinFE was started from.  It is on at first and takes effect after a restart.

The level you pick here decides what is written.  The level on the page only decides what is shown, so a record that was never written cannot be found by turning **All levels** down.

## Finding things

- _Why a table did not start._  Pick **Visual Pinball**, choose **Stream** and read the end of the file.  Keep the page following if you are about to start the table again.
- _The first thing that went wrong._  Choose **Digest**, pick **Warning** or **Error** under **All levels**, and read from the top.
- _Everything about one failure._  Find its row in **Digest**, switch to **Stream** and type part of its first line into **Search this log**.
- _The run before the last restart._  Pick **VPinFE previous**.
- _More detail._  Set **Log Verbosity** back to Debug if you changed it from Debug, restart VPinFE, repeat what went wrong and read the new file.

## When something looks wrong

- The page is empty.  Nothing is logged yet, or **Log Verbosity** is higher than what happened.
- It says "Nothing matches".  Clear **Search this log**, press Enter and set **All levels** back.
- New records stop arriving.  The follow button is stopped, or you are looking at an earlier file.
- The log is mostly one repeated line.  Choose **Digest** and see how often it happened.
- An error you saw is missing.  The page shows the last 512 KB, and a busy log can push it out.  Download the file, or pick **VPinFE previous** if VPinFE restarted since.
- **Visual Pinball** is not in the selector.  No Visual Pinball X launcher is the default, or the default one names no **Settings File**.  Set it on [Launchers](Launchers).

[Jobs](Jobs) shows how each long piece of work ended, and [Metrics](Metrics) shows the load on this device.
