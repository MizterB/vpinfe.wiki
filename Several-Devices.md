# Several Devices

You run VPinFE on more than one device, and you want to manage the library on one and play it on another.  Each device runs its own copy of VPinFE, and the copies find each other on the network.  The settings are on [Settings-This-Device](Settings-This-Device) and [Settings-Network](Settings-Network).

![Devices listing this device, a second VPinFE device and a VPX Mobile device, all Answering, with this device marked as the one in use](images/several-devices.png)

## The short version

- The games are shared.  Both devices need to reach the same game folders.  VPinFE does not copy or move games between devices, so sharing the folder is a step you take with the operating system's own file sharing.
- Everything else stays per device.  Settings, launchers, themes, extensions, collections and most players belong to the install they were made on.
- The playing device reads the library from the other.  It takes the game list, ratings, favorites, play counts, tags and pictures from there, and plays the files from its own view of the shared folder.

## What to do first

1. Decide where the library lives.  Usually it is the device you work at.
2. Share the game folder from that device with the operating system's own file sharing, and mount it on the playing device.  On Windows that is a shared folder, on macOS File Sharing in System Settings, and on Linux Samba or NFS.  VPinFE cannot do this step for you.  Mount it somewhere the playing device's account can write, because a game folder keeps its scores and table settings in itself.
3. On the library device, leave **Library** on and **Reachable From** at Your Network in [Settings-Network](Settings-Network), so the playing device can reach it.  The pictures and videos come through the playing device, signed in to the library device, so nothing else is opened on the library device.
4. On the playing device, turn **Frontend** on and **Library** off under **Features** on [Settings-This-Device](Settings-This-Device).  Under **Library** on [Settings-Network](Settings-Network), choose the library device.  The list offers the installs the network is announcing, written "{name} - {address}".  If yours is not there, type `http://<address>:8001`.
5. Add the mounted folder under **Folders** on [Settings-Library](Settings-Library).
6. Restart the playing device.  **Library** is read when VPinFE starts.

If the games are on the playing device's own disk instead, put **Library** on there and reverse the roles.  If you only want to watch or update one device from another, you need none of the above: leave **Device Management** on, open [Devices](Devices) on the one you work at, and the other appears.

## What each device is for

Every device running VPinFE is an _install_, with a name that is the device's own until you change it.  Four switches under **Features** on [Settings-This-Device](Settings-This-Device) decide what it does:

| Switch | What the device does with it |
|---|---|
| **Library** | Holds the games and curates them: [Games](Games), [Tables](Tables), [Media](Media), [Collections](Collections) and the rest of the library pages. |
| **Frontend** | Plays them: [Players](Players), [Launchers](Launchers) and [Themes](Themes), and the settings for screens, input and the frontend. |
| **Device Management** | Manages the other devices on the network: [Devices](Devices), and recording the installs it hears from. |
| **Overview** | Adds the [Overview](Overview) page as the front page of that device. |

A new install has all four on, and one that chose its own features keeps those.  Each switch adds its pages to the [Manager](The-Manager) on that device and takes them away when it is off.  Three setups cover most people:

- _One device that does everything._  The defaults.  Nothing on this page is needed.
- _A device that plays._  **Frontend** on.  **Library** is on if the games are on its own disk, and off if it reads them from another device.
- _A device that manages._  **Library** on and **Frontend** off to curate the library, with **Device Management** on to watch and update the others.

## What each device keeps

Each game is a folder, and what is learned about it is kept in that folder.

| Kept | Where it lives |
|---|---|
| The match to the online game list, ratings, the owner's play history, high scores and play time | The game's `.info` file, in its folder |
| A table's own settings and its saved PinMAME state | In the game's folder too |
| Players other than the owner, settings, launchers, themes, extensions, collections | In each install's own configuration |

So a game that both devices open from one shared folder is one game with one history.  Both read and write that one file, and VPinFE does not arrange for two of them writing at the same moment.  Two devices with their own copies are two games with two histories that never merge.

Launchers are per device, because the path of Visual Pinball differs from one device to the next.  **Copy to Devices** on [Launchers](Launchers) copies one to another device, as it is at that moment.  It is offered when **Device Management** is on for the device you copy from.  Players are per install too, so add them on the playing device and they are on the playing device.  An account on a service moves between installs as a card, with **Save Card** on the device that has it and **Use a Card** on the other.  [Players](Players) covers cards.  Saving a filter as a collection from the playing device creates it on the library device, because the wheel's collections are the library's.

A folder that is **Read-only** cannot keep what is learned.  Its chip reads "Scores and table settings may not be kept".  The playing device can still launch the games, but its scores and the table settings it changes are lost, so mount the share writable.

[Backing-Up-and-Moving](Backing-Up-and-Moving) covers backups, which are per device too.

## Checking that the files match

The playing device launches a game from its own folders, by the game's id, not from the library device.  A game that is not in one fails with "This game is not in any of this device's library folders".  A folder on a share that is not mounted yet shows **Not connected**, and the wheel fills by itself when it appears, as [The-Frontend](The-Frontend) describes.

