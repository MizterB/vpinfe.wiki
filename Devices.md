# Devices

Open **Devices** when you run more than one machine, such as a cabinet and a desktop, and want to see them side by side: which are on, what version each runs, what one has written in its log, and whether a newer release is waiting.  You can also update a machine, close the table it is playing or restart it from here, without walking over to it.  The page lists the other installs of VPinFE on your network and any mobile devices running VPX Mobile, and it lists this install too, marked as the device you are using.

![the Devices page with a device open on its Details section](images/devices-page.png)

Devices needs the **Device Management** feature, which is switched on under **Features** on **This Device** in [Settings](Settings).  It is on in a new install.  [Several-Machines](Several-Machines) explains how machines are meant to work together.

The first time you act on another machine, it asks for a pairing code.  That machine shows six digits on its screen, and you type them under **Pair**.  For a machine with no screen, choose **Use a Token** and paste a Full Control token made on it.  [Security](Security) covers both.

## The grid

Each device is a row with its **Name**, **Kind** (VPinFE, or a mobile device), **State** and **Version**.  **Search devices** filters as you type.  The count reads "N devices", or "X of N devices" while a search hides some, and "N devices, M not answering" when some are away.

| State | What it means |
|---|---|
| **Answering** | It is there |
| **Not answering** | It was asked and nothing came back |
| **Cannot be asked** | It has never said which port it uses |

The views narrow the list:

| View | What it shows |
|---|---|
| **All devices** | Every device, answering first |
| **Answering** | What is switched on and reachable right now |
| **Not answering** | Devices that did not answer, longest gone first |
| **Everything** | Every device, every column |

**Browser** tells you whether the browser a device's frontend runs in plays the videos VPinFE shows.  Most rows just show a browser name.  Three are worth a look: **No browser**, **No H.264** and **Can't play video**.  Each means the frontend there will show gaps where videos should be.  **Not checked yet** and "Checked when its frontend next opens" mean nobody has opened that frontend yet, so there is nothing to report.

### How devices are found

Other installs show up by themselves when they appear on the network, and VPinFE asks them again from time to time.  Press the refresh button, tip "Ask every device whether it is there", after you switch a machine on instead of waiting.  A device that is not answering has its own **Try Again** on its panel, which asks only that one.

## The panel

Select a row and its panel opens with up to four sections.

### Details

The first section is read down in groups:

- **Identity** holds the **Name** and the **Features**.  You can rename this install here.  Another device's name is plain text with the note "Only that device can change its name", because a machine is named in its own settings.  **Features** are each device's own switches, colored where the device has one and gray where it does not.  "Turned on in this device's Settings" tells you where to change them.  A device that reported nothing says **Not reported**.
- **Connection** holds the **State**, **Last seen**, **Address** and **First seen**.  Last seen says how long ago the device was known to be there, and hovering it gives the exact time.
- **Playing** appears while a table is open on that device, with its name and **Close the Table**.  It only shows for a device that answers and offers to close one.
- **Settings** holds **Open Its Settings**, which opens that device's own Console in a new tab.  On the device you are using it reads **Open Settings** and opens in place.  A device running another build keeps its settings in its own Console, because each version knows its own, so you open them there.

If the device is not answering, **Open Its Settings** is gray and says "It is not answering, so there is nothing to open."  If it never reported a port, the note reads "This device has not reported which port it uses, so it cannot be reached yet. It can be once it appears on the network again."

### Software

**Software** is for VPinFE installs.  A mobile device has no VPinFE on it, so it has no such section.  **Version** is asked of the device itself.

- A version in green is up to date.
- A warning with "{latest} available" beside the current version means a newer release is out.  The button _Update To_ then names it.  Pressing it asks "Update “{name}” to {latest}?" and adds "The new version is downloaded first, then VPinFE restarts with it."  The name is in the question because an update replaces the machine it runs on, and that may not be the one you are sitting at.
- If a table is being played there, the question adds "{name} is being played there and will be closed." and the button becomes **Stop the table and update**.  Without one the button reads **Update**.
- After you confirm, "Update staged. {name} is restarting to apply it." means the download has started and the restart follows.
- **Check Now** looks for a newer release at once instead of waiting for the next automatic check, and the page shows when it last looked.  "Could not check" means VPinFE could not reach the place releases are published.

