# Confirming a Change

You are signed in from another device, you choose something in the Manager, VPinFE's library and settings pages, and it asks for a second code.  That is a Confirm.  VPinFE asks for one only before a few bigger changes: running a program on the VPinFE device, the one VPinFE is installed on, changing the backups that let you undo, letting someone else in, or turning the device off.  Everything else in the Manager, and everything you do on the VPinFE device itself, never asks.

Answer one and you can make these changes for the next 30 minutes.  The 30 minutes start again each time you use one.  Signing in counts as a Confirm, so the first change after a sign-in goes straight through.

## Changes that need a Confirm

What runs on the VPinFE device:

- The commands VPinFE runs, and the program paths and options behind them, such as a launcher's program or the paths on **Tools**
- Downloading a tool
- Where themes come from, other than the official VPinFE Theme List
- Trusting a theme or an extension someone else made
- Installing an update

What destroys the way back:

- Restoring a backup, changing where backups are kept, deleting a backup
- **Delete from Disk**
- Going back to the release you upgraded from, which [Backups](Backups) covers

What hands out access:

- Creating a token
- Setting up an authenticator app, or switching off the codes on the screen
- The two lists on this page, **Trusted Proxies** and **Trusted Networks**

What takes the VPinFE device down:

- **Power Off**, **Reboot**, **Restart VPinFE** and **Quit VPinFE**

None of the rest asks.  Games, tables, media, collections, players, matching, scans and ordinary settings are the work you do in the Manager every day, and they stay as they are.  Pairing another VPinFE asks for its own code, shown on that device.  [Devices](Devices) covers it.

## Answering a Confirm

The window is titled **Confirm on “Game Room”**, with the VPinFE device's own name.  Type the six digits there, using one of three ways.

- A code on the VPinFE device.  VPinFE shows six digits on the device's screen the moment the window opens, with no **Show** to press, headed **Confirm Code**.
  - It says who is asking, such as “Safari on iPad at ipad.lan”, that the code allows a change that needs a Confirm, how long the code works, and how long the Confirm lasts.
  - With the frontend running, that is its screen, and a Manager open on the VPinFE device shows it too.  The terminal VPinFE started from prints it as well.
  - The code works for 10 minutes, and a few wrong tries use it up.  You can ask for a new one.
  - **Close** only hides the window, and the code keeps working.
  - Once confirmed, that browser can keep making changes until it has gone 30 minutes without one.
- An authenticator app.  Choose **Use Authenticator App** and type the six digits it shows.  No one needs to look at the VPinFE device.  [Signing In](Signing-In) sets one up.
- A connection VPinFE trusts.  Nothing to type.  If you reach VPinFE over HTTPS, through a proxy you listed or from a network you listed, such as your VPN, the window never opens.  The next section explains why.

When you have both an app and the screen, **Use Authenticator App** and **Use Code From Game Room** switch between them.

A program with a token can ask you to make one of these changes for it.  It does not hold a Confirm itself.  [Scripts and Other Programs](Scripts-and-Other-Programs) shows how you approve one.

## Encrypted connections

A code typed on a page that travels over plain HTTP can be read by someone on the same network, so VPinFE skips the Confirm only when the connection is already encrypted or comes from somewhere you have told it to trust.  It never skips the sign-in.

You tell VPinFE what to trust under **Encrypted Connections** on **VPinFE > Security** in [Settings](Settings).  Serving [HTTPS](HTTPS) yourself skips the Confirm without any list, and the two lists cover the other two ways in.  They answer different questions.

### Trusted Networks

**Trusted Networks** lists the networks whose devices skip the Confirm.  List only a network whose traffic is already encrypted, such as your VPN.  Each entry is one address, such as `192.168.1.20`, or a range no wider than a /24 (256 addresses), such as `10.8.0.0/24`.

- **Add Network** takes an address or range, in **Address Range**.
- **Add Tailscale** adds the range Tailscale connects from, so a device on your tailnet skips the Confirm.  [From Another Network](From-Another-Network) explains why a VPN is the way to reach VPinFE from outside.
- The remove button beside an entry takes the network off the list.

An entry trusts every device on that network.  List one that is not encrypted, such as your home Wi-Fi, and every device on it skips the Confirm for good.  That is why VPinFE refuses a range wider than a /24, or a /64 for IPv6, and says so.  **Add Tailscale** is the one entry allowed to be wider.

### Trusted Proxies

A proxy is a program that stands between the browser and VPinFE and serves it over HTTPS, such as Caddy or nginx.  To the VPinFE device, every request then comes from the proxy.  VPinFE needs to know the proxy is yours before it believes what the proxy says about the connection: that it was HTTPS, and which device is really asking.

**Trusted Proxies** lists the proxies VPinFE should believe.  **Add Proxy** takes one **Address**, because a range would let a whole network claim to be a proxy.  [HTTPS](HTTPS) walks through setting one up.

A proxy on the VPinFE device itself only counts once VPinFE serves HTTPS too, because until then VPinFE cannot tell it from the frontend's own windows.  The list says so while it holds an address on the device and HTTPS is off.

## If a Confirm asks too often, or not at all

- It asks every time you come back after a break.  A Confirm lasts 30 minutes from the last change that needed one.  An authenticator app answers it in a few seconds.
- It never asks.  You may be on the VPinFE device itself, or on a network in **Trusted Networks**.
- It asks over a VPN you listed.  VPinFE goes by the address the connection really comes from, so the entry must hold the range your VPN connects from.  With Tailscale, **Add Tailscale** adds it.
- You can see the window and not the code.  A table is running on the VPinFE device, or the frontend is off.  Exit the table, or look in a Manager open on the VPinFE device.
