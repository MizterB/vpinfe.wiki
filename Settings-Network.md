# Network

Most installs run on the defaults and never open Network.  You open it to:

- Reach the Manager, VPinFE's library and settings pages, from another device
- Keep the Manager to the VPinFE device, the one VPinFE is installed on
- Move a port that something else is holding
- Play a library held on another device

It is a page of [Settings](Settings), under **VPinFE**.

![Settings > VPinFE > Network with Connections and Shared Library](images/settings-network.png)

A change here does nothing until VPinFE restarts.  After you change one, a **Restart needed** chip appears beside it, and the Manager keeps a line over the page with **Restart VPinFE**.  The chip goes when the restart has happened, or when you change the setting back.  [The-Manager](The-Manager) covers that line.

## What reaches what

The **Port** serves the Manager, the remote, the mobile pages, the HTTP API, and the themes and table media the frontend's own windows load.  The **Window Port** is how those windows talk to VPinFE, and it answers the VPinFE device only.

Another device signs in to the Manager once, with a code that shows on the VPinFE device's screen.  Anyone who can reach the address can ask for that code, so keep it on a network you trust, or keep it to the VPinFE device with **Reachable From**, below.  [Signing-In](Signing-In) covers the code, and [Security](Security) covers who can do what.

## The settings

### Connections

| Setting | Default | What it is for |
|---|---|---|
| **Port** | 8001 | The port for the Manager (at `/` and `/manager`), the remote (at `/remote`), the HTTP API, the mobile pages, and the themes and table media the frontend's windows load.  Browsers on any device you let in, and other installs, use it.  Under it, **From another device, open** gives the address to type on the other device. |
| **Reachable From** | Your Network | Which devices can open VPinFE.  **Your Network** answers every device that can reach this one.  **This Device Only** answers the VPinFE device and keeps every other device out, the Remote included. |
| **Window Port** | 8002 | The port the windows and the theme use to talk to VPinFE.  There is no setting to open it: it can start a game and power the device off, so it answers this device only. |

A port is a number from 1 to 65535.  A field is checked and saved when you leave it or press Enter.

### Shared Library

| Setting | Default | What it is for |
|---|---|---|
| **Library** | empty | Which device this one reads its library from.  Empty means it holds its own.  Devices on your network are offered; type an address for one that is not. |
| **Verify Shared Library** | off | On startup, checks that the library this device reads is the one on disk here, by comparing file hashes.  It reports what does not match and changes nothing. |

## Ports that are refused

A port is checked when you leave the field.  One that fails is not written, and the field says why.

| It says | It means |
|---|---|
| "Use a port from 1 to 65535" | The number is outside that range, or is not a number. |
| "{setting} already uses port {port}" | The other port setting holds that number, and the name is the other one.  Typing 8002 into **Port** says "Window Port already uses port 8002". |
| "Port {port} is in use by another program" | Something on this device already answers on that number. |

The last one is skipped for a port this VPinFE is itself serving, so putting a field back to the number it is running on is not refused.  A port that cannot be used would otherwise only show up as an install that does not start again after the restart.

An old copy of VPinFE that is still running holds its ports, which is the usual cause of the last message.  Close it, or pick another number.

A port is checked again when VPinFE starts, for a number typed into the settings file by hand.  A start that cannot go ahead says which setting to change, in the terminal and in [Logs](Logs), for example "Port is set to 8001, and another program is using it.  Change Port (network.http_port) or close that program."  Two settings on one number are reported the same way.

## Reaching the Manager from another device

Leave **Reachable From** at Your Network.  The line under **Port** gives the address to open on the other device, such as `http://<address>:8001`.  If it is not shown, find the VPinFE device's address on your network and open `http://<address>:8001`.  [The-Manager](The-Manager) covers the ways in.

To find the address:

- **Windows**: open a Command Prompt and type `ipconfig`.  The address is the IPv4 line under your network connection.
- **macOS**: open System Settings, then Network, and choose the connection that is in use.  The address is shown under its details.
- **Linux**: type `ip addr` in a terminal, or look in your desktop's network settings.

