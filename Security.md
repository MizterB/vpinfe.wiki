# Security

VPinFE is more than the screen you play on.  It also runs the Manager, where you manage your games, and the Remote, where you pick one from the sofa.  You can open both from a mobile device or laptop on your network, so you do not have to walk over to the VPinFE device, the one VPinFE is installed on, every time you want to change something.  Other programs can use the same address too: a script, a home-automation system or another VPinFE can launch a game, rate one or edit your library for you.

That is the catch.  Anyone else on the same Wi-Fi can type in the same address, and so can any program on it.  The Manager can delete games, run programs and turn the device off, and a guest, a smart TV or a stranger on a shared network should not get that.

So VPinFE checks who is asking, and tries to stay out of your way while it does.  Nobody sets a password.  When a new browser wants into the Manager, a six-digit code appears on the VPinFE device's screen, and if you can read it you are allowed in.  The window names who is asking, such as “Safari on iPad at ipad.lan”, so you can tell your own request from someone else's.  Type the code once and that browser stays signed in until it goes unused for 90 days.  A program you want to let in gets a token, a long secret you create for it.  Playing on the VPinFE device never asks you anything, and the Remote opens from its own QR code.  A short list of bigger changes, such as running programs, letting someone in or turning the device off, asks for a second code first, which VPinFE calls a Confirm.

## What you will notice

| When you | You see | More |
|---|---|---|
| Play on the VPinFE device | Nothing | |
| Open the Manager from a laptop or tablet for the first time | The sign-in page.  Choose **Request a Code** and type the six digits from the VPinFE device's screen | [Signing-In](Signing-In) |
| Use the Remote on a mobile device | Nothing to sign in to.  Scan its QR code and go.  It can browse, launch, stop and rate, and it cannot change your library | [The-Remote](The-Remote) |
| Let a script or a home-automation system use VPinFE | You create a token for it, and it sends the token with each request | [Scripts-and-Other-Programs](Scripts-and-Other-Programs) |
| Make one of the bigger changes | A second code, which covers your changes until you go 30 minutes without one | [Confirming-a-Change](Confirming-a-Change) |

## If your network is not just yours

A home network needs nothing more.  If other people share yours, these are worth checking.

- If guests, a shared building, a hotel, a venue or a show are on your network, other devices can still open the address, and all they get is the sign-in page.  A request to sign in shows on the VPinFE device with **Show** and **Ignore**, and no code appears until you choose **Show**.  If you never open VPinFE from another device, set **Reachable From** to This Device Only and other devices cannot open it at all.  [Settings-Network](Settings-Network)
- If people can see the VPinFE device's screen, they can read a sign-in code there too.  Set up an authenticator app and switch off the codes on the screen, and only the app signs a browser in.  [Signing-In](Signing-In)

If you are unsure, leave everything as it is.

## Reaching VPinFE some other way

- To reach VPinFE from outside your home, use a VPN.  [From-Another-Network](From-Another-Network)
- To keep what you send private even on your own network, serve VPinFE over HTTPS.  [HTTPS](HTTPS)
- With more than one VPinFE device, each signs in to the other once, with a pairing code.  [Several-Devices](Several-Devices)

## What this does not cover

- Table scripts.  Every table is community code that Visual Pinball runs, and VPinFE cannot check what it does.
- Files that reach your game folders another way, such as over a file share.  They never pass through VPinFE.
- Someone who can change traffic on your network, not only read it.  On plain HTTP they can change a page while you have it open.  [HTTPS](HTTPS) closes that.

## Themes and extensions from other people

A theme that is not on the official VPinFE Theme List, or an extension that did not come with VPinFE, stays off until you accept it.  Accepting is a change that needs a Confirm, and the window that asks says what you are agreeing to.  [Themes](Themes) and [Extensions](Extensions) cover both.

## The details

### What each kind of change needs

VPinFE sorts what can be done into three kinds, by what can go wrong.

| Kind of change | What it covers | Who can make it |
|---|---|---|
| Playing | Browse your games, launch and stop a table, press a button, rate, favorite, take a picture | You on the VPinFE device.  A mobile device that scanned the Remote code.  A script with a token.  A browser that has signed in |
| Library work | Games, tables, media, collections, players, matching, scans and ordinary settings | A browser that has signed in.  A script with a Full Control token.  Another VPinFE you paired with ([Devices](Devices)) |
| A change that needs a Confirm | What runs, the way back, who can sign in and power | You on the VPinFE device.  A browser that has signed in and answered a second code |

### What is open to your network

VPinFE runs a small web server on the device it is installed on.  By default it serves the Manager, the Remote, the API that other programs use, and the themes and table media the frontend loads.  That is port 8001, on every network the device is connected to, so a laptop or a mobile device can open it.  The frontend's own windows talk to VPinFE over a second port that stays on that device.  [Installation](Installation) lists both ports.

VPinFE also announces its name, version, port and which features are on, on the local network, so that other installs can find it.  It says nothing about your games.

### The same on every system

Security works the same on Windows, macOS, Linux and VPinOS: the same sign-in, the same Confirm, the same page under **VPinFE > Security**.

- Another device can open VPinFE only if the VPinFE device lets port 8001 in, and a firewall on the device decides that.  [Installation](Installation) covers it.
- A code shows on the frontend's screen when the frontend is running, and in a Manager open on the VPinFE device.  The terminal VPinFE started from prints it too, and is where it shows when neither is open.
- Getting a certificate for [HTTPS](HTTPS) depends on the system and the network.  The steps in VPinFE are the same.

### Where to act

Everything you can change is under **VPinFE > Security** in [Settings](Settings), except **Reachable From**, which is on [Settings-Network](Settings-Network).  **Sign In** (who is waiting and who is signed in) and **Authenticator** are covered in [Signing-In](Signing-In), **Encrypted Connections** (**Trusted Proxies** and **Trusted Networks**) in [Confirming-a-Change](Confirming-a-Change), **HTTPS** in [HTTPS](HTTPS), and **Tokens** in [Scripts-and-Other-Programs](Scripts-and-Other-Programs).
