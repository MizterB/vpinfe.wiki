# Setup

The first time you start VPinFE, it asks a few questions so it can find your games, find Visual Pinball and fit the way you play.  That is **Setup**.  It runs in the Manager, VPinFE's library and settings pages, and opens by itself on a new install.  Until you finish, the Manager's plain address opens it too.  It takes a few minutes.  Every answer is saved as you give it, and you can change any of them later.

Press **Finish later** to leave.  The Manager then keeps a line above every page, **Setup isn't finished**, with **Continue**, and Setup reopens on the first question you have not answered.  The last page says **Finish** where the others say Next.

If VPinFE opens Setup in its own window, the first page also says "From another device, open" and an address.  Open it in a browser on any device on your network to finish Setup there instead.

![the Welcome to VPinFE step with Desktop and Cabinet](images/setup-welcome.png)

## The steps

| Step | What it decides |
|---|---|
| [**How you play**](#how-you-play) | Desktop or cabinet |
| [**Appearance**](#appearance) | How the Manager looks |
| [**Screens**](#screens) | Which screen is the playfield, backglass, DMD and topper (cabinet only) |
| [**Controls**](#controls) | The keys and buttons that move around VPinFE |
| [**Visual Pinball**](#visual-pinball) | Which program plays your tables |
| [**Tables**](#tables) | Where your games are |

The row of steps along the top shows where you are, with a mark on each one done.  A step that does not apply to you is left out.

### How you play

"How do you play?" has two answers, the two [presets](Screens#presets): **Desktop**, at a desk on one screen or several, and **Cabinet**, a pinball cabinet played with flipper buttons.  With one screen **Desktop** is chosen for you.  With two or more nothing is chosen, and you pick.  Your answer sets **Cabinet Mode** and Visual Pinball's **View Mode** together, so the frontend and Visual Pinball agree on how the screens are used.  It is the one answer that changes what the rest of Setup asks: the playfield screen page follows only **Cabinet**.
### Appearance

Pick the look of the Manager from four miniatures: **System**, which follows your device, **Synthwave**, the classic look, **Dark** and **Light**.  The page behind the dialog changes as you choose, and nothing is saved until you press Next, so closing Setup restores the old appearance.  You can change it later under **Appearance** on **Settings > VPinFE > Manager**.

### Screens

Say which screen is the playfield, the backglass, the DMD and the topper.  The step shows the screens VPinFE found, and below them the DMD and where the windows go.  A cabinet shows them as the cabinet's parts, and a desk shows them as your system arranges them, each with its part.  The same controls are on **Settings > Hardware > Displays**, and [Screens](Screens) explains each part.

If Visual Pinball already has a screen set differently, one question follows once you confirm the Visual Pinball program: "Change Visual Pinball's screens?".  **Match VPinFE** moves them, and **Leave as Is** keeps them.  Screens Visual Pinball has not set are filled in without asking.  On a Mac, setup also puts Visual Pinball's windows on full screen, and leaves a choice you already made.

![the Which screen is which? step on a three-screen setup](images/setup-screens.png)

### Controls

Click a row, then press the key or gamepad button that should do it.  Two pressed together make a chord, and keeping one down makes a hold.  On a Mac drawn with WebKit, the page hears a pad as soon as a button is pressed, with no frontend window open.  This step covers moving around VPinFE.  The keys for moving around VPinFE are on **Settings > Hardware > Input**, and [Controls](Controls) has the rest.  The keys for playing a table come in a later step, and live on **Launchers** under Visual Pinball X.

### Visual Pinball

This step has up to three pages:

1. **Which Visual Pinball?** when VPinFE finds several, **Where is Visual Pinball?** for one or none.
   - VPinFE looks in the usual places for your system and says where it looked.  On macOS that is Applications and the PATH, on Linux `/opt/vpinball` and the PATH, and on Windows PinballX, Popper, `C:\Visual Pinball`, `\vPinball` on each drive and the PATH.
   - It also reads the settings of PinballX and PinUP Popper if they are installed.
   - Each program it finds is listed with where it was found, such as **In Applications**, **On the PATH** or **From PinballX's settings**, and with the date it was last updated.
   - Pick one, choose **Somewhere else** to browse for it, or **Not installed yet** if you have none.
   - Nothing plays until you have it, and **Where to Download It** opens the download.
   - **Get the 10.9 Preview** opens the 10.9 preview builds, and downloading one asks you to sign in to GitHub.
   - The rest of this step waits for it.  You can finish it later on the **Launchers** page, under Visual Pinball X.
2. **Your playfield screen**: on a cabinet, give the size of the lit picture and its angle.  Visual Pinball sizes each table to the screen from these.
   - **Screen Size** has a **cm** and **in** switch and these choices:
     - **Your screen reports** where VPinFE can read the size from the screen.
     - **Already set in Visual Pinball** where a size is kept there.
     - **I measured it** with a **Long side** and a **Short side** to type, the longer one first.
     - **Leave Visual Pinball's own size** where Visual Pinball has one to offer.
   - Measure the lit picture, not the bezel.
   - **Screen Angle** is how far the screen slopes from level, and 0° is flat.  Lay a mobile device's level app on the screen, not on the glass above it.
   - Until you enter one it says **Not measured** and offers a typical cabinet angle.
3. **Playing a table**: the keys Visual Pinball uses while a table plays.  They are on **Launchers** under Visual Pinball X.

### Tables

Say where your games are:

- **In a folder**: choose Visual Pinball's Tables folder or one of your own.  VPinFE tells you what it found.  Folders that already hold a game each are used where they are, and nothing is copied or moved.  Loose `.vpx` files each get a folder of their own on the next page, in the import.
- **In another frontend**: import from PinUP Popper, PinballX or PinballY.  [Importing a Library](Importing-a-Library) walks through it.
- **None yet**: pick or make a folder where new tables will go.  The picker can create the folder for you.

[Your Game Library](Your-Game-Library) explains what VPinFE does with the folder you chose.

![the Where are your tables? step with the three answers](images/setup-tables.png)

When an import is needed, Setup closes once it has started and the import carries on in **Jobs**, where you can watch it.

On a beta release, the last page also says "You're on a beta release", with a **Tell Me About New Beta Releases** switch, switched on, so each new beta is offered as soon as it is published.  Switch it off to stay on Stable.  It is the same setting as **Channel** in [This Device](Settings-This-Device#version).

## Go through it again

**Settings > VPinFE > This Device** has a Setup section with **Open**.  It asks the same questions starting from your current answers, and only the ones you change are saved.

## When Setup does not behave

- It reopens at a step you thought you finished.  A step counts as answered only once you press Next on it, and Setup resumes at the first one that is not.
- **Cabinet** is chosen and you meant Desktop, or the reverse.  Open Setup again from **This Device**, choose the other, and carry on.  Your other answers stay as they are.  **Presets** on Displays does the same without going through Setup.
- A step is missing from the row.  It does not apply to your answers.  **Screens** and the playfield page appear only on a cabinet, and the last two Visual Pinball pages are left out once you have answered **Not installed yet**.
- Setup never opens.  It opens by itself only on a new install.  Use **Setup** on **Settings > VPinFE > This Device** whenever you like.