On a home network the address usually looks like 192.168.1.20.  It can change when the router restarts.  If you bookmark it, ask your router to always give the VPinFE device the same address, which most routers call an address reservation or a static lease.

The page on [Devices](Devices) shows the address of every other install VPinFE has heard from, if you have more than one.

If another device cannot connect, the cause is usually **Reachable From** set to This Device Only, or a firewall on the VPinFE device blocking the port.  To reach the VPinFE device from outside your network, see [From-Another-Network](From-Another-Network).

## Keeping the Manager to the VPinFE device

Set **Reachable From** to This Device Only and restart.  The Manager, the API, the remote and the mobile pages then answer on the VPinFE device only, and another device or another install can no longer reach it.

If you opened the Manager on the VPinFE device at 127.0.0.1 or localhost, the change is saved and waits for the restart.  If you opened it any other way, such as from another device or through the VPinFE device's own network address, saving would cut you off, so it asks first.  The question is "Change “Reachable From”?", with the line "After the restart, the Manager will be out of reach from this device."  **Change** saves it.  **Cancel** does not, and the page reverts to the address it had.

It does not ask when the setting is back on Your Network.

To undo it from the VPinFE device, set **Reachable From** back to Your Network and restart.

## Moving a port

Change **Port**, restart, and open the new port.  The Manager that was open follows the restart by itself, even at a new port.  Any other tab or bookmark needs the new address.

## Playing a library held on another device

**Library** is a choice you can type into.  Empty means this device holds its own library, which is every setup with one device.  Otherwise it is the address of another VPinFE install, such as `http://<address>:8001`, and this device reads its games from that install.

The list offers the installs on your network that have the **Library** feature, written "{name} - {address}".  [Devices](Devices) lists the same installs.  An install on another network, or one that does not announce itself, is typed in as an address.  Clear the field to go back to a library of its own.

With a library set, the frontend's windows ask that install for its games, its media and its own theme server port.  This device's **HTTP Port** and **Theme Server Port** describe what this device serves, not what it reads from.  On the install that holds the library:

- **HTTP Address** has to answer other devices, which the default does.
- **Theme Server Address** has to be opened past 127.0.0.1, or the frontend's windows on the reading device have no pictures or videos to show.  That is the setting whose line warns that it shares read access to the library.

Restart both installs.  Opening the theme server shares the library's media with the network, so do it on a network you trust.

When **Frontend** is on and **Library** is off on [Settings-This-Device](Settings-This-Device), this field is required.  It reads "No library chosen, and this device holds none of its own", because a frontend with no games to launch has nothing to show.  Either choose a library here or turn **Library** on.

**Verify Shared Library** matters only with a **Library** set.  On startup VPinFE compares the files on this device's disk with the games that library lists, by hashes.  A mismatch is the difference between a game that launches and one that fails for want of a file.  Turn it on, restart, and read the line in [Logs](Logs): it says how many tables match when all is well, and warns with the counts missing, different and not checkable when it is not.  It changes nothing.

[Several-Devices](Several-Devices) explains how devices are meant to work together.

## Other things you may want

To open the mobile pages to a mobile device, use **Port** and **Reachable From**, because the pages are on it.  [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) and [The-Remote](The-Remote) say how to open them.

To work on a theme from another device, open the address under **Port** there.  A device you have signed in can load the themes and the library's media, and a device that has not signed in cannot.  [For-Theme-Authors](For-Theme-Authors) covers theme work.

## When something looks wrong

- A port says it is in use.  Another program, or an old copy of VPinFE that is still running, holds it.  Pick another number or close the program.
- A port says another setting already uses it.  The two ports must differ.  The message names the one that has it.
- The Manager does not open after a restart.  A changed **Port** or **Reachable From** moved it.
- Another device cannot reach the Manager.  **Reachable From** is This Device Only, or a firewall on the VPinFE device is blocking the port.
- A device shows its games with no pictures.  The install holding the library has **Theme Server Address** at 127.0.0.1.
- A device shows no games at all.  **Library** is empty and this device has none of its own, or the install named there is off or unreachable.  [Devices](Devices) shows whether it answers.
- A change seems to do nothing.  The **Restart needed** chip is still showing.  Restart VPinFE from the line over the page.