Turn on **Verify Shared Library** next to **Library** on [Settings-Network](Settings-Network), and the playing device compares the library device's games with its own disk, by table id and file hash, once as VPinFE starts.  It changes nothing.  [Logs](Logs) gets "Shared library verified: {count} tables match" when all is well, and otherwise a warning with the counts of tables that match, are missing here, differ, or could not be checked.  A table that differs launches an older or newer file than the library device shows.  It is worth turning on the first time you set this up.

## How devices find each other

Each install announces itself on the local network: its name, which features are on, its version and its port, and nothing about the games.  A device with **Device Management** on records what it hears in [Devices](Devices).  Finding is best effort.  A network that filters multicast traffic, such as a guest network, some routers and some virtual machines, hides the other devices, and nothing else is lost.  Type the library device's address instead.  Devices cannot add an install by address, only a mobile device running VPX Mobile.

Two lists are fed in different ways.  The **Library** list on [Settings-Network](Settings-Network) is what the network is announcing now.  [Devices](Devices), the device picker in the Remote and the targets for **Copy to Devices** read what **Device Management** has recorded, so without it they hold only this device and any mobile device added manually.

Every install serves its Manager and API on **Port** 8001, on every interface by default.  A device signs in to each of the others once, with a code that shows on that device's screen, and a device you manage from another is paired with a code the same way.  [Signing-In](Signing-In) covers both, and [Security](Security) covers the rest.  Anyone who can open a device's address can ask for that code, so keep these devices on a network you trust.  A folder picker in the Manager shows the folders of the device VPinFE runs on, not of the one holding the browser, so use the Manager of the device whose disk you want.

## Managing a device from another

[Devices](Devices) shows each other install, whether it answers, its version, its browser and what it can do.  On a device you can:

- Check for an update and update it
- Close the table it is playing
- Restart or quit VPinFE on it
- Reboot or power off the device
- Read its logs
- Open its own Manager in a new tab with **Open Its Settings**

The Devices entry in the left menu is marked when a device has an update waiting.  [The-Remote](The-Remote) has a device picker, to drive the frontend of any device that runs one.  [Media](Media) marks a file "Won't play on {device} (H.264)" when a device that plays this library has a browser that cannot play it.  A device that plays another library is not counted.  [Overview](Overview) is for the device it is on and does not summarize the others.

A mobile device running VPX Mobile is added manually under **Add VPX Mobile**.  [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) covers it.

## Setups people ask for

_Run two playing devices from one library._  Do the steps above on each, naming the same library device.  Each keeps its own players, launchers, themes and screens.  If both play from the same shared folder, scores from either go into the same `.info`.  If each has a copy of the games, each has its own scores.

_Give a device only the library._  Turn **Frontend** off and leave **Library** on.  A playing device can read from it.

_Move a launcher to the other device._  Open [Launchers](Launchers), open the launcher's menu and choose **Copy to Devices**.  Pick the devices, and whether to copy the tables that use it.

_Update every device from one._  Open [Devices](Devices), where each device with an update waiting is marked, and update them from there.

_Find which device a problem is on._  Open [Devices](Devices), then a device's **Logs**, or **Open Its Settings** to view it in the browser.

## When devices disagree

- A device is missing from [Devices](Devices).  A device with **Device Management** off does not record others.  A network that blocks multicast hides it.  It may simply not be running.  Open Devices again to read the list afresh.  The refresh button asks the devices already listed whether they answer, and does not search for new ones.
- A device is listed as **Not answering**.  Its VPinFE is stopped, the device is asleep or off, or a firewall blocks its web port.  **Forget** removes it.
- A device is listed as **Cannot Be Asked**.  It was recorded before it said which port it uses, and becomes reachable once it appears on the network again.
- The playing device's **Library** list is empty.  No install with **Library** on is being announced.  Type its address.
- The playing device shows its games and no pictures.  It is not signed in to the library device, or **Reachable From** there is This Device Only.  Sign in to it, or set **Reachable From** to Your Network.
- The playing device shows no games and says no library is chosen.  Its **Library** field is empty and its **Library** feature is off.  Choose a library, or turn **Library** on and add folders.
- A game will not start and the message says it is not in any of this device's library folders.  It is not on the playing device's disk.  Add the folder that holds it under **Folders**, mount the share, or copy the game.  Its game folder needs its `.info` file, which is how the game is found by id.
- The list of games you scroll through, the wheel, is empty and says "Waiting for your tables".  The folders are on a drive or share that is not connected.  It fills when they appear.
- The playing device says the library could not be reached, and keeps the wheel it had.  Check that the library device is running and that its address is right.
- The log warns after **Verify Shared Library**.  Some tables are missing, differ or have no hash.  Copy the missing ones, or the right version of the ones that differ, from the library device.
- Scores or table settings are not kept.  The folder is **Read-only**.  Mount it writable.
- Two playing devices show different scores for one game.  They are playing two copies of it.  Share one folder, or accept the two histories.
- A device does not follow a change made on another.  Settings, launchers and players are per install, so a change reaches the other device only as a copy you make, or by changing that device's own Manager.
