# Security

You open this page to decide who can use your VPinFE, from where, and what they can change.  Most people never change anything here.

The settings are under **VPinFE > Security** in [Settings](Settings).

## The short version

- On the computer VPinFE runs on, nothing asks you for anything.
- Your phone joins by scanning a code, once.
- Another computer signs in once, with a six-digit code that shows on the VPinFE computer's screen.
- A few changes ask for a second code, because they can run programs or cannot be undone.
- Themes and extensions that did not come with VPinFE stay off until you say yes.
- Nobody sets a password.

## Who is who

| Who | How they get in | What they can do |
|---|---|---|
| You, on the VPinFE computer | Nothing to do | Everything |
| You, on another computer | A code from the VPinFE computer's screen, once | Everything, with a second code for the careful changes below |
| Your phone, and friends' phones | Scan the Remote code, or choose **Join** for a visitor | Browse, launch, stop, take a picture, rate, favorite |
| A script or another program | A token you make | Play, or Play and edit the library |

## Signing in from another computer

Do this the first time you open the Console from a laptop, a tablet or a second computer.

1. Open the VPinFE computer's address in the browser, such as `http://192.168.1.50:8001`.  [Settings-Network](Settings-Network) shows the port.
2. Choose **Get a Code**.
3. On the VPinFE computer, choose **Show** when it says a browser wants to sign in.
4. Type the six digits on the laptop and choose **Sign In**.

