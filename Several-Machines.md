# Several Machines

This page is for running VPinFE on more than one machine and having them work together: a cabinet that plays and a computer that manages, or two cabinets that share one library.  Each machine runs its own copy of VPinFE, and the copies find each other on the network.  The settings behind it are on [Settings](Settings), mostly [Settings-This-Device](Settings-This-Device) and [Settings-Network](Settings-Network).

![Devices listing this computer, a cabinet and a VPX Mobile device, all Answering, with this computer marked as the device in use](images/several-machines-devices.png)

## What a machine is for

Every machine running VPinFE is an _install_.  It has a name, which is the computer's own name until you change it, and an identity of its own that no other install shares.  What an install is _for_ is set by four switches under **Features** on [Settings-This-Device](Settings-This-Device):

| Switch | What the machine does with it |
|---|---|
| **Library** | Holds the games and curates them: [Games](Games), [Tables](Tables), [Media](Media), [Collections](Collections) and the rest of the library pages. |
| **Frontend** | Plays them: [Players](Players), [Launchers](Launchers) and [Themes](Themes), and the settings for screens, input and the frontend. |
| **Device Management** | Manages the other machines on the network: [Devices](Devices), and recording the installs it hears from. |
| **Overview** | Adds the [Overview](Overview) page as the front page of that machine, the one the Console opens on. |

A new install has all four on, and an install that chose its own features keeps exactly those.  Each switch adds its pages to the [Console](The-Console) on that machine and takes them away when it is off, so the Console on a machine shows only what that machine does.  A switch also decides what that install offers to other installs.  [Settings-This-Device](Settings-This-Device) has the full table.

Three combinations cover most setups:

- _One machine that does everything_.  The defaults.  Nothing on this page is needed.
- _A cabinet that plays_.  **Frontend** on.  **Library** is on if the games are on the cabinet's own disk, and off if it reads them from another machine, described below.
- _A computer that manages_.  **Library** on and **Frontend** off to hold and curate the library from a desk, with **Device Management** on to watch and update the others.  Its Console shows no pages for playing.

The switches are independent, so a machine can be any mix.  They are set per machine, in that machine's own Console.

## How machines find each other

Each install announces itself on the local network.  The announcement carries its identity, its name, which features are on, its version and the port its web server answers on, and nothing about the games.  Every install listens for the others.  A machine with **Device Management** on records what it hears in [Devices](Devices), which lists each install it has seen with its address, version and state.  Renaming an install changes its announcement, so the new name shows up on the others.

Finding is best effort.  A network that filters multicast traffic, such as some guest networks, some routers and some virtual machines, costs the finding and nothing else.  VPinFE starts and works either way.  An install that does not show up in the **Library** list is typed in by its address.  Devices has no way to add an install by address, only a mobile device running VPX Mobile.  [Devices](Devices) covers what each state means and the commands on a device's menu.

Two things follow from how the finding works:

- Two lists are fed in different ways.  The **Library** list on [Settings-Network](Settings-Network) is what the network is announcing now, and needs no help from **Device Management**.  [Devices](Devices), the machine picker in the Remote and the targets for **Copy to Devices** read what a machine has recorded, and a machine records the installs it hears from only with **Device Management** on.  Without it, they hold only this machine and any mobile device added by hand.
- An announcement is a claim, not a proof.  Anyone on the network can announce a VPinFE install.  Keep these machines on a network you trust.

## Reaching each machine

Every install serves its Console and its HTTP API on one web server, **HTTP Port** 8001 on **HTTP Address** 0.0.0.0 by default, so any computer or mobile device on the network can open it.  Another install reaches your API at the same address.  [Settings-Network](Settings-Network) has the three ports, what each one serves, and how to keep the Console to one machine.

The Console has no sign-in.  Whoever can open a machine's address can use it, including its settings, its commands, and what it will do to the other machines.  Leave it on a network you trust, or set **HTTP Address** to 127.0.0.1 on a machine that should answer only itself.  A folder picker in the Console shows the folders of the machine VPinFE runs on, not of the one holding the browser, so use the Console of the machine whose disk you want.

## Reading a library held on another machine

A cabinet does not have to hold the games.  Choose another install under **Library** on [Settings-Network](Settings-Network), and the cabinet's frontend reads its game list, collections, ratings, favorites, play counts, tags and pictures from that install.  The list offers the installs the network is announcing that have **Library** on, written "{name} - {address}".  An install that does not appear is typed in as `http://<address>:8001`.  Clear the field to go back to a library of its own.  **Library** and **Verify Shared Library** are read when VPinFE starts, so restart the cabinet after changing either.

The machine holding the library needs two things:

- **HTTP Address** answering other computers, which the default does.
- **Theme Server Address** opened to 0.0.0.0.  Left at 127.0.0.1, the cabinet shows its games with no pictures or videos.  Opening it shares read access to the library with the network.

