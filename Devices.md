# Devices

**Devices** lists the other installs of VPinFE on your network and the mobile devices running VPX Mobile, and what each can do.  It lists this install too, marked as the device you are using.

You come here when you run more than one machine, such as a cabinet and a desktop, and want to see them side by side: what is on, which version each runs, what one has written in its log, and whether it has a newer release waiting.  From here you can also update a machine, close the table it is playing, or restart it, without walking over to it.

<!-- SCREENSHOT devices-page.png | the Devices page with a device open on its Details section -->

Devices needs the **Device Management** feature, which is switched on under **Features** on **Settings > VPinFE > This Device**.  [Several-Machines](Several-Machines) explains how machines are meant to work together.

## The grid

One row per device, with its **Name**, **Kind** (VPinFE, or a mobile device), **State** and **Version**.  **Search devices** filters as you type.  The count says "N devices", or "X of N devices" while something is hiding some, and when some are away it reads "N devices, M not answering".

| State | What it means |
|---|---|
| **Answering** | It is there |
| **Not answering** | It was asked and nothing came back |
| **Cannot be asked** | It has never said which port it uses |

| View | What it shows |
|---|---|
| **All devices** | Every device, answering first |
| **Answering** | What is switched on and reachable right now |
| **Not answering** | Devices that did not answer, longest gone first |
| **Everything** | Every device, every column |

**Browser** says whether the browser its frontend runs in plays the videos VPinFE shows.  Most rows show a name.  The ones worth a look are **No browser**, **No H.264** and **Can't play video**, which mean the frontend there will show gaps where videos should be.  **Not checked yet** and "Checked when its frontend next opens" mean nobody has opened that frontend yet, so there is nothing to report.

### How devices are found

VPinFE finds other installs by itself, when they appear on the network, and asks them again from time to time.  The refresh button asks every device now, and its tip reads "Ask every device whether it is there".  Press it after switching a machine on, rather than waiting.  A single device has its own, **Try Again**, on the panel of one that is not answering, which asks only that one.


## The panel

Select a row and its panel has up to four sections.

### Details

The panel's first section is read down in groups:

- **Identity** has the **Name** and the **Features**.  The name of this install is a field you can change here.  For another device it is plain text with a note, "Only that device can change its name", because a machine is named in its own settings.  **Features** are each device's own switches, shown as green where it has one and grey where not.  "Turned on in this device's Settings" says where they are changed.  A device that reported nothing at all says **Not reported**.
- **Connection** has the **State**, **Last seen**, **Address** and **First seen**.  Last seen is how long ago it was known to be there, with the exact time when you hover it.
- **Playing** appears while a table is open there, with its name and **Close the Table**.  It appears only for a device that answers and offers to close one.
- **Settings** has **Open Its Settings**, which opens that device's own Console in a new tab.  On the device you are using it reads **Open Settings** and opens in place.  Another build's settings are not drawn here, because each version knows its own, so they are opened where they live.  "Settings are changed in that device's own Console" says so.

If the device is not answering, **Open Its Settings** is greyed with "It is not answering, so there is nothing to open."  If it never reported a port, the note reads "This device has not reported which port it uses, so it cannot be reached yet. It can be once it appears on the network again."

### Software

**Software** is for VPinFE installs, and a mobile device does not have one.  **Version** is what answered, and it is asked of the device itself.

- A version in green is up to date.
- A warning with "{latest} available" beside the current version means there is a newer release.  _Update To_ then names it.  Pressing it asks "Update “{name}” to {latest}?" with the line "The new version is downloaded first, then VPinFE restarts with it."  The name is there because an update replaces the machine it runs on, which may not be the one you are sitting at.
- If a table is being played there, the question adds "{name} is being played there and will be closed." and the button becomes **Stop the table and update**.  Without one it is **Update**.
- After you confirm, "Update staged. {name} is restarting to apply it." means the download has started and the restart will follow.
- **Check Now** reads for a newer release at once, instead of waiting for the next automatic check.  Beside it the page shows when it last looked.  "Could not check" means it could not reach the place releases are published.

Some installs cannot update themselves, and the page tells you why instead of offering a button:

