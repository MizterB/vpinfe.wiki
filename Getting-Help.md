# Getting Help

When something is not working and [Troubleshooting](Troubleshooting) did not fix it, the quickest way to an answer is to show people what VPinFE is doing.  A support package does that.  It is a small zip with your VPinFE version, what your device reports about itself and the recent log, with names and other private details already replaced.  Nothing is sent anywhere.  You choose where it goes.

Make one with **Create Support Package** on **About**, under **System** in the left menu of the [Manager](The-Manager).  The same button is in the menu on [Logs](Logs).

## Making a package

1. Open **About** and press **Create Support Package**.
2. **Include** has three switches: **Current Log**, **Previous Log** and **Settings**.  Most people leave all three on.  The previous log is where a crash is usually found.  Press **Next**.
3. **Privacy** lists what was replaced, by kind: **Home Folder**, **Device Name**, **Network Address** and so on.  A name keeps the same stand-in in every file, so a problem can still be followed.  Press **Next** when it looks right, or change it first:
   - **Hide Table Names** replaces every table name.
   - **Also Hide** replaces any word or phrase you type, wherever it appears.
   - **Inspect Everything** shows each file as it will be zipped, with every replaced value marked.  Hover a mark to see what it replaced.
     - You can search every file, remove any line of a log with **Remove Line** (it becomes a marker line, so the lines after it keep their numbers), or leave a whole log out with **Skip File**.
     - **Keep Line** leaves a line as it is, **Put Back {file}** includes a skipped file again, and **Restore {count} Removed Lines** puts every removed line back.
4. **Share** has the zip, its **Checksum** with **Copy Checksum** beside it, and the places to send it.  Press **Download** to save the zip, then use one of them.

The zip holds a README, a summary of VPinFE and your device, and the logs you left on.  Nothing waits on VPinFE afterward: the package is built for this window and goes when you close it.

## Where to send it

| Place | What to do |
| --- | --- |
| Discord | Press **Copy Summary**, then **Open Discord** to reach the vpinfe channel of the Virtual Pinball Chat server.  Paste the summary into your message and add the zip. |
| GitHub | Press **New Issue**.  A new issue opens with your version and system filled in.  Say what happened and add the zip. |
| A forum | Press **Copy as Markdown** to copy the whole summary for a post that shows Markdown. |

Both places open in a new tab, and neither receives anything until you post it.  The links carry your version and system and nothing else.

## What helps most

- What you did, what you expected and what happened instead.
- Whether it happens every time.
- The package made right after it happened, while the log still holds it.

## Less common cases

- A package over 10 MB says **Too large to package, turn a log off**.  Switch off **Previous Log** or **Current Log** on **Include** and press **Next** again.
- A section your device cannot report appears in the summary as "Not reported" with the reason, and the package says how many on the **Privacy** step.
