# Jobs

A _job_ is work VPinFE does in the background and that can take a while: an import, a media fill, a library scan.  **Jobs** lists what has run on this device and how each went, and opens the report of any job that kept one.  Open it when you started something and want to know whether it finished, when something looks half done and you want to know what happened, or when you want to read what an import did.

<!-- SCREENSHOT jobs-page.png | the Jobs page with an import job open -->

The page reads the list again every two seconds, so a running job updates while you watch.  It has two parts: a bar across the top, and a grid under it.

## The bar

- **All outcomes** is a list.  Choose **Running**, **Done**, **Done with errors**, **Failed** or **Stopped** and the grid shows only the jobs that ended that way.  Choose **All outcomes** to see them all again.
- **Find** narrows the grid to the rows with what you type in any column.  The clear button at its end empties it.

The two combine with each other and with the filters in the column headers.

An empty list says "Nothing has run yet".  When the outcome you chose leaves no job, it says "Nothing matches".  **Find** and the header filters leave the grid empty with its own "No Rows To Show".  If the page cannot read the list, it says "Could not read the jobs" and gives the reason under it.  The page keeps asking, so it fills in once the list can be read.

## The grid

One row for each job, newest first.  The list holds up to the last 500 jobs.

| Column | What it holds | Filter |
|---|---|---|
| **What ran** | The kind of work, or the name a job gives itself.  It stays in view when you scroll sideways. | Text, "Contains" |
| **Started** | When the job began, in your time. | None |
| **Took** | How long it ran, or how long so far while it is running.  It reads "Under a second", "{seconds} s", "{minutes} min {seconds} s" or "{hours} h {minutes} min". | None |
| **Outcome** | How it went. | A tick-list of the five outcomes, each with a count |
| **Detail** | What went wrong, what it is doing now, or what it did.  It ends in a **View Report** link on a job that kept a report. | Text, "Contains" |

Hover a header for what its column holds.  The tooltip on **Outcome** lists the five outcomes with a line each.

Click a header to sort by it, and click again to turn the order around.  Drag a header to move the column and its edge to resize it.  Right-click a header for **Pin Left**, which keeps the column in view while the others scroll, and for **Hide Column**.  A pinned column gets **Unpin** in its place.  When there is no room beside the columns already pinned, **Pin Left** is dimmed and its tooltip says "Not enough room to pin this column".  The order, widths and pins are kept for next time, and a hide is not.

### Outcome

| Outcome | What it means |
|---|---|
| **Running** | In progress |
| **Done** | Finished |
| **Done with errors** | Finished, and some did not come across |
| **Failed** | An error stopped it |
| **Stopped** | Ended early, because you stopped it |

A job that finished with parts that did not come across counts as **Done with errors**, and one that you stopped counts as **Stopped**, even though both finished.

### Detail

What **Detail** says depends on the outcome.

- **Running**: the step it is on, such as "Downloading the DOF config".  Blank until the work reports one.
- **Failed**: the error, in plain words.
- Anything else: a line of counts for the kinds that write one, as the next section sets out.

## What the kinds are

| What ran | What it is | Detail when finished |
|---|---|---|
| **Import** | Bringing a library in.  [Importing-a-Library](Importing-a-Library) covers it. | "Made {made}, failed {failed}", with ", filled {filled}" after made when media was fetched too, and ", stopped with {left} left" at the end of one you stopped |
| Media fill | Fetching missing pictures and videos, or replacing them.  See [Filling-Media](Filling-Media). | "{count} games, {filled} filled, {unmatched} unmatched, {failed} failed", or "{count} games, {updated} replaced, {failed} failed" |
| Library scan | Reading the library folders again | "{count} games", with ", {new} new, {matched} matched" after it when the read found games it had not seen.  A scan of folders reads "{found} found, {missing} not found". |
| Spreadsheet download | Fetching the Virtual Pinball Spreadsheet's list | None |
| VPS count | Counting your games against the spreadsheet | None |
| Recording | Capturing media from a running game, as [Media](Media) describes | "Recorded {done} of {total}" |
| Turn media | Turning pictures or videos | "{count} games, {turned} turned, {skipped} skipped" |
| Table settings | Changing settings on several tables at once, as [Changing-Many-Tables](Changing-Many-Tables) describes | "{count} tables changed, {failed} not" |
| Send to device | Sending games to a mobile device, in [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) | "Sent {count} games to {device}" |
| Move backups | Moving your backups to another folder, from [Backing-Up-and-Moving](Backing-Up-and-Moving) | "{count} backups moved, {left} left in the old folder, {failed} failed" |
| Tool download | Fetching a tool that VPinFE uses, such as FFmpeg | "Version {version}" |
| Marks | Putting ratings, tags and other marks on a selection of games | "{count} written, {failed} not" |
| DOF config | Downloading the DOF config from the DOF Config Tool, when asked with **Check Now**.  A scheduled check runs without a job.  [DOF-and-Real-DMD](DOF-and-Real-DMD) covers it. | "DOF config updated", or "Already up to date" when the file did not change |

A count of one reads in the singular: "1 game", "1 table changed", "Sent 1 game to {device}".

A library scan can carry a name of its own where it was started by something specific, and then **What ran** shows that name in place of "Library scan":

- "Startup Library Read", when VPinFE reads the library as it starts.
- "Reload from Disk".
- "Auto-Match".
- "Table Script Fixes".
- "Upgrade Game Metadata" and "Restore Game Metadata".
- "Restore a Backup" and "Put Back a Backup".

