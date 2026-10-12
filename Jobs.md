# Jobs

A _job_ is work VPinFE does in the background that can take a while: an import, a media fill, a library scan.  Open **Jobs** when you started something and want to know whether it finished, when something looks half done, or when you want to read what an import did.  It lists what has run on this device, how each went, and opens the report of any job that kept one.

![the Jobs page with an import job open](images/jobs-page.png)

The page reads the list again every two seconds, so a running job updates while you watch.

## The bar

- **All outcomes** is a list.  Choose **Running**, **Done**, **Done with errors**, **Failed** or **Stopped** and the grid shows only jobs that ended that way.  Choose **All outcomes** to see them all again.
- **Find** narrows the grid to the rows that contain what you type in any column.  The clear button at its end empties it.

The two combine with each other and with the filters in the column headers.

An empty list says "Nothing has run yet".  When the outcome you chose leaves no job, it says "Nothing matches".  **Find** and the header filters leave the grid empty with its own "No Rows To Show".  If the page cannot read the list, it says "Could not read the jobs" and gives the reason under it, and keeps asking, so it fills in once the list can be read.

## The grid

One row for each job, newest first, up to the last 500.

| Column | What it holds | Filter |
|---|---|---|
| **What ran** | The kind of work, or the name a job gives itself.  It stays in view when you scroll sideways. | Text, "Contains" |
| **Started** | When the job began, in your time | None |
| **Took** | How long it ran, or how long so far while it runs: "Under a second", "{seconds} s", "{minutes} min {seconds} s" or "{hours} h {minutes} min" | None |
| **Outcome** | How it went | A list of the five outcomes to check, each with a count |
| **Detail** | What went wrong, what it is doing now, or what it did.  It ends in a **View Report** link on a job that kept a report. | Text, "Contains" |

Hover a header for what its column holds.  The tooltip on **Outcome** lists the five outcomes with a line each.

Click a header to sort by it, and click again to turn the order around.  Drag a header to move the column and its edge to resize it.  Right-click a header for **Pin Left**, which keeps the column in view while the others scroll, and for **Hide Column**.  A pinned column gets **Unpin** in its place.  When there is no room beside the columns already pinned, **Pin Left** is gray and its tooltip says "Not enough room to pin this column".  Order, widths and pins are kept for next time.  A hidden column comes back.

### Outcome

| Outcome | What it means |
|---|---|
| **Running** | In progress |
| **Done** | Finished |
| **Done with errors** | Finished, and some did not come across |
| **Failed** | An error stopped it |
| **Stopped** | Ended early, because you stopped it |

### Detail

What **Detail** says depends on the outcome.  A running job shows the step it is on, such as "Downloading the DOF config", and stays blank until the work reports one.  A failed job shows the error in plain words.  Anything else shows a line of counts for the kinds that write one.

## What the kinds are

| What ran | What it is | Detail when finished |
|---|---|---|
| **Import** | Bringing a library in.  [Importing-a-Library](Importing-a-Library) covers it. | "Made {made}, failed {failed}", with ", filled {filled}" after made when media was fetched too, and ", stopped with {left} left" at the end of one you stopped |
| Media fill | Fetching missing pictures and videos, or replacing them.  See [Filling-Media](Filling-Media). | "{count} games, {filled} filled, {unmatched} unmatched, {failed} failed", or "{count} games, {updated} replaced, {failed} failed" |
| Library scan | Reading the library folders again | "{count} games", with ", {new} new, {matched} matched" after it when the read found games it had not seen.  A scan of folders reads "{found} found, {missing} not found". |
| Spreadsheet download | Fetching the Virtual Pinball Spreadsheet's list | None |
| Compare with VPS | Comparing your games against the spreadsheet, as [Discovery](Discovery) describes | None |
| Recording | Capturing media from a running game, as [Media](Media) describes | "Recorded {done} of {total}" |
| Turn media | Turning pictures or videos | "{count} games, {turned} turned, {skipped} skipped" |
| Table settings | Changing settings on several tables at once, as [Changing-Many-Tables](Changing-Many-Tables) describes | "{count} tables changed, {failed} not" |
| Send to device | Sending games to a mobile device, in [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) | "Sent {count} games to {device}" |
| Move backups | Moving your backups to another folder, from [Backing-Up-and-Moving](Backing-Up-and-Moving) | "{count} backups moved, {left} left in the old folder, {failed} failed" |
| Tool download | Fetching a tool that VPinFE uses, such as FFmpeg | "Version {version}" |
| Marks | Putting ratings, tags and other marks on a selection of games | "{count} written, {failed} not" |
| DOF config | Downloading the DOF config from the DOF Config Tool when you press **Check Now**.  A scheduled check runs without a job.  [DOF-and-Real-DMD](DOF-and-Real-DMD) covers it. | "DOF config updated", or "Already up to date" when the file did not change |

