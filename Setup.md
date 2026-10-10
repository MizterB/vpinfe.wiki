# Setup

The first time a new install starts, the Console opens on **Setup**.  An upgraded install skips it, and [Upgrading](Upgrading) covers that.  It takes a few minutes, and a bare Console address opens it by itself until you finish.  Every answer is saved as you give it and you can change any of them later.

Press **Finish later** to leave.  The Console then keeps a line above every page, **Setup isn't finished**, with **Continue**, and Setup reopens on the first question you have not answered.  The last page says **Finish** where the others say Next.

If the first run is on a cabinet with no mouse, the first page says "From another computer, open" and the address.  Open that address in a browser on any computer on your network and finish Setup there.

<!-- SCREENSHOT setup-welcome.png | the Welcome to VPinFE step with Desktop and Cabinet -->

## The steps

| Step | What it decides |
|---|---|
| **How you play** | Desktop or cabinet |
| **Appearance** | How the Console looks |
| **Screens** | Which screen is the playfield, backglass, DMD and topper (cabinet only) |
| **Controls** | The keys and buttons that move around VPinFE |
| **Visual Pinball** | Which program plays your tables |
| **Tables** | Where your games are |

The row of steps along the top shows where you are, with a mark on each one done.  A step that does not apply to you is left out.

### How you play

Choose **Desktop** for one screen with a keyboard and mouse, or **Cabinet** for two or more screens and flipper buttons.  VPinFE starts on **Cabinet** when it finds two or more screens.  Your answer sets how the frontend places its windows, and VPinFE writes the matching backglass setting, `Player.BGSet`, into Visual Pinball's settings file.  It is the one answer that changes what the rest of Setup asks: Desktop leaves out **Screens** and the playfield screen page.  Changing it later through Setup writes it again, and the same answer writes nothing.

### Appearance

Pick the look of the Console from four miniatures: **System**, which follows this computer, **Synthwave**, the classic look, **Dark** and **Light**.  The page behind the dialog changes as you choose, and nothing is saved until you press Next, so closing Setup puts the old look back.  You can change it later under **Appearance** on **Settings > VPinFE > Console**.

### Screens

On a cabinet, say which screen is the playfield, the backglass, the DMD and the topper.  The step shows the screens VPinFE found, and below them the DMD and where the windows go.  The same controls are on **Settings > Hardware > Displays**, and [Screens](Screens) explains each part.  If you chose **Desktop**, this step is left out.

<!-- SCREENSHOT setup-screens.png | the Which screen is which? step on a three-screen machine -->

### Controls

Click a row, then press the key or gamepad button that should do it.  Two pressed together make a chord, and keeping one down makes a hold.  This step covers moving around VPinFE.  The keys for moving around VPinFE are on **Settings > Hardware > Input**, and [Controls](Controls) has the rest.  The keys for playing a table come in a later step, and live on **Launchers** under Visual Pinball X.

### Visual Pinball

This step has up to three pages:

1. **Which Visual Pinball?** when VPinFE finds several, **Where is Visual Pinball?** for one or none.  VPinFE looks in the usual places for your system and says where it looked.  On macOS that is Applications and the PATH, on Linux `/opt/vpinball` and the PATH, and on Windows PinballX, Popper, `C:\Visual Pinball`, `\vPinball` on each drive and the PATH.  It also reads the settings of PinballX and PinUP Popper if they are installed.  Each program it finds is listed with where it was found, such as **In Applications**, **On the PATH** or **From PinballX's settings**, and with the date it was last updated.  Pick one, choose **Somewhere else** to browse for it, or **Not installed yet** if you have none.  Nothing plays until you have it, and **Where to Get It** opens the download.  The rest of this step waits for it.  You can finish it later on the **Launchers** page, under Visual Pinball X.
2. **Your playfield screen**: on a cabinet, give the size of the lit picture and its angle.  Visual Pinball draws each table to scale from these.  If VPinFE can read the size from the screen, it offers it as "From the screen" with **Use It**, and otherwise offers a typical cabinet size to measure yours against.  A size already kept from Visual Pinball is shown as kept.  Measure the lit picture, not the bezel.  For the angle, put a phone's level app on the screen, not on the glass.
3. **Playing a table**: the keys Visual Pinball uses while a table plays.  They are on **Launchers** under Visual Pinball X.

### Tables

Say where your games are:

- **In a folder**: choose Visual Pinball's Tables folder or one of your own.  VPinFE tells you what it found.  Folders that already hold a game each are used where they are, and nothing is copied or moved.  Loose `.vpx` files each get a folder of their own on the next page, in the import.
- **In another frontend**: import from PinUP Popper, PinballX or PinballY.  [Importing-a-Library](Importing-a-Library) walks through it.
- **None yet**: pick or make a folder where new tables will go.  The picker can create the folder for you.

<!-- SCREENSHOT setup-tables.png | the Where are your tables? step with the three answers -->

When an import is needed, Setup closes once it has started and the import carries on in **Jobs**, where you can watch it.

## Go through it again

**Settings > VPinFE > This Device** has a Setup section with **Open**.  It asks the same questions starting from your current answers, and only the ones you change are saved.  [Your-Game-Library](Your-Game-Library) explains what VPinFE does with the folder you chose.

## When Setup does not behave

- It reopens at a step you thought you finished.  A step counts as answered only once you press Next on it, and Setup resumes at the first one that is not.
- **Cabinet** is chosen and you meant Desktop, or the reverse.  Open Setup again from **This Device**, choose the other, and carry on.  Only the changed answer is written.
- A step is missing from the row.  It does not apply to your answers.  **Screens** and the playfield page appear only on a cabinet, and the last two Visual Pinball pages are left out once you have answered **Not installed yet**.
- Setup never opens.  An upgraded install has nothing to ask.  Use **Setup** on **Settings > VPinFE > This Device** whenever you like.
