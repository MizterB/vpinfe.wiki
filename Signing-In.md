# Signing In

Open VPinFE from a laptop, a tablet or any other device and it asks you to sign in.  There is no password.  A six-digit code appears on the screen of the VPinFE device, the one VPinFE is installed on, and you type it into the browser, and that browser stays signed in until you sign it out or leave it unused for 90 days.

On the VPinFE device itself, nothing asks you for anything.

## Signing in from another device

Do this the first time you open the Manager, VPinFE's library and settings pages, from another device.

1. Open the VPinFE device's address in the browser, such as `http://192.168.1.50:8001`.  The terminal VPinFE started from prints it, and [Settings-Network](Settings-Network) shows the port.
2. Choose **Request a Code**.
3. On the VPinFE device, choose **Show** when it says who wants to sign in, such as “Safari on iPad at ipad.lan wants to sign in”.  Check that it names your device before you do.  If nothing there can show a code, VPinFE prints it in the terminal at once and there is no **Show**.
4. Type the six digits in the other browser and choose **Sign In**.

![the window on the VPinFE device's screen headed Sign-In Code: the six digits, who is asking, and how long the code and the sign-in last](images/security-code.png)

The page you opened is titled **Sign In to Game Room**, with the VPinFE device's own name, so you can tell which install you are signing in to.  Name it under **Name** on [Settings-This-Device](Settings-This-Device) if you run more than one.

### Where the code shows

- With the frontend, the part you play on, running, on its screen.
- In a Manager open on the VPinFE device.
- In the terminal VPinFE started from, every time a code is shown.  The code is printed there and not in the log.

The screen and the Manager ask **Show** or **Ignore** first.  With neither up, nothing can ask, so the terminal has the code at once.  The window is headed **Sign-In Code**.  It says who is asking (for example “Safari on iPad at ipad.lan”, or “The browser at 192.168.1.20” when VPinFE cannot tell which browser it is), to type the code there, how long the code works, and how long the sign-in lasts once it is typed.

If a table is running on the VPinFE device, exit it first.  The code does not show while one plays.

If you cannot get to any of these, sign in with an authenticator app instead.

### How long it lasts

- The code works for 10 minutes.  Five wrong tries use it up, and you ask for a new one.
- Once signed in, that browser stays signed in until it goes unused for 90 days.
- You can ask for a new code every 30 seconds, and the wait grows if codes keep getting used up by wrong tries.
- Choosing **Close** on the code ends the request, and you ask for a new code.
- If you choose **Ignore** on the VPinFE device, VPinFE stops showing requests from that browser's address until it restarts.

## Staying signed in

Everything about who is signed in is in the **Sign In** section of **VPinFE > Security** in [Settings](Settings).

- **Waiting** shows while a browser is asking for a code, with its address and how long ago it asked.  It is only a notice.  **Show** and **Ignore** stay on the VPinFE device's screen, beside the code.
- **Signed In** says how many browsers are signed in and when one last signed in.  Choose it to open the list.  Each browser shows its name and address, how it signed in (**Owner** with a code from the VPinFE device, **Remote** from a mobile device that scanned the Remote's code), the day it first signed in and when it was last used.
- **Sign Out** in the list ends the browsers you picked, and **Sign Out Everywhere** ends all of them.  Each asks for a new code to sign in again.  Signing out the browser you are using asks first, then takes you back to the sign-in page.

![Settings > Security with the Sign In section: a summary of three browsers signed in and when one last signed in](images/security-signed-in.png)

![The Signed In list: each browser with its address, how it signed in, the day it first signed in and when it was last used, and Sign Out and Sign Out Everywhere](images/security-signed-in-list.png)

A sign-in belongs to the address you typed in the browser, a number like `192.168.1.50` or a name like `game-room.local`.  A name survives the VPinFE device getting a new number from your router.  The same device under a different name, such as a VPN name, asks again.  Tailscale's name for the device works at home and away, so it needs only one sign-in.

## An authenticator app

An authenticator app on a mobile device, such as Apple Passwords, Google Authenticator or 1Password, is optional.  It signs a browser in from any address and answers a Confirm, without anyone looking at the VPinFE device's screen.  Choose it if the VPinFE device is in another room, or has no screen to read.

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
- **Set Up Again** is for a new mobile device.  The old app keeps working until the new one's first code is accepted.
- **Remove** puts signing in and confirming back on the codes on the screen.  Browsers already signed in stay signed in.

If you lose the mobile device, browsers that are already signed in keep working.  At the VPinFE device itself nothing asks for a code, so open the Manager there and switch the codes back on, or choose **Remove**, then set up the new one.

## A mobile device on the Remote

A mobile device joins with the Remote code instead of a sign-in code.  Scan it from **Remote** on the frontend's main menu or **On your phone** at the foot of the Manager's left menu.  The code carries a pass that lets the mobile device browse and play, and nothing else.  A visitor joins the same way, with **Join**.

**New Remote Code**, on the same **VPinFE on your phone** sheet, makes the old code stop working and signs out the mobile devices that used it.  A mobile device that opens the Manager instead is a browser like any other, and signs in with a code.  [The-Remote](The-Remote) shows what a mobile device can do.

## Another VPinFE

To manage another VPinFE from this one, [Devices](Devices) asks for a pairing code the first time.  The other install shows six digits at once on its screen and in its terminal, headed **Pairing Code**.  It says which VPinFE device is asking, by its name and where it is, and that typing the code gives that device full control of the one showing it.  You type the digits under **Pair**.  A pairing stays until you remove it under **Security** > **Tokens**.  For an install with no screen, choose **Use a Token** and paste a Full Control token made on it.

## When something looks wrong

- No code shows on the VPinFE device's screen.  A table is running, or the frontend is off.  Exit the table, or look in the Manager open on that device.  The terminal prints a sign-in code once it is shown, and a Confirm or pairing code at once.
- **Show** does nothing, or the window is closed.  You may have chosen **Ignore**.  Restart VPinFE, or sign in with the app.
- The page says to wait.  You asked for codes too quickly.  Wait a little, then ask once.
- The code is refused.  It is older than 10 minutes, or used up by wrong tries.  Choose **Request a Code** again.
- You are asked again for a code you already gave.  You opened VPinFE under a different name or number than last time.  Use the same one each time.
