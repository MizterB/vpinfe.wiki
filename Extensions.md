# Extensions

An _extension_ adds a feature to VPinFE without being part of it.  Each has a page of its own under **Extensions** on [Settings](Settings), named for it.  The Console draws the page, so every extension looks and behaves the same way, and you read it once to know them all.  There you switch an extension on or off, set the options it offers, run the actions it provides, see what it is holding and read what it is allowed to do.

<!-- SCREENSHOT extensions-page.png | the VPinPlay page under Settings > Extensions -->

## What comes with VPinFE

| Extension | What it says it does | What it adds elsewhere |
|---|---|---|
| Library Importer | "Converts a frontend's library, or a folder of tables, into game folders" | The **Import a Library** action, and an **Import** job in [Jobs](Jobs).  [Importing-a-Library](Importing-a-Library) walks through it. |
| VPinPlay | "Community ratings and top lists, and your plays shared with VPinPlay" | A list under **Community** in the rail, as [Community](Community) describes, and a section on each player's panel in [Players](Players). |

While an extension is off, or is not running for any other reason, what it adds elsewhere is not there.  Library Importer needs the Library feature on this device, and VPinPlay has no such need.

## Finding one in Settings

**Extensions** is the last group in the Settings index, with one entry for each extension.  The entries are in alphabetical order of the name each one shows.

Two marks can sit on an entry:

- **Off** in the corner, for an extension that is not running because it is switched off, because it starts at the next restart, or because this device cannot run it.
- A warning mark, for an extension that is **Failed** or **Stopped**.  Hovering it gives the reason.  The same mark sits on the **Extensions** group while any entry under it has one.

A running extension has no mark.

## A page

The header names the extension, says "Version {version}" under the name, and gives its description.  When the extension cannot run, a block under the header says why, as the section below sets out.  The sections follow in this order.

### Settings

**Settings** starts with **Enabled**, the switch that turns the extension on or off.

- Switched off, the extension stops at once.  What it added to other pages, such as its list, its actions and its player sections, is not shown, its routes refuse to answer, and the entry in the index reads **Off**.  The switch is remembered, so it stays off through a restart.
- Switched on, the extension starts at the next restart, not at once.  Until then a note under the switch reads "Starts at the next restart".  An extension this device cannot run says why instead.
- A switch that cannot be changed says "Could not turn it on" or "Could not turn it off" and gives the reason.

An extension that has options of its own lists them below, such as the **Server** that VPinPlay talks to.  Each one is saved as you leave it.  A line of help, when the extension gives one, sits under its control.  An extension can offer four kinds of option:

- A switch.
- A list to choose from.
- A text field, which can show a hint of what to type when it is empty.
- A secret, such as a password or a key.  The field is always empty and never shows the value.  It reads "Set" when there is a value and "Not set" when there is none.  Typing and leaving it replaces the value.  Leaving it empty keeps the value, so saving an empty field does not clear it.

A setting that cannot be saved says "Could not save it" with the reason.  If the page cannot read the options at all, it says "Could not read them" with the reason.  The options appear only while the extension is running.  While it is not, and the device can run it, a note reads "Its other settings show here while it is running".  An extension with no options of its own shows **Enabled** alone.

### Actions

**Actions** appears for a running extension that offers any, such as **Import a Library**.  Each action is a button, and hovering it gives a line about what it does.  It opens a dialog the Console draws, in as many steps as the extension needs.

- A step that takes a moment shows "Getting it ready" while the next one loads.  A step that fails says "Could not go on" and gives the reason.
- A run that does not start says "It did not run", or the reason the extension gives.
- A run that takes time shows a progress bar and the step it is on, as "{message} ({done} of {total})", and "Working" until it reports one.  **Close** is dimmed until it finishes.  The run also shows in [Jobs](Jobs).
- When it ends, the dialog reads **What happened** over the result, or "It did not finish" over the error.  A result lists the counts it reports.  Where a count falls short of what was asked for, it reads "of {want}" with a "{short} short" chip.
- "Worth knowing" heads the notes an action has for you.
- "Already here ({count})" lists what was already in VPinFE, each as "{name} - matched by {how}".  "Did not come across ({count})" lists what failed, each as "{name} - {error}".  A long list ends "and {count} more".

For the import, [Importing-a-Library](Importing-a-Library) goes through every step.

### Held

A running extension can show what it is holding under a heading it chooses, **Held** where it names none.  Each row has a name, a small tag on the one row that differs, a line of detail and up to two buttons.  An extension with nothing to show says so in its own words, and "Nothing yet" where it gives none.  "Could not read it" with the reason replaces the rows when they cannot be read, and "Could not do that" with the reason follows a button that fails.

The two extensions that come with VPinFE hold nothing, so this section does not appear on their pages.

### What It Can Reach

**What It Can Reach** is last, because it is a question you ask once and not while using the extension.  It lists what the extension is allowed to do, in two groups, and it is the list the extension declared when it was written.

**Library** is what it may do with your games and your install.  The words it can show are:

- "read your library"
- "add and change games"
- "see who plays here"
- "read folders you point it at"
- "see where your games are kept"
- "add library folders"