Some installs cannot update themselves from here, and the page says why instead of offering a button:

| What it says | When |
|---|---|
| "This version runs from source. Update it with git pull." | VPinFE is running from a copy of its code rather than a release download |
| "This version was not published as a release, so there is nothing newer to update to." | A build that is not a published release |
| "No release is published for this device's processor type." | No download matches its hardware |
| "The latest release is incomplete, so there is nothing to update to yet." | Try again later |
| "Updating from here is not supported on this operating system." | This operating system updates another way |

**Software** repeats the **Browser** row from the grid.  A device that is not answering shows its state, when it was last seen and **Try Again**.  It does not say "up to date" for something nobody asked.

### Capabilities

**Capabilities** lists what the device offers: Capture, Launch, Launchers, Media Playback, Peripherals, Play and Players.  Each is **Available** or **Not offered**, or **Cannot be determined** when the device is not answering and the page cannot tell.  A device that declares none says "This device declares nothing".  Look here when a command is missing from a device's menu.

### Logs

**Logs** shows the newest records from that device's own log, with the time, the level and where each came from.  Warnings and errors are colored, and a message that spans lines, such as a traceback, stays together under the record that caused it.  The path of the log file is under the records, for when you want the rest.

Only a device that offers to share its log has this section.  [Logs](Logs) reads this install's log in full.  "Nothing has been written to the log on this device" means a quiet device, which is good news.  A device that is not answering shows its state and **Try Again**, and one too old to share its log says so.

## Forgetting a device, and adding one by hand

**Forget** removes a device's entry from the list.  It asks "Forget “{name}”?" and tells you nothing on the device changes.  An install that appears on the network again is listed again.  A mobile device you added by hand stays out until you add it again: "Nothing on the device changes. Add it again to restore it."  You cannot forget the device you are using, since it would announce itself at once: "This is the device you are using, so it cannot be forgotten".  With several selected it asks "Forget N devices?".

The plus button reads **Add VPX Mobile**.  It asks for an **Address** and a **Port**, which VPX Mobile shows once its web server is on.  Turning that on is a setting inside VPX.  A port is a number from 1 to 65535.  If the device does not answer, the dialog says "Check that the device is awake, VPX is open and its web server is on", and **Add anyway** adds a device you know is just off for now.

A mobile device has its own panel.  It lists what the device is **Carrying**, with a **Remove** on each, and what you can send to it under **Sending**.  You can change its **Address** and **Port** there.  [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) covers both.

## The menu

The menu for a device, or for several selected, runs a command on it:

- **Reopen the frontend windows**, **Open the frontend windows** and **Close the frontend windows**.  VPinFE keeps running.
- **Restart VPinFE** and **Quit VPinFE**.  After a quit, VPinFE has to be started again on that device.
- **Reboot** and **Power off** act on the whole machine.  [Shutdown-and-Reboot](Shutdown-and-Reboot) covers them.

Restart, Quit, Reboot and Power off ask first.  The question says which device it will happen on, and that it happens now.  Reopening the frontend windows does not ask.  With several devices selected it asks once for all of them, for example "VPinFE quits on 3 devices. It has to be started again on each."  If one fails it is reported by name, and the rest carry on.

## When something looks wrong

- A machine is not in the list.  Press the refresh button once it is on and running VPinFE.  A mobile device has to be added by hand.
- **Not answering** for a machine that is on.  Press **Try Again** on its panel.
- **Cannot be asked**.  The entry was made before the device said which port it uses.  It becomes reachable once it shows up on the network again.
- There is no _Update To_ for a machine.  Read the note under **Version**.  The install may run from source, or there may be no release for its hardware.
- A command is missing from the menu.  **Capabilities** shows whether that device offers it.
- You want to see why the cabinet misbehaves without standing at it.  Select it and open **Logs**.
- A table is stuck on another machine.  Select that machine and press **Close the Table** on its **Playing** row.
