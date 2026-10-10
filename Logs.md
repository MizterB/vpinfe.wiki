# Logs

**Logs** shows what VPinFE has been doing, in order.  Open it when something did not work and you want to know why, or when a bug report asks for the log.

<!-- SCREENSHOT logs-page.png | the Logs page on Stream with a warning in view -->

Most people come here with one of three questions: "what went wrong?", "what did Visual Pinball say?" or "what do I attach to a report?"  Each is answered below.

Logs is under **System** in the rail, and every install has it, whatever features are switched on.  The title is "Logs" and the line under it reads "What VPinFE has been doing, in order".  A bar of controls sits across the top, and the records fill the rest of the page.

## What you are reading

The page shows the latest 500 records of one file.  A record is one thing that happened, and it has three parts:

- The time it was written, to the second.
- Its level, which is Debug, Info, Warning, Error or Critical.  Error and Critical records are red and Warning records are amber, so a problem stands out in a long page.
- Where it came from, which is the part of VPinFE that wrote it.  In Visual Pinball's log it is the function and line that wrote it instead.

The message is under that, in a fixed-width type so the columns line up.  A traceback is folded into the record that raised it, so the line that says what failed and the lines that say where stay together, and filtering by level never drops one half of an error.

The page reads the last 512 KB of the file and shows the newest 500 records that match what the bar asks for.  A log that has grown to its full 2 MB is therefore read from its last quarter.  To see all of it, download it.

## The bar

- The first selector picks the file: **VPinFE**, **VPinFE previous**, **VPinFE previous 2** and so on, or **Visual Pinball**.  Hover the selector to see the path of the file it names.
- The second selector picks the view, **Stream** or **Digest**.
- The third selector is **All levels**, which narrows the page to one level.
- **Find** keeps only the records that contain what you type.
- The button after those follows the file, or reads it again.
- The menu, with the tooltip **More**, holds the actions on the file.

### The file

VPinFE writes one log for each time it runs.  Each start begins a new file and sets the last one aside, and a run that writes 2 MB sets its file aside and starts another.  VPinFE keeps the current log and three earlier ones.  **VPinFE** is the current file, **VPinFE previous** is the one before it, and **VPinFE previous 2** and **VPinFE previous 3** are older still.  An earlier file is only listed once it exists, so a fresh install offers only **VPinFE**.  When you want what happened before a restart, choose one of the earlier files.

**Visual Pinball** is the log that Visual Pinball writes, beside the **Settings File** of the default launcher.  It is listed whenever that launcher names a settings file, and says "Nothing logged yet" until Visual Pinball has written one.  VPinFE starts the program and does not write this file, so what the program said about a table, a missing font or a script error is here and not in the VPinFE log.  **Clear the Log on Launch** on the launcher empties it before each table, so it covers only the last table played.  [Launchers](Launchers) covers both.

If the file you chose is gone, for example because VPinFE rotated it away, the page goes back to **VPinFE**.

### Stream and Digest

Both views read the same records.

**Stream** lists them in the order they were written, oldest at the top, each with its time, level and source and the whole message under it.  Choose it when the order matters or when you want a traceback in full.

**Digest** collapses repeats.  A computer can write one mistake four thousand times, and a list of four thousand rows hides that it is one.  Each row of the digest has:

- A count, such as "4012x" or "1x".
- The first line of the message.
- Beneath it, the source and when the record first and last happened, as "{source} - first {first}, last {last}".

Records count as the same when they share a source and the first line of their message, so a traceback that differs a little each time is still counted as one mistake.  A row takes the worst level any of its records reached, and its color follows that level, red for an error, amber for a warning.  The rows are sorted with the worst level first and then the most frequent, so what is wrong with this computer is at the top.  Above the rows a line says how many there are, such as "38 distinct in 500 records".

Digest shows the first line only.  When a row looks interesting, switch to **Stream** and use **Find** on that line to see the whole record.

The address of the page carries the Digest choice, as `log=digest`, so a link to the Digest opens the Digest.

### Levels

**All levels** holds the choices **Debug**, **Info**, **Warning** and **Error**.  A level shows only the records of that level, so **Warning** does not include the errors.  A Critical record is not a choice of its own, and it shows under **All levels**.

