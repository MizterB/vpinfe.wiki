# Extensions

An extension is an add-on for VPinFE: a feature someone wrote that plugs in, so it can be there for the players who want it and out of the way for everyone else.  Rating games alongside other players, for example, needs an online service, and not everyone wants that.  Importing your tables from the program you used before is something most people do once, if at all.

<!-- confirm: the three media extensions come with VPinFE per the media sources plan, but their repositories and Extension List entries are not published yet.  Check this wording against what lands. -->
Four come with VPinFE, and everything else is something you add.

- Library Importer comes with VPinFE and is on from the start.  It imports your library from PinballX, PinballY or PinUP Popper, or from a plain folder of tables, and shows you what it will do before it does anything.  [Importing a Library](Importing-a-Library) walks through it.
- VPinMediaDB, VPXMedia and Media Folders come with VPinFE as well.  They are the places media comes from, and **Settings > Library > Media** lists them in order.  [Filling Media](Filling-Media#where-media-comes-from) describes each.
- VPinPlay is an extension you install when you want it.  It shows the games other players rate and play, under **Community** in the Manager, VPinFE's library and settings pages.  When you turn **Share** on for a player, VPinPlay sends that player's plays, ratings and high scores to its online service, and until then it sends nothing.  [Community](Community) and [Players](Players) cover it.
- The VPinFE team keeps a list of extensions it stands behind, the Extension List.  **System > Extensions** shows what is on it, and installs, updates and removes them for you.

The catch is that an extension runs inside VPinFE with the same access VPinFE has.  It can read and change files, start other programs and reach the internet.  So VPinFE asks first.  An extension on the Extension List is the VPinFE team's own, so it just runs.  An extension from anywhere else stays off until you trust it, and before you do, VPinFE shows you what its author says it needs.  VPinFE cannot check that the extension sticks to that list, so add one only if you trust where it came from.

## What you will notice

| When you | You see | More |
|---|---|---|
| Open **System > Extensions** | Every extension you have or could install, with its status | [The Extensions page](#the-extensions-page) |
| Open the + on Games or Tables | **Import a Library**, which Library Importer adds | [Importing a Library](Importing-a-Library) |
| Install VPinPlay | A **Community** group in the menu down the left, and a VPinPlay section on each player | [Community](Community), [Players](Players) |
| Open Overview | A row under **Needs You** when an extension has an update, was changed, left the list, or is waiting for its dependencies | [Overview](Overview) |
| Add an extension from someone else | Nothing, until you put it in a folder, restart VPinFE and trust it | [Adding one from somewhere else](#adding-one-from-somewhere-else) |

## The extensions page

**System > Extensions** lists every extension you have or could have, the ones running first.  Each row has a **Name** with its author under it, a **Status**, a **Trust** value, a **Version** and when it was **Last Updated**.  A **Repository** column is there too, hidden until you choose it from the column list.

The **View** list narrows the grid to **Everything**, **Installed**, **Updates** or **Available**.  A search box filters by name.

**Check for Updates**, the refresh button beside the count, asks the Extension List for what is new, and the line beside it says when it last did: "Checked 4 minutes ago".  If it cannot reach the list, it says so and the page keeps what it already knew.

**Status** says where an extension stands on this device.

| Status | What it means |
|---|---|
| **On** | It is running |
| **Update Available** | A newer version is listed |
| **Off** | It is installed and switched off |
| **Failed** | It could not start |
| **Changed** | One of its files changed since VPinFE installed it, so it stays off |
| **Not Trusted** | It is installed and waiting for you to trust it |
| **Not Installed** | It is on the Extension List and not on this device |

**Trust** says whether VPinFE stands behind it.

| Trust | What it means |
|---|---|
| **Official** | It comes with VPinFE, or it is from the Extension List |
| **Unofficial** | It is from your extensions folder, which VPinFE cannot check |
| **Unofficial Copy** | It uses the name of an official extension, but it is not that one |

Select a row to open its panel beside the grid.  Select several rows and the menu at the top of the grid acts on all of them.

## Installing one from the list

Choose **Available** in **View** and select the extension.  **Install** in its menu adds it from the Extension List, and it starts the next time VPinFE starts.  You do not copy any files.

Press **Check for Updates** first if you want the newest list.

Some extensions need extra Python libraries, which the extension calls its dependencies.  The panel shows **Waiting for its dependencies** until the device has them.  Press **Get Its Dependencies**, which downloads them from pypi.org and then starts the extension.  **Got its dependencies** appears when it is done, and **Could not get its dependencies** says it was not.  An extension that is on but cannot start for this reason also shows under **Needs You**.

## Adding one from somewhere else

An extension from outside the list is a folder, so you add one by copying it in.  VPinFE treats a folder as an extension when it holds a file named `extension.json`.  Add only one from someone you trust.  [Security](Security) covers what VPinFE does guard.

1. Put the folder in the `extensions` folder inside your config folder.  [File Locations](File-Locations) says where that is on each system, and **Configuration** on [About](About) shows where yours is.
2. Restart VPinFE.  The extension appears on **System > Extensions** with **Unofficial** in **Trust** and **Not Trusted** in **Status**.

It does not run yet.

### Trusting it

1. Select it.  A **Not Trusted** chip is beside the name, and the panel says it is waiting for you to trust it.
2. Read **What It Can Do** on its panel, which [below](#what-it-can-do) explains.  Trust only an extension you are sure of.
3. Choose **Trust** on the panel.  The **Trust an Unofficial Extension?** window opens.  It says the VPinFE team did not make it and cannot check what it does, and lists what its author says it needs, and any dependencies it will download.
4. Tick **I understand the VPinFE team won't support this setup while it's on**, then press **Trust and Turn On**.  The extension starts.

Trusting asks for a second code, a Confirm, when you are on another device, as [Confirming a Change](Confirming-a-Change) explains.  On the VPinFE device itself, the one VPinFE is installed on, it never asks.

After that, the chip beside the name reads **Unofficial**, as a reminder that it is not the VPinFE team's.  A small gray shield is beside anything the extension added, such as its entry in the menu down the left of the Manager.  Point at the shield and it says the extension is unofficial and names it.

## Switching one off and on

Select the extension.  **Enabled** is the first switch on its **Details**.  Switch it off and the extension stops at once, and everything it added is removed with it: its list, its actions, its player sections.  Its **Status** reads **Off**, and it stays off through a restart.  Switch it on and it starts.

To keep VPinPlay quiet without uninstalling it, switch **Enabled** off.  What is sent for each player is set in [Players](Players).

## Updating

**Check for Updates** on the extension's own **Details** asks for that one extension, and the one beside the grid asks the Extension List for all of them.  An extension with a newer version listed reads **Update Available**.  Choose **Update** in its menu.  The new version runs from the next restart, and its settings are kept.

If the new version asks for more than the old one did, VPinFE asks again before it uses it, and lists only what is new.

Extensions that came with VPinFE, which are Library Importer, VPinMediaDB, VPXMedia and Media Folders, update the same way, on their own and without waiting for a VPinFE release.  The one running is always the newer of the two, so a VPinFE update never takes you back a version.

An update that does not work out has two ways back, both in the menu:

- **Use the Version That Came with VPinFE** removes the update from an extension that came with VPinFE.  It asks first, the button is **Use It**, and its settings stay.
- **Use the Previous Version** puts back the version you updated from, until the next update.  It asks first, the button is **Go Back**, and its settings stay.

**Reinstall** puts back the files an extension came with from the Extension List.  Use it for an extension that reads **Changed**.

### An extension that is not on the list

An unofficial extension you added can also be updated from its author's repository, but only when you ask.  Open its **Details** and press **Check for Updates**.  VPinFE reads the repository named in the extension's **Source Code** link, on GitHub or on a Forgejo site such as Codeberg, and looks at its latest published release.  It never updates on its own and never raises an update on its own page of the Manager.

The **Updates** row says what it found.

| It says | What it means |
|---|---|
| **Up to date** | There is nothing newer |
| Update To and a version | A newer release is published.  **Update** opens a confirmation first |
| **No releases** | The repository has no published releases |
| **No updates from {host}** | VPinFE reads releases from GitHub and Forgejo sites only |
| **Could not reach {host}** | The repository did not answer.  Check again later |
| **Updated with Git** | The folder is kept with Git, so VPinFE leaves updating it to Git |

The confirmation is **Update {name}?**, and it says the version comes from the author's repository, not the VPinFE team.  It says if the repository has moved, and if the new version needs more than the old one did or adds libraries.  If it asks for more, the window carries the tick, and the button reads **Trust and Update**.  Otherwise it reads **Update**.  **What's New** opens the author's release page.

## Removing one

**Uninstall** in the menu of an extension you installed from the list asks first and deletes its files and settings.  You can install it again from the list.  The extensions that come with VPinFE have no Uninstall, so switch one off with **Enabled** if you do not use it.

To remove one you added from a folder, close VPinFE, delete its folder from `extensions` and start VPinFE.

## An extension's panel

Select an extension to open its panel.  It has up to three entries.

**Details** gives the extension's description and then:

| Row | What it shows |
|---|---|
| **Enabled** | The on and off switch |
| **Updates** | **Up to date**, or what is new, with **Check for Updates** |
| **Trust** | **Comes with VPinFE**, **On the VPinFE Extension List**, **From your extensions folder** and the other ways it can have got here, such as **Changed since it was installed** |
| **Version** | The version running |
| **Author** | Who wrote it |
| **Links** | **Help** opens its readme, and **Source Code** opens its repository |
| **Last Updated** | When the author last changed the release you would get |

**Actions** lists what the extension can do for you, each with a line about it and where else it shows.  Library Importer's is **Import a Library**, which is also in + on Games and on Tables.  An extension can put an action in the + of Games, Tables, Media or Assets, and in a game's or table's menu, so look there too.  An action that could do harm asks you to confirm first.

**Settings** holds the options an extension keeps for itself, such as the **Server** that VPinPlay talks to.  They show while the extension is running, and each one saves when you leave it.  A secret such as a password or a key is different: its field is always empty, and says whether a value is stored.  Type into it and leave to replace the value, leave it empty to keep it, or choose **Clear** to forget it, which asks first.

A running extension that works over time shows a progress bar and the step it is on, and also shows in [Jobs](Jobs).

![Library Importer's panel on System > Extensions](images/extensions-page.png)

### What it can do

**What It Can Do** is a few short lines the author wrote into the extension, grouped by what they touch.  For an unofficial extension, read it before you trust it.  VPinFE does not check it, so it is the author's word and not a guarantee, and the panel says so.

| Group | Lines you may see |
|---|---|
| **Your Files** | Reads folders you point it at, reads files, writes files |
| **Your Library** | Reads it, adds and changes games, sees where your games are kept |
| **Players** | Sees who plays here |
| **The Internet** | Sends and receives data |
| **VPinFE** | Adds library folders, adds to the Manager, keeps its own settings |

A group the extension does not use is left out.  For example:

- Library Importer reads folders you point it at, reads and writes files, reads your library, adds and changes games, sees where they are kept, adds library folders, adds to the Manager and keeps its own settings.
- VPinPlay uses the internet, reads your library, sees who plays here, keeps its own settings and adds to the Manager.

An extension can also ask for more.  It can ask to:

- See the buttons you press by name, such as Take Picture or Back, but never the key or button itself.
- Talk to USB devices.
- Run other programs.
- Install system updates on VPinOS.

If one cannot open a USB device, [Device Permissions](Device-Permissions) says what the device needs.  A permission VPinFE has no plain phrase for shows exactly as the extension wrote it.

## What an extension can add

An extension can add any of these.  They show only while the extension is running, and they go when you switch it off.

| It can add | Where it shows |
|---|---|
| An action | In the + of Games, Tables, Media or Assets, and in a game's or table's menu, under the extension's name |
| A list or a page | In the menu down the left of the Manager.  A list shows its rows in a grid ([The Manager](The-Manager)) |
| A group for a game or table | On its panel, with the extension's name and a small icon.  It is left out when the extension has nothing to show for that game |
| A section for a player | On the player's panel, such as VPinPlay's **Share** switch ([Players](Players)) |
| A row | Under **Needs You** on [Overview](Overview) |
| Progress | Under [Jobs](Jobs) |
| A page for a phone | On [The Remote](The-Remote) |
| A kind of media VPinFE has no slot for | With a game's other media |
| A place to download files from | A source in the **Online** tab when you add or replace a file, and in Discovery.  A switch for it is under **Sources** on **Settings > Library > Discovery** |

Library Importer adds one action and nothing else.  VPinPlay adds its list and its player section.

## When an extension does not run

Select it.  The panel says why, in plain words.

| It says | What it means |
|---|---|
| **Cannot run on this device** | The extension is fine.  A feature it needs is off on the VPinFE device, so its settings are hidden |
| **Failed** | VPinFE found the extension and it would not load.  It stays failed until the cause is fixed and VPinFE restarts |
| **Waiting for you to trust it** | It is not from VPinFE, so it stays stopped until you trust it |
| **Changed** | One of its files changed since VPinFE installed it, so it counts as unofficial and stays off.  **Reinstall** puts the files back |
| **Waiting for its dependencies** | It needs libraries this device does not have yet.  **Get Its Dependencies** gets them |

A device that lacks a feature the extension needs says which one is off.  Choose **Open This Device**, switch the feature on there and restart VPinFE.  Library Importer needs the **Library** feature, which a new install has on.  [This Device](Settings-This-Device) covers features.

**Failed** usually says the log has the reason.  Open [Logs](Logs) and read the lines that name the extension.  A broken extension takes only itself out, so the others and VPinFE keep running.

### When something looks wrong

- An extension you copied in is not in the list.  Check that its folder is in the `extensions` folder, that the folder holds an `extension.json`, and that you restarted VPinFE after adding it.
- It shows **Failed** with "Its manifest calls it {name}, so its folder has to be called that too".  Rename the folder to match the name in the message.
- It shows **Failed** and the message does not say why.  Open [Logs](Logs), choose **Warning** under **All levels** and read the lines that name it.
- **Enabled** is on and the extension is not running.  If the panel says it is waiting for you to trust it, trust it first.  If it says it is waiting for its dependencies, press **Get Its Dependencies**.
- **Could not check the Extension List** appears.  VPinFE could not reach it.  Check again later, and the extensions you have keep running.
- A feature the extension added is no longer in the Manager.  Look at its **Status**.  It is switched off or not running.

## Making one

Anyone can write an extension.  It is Python code in a folder, and the repository's own documents are the reference.  [For Extension Authors](For-Extension-Authors) says where to start for each job.  An extension can name the libraries it needs, publish releases that people update to from the panel, and carry a readme and help that **Help** opens.

## Less common cases

- A folder with the same name as an extension on the list does not take its place until you trust it.  The listed one keeps running, and the panel on your copy says a replacement is waiting for you to trust it.  Once you accept, your copy replaces it at the next restart.
- An extension that was on the Extension List and has left it counts as unofficial from the next restart.  **Needs You** says so.  To keep it running, trust it.  Or uninstall it.
- Removing an extension keeps your trust, its on or off switch and its saved options in the config folder, so putting the same extension back resumes where it was.
- Your VPinPlay settings are kept when you move from a beta that carried VPinPlay to one that does not.  Install VPinPlay from the Extension List and it picks up where it was.
- An extension that adds web pages of its own and was off when VPinFE started waits for the next restart when you switch it on.
- An extension's options show only while it is running.
- An extension built for a different operating system does not appear in the list.
- A **Failed** extension does not appear under **Needs You**.  Look for its **Status**.
- Other **Failed** messages name something wrong in the extension's own files, such as a manifest that cannot be read.
  - Some mean the extension and this VPinFE do not match, and name the version each one expects.  Look for a newer version of the extension.
  - Otherwise send the exact message to the extension's author, who can look it up in [For Extension Authors](For-Extension-Authors#when-an-extension-fails-to-load).
