# Jobs

A _job_ is work VPinFE does in the background that can take a while: an import, a media fill, a library scan.  Open **Jobs** when you started something and want to know whether it finished, when something looks half done, or when you want to read what an import did.  It lists what has run on this device, how each went, and opens a panel for each job with what it did to each game, table or file.  It is under **System** in the left menu of the [Manager](The-Manager).

![the Jobs page with an import job open](images/jobs-page.png)

The page reads the list again every two seconds, so a running job updates while you watch.

## The bar

- **All outcomes** is a list.  Choose **Running**, **Done**, **Needs You**, **Done with Errors**, **Failed** or **Stopped** and the grid shows only jobs that ended that way.  Choose **All outcomes** to see them all again.
- **All jobs** is a list of the kinds of job the grid holds now, such as **Convert Media** or **Scan the Library**.  Choose one to see only that kind, and **All jobs** to see them all again.
- **Search jobs** narrows the grid to the rows that contain what you type in any column.  The clear button at its end empties it.

The two combine with each other and with the filters in the column headers.

An empty list means nothing has run, or your filters hide everything.  If the page cannot read the list, it says so and gives the reason, and keeps asking, so it fills in once the list can be read.

## The grid

One row for each job, newest first, up to the last 500, or as far back as **Keep Jobs For** reaches.

