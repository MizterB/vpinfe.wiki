# Extensions

Open **Extensions** in [Settings](Settings) when you want to switch an extension off, set the options it offers, press a button it provides, or see what it is allowed to do.  An extension adds a feature to VPinFE without being part of it.

![the VPinPlay page under Settings > Extensions](images/extensions-page.png)

## What comes with VPinFE

| Extension | What it does | What it adds elsewhere |
|---|---|---|
| Library Importer | Converts another frontend's library, or a folder of tables, into game folders | The **Import a Library** action, and an **Import** job in [Jobs](Jobs).  [Importing-a-Library](Importing-a-Library) walks through it. |
| VPinPlay | Community ratings and top lists, and your plays shared with VPinPlay | A list under **Community** in the rail, as [Community](Community) describes, and a section on each player's panel in [Players](Players). |

When an extension is off, or not running for any other reason, what it adds elsewhere goes with it.  Library Importer needs the **Library** feature switched on for this device ([Settings-This-Device](Settings-This-Device)).  VPinPlay needs no feature.

Both come switched on, and most people leave them that way.

## Finding one in Settings

**Extensions** is the last group in the Settings index, with an entry for each extension in alphabetical order.  Two marks can sit on an entry:

- **Off** in the corner, when the extension is not running because you switched it off, because it starts at the next restart, or because this device cannot run it.
- A warning mark, when the extension is **Failed** or **Stopped**.  Hover it for the reason.  The **Extensions** group carries the same mark while any entry under it has one.

A running extension has no mark.

## An extension's page

The header gives the extension's name, its version and a line about what it does.  If the extension cannot run, a block under the header says why (see [below](#when-an-extension-does-not-run)).  The sections follow in this order.

### Settings

**Settings** starts with **Enabled**, the switch that turns the extension on or off.

- Switch it off and the extension stops at once.  Everything it added to other pages goes with it: its list, its actions, its player sections.  The entry in the index reads **Off**, and it stays off through a restart.
- Switch it on and the extension starts at the next restart, not right away.  A note under the switch reads "Starts at the next restart" until then.  Restart VPinFE to start it.
- If the switch cannot be changed, the page says "Could not turn it on" or "Could not turn it off" and gives the reason.

An extension can have options of its own, such as the **Server** that VPinPlay talks to.  They are listed under **Enabled** and each one saves when you leave it.  A line of help sits under a control when the extension gave one.  Options come in four kinds:

- A switch.
- A list to choose from.
- A text field, which may show a hint of what to type while it is empty.
- A secret, such as a password or a key.  The field is always empty.  It reads "Set" when a value is stored and "Not set" when there is none.  Type into it and leave to replace the value.  Leave it empty and the stored value stays.

If an option cannot be saved, the page says "Could not save it" with the reason.  If it cannot read the options at all, it says "Could not read them" with the reason.  Options only show while the extension is running, and until then a note says "Its other settings show here while it is running".  An extension with no options shows **Enabled** and nothing else.

### Actions

A running extension that offers buttons shows them under **Actions**.  **Import a Library** is one.  Hover a button for a line about what it does.  Pressing it opens a dialog with as many steps as the extension needs.

- A step that takes a moment shows "Getting it ready" while the next one loads.  If a step fails, the dialog says "Could not go on" and gives the reason.
- If the run does not start, you see "It did not run", or the reason the extension gives.
- A run that takes time shows a progress bar and the step it is on, as "{message} ({done} of {total})", or "Working" until it reports a step.  **Close** is gray until the run finishes, and the run also shows in [Jobs](Jobs).
- When it ends, the dialog shows **What happened** over the result, or "It did not finish" over the error.  A result lists the counts the extension reports.  Where a count falls short of what was asked for, it reads "of {want}" with a chip saying "{short} short".
- "Worth knowing" heads any notes the action has for you.
- "Already here ({count})" lists what VPinFE already had, each as "{name} - matched by {how}".  "Did not come across ({count})" lists what failed, each as "{name} - {error}".  A long list ends "and {count} more".

[Importing-a-Library](Importing-a-Library) goes through every step of the import.

### What It Says It Uses

Check **What It Says It Uses** at the bottom before you switch an extension on.  It is the list of permissions the author wrote into the extension, in two groups.  The author declares it and VPinFE does not enforce it, so it tells you what the author says the extension needs, not what stops it.  What an extension says it uses may not be what it does, and VPinFE cannot check.  Run only extensions you trust.

**Library** is what it may do with your games and your install:

| Word | What it lets the extension do |
|---|---|
| "read your library" | Look at your games |
| "add and change games" | Create games and change their records |
| "see who plays here" | Read the players' names and initials |
| "read folders you point it at" | Read folders you choose for it |
| "see where your games are kept" | See where your library folders are |
| "add library folders" | Add to the list of library folders |

**This Device** is what it may do on this computer:

| Word | What it lets the extension do |
|---|---|
| "add a page to the Console" | Add its own page and buttons to the Console |
| "keep its own settings" | Save its own options |
| "reach the internet" | Talk to servers outside your network |
| "run other programs" | Start other programs on this computer |
| "talk to USB devices" | Use USB hardware.  If it cannot open a device, [Device Permissions](Device-Permissions) says what the computer needs |
| "read files" | Read files on this computer |
| "write files" | Write files on this computer |

A permission VPinFE has no plain word for shows as the extension wrote it.  An empty group is left out, and an extension that asks for nothing has no **What It Says It Uses** at all.

Here is what the two that come with VPinFE ask for:

