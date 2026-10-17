# Signing In

Open VPinFE from a laptop, a tablet or any other device and it asks you to sign in.  There is no password.  A six-digit code appears on the screen of the VPinFE device, the one VPinFE is installed on, and you type it into the browser, and that browser stays signed in until you sign it out or leave it unused for 90 days.

On the VPinFE device itself, nothing asks you for anything.

## Signing in from another device

Do this the first time you open the Manager, VPinFE's library and settings pages, from another device.

1. Open the VPinFE device's address in the browser, such as `http://192.168.1.50:8001`.  The terminal VPinFE started from prints it, and [Settings-Network](Settings-Network) shows the port.
2. Choose **Request a Code**.
3. On the VPinFE device, choose **Show** when it says a browser wants to sign in.
4. Type the six digits in the other browser and choose **Sign In**.

![the window on the VPinFE device's screen: a browser at an address wants to sign in, with the six digits to type there](images/security-code.png)

The page you opened is titled **Sign In to Game Room**, with the VPinFE device's own name, so you can tell which install you are signing in to.  Name it under **Name** on [Settings-This-Device](Settings-This-Device) if you run more than one.

### Where the code shows

- With the frontend, the part you play on, running, on its screen.
- In a Manager open on the VPinFE device.
- In the terminal VPinFE started from, if you started it with `--headless`.  The code is printed there and not in the log.

If a table is running on the VPinFE device, exit it first.  The code does not show while one plays.

If you cannot get to any of these, sign in with an authenticator app instead.

### How long it lasts

- The code works for 10 minutes.  Five wrong tries use it up, and you ask for a new one.
- You can ask for a new code every 30 seconds, and the wait grows if codes keep getting used up by wrong tries.
- If you choose **Ignore** on the VPinFE device, VPinFE stops showing requests from that browser's address until it restarts.

## Staying signed in

Everything about who is signed in is in the **Sign In** section of **VPinFE > Security** in [Settings](Settings).

- **Waiting** shows while a browser is asking for a code, with its address and how long ago it asked.  It is only a notice.  **Show** and **Ignore** stay on the VPinFE device's screen, beside the code.
- **Signed In** says how many browsers are signed in and when one last signed in.  Choose it to open the list.  Each browser shows its name and address, how it signed in (**Owner** with a code from the VPinFE device, **Remote** from a phone that scanned the Remote's code), the day it first signed in and when it was last used.
- **Sign Out** in the list ends the browsers you picked, and **Sign Out Everywhere** ends all of them.  Each asks for a new code to sign in again.  Signing out the browser you are using asks first, then takes you back to the sign-in page.

![Settings > Security with the Sign In section: a summary of three browsers signed in and when one last signed in](images/security-signed-in.png)

![The Signed In list: each browser with its address, how it signed in, the day it first signed in and when it was last used, and Sign Out and Sign Out Everywhere](images/security-signed-in-list.png)

A sign-in belongs to the address you typed in the browser, a number like `192.168.1.50` or a name like `game-room.local`.  A name survives the VPinFE device getting a new number from your router.  The same device under a different name, such as a VPN name, asks again.  Tailscale's name for the device works at home and away, so it needs only one sign-in.

## An authenticator app

An authenticator app on your phone, such as Apple Passwords, Google Authenticator or 1Password, is optional.  It signs a browser in from any address and answers a Confirm, without anyone looking at the VPinFE device's screen.  Choose it if the VPinFE device is in another room, or has no screen to read.

Set it up under **Authenticator** on **VPinFE > Security**:

1. Choose **Set Up**.
2. Scan the code with your authenticator app, or type in the **Key** shown beside it.
3. Type the six digits the app shows.

![the Authenticator step: a code to scan with an authenticator app and a box for the six digits it shows](images/security-authenticator.png)

VPinFE offers it once, right after your first sign-in.  **Not Now** skips it, and you can set it up any time under **Authenticator**.  After an upgrade, **What's New** lists it as a step until you set it up.  **What's New** is also under About.

When the app is set up:

- Its six digits sign you in from any browser, at any address, and answer a Confirm.  [Confirming-a-Change](Confirming-a-Change) explains the Confirm.
- Typing wrong digits from the app makes VPinFE wait longer each time, up to an hour.
- **Show Sign-In Codes on Game Room's Screen** is a switch under **Authenticator**, with the VPinFE device's own name.  Switch it off once the app works, and only the app signs a browser in.  Confirm codes still show.  If you lose the app with the switch off, no other device can sign in.
- **Set Up Again** is for a new phone.  The old app keeps working until the new one's first code is accepted.
- **Remove** puts signing in and confirming back on the codes on the screen.  Browsers already signed in stay signed in.

If you lose the phone, browsers that are already signed in keep working.  At the VPinFE device itself nothing asks for a code, so open the Manager there and switch the codes back on, or choose **Remove**, then set up the new phone.

## A phone on the Remote

A phone joins with the Remote code instead of a sign-in code.  Scan it from **Remote** on the frontend's main menu or **On your phone** at the foot of the Manager's left menu.  The code carries a pass that lets the phone browse and play, and nothing else.  A visitor joins the same way, with **Join**.

**New Remote Code**, on the same **VPinFE on your phone** sheet, makes the old code stop working and signs out the phones that used it.  A phone that opens the Manager instead is a browser like any other, and signs in with a code.  [The-Remote](The-Remote) shows what a phone can do.

## Another VPinFE

To manage another VPinFE from this one, [Devices](Devices) asks for a pairing code the first time.  The other install shows six digits on its screen, headed **Pairing Code**, and you type them under **Pair**.  For an install with no screen, choose **Use a Token** and paste a Full Control token made on it.

## When something looks wrong

- No code shows on the VPinFE device.  A table is running, or the frontend is off.  Exit the table, or look in the Manager open on that device or in the terminal.
- **Show** does nothing, or the window is closed.  You may have chosen **Ignore**.  Restart VPinFE, or sign in with the app.
- The page says to wait.  You asked for codes too quickly.  Wait a little, then ask once.
- The code is refused.  It is older than 10 minutes, or used up by wrong tries.  Choose **Request a Code** again.
- You are asked again for a code you already gave.  You opened VPinFE under a different name or number than last time.  Use the same one each time.