**This Device** is what it may do on this computer.  The words it can show are:

- "add a page to the Console"
- "keep its own settings"
- "reach the internet"
- "run other programs"
- "talk to USB devices"
- "read files"
- "write files"

An entry that VPinFE has no plain word for is shown as the extension wrote it.  A group with nothing in it is left out, and an extension that asks for nothing has no **What It Can Reach**.

An extension reaches only what it declares there.  Read it before you switch one on.  Library Importer lists "read your library", "add and change games", "read folders you point it at", "see where your games are kept" and "add library folders" under **Library**, and "add a page to the Console", "keep its own settings", "read files" and "write files" under **This Device**.  VPinPlay lists "read your library" and "see who plays here" under **Library**, and "reach the internet", "keep its own settings" and "add a page to the Console" under **This Device**.

## When an extension does not run

The block under the header says why, with the reason in plain words.

| Block | When |
|---|---|
| **Cannot run on this device** | Nothing is wrong with the extension.  This device cannot run it, so its settings are not shown. |
| **Failed** | The extension was found and would not load.  It stays failed until the cause is fixed and VPinFE restarts. |
| **Stopped** | The extension ran, and then something it owns failed.  It stays stopped for this run only, and the next start tries it again. |

A device that cannot run an extension says one of two things:

- "It does not run on {platform}", where the platform is Linux, macOS or Windows.  The extension is not built for this operating system.
- "It needs the {feature} feature, which is off on this device", or "It needs the {features} features, which are off on this device" for several.  An **Open This Device** button goes to **This Device**, where features are switched on, and its hint says "Opens This Device, where its features are switched on".  Turn the feature on and restart.

**Failed** says one of these:

| Reason | What to do |
|---|---|
| "The log says why it did not start" | Open [Logs](Logs) and read the lines naming the extension. |
| "Its manifest cannot be read" | The `extension.json` is not valid. |
| "Its manifest name must be 2 to 40 characters: a-z, 0-9 and _, starting with a letter" | Rename the extension in its manifest. |
| "Its manifest calls it {name}, so its folder has to be called that too" | Rename the folder to match the manifest. |
| "{field} in its manifest is not a list" | Make that field a list. |
| "Its manifest provides {action}, which cannot be an action name" | Rename that action. |
| "Its manifest does not say which extension platform it is for" | The manifest has to name one. |
| "Built for extension platform {abi}, and this build offers {offered}" | The extension was written for another version of the extension platform. |
| "Asks for capabilities this version of VPinFE does not offer: {capabilities}" | The extension wants something this version has no word for. |
| "Asks for scopes that do not exist: {scopes}" | Same, for what it may do with your library. |
| "Needs features that do not exist: {features}" | The manifest names a feature VPinFE does not have. |
| "Names platforms that do not exist: {platforms}" | The manifest names an operating system VPinFE does not know. |

**Stopped** says "Failed while handling {event}" or "Unhandled error serving {path}", and "No reason recorded" where none was.  Open [Logs](Logs) for the lines.

A broken extension is one extension not running, with a line saying why.  It does not take the rest, or VPinFE, down with it.

## Where they live

Two folders hold extensions: the `extensions` folder in your config folder ([File-Locations](File-Locations)), and the ones that come with VPinFE.  VPinFE reads both when it starts, your folder first.  An extension in your folder that shares a name with a bundled one is the one used, and the bundled one is left alone.

A folder is an extension when it holds an `extension.json`.  Its name has to match the `name` inside, and a folder that does not shows as **Failed** under its folder name.  A folder without an `extension.json` is not looked at.

To add an extension, put its folder in the `extensions` folder and restart VPinFE.  Its page appears under **Extensions**.  [For-Extension-Authors](For-Extension-Authors) covers writing one.

## Jobs people do here

To stop an extension without removing it, open its page and switch **Enabled** off.

To start it again, switch **Enabled** on and restart VPinFE.

To see what an extension is doing with your data, read **What It Can Reach**.  For VPinPlay, what is sent is set per player on [Players](Players) and read on [Community](Community).

To run what an extension offers, open its page and press its button under **Actions**.

To see what an action did, open [Jobs](Jobs).

## When something looks wrong

- An extension is not in the list.  It is not in the `extensions` folder, its folder has no `extension.json`, or VPinFE has not restarted since you added it.
- An extension shows **Failed** with "Its manifest calls it {name}, so its folder has to be called that too".  The folder's name differs from the name in its manifest.
- Its settings are missing.  The extension is not running, so start with the block under the header.
- **Failed**.  Open [Logs](Logs), choose **Warning** under **All levels**, and read the lines naming it.
- **Stopped**.  It failed once while running.  Restart VPinFE to try it again, and read [Logs](Logs) if it stops again.
- **Enabled** is on and the extension is not running.  "Starts at the next restart" is under the switch.  Restart VPinFE.
- A feature of the extension is gone from the Console.  It is switched off or not running, so look at its entry in the Settings index.
- A route of an extension answers "The {display} extension is not running: {value}".  The extension is off or stopped, and the reason follows.
