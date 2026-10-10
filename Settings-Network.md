# Network

This is where you decide which ports and addresses VPinFE answers on, who can reach them, and whether this device keeps its own game library or reads another one's.  It is a page of [Settings](Settings), under **VPinFE**.

Most people come here with one of four questions: "how do I reach the Console from another computer?", "how do I keep it to this computer?", "why does it say a port is in use?" and "how do I make this cabinet play a library held on another computer?"  Each is answered below.

<!-- SCREENSHOT settings-network.png | Settings > VPinFE > Network with Local Services and Remote Services -->

The page head reads "Changes take effect after VPinFE restarts."  Every setting here is read once, when VPinFE starts, so none of them changes anything until then.  After you change one, a chip reading "Restart needed" appears beside it, and the Console keeps a line over the page with **Restart VPinFE**.  The chip goes when the restart has happened, or when you put the setting back.  [The-Console](The-Console) covers that line.

## What reaches what

VPinFE serves three things on this device, and the settings on this page are their ports and addresses.

| Service | Setting | Default | What it serves | Who uses it |
|---|---|---|---|---|
| Theme server | **Theme Server Port**, **Theme Server Address** | 8000, 127.0.0.1 | Theme packages and your table media | The frontend's windows |
| WebSocket bridge | **WebSocket Bridge Port** | 8002 | The channel the windows and the theme use to talk to VPinFE | The frontend's windows, on this device |
| Web server | **HTTP Port**, **HTTP Address** | 8001, 0.0.0.0 | The Console at `/` and `/console`, the remote at `/remote`, the HTTP API at `/api/v1`, and the mobile pages | Browsers on any computer or mobile device you let in, and other installs |

The bridge has a port and no address setting, and its line reads "Port the frontend windows and the theme use to talk to VPinFE.  Reachable from this device only."  It can start a game and power the machine off, so there is no setting that opens it to the network.

The web server has no sign-in.  Anyone who can reach its address can use the Console, so keep it on a network you trust, or keep it to this device with **HTTP Address**, below.

## The page

The title is "Network".  There are two headings.

### Local services

| Setting | Default | Its line |
|---|---|---|
| **Theme Server Port** | 8000 | none |
| **Theme Server Address** | 127.0.0.1 | "Which address to serve theme packages and table media on.  The default answers this device only.  Opening it wider shares read access to your table library." |
| **WebSocket Bridge Port** | 8002 | "Port the frontend windows and the theme use to talk to VPinFE.  Reachable from this device only." |
| **HTTP Port** | 8001 | "Port this device answers on: the HTTP API, the Console, and the remote and mobile pages" |
| **HTTP Address** | 0.0.0.0 | "Which address to serve on.  The default answers every interface - set 127.0.0.1 to reach it only from this device." |

A port is a number from 1 to 65535.  An address is the one VPinFE listens on.  0.0.0.0 means every interface this computer has, so other computers can reach it.  127.0.0.1 means this computer only.

The two addresses are text fields and the three ports are number fields.  A field is checked and saved when you leave it or press Enter.

### Remote services

| Setting | Default | Its line |
|---|---|---|
| **Library** | empty | "Which device this one reads its library from.  Empty means it holds its own.  Devices on your network are offered; type an address for one that is not." |
| **Verify Shared Library** | off | "On startup, check that the library this device reads is the one on disk here, by comparing file hashes.  Reports what does not match, and changes nothing." |

## Ports that are refused

A port is checked at the field when you leave it.  A port that fails is not written, and the field says why.

| It says | It means |
|---|---|
| "Use a port from 1 to 65535" | The number is outside that range, or is not a number at all. |
| "{setting} already uses port {port}" | Another of the three port settings holds that number.  The name is the other one: typing 8002 into **HTTP Port** says "WebSocket Bridge Port already uses port 8002". |
| "Port {port} is in use by another program" | Something on this computer already answers on that number. |

The last one is skipped for a port this VPinFE is itself serving, so putting a field back to the number it is running on is not refused.  What is listening is a fact about the computer the setting belongs to, so the check is made by that device.

Refusing a port when it is typed matters because a port is read once, at startup.  A bad one would be found by an install that did not come back.

## Keeping the Console to this device

**HTTP Address** set to 127.0.0.1 makes the Console, the API, the remote and the mobile pages answer on this computer only.  After the restart, another computer, a mobile device or another install can no longer reach it.