| Column | What it holds | Filter |
|---|---|---|
| **Job** | The kind of work, or the name a job gives itself.  It stays in view when you scroll sideways. | Text, "Contains" |
| **Target** | What the job ran on: a game's name, a table, a device, a tool or a collection, or "{name} and {count} more" for several | Text, "Contains" |
| **Started** | When the job began, in your time | None |
| **Duration** | How long it ran, or how long so far while it runs: "Under a second", "{seconds} s", "{minutes} min {seconds} s" or "{hours} h {minutes} min" | None |
| [**Outcome**](#outcome) | How it went | A list of the outcomes to check, each with a count |
| [**Detail**](#detail) | What went wrong, what it is doing now, or what it did | Text, "Contains" |

Hover a header for what its column holds.  The tooltip on **Outcome** lists the outcomes with a line each.

Click a header to sort by it, and click again to turn the order around.  Drag a header to move the column and its edge to resize it.  Right-click a header for **Pin Left**, which keeps the column in view while the others scroll, and for **Hide Column**.  A pinned column gets **Unpin** in its place.  When there is no room beside the columns already pinned, **Pin Left** is gray and its tooltip says "Not enough room to pin this column".  Order, widths and pins are kept for next time.  A hidden column returns.

### Outcome

| Outcome | What it means |
|---|---|
| **Running** | In progress |
| **Done** | Finished |
| **Needs You** | Finished, with something waiting on you |
| **Done with Errors** | Finished, and some parts failed |
| **Failed** | An error stopped it |
| **Stopped** | Ended early, because you stopped it |

### Detail

What **Detail** says depends on the outcome.  A running job shows the step it is on, such as "Downloading the DOF config", and stays blank until the work reports one.  A failed job shows the error in plain words.  Anything else shows a line of counts for the kinds that write one.

## What the kinds are

| Job | What it is | Detail when finished |
|---|---|---|
| **Import** | Importing a library.  [Importing a Library](Importing-a-Library) covers it. | How many games were made and how many failed, how many got media too, and how many were left when you stopped it |
| Fill In Missing Media | Downloading missing images and videos, or replacing them.  See [Filling Media](Filling-Media). | How many games, and how many were filled or replaced, left unmatched or failed |
| Scan the Library | Reading the library folders again | How many games, and how many are new or matched when the read found games it had not seen.  A scan of folders says how many were found and how many were not. |
| Download the VPS Database | Downloading the Virtual Pinball Spreadsheet's list | None |
| Compare the Library With VPS | Comparing your games against the spreadsheet, as [Discovery](Discovery) describes | None |
| Record Media From the Screens | Capturing media from a running game, as [Filling Media](Filling-Media) describes | How many were recorded out of the total |
| Rotate Images and Videos | Turning images or videos |
| Convert Media | Converting media files to a format the frontend plays, as [Converting Media](Converting-Media) describes | How many games, and how many were converted or skipped |
| Check Media for Changes | Looking for newer versions of the media your games hold | How many games were checked, how many have newer ones and how many could not be read | How many games, and how many were turned or skipped |
| Write Table Settings | Changing settings on several tables at once, as [Changing Many Tables](Changing-Many-Tables) describes | How many tables changed and how many did not |
| Send Games to a Device | Sending games to a mobile device, in [Playing on a Mobile Device](Playing-on-a-Mobile-Device) | How many games were sent, and to which device |
| Move Backups to a New Folder | Moving your backups to another folder, from [Backing Up and Moving](Backing-Up-and-Moving) | How many backups moved, how many are left in the old folder and how many failed |
| Download a Tool | Downloading a tool that VPinFE uses, such as FFmpeg | The version |
| Delete Old Pictures | Clearing out pictures by the limits under **Settings > Library > Automatic**.  It shows only when it deleted something.  [Pictures](Pictures) covers them. | How many were deleted |
| Save Ratings and Tags | Putting ratings, tags and other marks on a selection of games | How many were written and how many were not |
| Download the DOF Config | Downloading the DOF config from the DOF Config Tool when you press **Check Now**.  A scheduled check runs without a job.  [DOF and Real DMD](DOF-and-Real-DMD) covers it. | Whether the file was updated or was already up to date |

A library scan started by something specific can carry a name of its own, and **Job** shows that name in place of "Library scan":

- "Startup Library Read", when VPinFE reads the library as it starts.
- "Reload from Disk".
- "Auto-Match".
- "Upgrade Game Metadata" and "Restore Game Metadata".
- "Restore a Backup".

An extension that runs work of its own appears under its name and the kind of work, joined by a dot.  Library Importer's import has a word of its own and reads **Import**.

A DOF config download that fails says why: "The DOF Config Tool did not accept your API key", "Could not reach the DOF Config Tool", "Could not write to the DOF config folder" or "Could not download the DOF config", and a line of detail can follow.

## A job's panel

Click a row, or open a job's link, and a panel opens beside the grid.  The panel's title is the job and what it ran on.  It shows:

- **Outcome**, **Started**, **Duration** and, where it applies, **From**, the source of the files it worked on.
- **Started** says what began the job: you, or "automatically", "when VPinFE started", "on its schedule", "because a setting is on" naming the setting, or "after" another job.
- **Detail**, for a job that failed or finished with a line to say.
- While a job runs, what it is doing now, a progress bar and a **Stop** button where the job can be stopped.
- What the job did to each game, table or file, in groups: **Needs You**, **Failed**, **Done** and **Skipped**, each with a count.  A name opens the game, table or device it is, an item can carry a note or an error with **Details** to open it, and an item can offer a link of its own, such as one to fix a game.
- Where a later fill added media because of this job, a link to that fill.

An import shows its report in the panel instead, as the next section describes.

## One at a time

Most kinds run one at a time.  Starting a second of a kind already running is refused instead of queued, and the notice says what is running.  Different kinds run side by side, except a recording and a media fill, which wait for each other.

## An import's report

An import keeps a report, and its panel shows it.

For an import the panel groups the games by what happened to them, and [Importing a Library](Importing-a-Library) explains how to resolve each group.  Under the report, **Open in Its Own Tab** keeps it beside the Manager while you work through it.  The own-tab page has no left menu, and it reads the library again whenever you return to it, so it shows what the games you settled in the other tab have changed.

A long **Imported** group shows its first rows and a link reading "Show All {count} in Tables", which opens Tables on all of them.  A link in a report to a group that holds no games opens Tables with the notice "That report has no games in this group".  When a report cannot be opened, a notice says "Could not open the report" and gives the reason.

Jobs are kept for as long as **Keep Jobs For** says, under **Settings > Library > Automatic**: **1 Week**, **1 Month**, **3 Months** or **1 Year**.  The default is 1 Month.  Older jobs are removed.  A kept job is still there after VPinFE restarts, with its outcome and what it did as they were.

## In the left menu

The left menu tells you about a job without the Jobs page open.

- _The running line._  At the foot of the left menu, while a job runs, a line names what it is doing and the percent it has reached, as "{message} {percent}%".  It reads "Working" until the job reports a step.  "+{count} more" follows when others run too, and hovering it lists them.
- _Stop._  A job that can be stopped has **Stop** beside the line: an import, or a recording.
  - An import asks "Stop the import?" and says it stops after the game it is on, and what it has made so far stays.
  - A recording asks "Stop recording?" and says the game being recorded is discarded, and what the run recorded before it stays.
  - Each confirms with **Stop**.  A stop that fails says "Couldn't stop it" with the reason.
- _A recording left waiting._  When no job is running and a recording run is paused, the line reads "Recording paused at {at} of {of}", or "Recording stopped at {at} of {of}", with **Resume** and **Discard**.  Hovering it says why.
- _A failure._  When no job is running and one failed since the page opened, its line shows what the job said, or "Failed", and hovering it gives the error.  Opening **Jobs** clears it.
- _The Jobs entry._  It carries a count of the jobs that ended **Failed** or **Done with Errors** since this browser last opened **Jobs**.  Hover it to see the first few.  Opening **Jobs** clears it.
- _An import that ends while you are elsewhere._  A notice says "Import finished", "Import finished - not imported: {count}" or "Import stopped", with **View report** beside it.  You do not get it while the import's own dialog is open.

## Finding things

- _Did it finish?_  Read the top row.  **Running** with a **Detail** that changes is working.
- _Why did it fail?_  Choose **Failed** under **All outcomes** and read **Detail**, or open the job's panel.
- _What did an import do?_  Click its row.
- _Every job of one kind._  Choose it under **All jobs**, or type its name into **Search jobs**.
- _Only the jobs that need review._  Check **Needs You**, **Failed** and **Done with Errors** in the **Outcome** filter.

## When something looks wrong

- A job is **Running** and its **Detail** has not changed for a long time.  A send to a mobile device or a download from the network waits on the other side.  Check that the device is awake or the network is up, and see [Logs](Logs).
- A job is no longer listed.  The list holds the last 500 jobs, and none older than **Keep Jobs For**.
- **Done with Errors** and nothing under it.  Read **Detail** for the count, then [Logs](Logs) for each record.
- An empty grid with a filter you did not set.  Check **All outcomes**, **All jobs**, **Search jobs** and the header filters. 
- A refusal reading "That is already running".  The same kind of work is in progress.  Find it in the list and wait for it, or stop it from the left menu.
