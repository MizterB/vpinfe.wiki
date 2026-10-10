# Why VPinFE

VPinFE is a frontend for Visual Pinball and a Console for looking after the library behind it.  The frontend is where you pick a game and play.  The Console is where you match games to the Virtual Pinball Spreadsheet, fill in artwork, build collections, import a library from another frontend and set the machine up.

This page says what VPinFE is for and the rules it keeps while it does that.  They explain why a screen is named what it is, why a setting defaults to what it does, and what you can count on when you build something that touches VPinFE.

## What it is for

VPinFE exists so that a pinball collection is easy to run and easy to look after, on whatever machine you have.

- *Playing comes first.*  Choosing a game and starting it takes the fewest steps the hardware allows, whether the hardware is a laptop and a keyboard or a three-screen cabinet with flipper buttons.  [The-Frontend](The-Frontend) walks through it.
- *Looking after the library is its own job.*  Matching, media, collections, tags, players and backups live in the Console, which you open in a browser on this machine or any other on your network.  [The-Console](The-Console) is the tour.
- *It works with what the hobby already has.*  Visual Pinball, the Virtual Pinball Spreadsheet, VPinMediaDB, DOF, ZeDMD and the other real DMDs, VPX Mobile and VPinPlay each do something well already.  VPinFE connects to them and does not rebuild them.

## The principles

### 1. Start on a desktop, grow into a cabinet

A cabinet is a desktop install with more switched on.  One screen, a keyboard and a folder of tables is enough to try everything that matters, and the same install adds a backglass, a score screen, a topper, flipper buttons, DOF and a real DMD as you add the hardware.  Nothing on a desktop is a cut-down version of something on a cabinet.  [Screens](Screens), [Controls](Controls) and [DOF-and-Real-DMD](DOF-and-Real-DMD) are the pages that only matter once the hardware is there.

### 2. Use the community's words

The hobby already named its things, and VPinFE uses those names so you do not have to translate.

- A *game* is the machine, such as Medieval Madness.  A *table* is one playable version of it, the file a player program runs, which today is a Visual Pinball `.vpx`.  That is how the Virtual Pinball Spreadsheet uses both words, and one game can hold several tables.  VPinFE is built around a game and the program that plays it.  Visual Pinball X has a launcher of its own, a generic launcher runs any other program, and [Launchers](Launchers) is where the program is chosen.
- The screens carry the names the hobby gives them: **Playfield**, **Backglass**, **Score View** and **Topper**.  A real DMD is separate hardware, and [Screens](Screens) keeps the two apart.
- Media kinds, file names and settings follow the same rule.  Where a name has a Visual Pinball or Spreadsheet spelling, that spelling is the one on screen.

[Key-Concepts](Key-Concepts) teaches the vocabulary in one sitting.

### 3. Follow the layout Visual Pinball publishes

A game is a folder, named the way the [VPinball table organization standard](https://github.com/vpinball/vpinball/blob/master/docs/FileLayout.md) names it, holding its table, its backglass file, its settings, its ROM and the rest.  VPinFE reads that layout and does not ask you to arrange your files for it.  A game folder with a single table in it and nothing else works.

Media is found the way Visual Pinball names it.  A kind accepts every extension in its family, so a `.jpg` where a `.png` is the usual file is found and shown rather than missed.  [Your-Game-Library](Your-Game-Library) shows a full game folder.

### 4. Your files stay your files

Everything VPinFE knows about a game sits in the game's folder as ordinary files: your tables, your media, and a `.info` file that is plain JSON you can open in any editor.  There is no database to export from and nothing to be locked into.  Move the folder to another machine and the game goes with what VPinFE knew about it.

VPinFE is careful with what it did not make.  Importing offers *Copy them* or *Move them* and says what each one means.  Hiding a table leaves the file on disk.  Media you added or changed is never replaced by a download.  A library folder on a share that has dropped says so, and is not read as empty.  [Importing-a-Library](Importing-a-Library) and [Tables](Tables) describe each one.

### 5. Build on what the community has made

Where someone has already solved a problem for the hobby, VPinFE uses their work.

| For | VPinFE uses |
|---|---|
| Knowing which table is which | The Virtual Pinball Spreadsheet, matched from the folder name |
| Artwork and video | VPinMediaDB |
| Running tables on Linux and macOS | Script fixes the community publishes, matched on the script a table really runs |
| Cabinet feedback | DOF |
| A real DMD | ZeDMD, Pixelcade and PIN2DMD |
| Playing on a mobile device | VPX Mobile |
| Shared lists and scores | VPinPlay, one of the extensions that ship with VPinFE |
| Libraries you already have | PinballX, PinballY and PinUP Popper, through the importer |

A match you made yourself stays when matching runs again.  [Filling-Media](Filling-Media), [Importing-a-Library](Importing-a-Library) and [Community](Community) cover the details, and the credits are at the foot of the project's readme.

### 6. Defaults follow the community, and you can change them

When a setting has a value most of the hobby already settled on, that is its default.  The Console says so beside the setting, as **Community standard** at the default and with the standard's value when you have moved off it, so you can always see what you changed and what you changed it from.

Video is the clearest case.  Recording defaults to H.264, which is what the community uses, and falls back to VP9 only on a device whose browser cannot play H.264.  You can pick either, and [Filling-Media](Filling-Media) shows where.

### 7. Open to build on

Four doors are open, and each is documented.

- *Themes* are plain HTML, CSS and JavaScript.  [For-Theme-Authors](For-Theme-Authors) points to the guide, and a theme declares the oldest VPinFE it runs on.
- *Extensions* add a feature without being part of VPinFE.  VPinPlay, which shares lists and scores, is one of them, and the same door is open to anyone who wants to connect VPinFE to another service or add a feature of their own.  The ones that ship with it are held to the same rules as one you write, and each lists what it can reach.  [Extensions](Extensions) and [For-Extension-Authors](For-Extension-Authors) cover both sides.
- *The HTTP API* lets your own program read the library and start a game.  It is marked unstable and can change without notice between releases, so pin to a release.  [For-Integrators](For-Integrators) points to it.
- *The Remote* is a page any phone on the network can open to see what is playing and start a game.  [The-Remote](The-Remote) explains it.

### 8. Say what happened, and let it be undone

A change that touches a lot of your library comes with a way back.  Changing many tables at once offers Undo.  VPinFE keeps a copy before it changes something it cannot easily undo, and [Backups](Backups) lists the copies and brings one back.  A job that runs for a while reports what it did when it finishes, in [Jobs](Jobs).  A failure names what went wrong in words and does not just stop.

A file written by a newer VPinFE than the one you run is left alone and reported, not rewritten into something it was not.

### 9. Every word is translatable

Everything the screen says comes from a translation catalog, English included.  Another language is a file added to the catalog and does not need a change to the program, and English is what ships today.

### 10. Built in the open

VPinFE is open source under the MIT license, written by [@superhac](https://github.com/superhac) and contributors, and it leans on a long list of other people's work.  The readme credits them by name.  Questions, bug reports and ideas are welcome in the `vpinfe` channel of the VPC Discord and in the project's GitHub issues.

## Where to go next

- New here: [Installation](Installation), then [Setup](Setup).
- Bringing a library from another frontend: [Importing-a-Library](Importing-a-Library).
- Building a cabinet: start with [Screens](Screens).
- Building something on VPinFE: [For-Theme-Authors](For-Theme-Authors), [For-Extension-Authors](For-Extension-Authors) or [For-Integrators](For-Integrators).