If you opened the Console from this computer at 127.0.0.1 or localhost, the change is saved and waits for the restart.  If you opened it any other way, such as from another device or through this computer's own network address, saving it would cut you off, so it asks first.  The question is "Change “HTTP Address”?" with the line "After the restart, the Console will be out of reach from this device."  **Change** saves it.  **Cancel** does not, and the page redraws with the address it had.

It asks for any address other than the default, because any other address narrows who can reach the Console, not only 127.0.0.1.  It does not ask when the field is empty or back on 0.0.0.0.  **Theme Server Address** does not ask at all, and its own line warns about the other direction: opening it wider shares your library.

To undo it from this computer, set **HTTP Address** back to 0.0.0.0 and restart.

## Reading the library from another device

**Library** is a choice you can type into.  Empty means this device holds its own library, which is every single-computer setup.  Otherwise it is the address of another VPinFE install, such as `http://<address>:8001`, and this device reads its games from that install.

The list offers the installs on your network that have the **Library** feature, written "{name} - {address}".  [Devices](Devices) lists the same installs.  An install on another network, or one that does not announce itself, is typed in as an address.  Clear the field to go back to a library of its own.

With a library set, the frontend's windows ask that install for its games, its media and its own theme server port.  This device's **HTTP Port** and **Theme Server Port** describe what this device serves, not what it reads from.  On the install that holds the library:

- **HTTP Address** has to answer other computers, which the default does.
- **Theme Server Address** has to be opened past 127.0.0.1, or the windows have no pictures or videos to show.  That is the setting whose line warns that it shares read access to the library.

The field is required when **Frontend** is on and **Library** is off on [Settings-This-Device](Settings-This-Device) with no library chosen.  The field is marked and reads "No library chosen, and this device holds none of its own", because a frontend with no games to launch has nothing to show.  Either choose a library here or turn **Library** on.

**Verify Shared Library** matters only with a **Library** set.  On startup VPinFE compares the files on this device's disk with the games that library lists, by hashes.  A mismatch is the difference between a game that launches and one that fails for want of a file.  The result goes to [Logs](Logs): "Shared library verified: {count} tables match" at the Info level when all is well, and a warning with the counts missing, different and not checkable when it is not.  It changes nothing.  A warning shows at every level except **Error**.  [Settings-This-Device](Settings-This-Device) covers that setting.

[Several-Machines](Several-Machines) explains how machines are meant to work together.

## Jobs people do here

To reach the Console from another computer, leave **HTTP Address** at 0.0.0.0, find this computer's address on your network, and open `http://<address>:8001` on the other computer.  [The-Console](The-Console) covers the ways in.

To keep the Console to this computer, set **HTTP Address** to 127.0.0.1 and restart.

To move the Console to another port, change **HTTP Port**, restart, and open the new port.  The Console that was open follows the restart by itself, even at a new port.

To open the mobile pages to a mobile device, use the web server's **HTTP Port** and **HTTP Address**, because the pages are on it.  [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device) and [The-Remote](The-Remote) say how to open them.

To make a cabinet play a library held elsewhere, choose that install under **Library** on the cabinet.  On the install holding the library, set **Theme Server Address** to 0.0.0.0.  Restart both.

To work on a theme from another computer, set **Theme Server Address** to 0.0.0.0 and restart, knowing that shares the library's media with the network.  [For-Theme-Authors](For-Theme-Authors) covers theme work.

To check that two machines see the same files, turn **Verify Shared Library** on, restart, and read the line in [Logs](Logs).

## When something looks wrong

- A port says it is in use.  Another program, or an old copy of VPinFE that is still running, holds it.  Pick another number or close the program.
- A port says another setting already uses it.  The three ports must differ.  The message names the one that has it.
- The Console does not open after a restart.  A changed **HTTP Port** or **HTTP Address** moved it.  Any other tab or bookmark needs the new address.
- Another computer cannot reach the Console.  **HTTP Address** is 127.0.0.1, or a firewall on this computer is blocking the port.
- A cabinet shows its games with no pictures.  The install holding the library has **Theme Server Address** at 127.0.0.1.
- A cabinet shows no games at all.  **Library** is empty and this device has none of its own, or the install named there is off or unreachable.  [Devices](Devices) shows whether it answers.
- A change seems to do nothing.  The "Restart needed" chip is still showing.  Restart VPinFE from the line over the page.
