# VPinFE

VPinFE is a frontend for Visual Pinball and a Console for looking after the library behind it.  You pick a game and play it in the frontend.  You match games to the Virtual Pinball Spreadsheet, fill in artwork, build collections and set the machine up in the Console, which opens in a browser.

<!-- SCREENSHOT hero-desktop.png | the frontend on a desktop, showing the wheel of games -->

It runs on Linux, Windows and macOS (Apple silicon).  A laptop with a keyboard is enough to start, and a cabinet is the same install with the hardware attached - more screens, flipper buttons, feedback devices - and **Cabinet** chosen in [Setup](Setup).  What VPinFE is for, and the rules it keeps while it does that, are on [Why-VPinFE](Why-VPinFE).

<!-- SCREENSHOT hero-cabinet.png | the frontend across a cabinet's playfield, backglass and DMD screens -->

## Where to start

- _I have just found VPinFE._  Read [Key-Concepts](Key-Concepts) for the words it uses, then [Installation](Installation).
- _I want to set it up._  [Installation](Installation), then [Setup](Setup), then [Importing-a-Library](Importing-a-Library) if your games are in another frontend, or [Adding-Tables](Adding-Tables) if you are starting with a table or two.
- _I know VPinFE and want to know what 3.0 gives me._  [Whats-New-in-3.0](Whats-New-in-3.0), and [Upgrading](Upgrading) if you run an earlier VPinFE.
- _I have games and want them to look right._  [Adding-Tables](Adding-Tables) or [Importing-a-Library](Importing-a-Library), then [Filling-Media](Filling-Media).
- _I am building a cabinet._  [Screens](Screens), then [Controls](Controls) and [DOF-and-Real-DMD](DOF-and-Real-DMD).
- _I want a different look, or to make a theme._  [Themes](Themes) to install one, [For-Theme-Authors](For-Theme-Authors) to write one.
- _Something is not working._  [Troubleshooting](Troubleshooting).
- _I have a quick question._  [FAQ](FAQ).

## Setting up

- [Installation](Installation) - download, unpack, start.
- [Setup](Setup) - the first run: how you play, Visual Pinball and where your games are.
- [Importing-a-Library](Importing-a-Library) - bring a library in from another frontend.
- [Upgrading](Upgrading) - what to expect when you move to 3.0.
- [Your-Game-Library](Your-Game-Library) - how games are kept on disk.

## Doing things

- [Adding-Tables](Adding-Tables) - put a table in the library.
- [Filling-Media](Filling-Media) - get pictures and videos for your games.
- [Changing-Many-Tables](Changing-Many-Tables) - change a setting on a whole selection at once.
- [Players-and-High-Scores](Players-and-High-Scores) - who is playing, and what they scored.
- [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) - send games to a mobile device.
- [Backing-Up-and-Moving](Backing-Up-and-Moving) - back up, restore and move to another computer.

## The Console

[The-Console](The-Console) is the tour.  The pages it opens are [Overview](Overview), [Games](Games), [Tables](Tables), [Media](Media), [Assets](Assets), [Collections](Collections), [Tags](Tags), [Players](Players), [Launchers](Launchers), [Themes](Themes), [Settings](Settings), [Devices](Devices), [Metrics](Metrics), [Logs](Logs), [Jobs](Jobs), [Backups](Backups) and [About](About).  [Community](Community) joins them when an extension offers a list, and [Extensions](Extensions) is on Settings.

## The frontend

[The-Frontend](The-Frontend) is where you play.  [Screens](Screens) puts the playfield, backglass, DMD and topper on the right displays, [Controls](Controls) sets the keys and buttons, and [The-Remote](The-Remote) drives it from a mobile device.

## Building a cabinet?

- [Screens](Screens) - one display for each part of the frontend.
- [Controls](Controls) - keyboard, encoder and flipper buttons.
- [DOF-and-Real-DMD](DOF-and-Real-DMD) - solenoids, shakers, lights and a real DMD.
- [Settings-This-Device](Settings-This-Device) and [Settings-Network](Settings-Network) - the name, features and addresses of each machine.
- [Several-Machines](Several-Machines) - a cabinet and the computer you manage it from.
- [Shutdown-and-Reboot](Shutdown-and-Reboot) - power off and restart from the frontend.

## Reference

- [Settings-Reference](Settings-Reference) - every setting, its key and its default.
- [Command-Line-Options](Command-Line-Options) - the options VPinFE starts with.
- [File-Locations](File-Locations) - where it keeps its files on your system.
- [Release-Notes](Release-Notes) - what each release changed.

## Building on VPinFE

- [For-Theme-Authors](For-Theme-Authors) - design and publish a theme.
- [For-Integrators](For-Integrators) - drive VPinFE from your own program.
- [For-Extension-Authors](For-Extension-Authors) - write an extension.

## Getting help

Questions, or something here is wrong?  Find us on the [VPC Discord](https://discord.gg/SFBfA6Te2A) in the `vpinfe` channel, or open an [issue](https://github.com/superhac/vpinfe/issues).  [Troubleshooting](Troubleshooting#before-you-ask-for-help) says what to collect first.