The cabinet's own **HTTP Port** and **Theme Server Port** describe what the cabinet serves.  They have no say in where it reads from, and need not match the library machine's.

### The game files are still needed on the cabinet

Reading a library gives the cabinet the list.  It does not give it the files.  When a table is launched, VPinFE looks the game up by its id in the cabinet's _own_ library folders, and a game that is not in one fails with "This game is not in any of this device's library folders".  So each game the cabinet plays has to be on its own disk, in a folder listed under **Folders** on [Settings-Library](Settings-Library), with its game folder as the library machine has it.  That can be a share the operating system mounts, or a copy.  VPinFE uses your folders where they are and does not copy or move games between machines.

A folder on a share that is not mounted yet shows **Not connected** and no game count, because a count of zero would say its games are gone when they are only away.  A frontend whose folders are not there yet waits and fills the wheel by itself when they appear, as [The-Frontend](The-Frontend) describes.

### Checking that the files match

With **Verify Shared Library** on, the cabinet compares, once as VPinFE starts, the games the library machine lists with the games on its own disk, by table id and file hash.  It changes nothing.  The result goes to [Logs](Logs).  When everything matches it reads "Shared library verified: {count} tables match" at the Info level.  Otherwise it is a warning with counts of the tables that match, that are missing here, that differ, and that could not be checked for want of a hash.  A table that differs launches an older or newer file than the library machine shows.  When no table can be matched at all, such as when none of the library's tables are on the cabinet's disk or none could be hashed, it is that warning as well, with "Launching may fail per game." at the end, and not the verified line.  The setting is on [Settings-Network](Settings-Network), next to **Library**, and matters only when **Library** is set.

### What a cabinet reading a library keeps

Saving a filter as a collection from the cabinet's frontend creates the collection on the library machine, because the wheel's collections are the library's.  Its ratings, favorites and play history shown on the wheel are the library machine's.

If the library machine cannot be reached, the cabinet keeps showing the wheel it had and reports "The library at {url} could not be reached".  Reloading does not clear that wheel.  With **Frontend** on, **Library** off and no library chosen, there is nothing to show, and the finding against the **Library** setting reads "No library chosen, and this device holds none of its own".  Two other checks read "This device has no library folder, so there is nowhere to find games" when there is no folder at all, and "None of this device's library folders can be reached. A share may not be mounted." when none of them answers.

## What happens to games, scores and settings

Each game is a folder, and what is learned about it is kept in that folder.  That settles most of what two machines do with the same game.

| Kept | Where it lives |
|---|---|
| The match to the online game list, ratings, the owner's play history, high scores and play time | The game's `.info` file, in its folder. |
| A table's own settings and its saved PinMAME state | In the game's folder too. |
| Players, other than the owner, and their records | In each install's own configuration, per install. |
| Settings, launchers, themes, extensions, collections | In each install's own configuration, per install. |

So a game that two machines both open from one shared folder is _one_ game with one history.  Both machines read and write that one file, and VPinFE does not arrange for two of them writing at the same moment.  Two machines with their own copies of a game are two games with two histories, and each machine's scores stay on its own copy.  Neither merges into the other.

A folder that is **Read-only** cannot keep what is learned.  Its chip on **Folders** reads "Scores and table settings may not be kept".  A cabinet that plays from a read-only share can launch the games, but its scores and the table settings it changes are not kept in that folder.  Mount the share writable, or play from a copy that is.

Everything that is not in a game folder belongs to one install.  Add a player on the cabinet and they are on the cabinet.  The computer that manages has its own [Players](Players).  An account on a service moves between installs as a card: **Save Card** on the machine that has it, and **Use a Card** on the other.  [Players-and-High-Scores](Players-and-High-Scores) covers scores and players, and [Players](Players) covers cards.

Launchers are per machine, because the path of Visual Pinball differs from one machine to the next.  A launcher set up on one machine is copied to another with **Copy to Devices** on [Launchers](Launchers), which is offered only when **Device Management** is on for the machine you copy from.  It is a copy at that moment, and a later change on either machine stays there.

[Backing-Up-and-Moving](Backing-Up-and-Moving) covers backups, which are per machine too.  A copy restored on a new computer makes a new install with its own identity.

## Managing a machine from another

[Devices](Devices) is the place for it.  From one machine it shows each other install, whether it answers, its version, its browser and what it can do.  On a device you can check for an update and update it, close the table it is playing, restart or quit VPinFE on it, reboot or power off its computer, read its logs, and open its own Console in a new tab with **Open Its Settings**.  [Devices](Devices) has each command, what asks first, and the jobs they run under [Jobs](Jobs).

A few other places show the other machines:

