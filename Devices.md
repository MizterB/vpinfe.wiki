# Devices

Open **Devices**, under **System** in the left menu of the [Manager](The-Manager), when you run more than one device and want to see them side by side:

- Which are on
- What version each runs
- What one has written in its log
- Whether a newer release is waiting

You can also update a device, close the table it is playing or restart it from here, without walking over to it.  The page lists the other installs of VPinFE on your network and any mobile devices running VPX Mobile, and it lists this install too, marked as the device you are using.

![the Devices page with a device open on its Details section](images/devices-page.png)

Devices needs the **Device Management** feature, which is switched on under **Features** on **This Device** in [Settings](Settings).  It is on in a new install.  [Several Devices](Several-Devices) explains how devices are meant to work together.

The first time you act on another device, it asks for a pairing code.  That device shows six digits on its screen and in its terminal, headed **Pairing Code**, with the name of the device that is asking, and you type them under **Pair**.  For a device with no screen, choose **Use a Token** and paste a Full Control token made on it.  [Signing In](Signing-In) and [Security](Security) cover both.

## The grid

Each device is a row with its **Name**, **Kind** (VPinFE, or a mobile device), **State** and **Version**.  **Search devices** filters as you type.  The count reads "N devices", or "X of N devices" while a search hides some, and "N devices, M not answering" when some are away.

| State | What it means |
|---|---|
| **Answering** | It is there |
| **Not answering** | It was asked and there was no reply |
| **Cannot Be Asked** | It has never said which port it uses |

The views narrow the list:

| View | What it shows |
|---|---|
| **All devices** | Every device, answering first |
| **Answering** | What is switched on and reachable right now |
| **Not answering** | Devices that did not answer, the longest silent first |
| **Everything** | Every device, every column |

**Browser** tells you whether the browser a device's frontend runs in plays the videos VPinFE shows.  Most rows just show a browser name.  Three are worth checking: **No Browser**, **No H.264** and **Can't Play Video**.  Each means the frontend there will show gaps where videos should be.  **Not Checked Yet** and "Checked when its frontend next opens" mean nobody has opened that frontend yet, so there is nothing to report.

### How devices are found

Other installs are listed by themselves when they appear on the network, and VPinFE asks them again from time to time.  Press the refresh button, tip "Ask every device whether it is there", after you switch a device on instead of waiting.  A device that is not answering has its own **Try Again** on its panel, which asks only that one.

## The panel

Select a row and its panel opens with up to four sections.

### Details

The first section is read down in groups:

- **Identity** holds the **Name** and the **Features**.  You can rename this install here.
  - Another device's name is plain text with the note "Only that device can change its name", because a device is named in its own settings.
  - A mobile device also shows its **VPX Version** and its **Profile Name**, the profile Visual Pinball X 10.9 reads on that device, read from the device each time you open it.  A device that is not answering says **Not reported**.  Where the profile is not the one the **Mobile INI Word** names, a note says "This device reads {device}, not {word}, so mobile files replace its settings".  [Playing on a Mobile Device](Playing-on-a-Mobile-Device) covers what that changes.
  - **Features** are each device's own switches, colored where the device has one and gray where it does not.  "Turned on in this device's Settings" tells you where to change them.  A device that reported nothing says **Not reported**.
- **Connection** holds the **State**, **Last seen**, **Address** and **First seen**.  Last seen says how long ago the device was known to be there, and hovering it gives the exact time.
- **Playing** appears while a table is open on that device, with its name and **Close the Table**.  It only shows for a device that answers and offers to close one.
- **Settings** holds **Open Its Settings**, which opens that device's own Manager in a new tab.  On the device you are using it reads **Open Settings** and opens in place.  A device running another build keeps its settings in its own Manager, because each version knows its own, so you open them there.

**Open Its Settings** is gray when the device is not answering, or when it has never reported which port it uses.  In the second case it works once the device appears on the network again.

### Software

**Software** is for VPinFE installs.  A mobile device has no VPinFE on it, so it has no such section.  **Version** is asked of the device itself.

- A version in green is up to date.
- A warning beside the current version means a newer release is out, and the button _Update To_ names it.  Pressing it asks first.  The new version downloads, then VPinFE restarts with it.  The question names the device because the update restarts VPinFE there, and that may not be the one you are sitting at.
- If a table is being played there, the question says it will be closed, and the button becomes **Stop the table and update**.  Without one the button reads **Update**.
- After you confirm, a notice says the download has started and the restart follows.
- On a Mac, VPinFE mounts the download, checks the new app's signature, swaps it in beside the old one and opens it.  If anything goes wrong it puts the old app back.
- **Check Now** looks for a newer release at once instead of waiting for the next automatic check, and the page shows when it last looked.  "Could not check" means VPinFE could not reach the place releases are published.

