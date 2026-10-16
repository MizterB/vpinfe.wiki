# Why VPinFE

VPinFE is much more than a frontend.  It is the center of your virtual pinball experience: it looks after your tables, their media, your collections, your players and your hardware, and it is still a great place to browse your games and start the one you want, on a desktop, a laptop or a full cabinet.

It starts on the device you already have, scales up to a full cabinet, and sends games to a mobile device when you want them there.  People from the virtual pinball community built it on what the hobby already shares.

| It looks after | So you can |
|---|---|
| Your games | Browse them in the frontend and start one from the keyboard or the flipper buttons.  [The-Frontend](The-Frontend) |
| Your library | Match games to the Virtual Pinball Spreadsheet, tag them and group them into collections.  [Games](Games), [Tags](Tags), [Collections](Collections) |
| Media | Fill in pictures and videos from VPinMediaDB, and keep the ones you add yourself.  [Filling-Media](Filling-Media) |
| Players and scores | Know who is playing and what they scored.  [Players](Players) |
| Screens and hardware | Show a backglass, a score view and a topper, and drive DOF and a real DMD.  [Screens](Screens), [DOF-and-Real-DMD](DOF-and-Real-DMD) |
| Other devices | Look after the library from another device, send tables to a mobile device and start a game from the Remote.  [Several-Devices](Several-Devices), [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device), [The-Remote](The-Remote) |

## Start with what you have

Most people begin on a device they already own, and that is a first-class way to use VPinFE.  One screen, a keyboard and a folder of tables is enough to try everything that matters.

- Pick a game from the wheel, the list of games you scroll through, and play it from the keyboard.  [The-Frontend](The-Frontend) walks through it, and [Themes](Themes) covers changing how it looks.
- Look after your library in the Manager, a web page that VPinFE opens in your browser.  Match games to the Virtual Pinball Spreadsheet, fill in media, build collections, tag games, keep track of who is playing and set VPinFE up, all in the browser.  [The-Manager](The-Manager) is the tour.
- Import your library.  If your tables are already in PinballX, PinballY or PinUP Popper, the importer reads that library, media, ROMs and play history included, and you choose whether to copy or move the files.  [Importing-a-Library](Importing-a-Library) is the walk through.

It runs on Windows, Linux and macOS (Apple silicon).  [Installation](Installation) lists what you need.

## Grow into a cabinet

A cabinet is the same install with more switched on.  Nothing you start with is a cut-down version of it.  As you add hardware, VPinFE adds the matching screen or device:

- A backglass, a score screen and a topper, one display for each.  [Screens](Screens) explains how they are laid out.
- Flipper buttons and an encoder to pick a game and start it.  [Controls](Controls) covers them.
- DOF for solenoids, shakers and lights, and a real DMD through ZeDMD, Pixelcade or PIN2DMD.  [DOF-and-Real-DMD](DOF-and-Real-DMD) covers them.

When the cabinet is in a corner of the room, you can keep doing the housekeeping from another device.  [Several-Devices](Several-Devices) shows how one Manager looks after both.

## Take games with you

VPX Mobile plays Visual Pinball tables on a mobile device.  VPinFE keeps the library and sends the tables you choose across your network.  [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) covers it.

The Remote is a page any phone on the network can open to see what is playing and start a game, which is handy from the sofa or across the room.  [The-Remote](The-Remote) explains it.

## Built on what the community shares

VPinFE connects to the things the hobby already has instead of rebuilding them:

- The Virtual Pinball Spreadsheet gives each game its name, details and update notices.  The folder name is matched to the spreadsheet, and a match you made yourself stays when matching runs again.
- VPinMediaDB supplies pictures and videos, and anything you added or changed yourself is kept.  [Filling-Media](Filling-Media) shows how.
- Visual Pinball, DOF, ZeDMD and the other real DMDs: VPinFE starts the tables and drives the extras.  Visual Pinball is the program it starts most often, and a launcher can start any other program.  [Launchers](Launchers) covers it.  On Linux and macOS, the script fixes the community publishes are matched to the script a table really runs, not to its file name.
- VPinPlay shares plays and scores, and it ships with VPinFE as an extension.  [Community](Community) covers it.

It also speaks the hobby's own language.  A *game* and a *table* mean what the Virtual Pinball Spreadsheet means by them, and the screens carry the names you know: **Playfield**, **Backglass**, **Score View** and **Topper**.  [Key-Concepts](Key-Concepts) teaches the vocabulary in one sitting.

Defaults follow what most of the community does.  Recording defaults to H.264, for example.  The Manager shows **Community standard** beside a setting at its default, and the standard's value when you have moved off it, so you can see what you changed.

## Your files stay yours

Everything VPinFE knows about a game sits in the game's folder as ordinary files: your tables, your media and a small details file you can open in any editor.  There is no database to export from.  Move a folder to another device and the game arrives with what VPinFE knew about it.

A game is a folder named the way the [VPinball table organization standard](https://github.com/vpinball/vpinball/blob/master/docs/FileLayout.md) names it, holding its table, backglass file, settings, ROM and the rest.  VPinFE reads that layout as it finds it, and a folder with a single table in it works.  Media is found the way Visual Pinball names it, and a `.jpg` where a `.png` is the usual file is shown, not missed.  [Your-Game-Library](Your-Game-Library) shows a full game folder.

VPinFE looks after what it did not make:

- Importing offers **Copy them** or **Move them** and says what each one means.
- Hiding a table leaves the file on disk.
- A library folder on a share that has dropped says so, and is not read as empty.
- A change that touches a lot of your library comes with a way back.  Changing many tables at once offers Undo, and VPinFE keeps a copy before it changes something that cannot easily be undone.  [Backups](Backups) lists the copies and brings one back.
- A file written by a newer VPinFE is left alone and reported.

## Good to know

- You bring Visual Pinball.  VPinFE needs Visual Pinball 10.8.0 or a recent 10.8.1 prerelease, and Setup asks where it is.  That takes a minute, and most people only do it once.
- The frontend's windows open in Google Chrome.  The full build carries a Chromium for devices with no Chrome, and that Chromium cannot play H.264 video, so most people take the slim build.  [Installation](Installation) helps you choose.
- Another device signs in to the Manager once, with a code that shows on the VPinFE device's screen.  Run it on a network you trust.  [Signing-In](Signing-In) explains the code, and [Security](Security) has the details.
- The screens are in English for now.  Every word comes from a translation catalog, so another language is a file added to the catalog.
- The HTTP API is marked unstable and can change between releases.  If you build on it, pin to a release.
- On macOS the first start asks you to allow VPinFE, because it is not notarized yet.

## Build on it

- **Themes** are plain HTML, CSS and JavaScript.  [For-Theme-Authors](For-Theme-Authors) points to the guide.
- **Extensions** add a feature without being part of VPinFE.  VPinPlay is one, and the ones that ship with it follow the same rules as one you write.  [Extensions](Extensions) and [For-Extension-Authors](For-Extension-Authors) cover both sides.
- The HTTP API lets your own program read the library and start a game.  [For-Integrators](For-Integrators) points to it.

## Who makes it

VPinFE is open source under the MIT license, written by [@superhac](https://github.com/superhac) and contributors, and it leans on a long list of other people's work.  The readme credits them by name.  Questions, bug reports and ideas are welcome in the `vpinfe` channel of the VPC Discord and in the project's GitHub issues.

## Where to go next

- New here: [Installation](Installation), then [Setup](Setup).
- Building a cabinet: start with [Screens](Screens).
- Coming from another frontend: [Importing-a-Library](Importing-a-Library).
