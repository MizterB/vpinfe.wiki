# Start Here

This is the shortest way from nothing to a game running.  It covers installing VPinFE, starting it, answering its first questions and playing a table.  Each step says where the full detail is.

## Before you begin

You need three things:

- Visual Pinball 10.8.0 or a recent 10.8.1 prerelease, already able to start a table on its own.  VPinFE starts the Visual Pinball you have and does not install it.
- Google Chrome, if you take the slim build.  [Installation](Installation#choose-a-build) says which build to take.
- Some tables on the device, or on a share it can reach.  [Adding Tables](Adding-Tables) says how to put a table you have into the library.

VPinFE runs on Linux, Windows and macOS (Apple silicon).

## Install it

There is no installer.  Take the release for your system from [Releases](https://github.com/vpinfe/vpinfe/releases) and unpack it somewhere it can stay.  Each release comes in a slim build and a full one, and the slim build is recommended.  The folder you unpack is the program.  [Installation](Installation#download) has the Arch Linux package and the rest.

## Start it

Where the first step differs:

| System | Start it by |
|---|---|
| Linux | Opening a terminal in the folder and running `./vpinfe`. |
| Windows | Double-clicking `vpinfe.bat`.  Use the batch file every time. |
| macOS | Opening the disk image in the zip, dragging VPinFE to Applications and opening it.  macOS refuses it the first time, so press **Open Anyway** under System Settings > Privacy & Security and sign in when macOS asks.  VPinFE then opens by itself. |

The macOS steps and what to do if Linux says permission denied are under [On a Mac](Installation#on-a-mac).  The terminal prints the address of the Manager as VPinFE starts, and on the VPinFE device it is `http://localhost:8001`.

## Answer the first questions

The first time VPinFE starts, the Manager opens on **Setup**.  It takes a few minutes, and every answer can be changed later.

1. **How you play**: **Desktop** for one screen with a keyboard, or **Cabinet** for several screens and flipper buttons.
2. **Appearance**: how the Manager looks.
3. **Screens**: on a cabinet, which screen is the playfield, backglass, DMD and topper.
4. **Controls**: the keys and buttons that move around VPinFE.
5. **Visual Pinball**: which Visual Pinball to run.  Pick the one it found, or browse for it.
6. **Tables**: where your games are.  Choose **In a folder** for a folder you already have, or import from another frontend.

Press **Finish** on the last page.  [Setup](Setup) describes each step, and [Importing a Library](Importing-a-Library) covers bringing a library from another frontend.

## Play your first game

The frontend is the wheel of your games, with the backglass and the other screens following it.  [The Frontend](The-Frontend) says how it opens.

1. Move along the wheel with the keys you set under **Controls**.
2. Press **Select** on the game you want.

The windows step aside while the table runs and return when it exits, with the play and any new high score on the wheel.  If the table does not start, the reason is in [Logs](Logs), and [Troubleshooting](Troubleshooting#a-table-starts-and-misbehaves-or-does-not-start) lists the usual causes.  [The Frontend](The-Frontend) covers the wheel and its menus.

## What next

You have a library that plays.  These are the usual next steps:

- Fill in the missing pictures and videos with [Filling Media](Filling-Media).
- Group games into lists to browse with [Collections](Collections), and give them your own words with [Tags](Tags).
- Add the people who play with [Players](Players).
- Change how the frontend looks with [Themes](Themes).
- Find tables you do not have yet with [Discovery](Discovery).
- Learn the words VPinFE uses in [Key Concepts](Key-Concepts), and take the tour of the Manager in [The Manager](The-Manager).

If something does not work, [Troubleshooting](Troubleshooting) starts with three checks.  [Getting Help](Getting-Help) says where to ask.