Some installs cannot update themselves from here, and the page says why instead of offering a button:

| What it says | When |
|---|---|
| "This version runs from source. Update it with git pull." | VPinFE is running from a copy of its code rather than a release download |
| "This version was not published as a release, so there is nothing newer to update to." | A build that is not a published release |
| "No release is published for this device's processor type." | No download matches its hardware |
| "The latest release is incomplete, so there is nothing to update to yet." | Try again later |
| "Updating from here is not supported on this operating system." | This operating system updates another way |
| "Drag VPinFE to Applications and open it from there to update." | A Mac running VPinFE from the disk image or another folder |
| "VPinFE cannot replace itself here. Move it to Applications to update." | A Mac where VPinFE is in a folder it cannot write to |

**Software** repeats the **Browser** row from the grid.  A device that is not answering shows its state, when it was last seen and **Try Again**.  It does not say "up to date" for something nobody asked.

### Capabilities

**Capabilities** lists what the device offers: Capture, Launch, Launchers, Media Playback, Peripherals, Play and Players.  Each is **Available** or **Not offered**, or **Cannot be determined** when the device is not answering and the page cannot tell.  A device that declares none says "This device declares nothing".  Look here when a command is missing from a device's menu.

### Logs

**Logs** shows the newest records from that device's own log, with the time, the level and where each came from.  Warnings and errors are colored, and a message that spans lines, such as a traceback, stays together under the record that caused it.  The path of the log file is under the records, for when you want the rest.

Only a device that offers to share its log has this section.  [Logs](Logs) reads this install's log in full.  "Nothing has been written to the log on this device" means a quiet device, which is good news.  A device that is not answering shows its state and **Try Again**, and one too old to share its log says so.

## Forgetting a device, and adding one yourself

**Forget** removes a device's entry from the list.  It asks first, and nothing on the device changes.  An install that appears on the network again is listed again.  A mobile device you added manually stays out until you add it again.  You cannot forget the device you are using, since it would announce itself at once.  With several selected, it asks about all of them.

The plus button reads **Add VPX Mobile**.  It asks for an **Address** and a **Port**, which VPX Mobile shows once its web server is on.  Turning that on is a setting inside VPX.  A port is a number from 1 to 65535.  If the device does not answer, the dialog says "Check that the device is awake, VPX is open and its web server is on", and **Add anyway** adds a device you know is just off for now.

A mobile device has its own panel.  It lists what the device is **Carrying**, with a **Remove** on each, and what you can send to it under **Sending**.  You can change its **Address** and **Port** there.  [Playing on a Mobile Device](Playing-on-a-Mobile-Device) covers both.

## The menu

The menu for a device, or for several selected, runs a command on it:

- **Open the Frontend**, **Close the Frontend** and **Restart the Frontend** open, close or reopen the frontend's windows, and VPinFE keeps running.  A device with the windows closed offers **Open the Frontend**, and one with them open offers **Close the Frontend** and **Restart the Frontend**.
- **Restart VPinFE** and **Quit VPinFE**.  After a quit, VPinFE has to be started again on that device.
- **Reboot** and **Power off** act on the whole device.  [Shutdown and Reboot](Shutdown-and-Reboot) covers them.

**Restart VPinFE**, **Quit VPinFE**, **Reboot** and **Power off** ask first.  The question says which device it will happen on, and that it happens now.  The three Frontend commands do not ask.  With several devices selected it asks once for all of them, for example "VPinFE quits on 3 devices. It has to be started again on each."  If one fails it is reported by name, and the rest carry on.

## When something looks wrong

- A device is not in the list.  Press the refresh button once it is on and running VPinFE.  A mobile device has to be added manually.
- **Not answering** for a device that is on.  Press **Try Again** on its panel.
- **Certificate changed**.  The device shows a different certificate than when you paired.  Pair again to trust the one it shows now.  [HTTPS](HTTPS) covers certificates.
- **Cannot Be Asked**.  The entry was made before the device said which port it uses.  It becomes reachable once it appears on the network again.
- There is no _Update To_ for a device.  Read the note under **Version**.  The install may run from source, or there may be no release for its hardware.
- A command is missing from the menu.  **Capabilities** shows whether that device offers it.
- You want to see why a device misbehaves without going over to it.  Select it and open **Logs**.
- A table is stuck on another device.  Select that device and press **Close the Table** on its **Playing** row.