### Find

**Find** keeps the records whose message or source contains what you type, whatever its case.  It looks through the whole message, traceback included.  It applies when you press Enter and not as you type, so clearing the box needs Enter as well.  It narrows the records before the page counts 500, so a search shows the newest 500 matches in the last 512 KB, and not a search of what was already on the page.

### Following the file

The first button follows the file, so new records arrive as they are written.  The page reads again every two seconds while it is following.  While following, the button shows a colored play arrow and its tooltip says "Following. Click to stop."  Stopped, it shows a pause icon and says "Not following. Click to follow."  Stop it to read in peace.

The scroll keeps up with new records only while you are at the bottom of a Stream.  Scroll up and it leaves you where you are.  A Digest is not scrolled to the bottom.

Only a file that is still being written can be followed, which is the current VPinFE log and Visual Pinball's.  An earlier VPinFE file does not change, so it has a refresh button with the tooltip **Read it again** in the place of the follow button.

### The More menu

- **Wrap Long Lines**, which is on at first.  When it is on, the item reads **Stop Wrapping**.  With wrapping off, a long line keeps to one row and scrolls sideways.
- **Copy Path**, for the path of the file on disk.  It says "Copied", and where the browser refuses it opens the same window About does, which says "This browser will not let a page write to the clipboard".  [About](About) describes it.
- **Download**, to save the file.

**Copy Path** and **Download** appear once the page knows which file it is reading.  **Download** saves the whole file under its own name, as plain text, and not only the 500 records on screen.  A file larger than 32 MB is refused, and a download that fails says "Could not do that" with the reason under it.

## When there is nothing to show

- "Nothing logged yet" means the file is empty or does not exist.  It is what **Visual Pinball** shows before Visual Pinball has run.
- "Nothing matches" means **Find** or **All levels** leaves no record.
- "Could not read the log" means the file could not be read, and the reason sits under it.

## How much is written

Under **Settings > VPinFE > Logging**.  That page notes "How much VPinFE writes down. The records themselves are under Logs."

- **Log Verbosity** is how much VPinFE writes down, Debug, Info, Warning or Error.  It starts on Debug, so a bug report has the detail.  A higher level makes the file grow more slowly, so it holds more time.  It takes effect after VPinFE restarts.
- **Log to Terminal** also prints the records to the terminal VPinFE was started from.  It is on at first, and it takes effect after VPinFE restarts.

The level you pick here decides what is written.  The level on the page only decides what is shown, so a record that was never written cannot be found by turning **All levels** down.

## Jobs people do here

To send a bug report, pick **VPinFE**, choose **Download** and attach the file.  If the problem happened before the current file began, pick **VPinFE previous** and download that.  [About](About) holds the version and paths a report also asks for.

To find why a table did not start, pick **Visual Pinball** and read the end of the file.  Choose **Stream**, and keep the page following if you are about to start the table again.

To find the first thing that went wrong, choose **Digest**, pick **Warning** or **Error** under **All levels**, and read from the top.

To see everything about one failure, find its row in **Digest**, switch to **Stream** and type part of its first line into **Find**.

To read the run before the last restart, pick **VPinFE previous**.

To get a run in more detail, set **Log Verbosity** back to Debug if it was raised, restart VPinFE, repeat what went wrong and read the new file.

## When something looks wrong

- The page is empty.  Nothing is logged yet, or **Log Verbosity** is higher than what happened.
- It says "Nothing matches".  Clear **Find**, press Enter and set **All levels** back.
- New records stop arriving.  The follow button is stopped, or you are looking at an earlier file.
- The log is mostly one repeated line.  Choose **Digest**, find its row and see how often it happened.
- An error you saw is missing.  The page shows the last 512 KB of the file, and a busy log can push it out of that.  Download the file, or pick **VPinFE previous** if VPinFE restarted since.
- **Visual Pinball** is not in the selector.  No Visual Pinball X launcher is the default, or the default one names no **Settings File**.  Set it on [Launchers](Launchers).

[Jobs](Jobs) shows how each long piece of work ended, and [Metrics](Metrics) shows the load on this computer.
