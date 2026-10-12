# About

Open **About** when you need to say which VPinFE this is and what it runs on.  It is the page to copy from when you report a bug, because half of what looks like a bug is VPinFE reading a different folder than the one you edited.  It is under **System** in the rail, and every install has it, whatever features are switched on.

![the About page](images/about-page.png)

Press **Copy** and paste the block into your bug report.

## What it lists

A fact VPinFE cannot read says **Unknown** instead of being left blank, so you never go looking for a gap.  The facts are read the first time the page is opened and again when you press **Refresh**.

**VPinFE**

- **Version** is the release.  A build run from source shows dev-local in place of a release number.
- **Build** is **Full**, **Slim**, **Source** or **Non-release**.  **Source** is VPinFE run from its code, and **Non-release** is a build that was not published.  A **Slim** build has no browser of its own, and a **Full** build has one.
- **Release target** is the platform this build was made for, such as linux-x64, linux-arm64 or win-x64, with -slim added for a slim build.  A source, non-release or macOS build says **Unknown**, because no release package was made for it.
- **Features** are the parts of the Console this install has switched on, named as **Settings** names them, such as Library, Frontend, Device Management and Overview.  You change them under **This Device** in [Settings](Settings).  When none is on it says **None**, because the part every install has is not counted.
- **Frontend theme** is the theme in use.

**Device**

- **Host** is the name of this computer.
- **Operating system** names the system and its version.
- **Architecture** is the processor family, such as arm64 or x86_64.
- **Windowing system** is the system that puts windows on the screen: Windows, Quartz on a Mac, and on Linux Wayland or X11.  It decides whether a screen grab works.  A Linux session that names neither says **Unknown**.
- Python is the version VPinFE runs on.
- **Graphics** is one line naming the card, and several cards are joined with commas.  When it cannot name one it gives the reason, and when there is none it says "Not reported".  [Metrics](Metrics) watches the card work.

**Browser**

The browser the frontend opens its windows in, with its **Name**, **Version** and **Path**.  VPinFE runs the browser to ask which build it is, and waits five seconds for an answer.  A browser that does not answer leaves **Version** at **Unknown**.  This is the browser that **Browser Program** on **Settings > Frontend > Browser** shows, whether you set it or VPinFE chose it.  "Not configured" means there is none, and then **Name** and **Path** both say so.

**Locations**

Where this install keeps its things:

- **Configuration** is VPinFE's own folder, the one your settings are saved in.
- **Settings file** names the file in that folder that holds them.
- **Log file** is the file VPinFE is writing its log to, which [Logs](Logs) reads.  It says "Not written yet" when there is none.
- **Library Folder** appears once for each library folder you have added, and says "Not set" when there are none.

[File-Locations](File-Locations) says what is in each.

A long path is cut short at the start so its end stays in view, and hovering it shows the whole path.  Each has a **Copy Path** button beside it, which copies that path alone and says "Copied".

## The three buttons

- **Copy** puts all of it on the clipboard in one block of plain text, which is everything a bug report asks for.  It pastes cleanly into a forum post, a chat or an issue.  It holds the host name and the paths of your folders, and a path can carry your account name, so read it before you post it where others can see.
- **What's New** shows what changed in this version and what it did to your files, the same notes you saw after an upgrade.  The next section describes it.
- **Refresh** reads the device again.  You need it only after something outside VPinFE changed, such as a new browser.

If the page cannot read the facts at all it says "Could not read this device", with the reason under it, and **Refresh** tries again.

### When the browser refuses to copy

A browser lets a page write to the clipboard only on an address it trusts, which means the computer itself or an HTTPS address.  Open the Console from another device by its plain network address and the copy may be refused.  VPinFE then tries a second method, and when that also fails it opens a window titled "This browser will not let a page write to the clipboard".  The window says "Press the usual copy shortcut - it is already selected" and holds the text selected and ready.  Press the usual shortcut for your system, then use **Close**.  **Copy Path** does the same.

## What's New

**What's New** opens a window titled "What's New".  It holds up to three parts, and a part with nothing in it is left out.  When more than one is left, a row of steps names them, **Next** moves to the following one and **Back** to the one before.  The last part ends with **Done**, and **Close** leaves at any point.  When the notes are longer than the window, "More below" says there is more to scroll to.

- **What changed** gives the release notes of this version, in sections, each entry with its area tag on the left, such as Core, Frontend or Themes.
- **What it did to your files** says what the update changed on disk.  Its rows are **Collection Order**, **Game Metadata** and **Last Played**, each with a sentence such as "{count} collections keep the order they were showing", "{count} games' metadata brought onto the current format" or "Now worked out from what you have played".  A line notes that "A game whose metadata was changed has the copy it had before beside it".
- **What needs you** lists a step an update asks you to take, each with its name and what to do.  It appears only when an update has one waiting.

From **About** it shows this version alone.  When this version has nothing to say, it says "Nothing to show for this version" and opens no window.  Opening it from here never marks anything as read.

The window also opens by itself on the first start after an update, with everything since the version you last read, under "Everything since {version}".  However you leave it, that update counts as read and it does not open again.  It stays shut on a source or non-release build, because those are not updates, and while [Setup](Setup) is waiting, because a new install has nothing to catch up on.

## Finding things

- _Report a bug._  Press **Copy**, paste the block into the report and attach the log from [Logs](Logs).
- _Which folder VPinFE is reading._  Look at **Configuration**, **Settings file** and **Library Folder** under **Locations**.
- _Tell someone where a folder is._  Press **Copy Path** beside it.
- _Whether the browser is the one you expect._  Read **Name**, **Version** and **Path** under **Browser**.
- _What an update did to your library._  Press **What's New** and read **What it did to your files**.

## When something looks wrong

- **Version** under **Browser** is **Unknown**.  The browser did not answer.  Check the **Path** under **Settings > Frontend > Browser**.
- **Name** and **Path** under **Browser** both say "Not configured".  No browser is set, and a slim build has none of its own.  [Settings](Settings) describes the **Browser** page.
- **Graphics** says it cannot report.  Read the reason it gives, and see [Metrics](Metrics) for what can read a card.
- **Windowing system** says **Unknown** on Linux.  The session names neither Wayland nor X11.
- **Library Folder** says "Not set".  No library folder has been added.  Add one under **Settings > Library > Folders**.
- A fact is out of date after you changed something.  Press **Refresh**.
- **Copy** does nothing.  Use the window that opens, or select the text on the page.
- **What's New** says "Nothing to show for this version".  This version has no notes to show.