![the dialog on this computer's screen: a browser at an address wants to sign in, with the six digits to type there](images/security-code.png)

If a table is running on the VPinFE computer, exit it first.  The code is not shown while one plays.

The code works for 10 minutes.  That browser stays signed in until you sign out or leave it unused for 90 days.  **Signed In** on **Security** lists every signed-in browser, with **Sign Out** on each and **Sign Out Everywhere** to end them all.

![Settings > Security with three browsers signed in, each with its address and when it was last used](images/security-signed-in.png)

If you choose **Ignore**, that computer cannot ask again until VPinFE restarts.  A computer that asks again too soon is told to wait, and the wait grows when codes keep going unused.

A VPinFE with no screen, such as one that runs without the frontend, prints the code in the terminal it was started from, and not in the log.  Look there, or sign in with an authenticator app.

A sign-in belongs to the name you typed in the browser, whether that is a number like `192.168.1.50` or a name like `cabinet.local`.  Use a name and the sign-in survives the VPinFE computer getting a new number from your router.  A different name for the same computer, such as a VPN name, signs in again.  With Tailscale, its name for the computer works at home and away, so one name means one sign-in.

## Careful changes

Some changes can run programs on your computer or cannot be undone.  From another computer they ask for a second code, called a _Confirm_, which shows on the VPinFE computer's screen.  One Confirm covers 30 minutes of work, and each careful change you make extends it.  Signing in counts as one, so setting up for the first time runs straight through.

- What runs: commands, launcher programs, tools, theme and extension sources, accepting a theme or extension, installing an update.
- Getting it back: restoring a backup, changing the backups folder, deleting a game's folder from the disk.
- Who gets in: making a token, setting up an authenticator app, the lists under **Encrypted Connections**.
- Power: shut down, reboot, quit.

Those are the changes that ask.  Adding and removing games and tables from the library, media, collections, players, matching and scans do not, once you have signed in.

When a change needs a Confirm, a dialog titled Confirm on, with the VPinFE computer's name, opens.  Type the six digits shown on that computer, or use your authenticator app if you have set one up.

## Skipping the second code

When the connection is encrypted, VPinFE skips the second code.  Three things make a connection count as encrypted:

- You reached VPinFE over HTTPS.  [HTTPS](HTTPS) shows how.
- A proxy you trust passed the request on and said it came over HTTPS.  [HTTPS](HTTPS) covers this too.
- The request comes from a network you listed under **Encrypted Networks**, such as a VPN.

**Encrypted Connections** on **Security** holds both lists.

- **Add Tailscale** adds Tailscale's addresses in one step.  Use it if you reach VPinFE through Tailscale.
- To add another VPN, choose **Add** under **Encrypted Networks** and type its range, such as `10.8.0.0/24`.  Every computer on a network you list skips the second code, so list only a network you control.
- Leave the lists empty if you are unsure.  The cost is walking to the VPinFE computer for a code.

A browser from an encrypted network still signs in once.  It only skips the second code.  VPinFE refuses a range that covers every address.

**Trusted Proxies** is a separate list and takes one address at a time, never a range.  A proxy passes on who is really calling, so a range of them would let anything on your network pass itself off as someone else.

## An authenticator app

An authenticator app on your phone, such as Apple Passwords, Google Authenticator or 1Password, is optional.  It is the one to choose if your cabinet has no keyboard, because you never need to be at the cabinet to sign in or to confirm a careful change.

Set it up under **Authenticator** on **Security**:

1. Choose **Set Up**.
2. Scan the code with your authenticator app, or type the key into it.
3. Type the six digits the app shows.

![the Authenticator step: a code to scan with an authenticator app and a box for the six digits it shows](images/security-authenticator.png)

VPinFE offers this once right after your first sign-in, and again in the **What's New** window the first time you open the Console after an upgrade.  **What's New** is also under About.  Choose **Not Now** to leave it for later.

- Its six digits sign you in from any browser, at any address, and answer the Confirm.
- Show Sign-In Codes on the VPinFE computer's screen is a switch under **Authenticator**.  Switch it off once the app works, and only the app signs a browser in.  Confirm codes still show.  If you lose the app with the switch off, no other computer can sign in.
- **Set Up Again** is for a new phone.  The old app keeps working until the new one's first code is accepted.
- **Remove** puts signing in and confirming back on the codes on the screen.  Browsers already signed in stay signed in.
- If you lose the phone, browsers that are already signed in keep working.  At the VPinFE computer itself nothing asks for a code, so open the Console there and switch the codes back on, or choose **Remove**, then set up the new phone.

## Managing another VPinFE

To manage a cabinet from your desktop, [Devices](Devices) asks for a pairing code the first time.  The cabinet shows the six digits on its screen, and you type them under **Pair**.  For a machine with no screen, choose **Use a Token** and paste a Full Control token made on it.

## Themes and extensions from other people

A theme that is not on the VPinFE Theme List, or an extension that did not come with VPinFE, stays off until you accept it.  A theme shows **Not Accepted** until then.  An extension waits with the same chip.

A window titled **Install an Unofficial Theme?**, **Use an Unofficial Theme?** or **Run an Unofficial Extension?** says what you are agreeing to: it can run programs and read or change files on your computer, and VPinFE cannot check what it does.  Choose **Accept** only if you trust where it came from.  Accepting is a careful change.

A theme you have not accepted falls back to the default theme.  Themes already installed when you upgrade count as accepted.  Table scripts are not on this list.  Every table is community code, and Visual Pinball runs it.

## On a network you do not trust

Cafe, hotel, school and show networks are the ones to think about.  Other people there can open the VPinFE computer's sign-in page, and nothing more.  A request to sign in shows on your screen with **Show** and **Ignore**, and no digits appear until you choose **Show**.

- To close VPinFE to the network completely, set **HTTP Address** to 127.0.0.1 on [Settings-Network](Settings-Network).  Your phone cannot reach it then either.
- A cabinet in a public place is different: anyone standing at it can choose **Show**.  Use a network the public cannot join, set **HTTP Address** to 127.0.0.1, or set up an authenticator app and switch off the on-screen codes, keeping in mind that losing the app then locks other computers out.

## Your phone

The Remote code carries a pass that lets a phone browse and play, and nothing else.  You find it by choosing **On your phone** at the foot of the Console's rail, or **Remote** on the frontend's main menu.  Anyone who can see it can scan it, which is how a visitor joins.

**New Remote Code**, on the same **VPinFE on your phone** sheet, makes the old one stop working and signs out the phones that used it.  The Console opened on a phone is a browser like any other and signs in with a code.  [The-Remote](The-Remote) shows what a phone can do.

## Scripts and other programs

A script or a home-automation system gets in with a token, made under **Tokens** on **Security**.  A Full Control token can also ask you to approve one careful change, which shows in **Needs You** and on the computer's screen.  [Scripts-and-Other-Programs](Scripts-and-Other-Programs) covers both.

## Away from home

[Away-From-Home](Away-From-Home) covers reaching VPinFE from outside your house.  Connect a VPN first.  Do not forward the port on your router.