A count of one reads in the singular: "1 game", "1 table changed", "Sent 1 game to {device}".

A library scan started by something specific can carry a name of its own, and **What ran** shows that name in place of "Library scan":

- "Startup Library Read", when VPinFE reads the library as it starts.
- "Reload from Disk".
- "Auto-Match".
- "Table Script Fixes".
- "Upgrade Game Metadata" and "Restore Game Metadata".
- "Restore a Backup" and "Put Back a Backup".

An extension that runs work of its own appears under its name and the kind of work, joined by a dot.  Library Importer's import has a word of its own and reads **Import**.

A DOF config download that fails says why: "The DOF Config Tool did not accept your API key", "Could not reach the DOF Config Tool", "Could not write to the DOF config folder" or "Could not download the DOF config", and a line of detail can follow.

## One at a time

Most kinds run one at a time.  Starting a second of a kind already running is refused instead of queued, and the notice says which it is:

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
| Compare with VPS | "Already comparing the library with VPS" |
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

The report opens in a window titled with the job's name.  For an import it groups the games by what happened to them, and [Importing-a-Library](Importing-a-Library) explains how to settle each group.  In the footer, **Open in Its Own Tab** keeps the report beside the Console while you work through it.  **Close** shuts the window.  The own-tab page has no rail, and it reads the library again whenever you come back to it, so it shows what the games you settled in the other tab have changed.

A long **Imported** group shows its first rows and a link reading "Show All {count} in Tables", which opens Tables on all of them.  A link in a report to a group that holds no games opens Tables with the notice "That report has no games in this group".  When a report cannot be opened, a notice says "Could not open the report" and gives the reason.

The last 20 reports are kept.  Each is a row for every game in an import of a whole library, so the oldest go first.  A kept report comes back after VPinFE restarts, with its outcome and **Detail** as they were.  Every other job is gone after a restart.

## On the rail

The rail tells you about a job without the Jobs page open.

- _The running line._  At the foot of the rail, while a job runs, a line names what it is doing and the percent it has reached, as "{message} {percent}%".  It reads "Working" until the job reports a step.  "+{count} more" follows when others run too, and hovering it lists them.
- _Stop._  A job that can be stopped has **Stop** beside the line: an import, or a recording.  An import asks "Stop the import?" and says it stops after the game it is on, and what it has made so far stays.  A recording asks "Stop recording?" and says the game being recorded is thrown away, and what the run recorded before it stays.  Each confirms with **Stop**.  A stop that fails says "Couldn't stop it" with the reason.
- _A recording left waiting._  When no job is running and a recording run is paused, the line reads "Recording paused at {at} of {of}", or "Recording stopped at {at} of {of}", with **Resume** and **Discard**.  Hovering it says why.
- _A failure._  When no job is running and one failed since the page opened, its line shows what the job said, or "Failed", and hovering it gives the error.  Opening **Jobs** clears it.
- _The Jobs entry._  It carries a count of the jobs that ended **Failed** or **Done with errors** since this browser last opened **Jobs**.  Its tooltip names up to three as "{what}, {outcome}", and says "{count} jobs to look at" past three.  Opening **Jobs** clears it.
- _An import that ends while you are elsewhere._  A notice says "Import finished", "Import finished - did not come across: {count}" or "Import stopped", with **View report** beside it.  You do not get it while the import's own dialog is open.

## Finding things

- _Did it finish?_  Read the top row.  **Running** with a **Detail** that changes is working.
- _Why did it fail?_  Choose **Failed** under **All outcomes** and read **Detail**.
- _What did an import do?_  Double-click its row.
- _Every job of one kind._  Type its name into **Find**.
- _Only the jobs that need a look._  Check **Failed** and **Done with errors** in the **Outcome** filter.

## When something looks wrong

- A job is **Running** and its **Detail** has not changed for a long time.  A send to a mobile device or a fetch from the network waits on the other side.  Check that the device is awake or the network is up, and see [Logs](Logs).
- A job is gone.  The list holds the last 500 jobs, and only an import's report survives a restart.
- **Done with errors** and no report.  Read **Detail** for the count, then [Logs](Logs) for each record.
- A row has no **View Report** link.  Only an import keeps a report, and one past the last 20 has been cleared.
- An empty grid with a filter you did not set.  Check **All outcomes**, **Find** and the header filters.  "Nothing matches" means the outcome list is the cause.
- A refusal reading "That is already running".  The same kind of work is in progress.  Find it in the list and wait for it, or stop it from the rail.
