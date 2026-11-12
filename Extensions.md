# Extensions

An extension is an add-on for VPinFE: a feature someone wrote that plugs in, so it can be there for the players who want it and out of the way for everyone else.  Rating games alongside other players, for example, needs an online service, and not everyone wants that.  Importing your tables from the program you used before is something most people do once, if at all.

Two come with VPinFE.  Both are on from the start, and neither needs setting up.

- VPinPlay shows the games other players rate and play, under **Community** in the Manager, VPinFE's library and settings pages, so you can find something good to play next.  When you turn **Share** on for a player, VPinPlay sends that player's plays, ratings and high scores to its online service, and until then it sends nothing.  [Community](Community) and [Players](Players) cover it.
- Library Importer imports your library from PinballX, PinballY or PinUP Popper, or from a plain folder of tables, and shows you what it will do before it does anything.  [Importing a Library](Importing-a-Library) walks through it.

Those are the two so far.  You switch each one on or off on its own page, under **Extensions** in [Settings](Settings), and everything it added is removed when you switch it off.

The catch is that an extension runs inside VPinFE with the same access VPinFE has.  It can read and change files, start other programs and reach the internet.  So VPinFE asks first.  The two that come with VPinFE are part of the project, so they just run.  Any other extension stays off until you trust it, and before you do, VPinFE shows you what its author says it needs.  VPinFE cannot check that the extension sticks to that list, so add one only if you trust where it came from.

## What you will notice