| What it says | When |
|---|---|
| "This version runs from source. Update it with git pull." | It runs from a git checkout |
| "This version was not published as a release, so there is nothing newer to update to." | A build that is not a published release |
| "No release is published for this device's processor type." | No download matches its hardware |
| "The latest release is incomplete, so there is nothing to update to yet." | Try again later |
| "Updating from here is not supported on this operating system." | This operating system updates another way |

Software also repeats the **Browser** row from the grid.

A device that is not answering does not get a guess.  The section shows its state, when it was last seen and **Try Again**, not "up to date" for something nobody asked.

### Capabilities

**Capabilities** lists what that device offers: Capture, Launch, Launchers, Media Playback, Peripherals, Play and Players.  Each is **Available**, **Not offered**, or **Cannot be determined** when the device is not answering and the page cannot tell.  A device that declares none says "This device declares nothing".  Use this to see why a command is missing from a device's menu.

### Logs

**Logs** shows the newest records from that device's own log, with the time, the level and where it came from.  Warnings and errors are colored.  The path of the log file is under them, for when you want the rest.  A message that spans lines, such as a traceback, stays together under the record that caused it.

It is shown for a device that offers to share its log.  Another page, [Logs](Logs), reads this install's log in full.  "Nothing has been written to the log on this device" is a quiet device, not a fault.  A device that is not answering shows its state and **Try Again**, and one too old to share its log says so.

## Forgetting, and adding by hand

**Forget** removes a device's entry from the list.  It asks "Forget “{name}”?" and says that nothing on the device changes.  An install that appears on the network again is listed again.  A mobile device you added by hand stays out until you add it again: "Nothing on the device changes. Add it again to restore it."  This install cannot be forgotten, since it would announce itself at once: "This is the device you are using, so it cannot be forgotten".  With several selected, it asks "Forget N devices?".

The plus button reads **Add VPX Mobile**.  It asks for an **Address** and a **Port**, which VPX Mobile shows when its web server is on, and turning that on is a setting inside VPX.  A port is a number from 1 to 65535.  If the device does not answer, the dialog says "Check that the device is awake, VPX is open and its web server is on", with **Add anyway** for a device you know is just off for now.

A mobile device has no **Software** section, since VPinFE does not run on it.  Its panel lists what it is **Carrying**, with a **Remove** on each, and what you can send to it under **Sending**.  [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) covers both, and the **Address** and **Port** can be changed from its panel.

## The menu

The menu for a device, or for several selected, runs a command on it:

- **Reopen the frontend windows**, **Open the frontend windows** and **Close the frontend windows**.  VPinFE keeps running.
- **Restart VPinFE** and **Quit VPinFE**.  A quit has to be undone by starting VPinFE again on that device.
- **Reboot** and **Power off** act on the whole machine.  [Shutdown-and-Reboot](Shutdown-and-Reboot) covers them.

Restart, Quit, Reboot and Power off ask first.  The question says which device it will happen on, and that it happens now.  Reopening the frontend windows does not ask.  With several selected, it asks once for all of them, such as "VPinFE quits on 3 devices. It has to be started again on each."  If one fails, it is reported by name, and the rest go on.

## Jobs people do here

To see whether the cabinet is up, open **Devices** and look at its **State**.  If it says **Not answering**, press the refresh button once the machine has had time to start.

To update a machine, select it, open **Software**, and press _Update To_.  Check that the name in the question is the one you mean.

To read what went wrong on the cabinet without standing at it, select it and open **Logs**.

To end a stuck table on another machine, select it and press **Close the Table** on its **Playing** row.

To change another machine's settings, select it and press **Open Its Settings**.

## When something looks wrong

- A machine is not in the list.  Press the refresh button once it is on and running VPinFE.  A mobile device is added by hand.
- **Not answering** for a machine that is on.  **Try Again** on its panel asks once more.
- **Cannot be asked**.  The entry was made before the device said which port it uses.  It becomes reachable once it appears on the network again.
- There is no _Update To_ for a machine.  Read the note under **Version**: the install may run from source, or there may be no release for its hardware.
- A command is missing from the menu.  **Capabilities** shows whether that device offers it.