An extension that runs work of its own appears under its name and the kind of work, joined by a dot and written as the extension gave it.  Library Importer's import has a word of its own and reads **Import**.

A DOF config download that fails says why, with "The DOF Config Tool did not accept your API key", "Could not reach the DOF Config Tool", "Could not write to the DOF config folder" or "Could not download the DOF config", and a line of detail can follow.

## One at a time

Most kinds run one at a time.  Starting a second of a kind already running is refused, not queued, and the notice says which it is:

| Kind | What the refusal says |
|---|---|
| Library scan | "The library is busy - try again when it finishes" |
| Media fill | "Media is already being fetched" |
| Recording | "A recording is already running" |
| Turn media | "Media is already being turned" |
| Move backups | "Backups are already being moved" |
| Table settings | "Settings are already being written to other tables" |
| Marks | "A selection is already being written" |
| Send to device | "Already sending games to a device" |
| VPS count | "Already counting what VPS lists" |
| Spreadsheet download | "The spreadsheet is being downloaded already" |
| Tool download | "FFmpeg is being downloaded already" |
| DOF config | "The DOF config is being downloaded already" |
| Anything else, including an import | "That is already running" |

Different kinds run side by side, with one exception.  A recording and a media fill do not: asking for a recording while media is being fetched says "Media is being fetched. Record when it has finished", and asking for a fill during a recording says "A recording is running".

## A job's report

An import keeps a report.  Its row ends with a **View Report** link in **Detail**, and the report opens three ways:

- Click **View Report** in the row.
- Double-click the row anywhere else.
- Right-click the row and choose **View Report**.  The menu opens with the job's name above it.

A job with no report has no link, a double-click does nothing, and a right-click opens no menu.

The report opens in a window titled with the job's name.  For an import it groups the games by what happened to them, and [Importing-a-Library](Importing-a-Library) explains how to settle each group.  In the footer, **Open in Its Own Tab** keeps the report beside the Console while you work through it, and its hint says "Keep it beside the Console while you work through it".  **Close** shuts the window.  The own-tab page is titled "{what} Report" in the browser, has no rail, and reads the library again whenever you come back to it, so it shows what the games you settled in the other tab have changed.

A long **Imported** group shows its first rows and a link reading "Show All {count} in Tables", which opens Tables on all of them.  A link in a report to a group that holds no games opens Tables with the notice "That report has no games in this group".

When a report cannot be opened, a notice says "Could not open the report" and gives the reason.  The own-tab page says the same at the top of an otherwise empty page.

The last 20 reports are kept.  Each is a row for every game in an import of a whole library, so the oldest go first.  A kept report comes back after VPinFE restarts, with its outcome and its **Detail** as they were.  Every other job is gone after a restart.

## On the rail

The rail does not need the Jobs page open to tell you about a job.

- _The running line._  At the foot of the rail, while a job runs, a line names what it is doing and the percent it has reached, as "{message} {percent}%".  It reads "Working" until the job reports a step.  "+{count} more" follows when others run too, and hovering it lists them.
- _Stop._  A job that can be stopped has **Stop** beside the line: an import, or a recording.  An import asks "Stop the import?" with "It stops after the game it is on.  What it has made so far stays."  A recording asks "Stop recording?" with "The game being recorded is thrown away.  What the run recorded before it stays."  Each confirms with **Stop**.  A stop that fails says "Couldn't stop it" with the reason.
- _A recording left waiting._  When no job is running and a recording run is paused, the line reads "Recording paused at {at} of {of}", or "Recording stopped at {at} of {of}", with **Resume** and **Discard**.  Hovering it says why.  A failure says "Couldn't resume recording" or "Couldn't discard the recording".
- _A failure._  When no job is running and one failed since the page opened, its line shows what the job said, or "Failed", and hovering it gives the error.  Opening **Jobs** clears it.
- _The Jobs entry._  It carries a count of the jobs that ended **Failed** or **Done with errors** since this browser last opened **Jobs**.  Its tooltip names up to three as "{what}, {outcome}", joined by semicolons, and says "{count} jobs to look at" past three.  Opening **Jobs** clears it.
- _An import that ends while you are elsewhere._  A notice says "Import finished", "Import finished - did not come across: {count}" or "Import stopped", with **View report** beside it.  You do not get it while the import's own dialog is open.

## Jobs people do here

To find out whether something finished, open **Jobs** and read the top row.  **Running** with a **Detail** that changes is working.

To find out why something failed, choose **Failed** under **All outcomes** and read **Detail**.

To see what an import did, double-click its row.

To find every job that ran a kind of work, type its name into **Find**.

To see only the jobs that need a look, tick **Failed** and **Done with errors** in the **Outcome** filter.

## When something looks wrong

- A job is **Running** and its **Detail** has not changed for a long time.  A send to a mobile device or a fetch from the network waits on the other side.  Check that the device is awake or the network is up, and see [Logs](Logs) for what VPinFE was doing.
- A job is gone.  The list holds the last 500 jobs, and only an import's report survives a restart.
- **Done with errors** and no report.  Read **Detail** for the count, then [Logs](Logs) for each record.
- A row has no **View Report** link.  Only an import keeps a report, and one past the last 20 has been cleared.
- "Could not read the jobs".  The reason is under it.  The page asks again every two seconds, so it comes back by itself once the reason is gone.
- An empty grid with a filter you did not set.  Check **All outcomes**, **Find** and the header filters.  "Nothing matches" means the outcome list is the cause.
- A refusal reading "That is already running".  The same kind of work is in progress.  Find it in the list and wait for it, or stop it from the rail.