| When you | You see | More |
|---|---|---|
| Open the Manager | A **Community** group in the menu down the left, with VPinPlay's list of games | [Community](Community) |
| Open a player | A VPinPlay section with the **Share** switch | [Players](Players) |
| Import a library | **Import a Library** on the Library Importer's page, and its progress under [Jobs](Jobs) | [Importing a Library](Importing-a-Library) |
| Remove one | Switch **Enabled** off on its page.  Everything it added is removed with it | [Switching one off and on](#switching-one-off-and-on) |
| Add an extension from someone else | Nothing, until you put it in a folder, restart VPinFE and trust it | [Adding an extension](#adding-an-extension) |

## Switching one off and on

Open **Extensions** in [Settings](Settings) and choose the extension.  **Enabled** is the first switch on its page.

- Switch it off and the extension stops at once.  Everything it added is removed with it: its list, its actions, its player sections.  Its entry in the Settings list reads **Off**, and it stays off through a restart.
- Switch it on and the extension starts at once.

To keep VPinPlay quiet without removing it, switch **Enabled** off.  What is sent for each player is set in [Players](Players).

## Adding an extension

An extension is a folder, so you add one by copying it in.  VPinFE treats a folder as an extension when it holds a file named `extension.json`.  Add only one from someone you trust.  [Security](Security) covers what VPinFE does guard.

1. Put the folder in the `extensions` folder inside your config folder.  [File Locations](File-Locations) says where that is on each system, and **Configuration** on [About](About) shows where yours is.
2. Restart VPinFE.  The extension's page appears under **Extensions** in [Settings](Settings).

It does not run yet.  A row under **Needs You** on [Overview](Overview) says the extension isn't running, and a click on it opens the extension's page.

### Trusting it

Every extension except the two that come with VPinFE is marked Unofficial, and stays off until you trust it.  Themes that do not come from the official VPinFE Theme List work the same way, as [Themes](Themes) describes.

1. Open its page.
   - A **Not Trusted** chip is beside the name, and a block under the header says the extension is waiting for you to trust it.
   - Its author and version are under the name, and **About** says where it came from.
2. Read **Reported Capabilities** in **About**, which [below](#reported-capabilities) explains.  Trust only an extension you are sure of.
3. Choose **Trust** on the page.  A window asks you to confirm.  It shows the extension's author, version, source and the folder VPinFE found it in, and the same list, headed **Reported Capabilities**.  **A Remote Can Open** lists anything it puts in front of a phone running [The Remote](The-Remote).
4. Choose **Trust** in the window.  The extension starts.

Trusting asks for a second code, a Confirm, when you are on another device, as [Confirming a Change](Confirming-a-Change) explains.  On the VPinFE device itself, the one VPinFE is installed on, it never asks.

After that, the chip beside the name reads **Unofficial**, as a reminder that the extension did not come with VPinFE.  A small gray shield is beside anything the extension added, such as its entry in the menu down the left of the Manager.  Point at the shield and it says the extension is unofficial and names it.  The two that come with VPinFE carry no shield.

## The details

### Updating, replacing and removing one

To update an extension, replace its folder with the new version and restart VPinFE.  If the new version asks for nothing more than the old one did, it keeps running.  If it asks for more, it stops and the block returns.  **Trust** then opens a window that says which version it updated from and to, names the author and lists only what is new, under **New Capabilities**.

To remove an extension, close VPinFE, delete its folder from `extensions` and start VPinFE.  Its page is removed.

To stop one without removing it, switch **Enabled** off on its page.

### What an extension can add

An extension can add any of these.  They show only while the extension is running, and they go when you switch it off.

| It can add | Where it shows |
|---|---|
| A page of its own | Under **Extensions** in [Settings](Settings), described next |
| A list or a page | In the menu down the left of the Manager.  A list shows its rows in a grid ([The Manager](The-Manager)).  Until you open a row, the pane beside the list says "Select a row".  The row's details open there, and a field saves when you leave it |
| Items for a game or table | At the end of its menu, under the extension's name.  If one could do harm, VPinFE asks you to confirm first |
| A group for a game or table | On its panel, with the extension's name and a small icon.  It fills in a moment after the panel opens, and is left out when the extension has nothing to show for that game |
| A section for a player | On the player's panel, such as VPinPlay's **Share** switch ([Players](Players)) |
| A row | Under **Needs You** on [Overview](Overview) |
| Progress | Under [Jobs](Jobs) |
| A page for a phone | On [The Remote](The-Remote) |
| A place to download files from | A source in the **Online** tab when you add or replace a file, and in Discovery.  A switch for it is under **Sources** on **Settings > Library > Discovery**, where a source an extension adds is listed too |

The two that come with VPinFE add none of the menu items, panel groups, **Needs You** rows or online sources.  An extension from someone else can.

### An extension's page

**Extensions** is the last group in the Settings list, with an entry for each extension in alphabetical order.  Two marks can appear on an entry:

- **Off** in the corner, when the extension is not running.  You may have switched it off, it may be waiting for the next restart or for you to trust it, or it may need a feature that is switched off.
- A warning mark, when the extension is **Failed** or **Stopped**.  Hover it for the reason.  The **Extensions** group carries the same mark while any entry under it has one.

A running extension has no mark.

The page's header gives the extension's name, its author and version, and a line about what it does.  A picture appears before the name: the author's own once you have trusted the extension, and a plain extension mark until then.  An extension that did not come with VPinFE carries a chip beside the name, **Not Trusted** until you trust it and **Unofficial** after.  If the extension cannot run, a block under the header says why (see [below](#when-an-extension-does-not-run)).

![the VPinPlay page under Settings > Extensions](images/extensions-page.png)

**About** comes next, and says where the extension comes from:

| Row | What it shows |
|---|---|
| **Home** | A web page the author keeps about it, as a link |
| **Source** | Where its code is kept, as a link.  A GitHub address reads as owner/repo |
| **Folder Path** | Where the extension is on the VPinFE device.  The two that come with VPinFE have none |
| **Reported Capabilities** | What its author says it uses, [below](#reported-capabilities) |
| **A Remote Can Open** | The pages it puts in front of a phone running [The Remote](The-Remote) |

An extension can have options of its own, such as the **Server** that VPinPlay talks to.  They are listed under **Settings**, after the **Enabled** switch, and each one saves when you leave it.  An option can be a switch, a list, a number, text or a path with a picker beside it.  A secret such as a password or a key is different: its field is always empty, and says whether a value is stored.  Type into it and leave to replace the value, leave it empty to keep it, or choose **Clear** to forget it, which asks first.

A running extension that offers buttons shows them under **Actions**.  **Import a Library** is one.  Hover a button for a line about what it does.  Pressing it opens a dialog that takes you through the steps, and says why when a step fails or the run does not start.

A run that takes time shows a progress bar and the step it is on, and also shows in [Jobs](Jobs).  **Close** is gray until the run finishes.  When it ends, the dialog shows:

- **What happened**, with the counts the extension reports, or a line saying it did not finish and why.
- Under the result, notes for you, what VPinFE already had and how it was matched, and anything that failed, each with its error.

[Importing a Library](Importing-a-Library) goes through the import step by step.

### Reported Capabilities

Check **Reported Capabilities** in **About** before you trust an extension.  It is one row of short phrases, the permissions the author wrote into the extension.  VPinFE does not check it, so it is the author's word and not a guarantee, and the page says so under the row.

Some phrases are about your games and your install:

| Phrase | What it lets the extension do |
|---|---|
| **Read Your Library** | Look at your games |
| **Add and Change Games** | Create games and change their records |
| **See Who Plays Here** | Read the players' names and initials |
| **See Actions** | Hear which named button you press, such as Take Picture or Back, but never the key or button itself |
| **Read Folders You Point It At** | Read folders you choose for it |
| **See Where Your Games Are Kept** | See where your library folders are |
| **Add Library Folders** | Add to the list of library folders |

The rest are about the VPinFE device:

| Phrase | What it lets the extension do |
|---|---|
| **Add a Page to the Manager** | Add its own page and buttons to the Manager |
| **Keep Its Own Settings** | Save its own options |
| **Reach the Internet** | Talk to servers outside your network |
| **Run Other Programs** | Start other programs on the VPinFE device |
| **Talk to USB Devices** | Use USB hardware.  If it cannot open a device, [Device Permissions](Device-Permissions) says what the device needs |
| **Read Files** | Read files on the VPinFE device |
| **Write Files** | Write files on the VPinFE device |
| **Install System Updates on This Device** | Look for system updates and install them.  VPinOS is the only system where this does anything |

The two that come with VPinFE ask for:

| Extension | Phrases |
|---|---|
| Library Importer | **Read Your Library**, **Add and Change Games**, **Read Folders You Point It At**, **See Where Your Games Are Kept**, **Add Library Folders**, **Add a Page to the Manager**, **Keep Its Own Settings**, **Read Files**, **Write Files** |
| VPinPlay | **Read Your Library**, **See Who Plays Here**, **Reach the Internet**, **Keep Its Own Settings**, **Add a Page to the Manager** |

### When an extension does not run

A block under the header says why, in plain words.

| Block | What it means |
|---|---|
| **Cannot run on this device** | The extension is fine.  A feature it needs is off on the VPinFE device, so its settings are hidden. |
| **Failed** | VPinFE found the extension and it would not load.  It stays failed until the cause is fixed and VPinFE restarts. |
| **Stopped** | The extension ran, and then something it owns broke.  It stays stopped until you switch **Enabled** off and on again, or restart VPinFE.  Either tries it again. |

A device that lacks a feature the extension needs says which one is off.  Choose **Open This Device**, switch the feature on there and restart VPinFE.  Library Importer needs the **Library** feature, which a new install has on.  [This Device](Settings-This-Device) covers features.

**Failed** usually says the log has the reason.  Open [Logs](Logs) and read the lines that name the extension.

**Stopped** says what it was doing when it broke, or that no reason was recorded.  [Logs](Logs) has the lines.

A broken extension takes only itself out.  The others and VPinFE keep running.

### When something looks wrong

- An extension is not in the list.  Check that its folder is in the `extensions` folder, that the folder holds an `extension.json`, and that you restarted VPinFE after adding it.
- It shows **Failed** with "Its manifest calls it {name}, so its folder has to be called that too".  Rename the folder to match the name in the message.
- Its settings are missing.  The extension is not running, so start with the block under the header.
- It shows **Failed**.  Open [Logs](Logs), choose **Warning** under **All levels** and read the lines that name it.
- It shows **Stopped**.  It broke once while running.  Switch **Enabled** off and on again, or restart VPinFE, to try it again, and read [Logs](Logs) if it stops again.
- **Enabled** is on and the extension is not running.  If the note under the switch says "Starts at the next restart", restart VPinFE.  If a block says it is waiting for you to trust it, trust it first.
- A feature the extension added is no longer in the Manager.  Look at the extension's entry in the Settings list.  It is switched off or not running.

## Making one

Anyone can write an extension.  It is Python code in a folder, and the repository's own documents are the reference.  [For Extension Authors](For-Extension-Authors) says where to start for each job.

## Less common cases

- A folder with the same name as an extension that comes with VPinFE does not take its place until you trust it.  The one that comes with VPinFE keeps running, and the block on your copy's page says a replacement is waiting for you to trust it.  Once you accept, your copy replaces it at the next restart.
- Removing an extension keeps your trust, its on or off switch and its saved options in the config folder, so putting the same extension back resumes where it was.
- An extension that adds web pages of its own and was off when VPinFE started waits for the next restart when you switch it on.  A note under the switch reads "Starts at the next restart" until then.  If the **Enabled** switch cannot be changed, the page says so and gives the reason.
- An extension's options show only while it is running, and until then a note says they show here while it is running.
- A permission VPinFE has no plain phrase for shows exactly as the extension wrote it.  An extension that asks for nothing has no **Reported Capabilities** row on its page, and the trust window lists None.
- **Home**, **A Remote Can Open** and the picture show only when the extension has them.  An extension whose manifest was refused shows no author, version, picture or **About** at all, only the reason it failed.
- An extension built for a different operating system does not appear in Settings.
- A **Failed** or **Stopped** extension does not appear under **Needs You**.  Look for its mark in the Settings list.
- Other **Failed** messages name something wrong in the extension's own files, such as a manifest that cannot be read.
  - Some mean the extension and this VPinFE do not match, and name the version each one expects.  Look for a newer version of the extension.
  - Otherwise send the exact message to the extension's author, who can look it up in [For Extension Authors](For-Extension-Authors#when-an-extension-fails-to-load).