- The Devices entry in the Console's left rail carries a mark when a device has an update waiting.  Hovering it names the devices when there are three or fewer, and counts them when there are more.
- [The-Remote](The-Remote) has a machine picker, to drive the frontend of any machine that runs one from a mobile device.  It lists the recorded installs with **Frontend** on and an address, this one first, so it too depends on **Device Management** for the machines other than this one.
- [Media](Media) marks a file "Won't play on {device}" when one of your devices has a browser that cannot play it.  The **Browser** column on [Devices](Devices) shows the same.
- [Launchers](Launchers) offers **Copy to Devices** to the other recorded installs with **Frontend** on, when **Device Management** is on.  With none known, it reads "No other known device runs the frontend."

[Overview](Overview) is for the machine it is on.  It does not summarize the others.

## Jobs people do here

_Set up a cabinet and a computer to manage it_.  On the cabinet, turn on **Frontend** and, if the games are there, **Library**.  On the computer, leave **Device Management** on.  Start both, open [Devices](Devices) on the computer, and the cabinet appears within a moment.  Open its settings from there.  If it does not show, open Devices again, because the list is read when the page opens.

_Hold the library on a computer and play it on a cabinet_.  On the computer, leave **Library** on, and set **Theme Server Address** to 0.0.0.0 in [Settings-Network](Settings-Network).  Restart it.  On the cabinet, turn **Library** off, turn **Frontend** on, and choose the computer under **Library** on [Settings-Network](Settings-Network).  Make the game folders reachable from the cabinet, with a share it mounts or a copy, and add them under **Folders** on [Settings-Library](Settings-Library).  Restart the cabinet, and turn on **Verify Shared Library** if you want it to say whether the files agree.

_Run two cabinets from one library_.  Do the above on each cabinet, naming the same library machine.  Each cabinet keeps its own players, launchers, themes and screens, and the wheel's collections are the computer's.  If both cabinets play from the same shared folder, scores from either land in the same `.info`.  If each has a copy of the games, each has its own scores.

_Give a computer only the library_.  Turn **Frontend** off and leave **Library** on.  Its Console has the library pages and no pages for playing, and a cabinet can read from it.

_Move a launcher to the other cabinet_.  Open [Launchers](Launchers), open the launcher's menu, and choose **Copy to Devices**.  Pick the cabinets, and whether to copy the tables that use it.  The choice is offered when **Device Management** is on.

_Update every machine from one_.  Open [Devices](Devices), where each device with an update waiting is marked, and update them from there.

_Find which machine a problem is on_.  Open [Devices](Devices), then a device's **Logs**, or **Open Its Settings** to look at it in the browser.

_Put a mobile device in the mix_.  A mobile device running VPX Mobile is added by hand under **Add VPX Mobile**.  [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) covers it.

## When something looks wrong

- A machine is missing from [Devices](Devices).  The machine with **Device Management** off does not record others.  A network that blocks multicast hides it, and Devices cannot add an install by address.  It may simply not be running.  Open Devices again to read the list afresh.  The refresh button asks the devices already listed whether they answer, and does not search for new ones.
- A device is listed as **Not answering**.  Its VPinFE is stopped, the computer is asleep or off, or a firewall blocks its web port.  Its row stays, because the install is still known.  **Forget** removes it.  [Devices](Devices) has the details.
- A device is listed as **Cannot be asked**.  It was recorded before it said which port it uses.  It becomes reachable once it appears on the network again.
- A cabinet's **Library** list is empty.  No install with **Library** on is being announced.  Type its address.  The list needs no help from **Device Management**, but it needs the announcements to arrive.
- The cabinet reads a library and shows no pictures.  **Theme Server Address** on the library machine is still 127.0.0.1.  Open it and restart that machine.
- The cabinet shows no games, and reads "No library chosen, and this device holds none of its own".  The **Library** field on the cabinet is empty with the **Library** feature off.  Choose a library, or turn **Library** on and add folders.
- The cabinet shows its games and one will not start, with "This game is not in any of this device's library folders".  The game is not on the cabinet's disk.  Add the folder that holds it under **Folders**, mount the share, or copy the game.  Its game folder needs its `.info` file, which is how the game is found by id.
- The wheel is empty with "Waiting for your tables".  The folders are on a drive or a share that is not connected.  It fills when they appear.
- The log warns after **Verify Shared Library**.  Some tables are missing, differ, or have no hash, or none matched at all.  The counts say how many.  Copy the missing ones, or the right version of the ones that differ, from the library machine.
- Scores or table settings on a game are not kept.  Its folder is **Read-only**.  Mount it writable.
- Two cabinets show different scores for one game.  They are playing two copies of it.  Share one folder, or accept the two histories.
- A cabinet does not follow a change made on the computer.  Settings, launchers and players are per install, so a change on the computer reaches the cabinet only as a copy you make, or by changing the cabinet's own Console.
