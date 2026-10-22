# VPinFE

VPinFE is much more than a frontend.  It is the center of your virtual pinball experience: it manages your tables, their media, your collections, your players and your hardware, and it is still a great place to browse your games and start the one you want, on a desktop, a laptop or a full cabinet.

It is open by design.  It follows the community's folder layout, works with the Virtual Pinball Spreadsheet, VPinMediaDB, DOF and the real DMDs, and has room for themes, extensions and your own programs through an HTTP API.  Visual Pinball is the program it starts most often, and a launcher can start any other.

Getting started takes a few minutes.  [Install it](Installation), answer a few questions in [Setup](Setup) and pick a game.  The Manager, its library and settings pages, opens in your browser for everything after that.

![the frontend on a desktop, showing the wheel of games](images/hero-desktop.png)

It runs on Linux, Windows and macOS (Apple silicon).  A laptop with a keyboard is enough to start, and a cabinet is the same install with the hardware attached - more screens, flipper buttons, feedback devices - and **Cabinet** chosen in [Setup](Setup).  [Why-VPinFE](Why-VPinFE) tells the story for a desktop, a cabinet and a mobile device, and what VPinFE builds on.

![the frontend across a cabinet's playfield, backglass and DMD screens](images/hero-cabinet.png)

## Where to start

- _I have just found VPinFE._  Read [Key-Concepts](Key-Concepts) for the words it uses, then follow Setting up below.
- _I know VPinFE and want to know what 3.0 gives me._  [Whats-New-in-3.0](Whats-New-in-3.0), and [Upgrading](Upgrading) if you run an earlier VPinFE.
- _I want a different look, or to make a theme._  [Themes](Themes) to install one, [For-Theme-Authors](For-Theme-Authors) to write one.
- _Something is not working._  [Troubleshooting](Troubleshooting).
- _I have a quick question._  [FAQ](FAQ).

## Setting up

- [Installation](Installation) - download, unpack, start.
- [Setup](Setup) - the first run: how you play, Visual Pinball and where your games are.
- [Importing-a-Library](Importing-a-Library) - import a library from another frontend.
- [Upgrading](Upgrading) - what to expect when you move to 3.0.
- [Your-Game-Library](Your-Game-Library) - how games are kept on disk.

## Doing things

- [Adding-Tables](Adding-Tables) - put a table in the library.
- [Filling-Media](Filling-Media) - fill in the pictures and videos for your games.
- [Changing-Many-Tables](Changing-Many-Tables) - change a setting on a whole selection at once.
- [Players-and-High-Scores](Players-and-High-Scores) - who is playing, and what they scored.
- [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) - send games to a mobile device.
- [Backing-Up-and-Moving](Backing-Up-and-Moving) - back up, restore and move to another device.

## The Manager

[The-Manager](The-Manager) is the tour, and [Grids-and-Panels](Grids-and-Panels) explains the grid and panel most of its pages share.  The pages it opens are [Overview](Overview), [Games](Games), [Tables](Tables), [Media](Media), [Assets](Assets), [Collections](Collections), [Tags](Tags), [Discovery](Discovery), [Players](Players), [Launchers](Launchers), [Themes](Themes), [Settings](Settings), [Devices](Devices), [Metrics](Metrics), [Logs](Logs), [Jobs](Jobs), [Backups](Backups) and [About](About).  [Community](Community) joins them when an extension offers a list, and [Extensions](Extensions) is on Settings.

## The frontend

[The-Frontend](The-Frontend) is where you play, and [The-Remote](The-Remote) drives it from a mobile device.  Screens and controls are under Building a cabinet.

## Building a cabinet?

- [Screens](Screens) - one display for each part of the frontend.
- [Controls](Controls) - keyboard, encoder and flipper buttons.
- [DOF-and-Real-DMD](DOF-and-Real-DMD) - solenoids, shakers, lights and a real DMD.
- [Settings-This-Device](Settings-This-Device) and [Settings-Network](Settings-Network) - the name and features of each device, and the port and who can reach it.
- [Several-Devices](Several-Devices) - one device that holds the library and another you play on.
- [Shutdown-and-Reboot](Shutdown-and-Reboot) - power off and restart from the frontend.

## Reference

- [Settings-Reference](Settings-Reference) - every setting and its default.
- [Command-Line-Options](Command-Line-Options) - the options VPinFE starts with.
- [File-Locations](File-Locations) - where it keeps its files on your system.
- [Release-Notes](Release-Notes) - what each release changed.

## Building on VPinFE

- [For-Theme-Authors](For-Theme-Authors) - design and publish a theme.
- [For-Integrators](For-Integrators) - drive VPinFE from your own program.
- [For-Extension-Authors](For-Extension-Authors) - write an extension.

## Getting help

Questions, or something here is wrong?  Find us on the [VPC Discord](https://discord.gg/SFBfA6Te2A) in the `vpinfe` channel, or open an [issue](https://github.com/vpinfe/vpinfe/issues).  [Troubleshooting](Troubleshooting#before-you-ask-for-help) says what to collect first.