- Library Importer: under **Library**, "read your library", "add and change games", "read folders you point it at", "see where your games are kept" and "add library folders".  Under **This Device**, "add a page to the Console", "keep its own settings", "read files" and "write files".
- VPinPlay: under **Library**, "read your library" and "see who plays here".  Under **This Device**, "reach the internet", "keep its own settings" and "add a page to the Console".

## What an extension adds to other pages

The page described above is where you switch an extension on and off and set it up.  An extension can also put things in other parts of the Console.  They appear only while it is running, and they go when you switch it off.

- Menu entries on games and tables.  They sit at the end of the menu, under the extension's name.  You find them in the row menu, in the selection menu, and in the menu at the top of a game's or table's panel.  If an entry could do harm, VPinFE asks you to confirm first.
- A group on a game's or table's panel.  It is either a section of its own after the ones VPinFE draws, headed with the extension's name and a small icon, or it ends one of the panel's sections (**Details**, **Play**, **Collections** or **Guides**).  The panel draws first and the group fills in a moment later.  If the extension has nothing to show for that game, the group is left out.  If it cannot be read, it says "Could not read {name}" with the reason.  A Private game shows only the groups made for Private games.
- A list in the rail down the left ([The-Console](The-Console)), in the place the extension names: **Library**, **Frontend**, **Community** or **System**.  Until you open a row, the pane beside the list says "Select a row".  The row's details open in that pane, and a field there saves when you leave it.
- A page in the rail, shown as one panel with no list.

Neither extension that comes with VPinFE adds a group or a page.  VPinPlay's list is described in [Community](Community).

## When an extension does not run

A block under the header says why, in plain words.

| Block | What it means |
|---|---|
| **Cannot run on this device** | The extension is fine.  This device cannot run it, so its settings are hidden. |
| **Failed** | VPinFE found the extension and it would not load.  It stays failed until the cause is fixed and VPinFE restarts. |
| **Stopped** | The extension ran, and then something it owns broke.  It stays stopped until you restart VPinFE, which tries it again. |

A device that cannot run an extension gives one of these reasons:

- "It does not run on {platform}", where the platform is Linux, macOS or Windows.  The extension is not built for this operating system.
- "It needs the {feature} feature, which is off on this device".  With several missing it reads "It needs the {features} features, which are off on this device".  Press **Open This Device** to go to **This Device**, where features are switched on, then turn the feature on and restart.

**Failed** usually reads "The log says why it did not start".  Open [Logs](Logs) and read the lines that name the extension.  Every other **Failed** message points at the extension's own files, such as "Its manifest cannot be read" or "Asks for scopes that do not exist".  You cannot fix those from the Console.  Send the exact message to the extension's author.  Authors can find what each one means in [For-Extension-Authors](For-Extension-Authors#when-an-extension-fails-to-load).

**Stopped** says "Failed while handling {event}" or "Unhandled error serving {path}", or "No reason recorded" when there was none.  [Logs](Logs) has the lines.

A broken extension takes only itself out.  The others and VPinFE keep running.

## Adding an extension

The Console has no button for this.  Put the extension's folder in the `extensions` folder inside your config folder ([File-Locations](File-Locations)) and restart VPinFE.  Its page then appears under **Extensions**.  [For-Extension-Authors](For-Extension-Authors) explains what a folder has to hold.

An extension you add does not run until you accept it.  VPinFE cannot check what it does, and an extension can run programs and read or change files on this computer.

1. Open its page.  The **Found In** row under **Enabled** shows the folder it came from and a **Not Accepted** chip.  A block under the header reads "Waiting for you to accept it".
2. Read **What It Says It Uses** at the bottom of the page.  It is what the author says, not something VPinFE has checked, so accept only an extension you trust.
3. Press **Accept**.  A window titled "Run an Unofficial Extension?" lists the same permissions.  Confirm it and the extension starts.  Some need a restart first, and then the note under **Enabled** reads "Starts at the next restart".

After that **Found In** shows an **Unofficial** chip.  It stays there as a reminder that the extension did not come with VPinFE.

A small grey shield marks the same thing wherever an extension's name stands for something it added: beside its entry in the navigation rail, on its menu entries, on a group it added to a panel, and on its rows under **Needs You**.  Point at the shield and it reads "Unofficial, from" and the extension's name.  Extensions that come with VPinFE carry no shield.

If an update to an extension asks for something it did not ask for before, it stops again.  The same block returns and **Accept** opens a window titled "Accept New Access for" the extension, with the new permissions listed.

If your folder has the same name as one that comes with VPinFE, the one that comes with VPinFE keeps running until you accept yours.  The block reads "A replacement is waiting for you to accept it".  Once you accept, yours takes over at the next restart.

## When something looks wrong

- An extension is not in the list.  Check that its folder is in the `extensions` folder and that you restarted VPinFE after adding it.
- It shows **Failed** with "Its manifest calls it {name}, so its folder has to be called that too".  Rename the folder to match the name in the message.
- Its settings are missing.  The extension is not running, so start with the block under the header.
- It shows **Failed**.  Open [Logs](Logs), choose **Warning** under **All levels** and read the lines that name it.
- It shows **Stopped**.  It broke once while running.  Restart VPinFE to try it again, and read [Logs](Logs) if it stops again.
- **Enabled** is on and the extension is not running.  The note under the switch says "Starts at the next restart".  Restart VPinFE.
- A feature the extension added is gone from the Console.  Look at the extension's entry in the Settings index.  It is switched off or not running.
- You want VPinPlay quiet without removing it.  Switch **Enabled** off on its page.  What is sent for each player is set in [Players](Players) and read in [Community](Community).
