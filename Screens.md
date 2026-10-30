# Screens

VPinFE shows the frontend on up to four screens: the **Playfield**, the **Backglass**, the **Score View** (the DMD) and the **Topper**.  Say which screen is which once, and every window opens where it belongs.  On a device with one screen there is nothing to set.

A window on the wrong screen, a screen you have added and a playfield that is sideways all have the same fix: put each screen on the part it is behind.  The parts are shown next to the screens the device has, and you drag one onto the other.

![Settings > Hardware > Displays on a cabinet with four screens](images/screens-displays.png)

You set them in two places, which are the same controls: the **Screens** step of [Setup](Setup), asked as "Which screen is which?", and **Settings > Hardware > Displays**.  A change is saved as you make it.  The playfield's takes effect when the windows reopen, and the others after VPinFE restarts, and the page says so beside the setting.

## The picture

Four boxes stand for the parts, from the top: **Topper**, **Backglass**, **Score View** and **Playfield**.  Beside them is a list of the screens this device has, each with its number, its model name if it reports one, and its size.  Each screen says which part uses it, or **Not used**.

To put a screen on a part, drag the screen from the list onto the part, or click the part and pick from the list.  The menu names each screen with a small drawing of its shape.  A part with **No screen** gets no window, so with no topper, leave **Topper** as it is.  The small cross in a part's box takes its screen away again.

| Part | What it shows |
|---|---|
| **Playfield** | The wheel and the menus |
| **Backglass** | The game's backglass picture or video |
| **Score View** | The DMD, or the screen the score shows on |
| **Topper** | The game's topper picture or video.  VPinFE opens a window for it only where it has a screen, and shows it unless the theme shows its own |

A screen is on one part and a part holds one screen.  Put a screen on a part that already has one and the two swap: the part you took it from gets the one you displaced.  If the backglass and score view are the wrong way round, drag one onto the other.

### Which screen is which

Screens are numbered the way a person counts them, from 1.  The numbers are the device's order, which is not always where the screens are on the cabinet.  **Show Numbers** puts each screen's number and name on that screen for a few seconds, and it settles which box is which when two look alike.  The button reads **Showing** while it is up.

### My screen is sideways

The playfield screen of a cabinet is often a monitor mounted on its side, and the picture has to turn to match.  How it turns depends on two things: how the screen is mounted, and whether the operating system already turns the display.

With **Cabinet Mode** on, the picture asks **Is the Playfield Rotated Correctly?** under the screens, and the way to answer it is a test card.

1. Look at the playfield screen from where you play, and press **Show Test Card**.  A card opens on that screen with **TOP** at one edge.  **TOP** should be toward the backglass.
2. If it is not, press **Turn Left**, **Turn Around** or **Turn Right** until it is.  Each is a quarter turn to the left, a half turn, or a quarter turn to the right, on top of any turn your device already makes.
3. Press **Looks Right**.  The check ends and the open windows reopen, so the playfield turns at once.

A key or a click on the card closes it.  The panel then asks **Did the card face the right way up?**, with **Show Test Card Again** to open the card as you left it and **Check Again** to start over.  **Close Test Card** takes the card down without saving an answer.  Once a turn is saved, a chip beside the question says how the screen is turned: **Turned Left**, **Turned Around** or **Turned Right**.

If your system's own display settings already turn the monitor so the desktop is upright on it, leave the card as it opens and press **Looks Right**, and VPinFE adds no turn of its own.  If the desktop is sideways on that monitor, turn the card until **TOP** is toward the backglass and VPinFE turns the frontend.  VPinFE turns only its own playfield window.

Press **Looks Right** and **Rotation** and **Mounting** are set for you.  If the saved turn is waiting on a VPinFE restart rather than on the windows reopening, **Looks Right** leaves it, and the **Restart needed** tag stays until VPinFE restarts.

![the numbers and the arrow on the playfield screen of a cabinet](images/screens-show-numbers.png)

## A window's place

**Backglass** and **Score View** each have a **Window Override**: the position and size as `x,y,width,height`.  Empty means no override, and the window fills its screen.  Use it when the picture should fill only part of a screen, such as a DMD in a corner of a larger display.  It takes effect when the windows reopen.

## Visual Pinball's screens

Visual Pinball keeps screens of its own for the same parts.  Each launcher for Visual Pinball X, the entry that starts it, has them on its **Displays** page, which says "The same as VPinFE's screens until one is changed here or in Visual Pinball", and where VPinFE's are.  It shows the same picture, with an extra choice on a part's menu, **In the playfield**, for a part that is inside the playfield's window instead of on a screen of its own.  A **Screen Size** row holds the playfield screen's **Long side** and **Short side**, and **Screen Angle** is how far that screen slopes from level, with 0° flat.  Its tooltip says Inclination in Visual Pinball, which is the name Visual Pinball's own settings use.  A **Not measured** chip marks an angle you have not measured, and a mobile device's level app laid on the screen, not on the glass, gives it.

Three things keep the two in step:

- Setup sets Visual Pinball's to match, including the **Topper**.  It fills in the parts Visual Pinball leaves unset, and after you confirm the Visual Pinball program it asks once, **Change Visual Pinball's screens?**, before it changes a part Visual Pinball already sets differently.  **Leave as Is** keeps Visual Pinball's, and **Match VPinFE** moves them.
- When you change VPinFE's screens, each launcher that still matched moves with them.  One you set apart on purpose stays where you put it.
- Where a launcher differs, its page says **Different from VPinFE**, names the parts, and offers **Match VPinFE**, which moves the launcher's screens to where VPinFE has them.  A part that differs is marked in the picture.

[Launchers](Launchers) covers the rest of a launcher's page.

## A real DMD

The score can go to an LED panel of its own in place of a screen.  The settings are on the Displays page under **Real DMD**, and Setup asks the same two questions:

- **DMD panel**, a switch: "An LED panel of its own, rather than a screen".
- **Which panel**: **PIN2DMD**, **Pixelcade** or **ZeDMD**.

The answer is carried to Visual Pinball's launcher, so it knows which kind of panel to use.  [DOF-and-Real-DMD](DOF-and-Real-DMD) covers them.

## Linux with Wayland

A Wayland desktop decides where windows go, not the application.  Under **Window Placement**, the Displays page shows what your desktop allows:

- **Sway** and **Hyprland**: VPinFE writes a rules file, shown as **Rules file**, that sends each window to its screen and keeps the backglass from taking focus.  **Your config** names the file it belongs in.  **Add It** puts the one line it needs in your config and reloads the desktop.  **I'll Add It Myself** shows the line to copy.  Once the line is added, the rules are written again whenever you change the screens, so they keep up.
- **GNOME** and **KDE Plasma**: they do not let VPinFE place windows on screens.  **Use XWayland** adds `--ozone-platform=x11` to the Chromium options, which lets VPinFE place them.  Remove it from **Browser** under Frontend in Settings to undo.

On X11, Windows, macOS and VPinOS this section is not shown.

## Common jobs

| To | Do this |
|---|---|
| Set up the screens | Open **Settings > Hardware > Displays**, press **Show Numbers**, and drag each screen onto the part it sits behind.  Then check the playfield's rotation with **Show Test Card**. |
| Swap the backglass and the score view | Drag one onto the other. |
| Use a screen for something else | Drag it onto the part.  The one that was there swaps to where it came from. |
| Take a topper out of use | Click its box and pick **No screen**. |
| Put the DMD in a corner of a screen | Set **Score View** to that screen and give it a **Window Override**. |
| Match Visual Pinball to VPinFE | Open the launcher's **Displays** and press **Match VPinFE**. |

## When a screen is wrong

- A window opens on the wrong screen.  Press **Show Numbers** and compare.  The numbers are the device's order, and a screen can take another number when the cabling changes.
- The playfield is on its side or upside down.  Turn **Cabinet Mode** on, press **Show Test Card** and turn the card until **TOP** is toward the backglass, then press **Looks Right**.
- A part says **Not connected**.  The screen it names is not reported by the device now.
- A change to the backglass does nothing yet.  It takes effect after VPinFE restarts.
- Visual Pinball shows its windows elsewhere.  Open its launcher's **Displays**.  **Different from VPinFE** and **Match VPinFE** appear when they disagree.
- No rotation question.  It shows only with **Cabinet Mode** on.
- On Wayland the windows will not go where you put them.  See **Window Placement** above.

## Less common cases

- A part shows **Not connected** when it was given a screen the device no longer reports, such as a screen that is switched off.  Nothing is lost: turn the screen back on, or put the part on another.  The playfield has screen 1 unless you say otherwise, and opens on the first screen when its own is missing.  The other windows stay closed while their screen is missing, and [Logs](Logs) says so.
- If the device cannot show the numbers, **Show Numbers** says "Could not show the numbers on the screens" and gives the reason.
- Setup leaves a part of Visual Pinball's screens where it was, and says why, when Visual Pinball has no name for that screen yet or the playfield has no screen to hold a part.
- On Windows, VPinFE minimizes its windows when a table starts so that Visual Pinball gets the foreground, and shows them again when the table ends.
- Setup warns "Videos need FFmpeg, which was not found" when a DMD panel is on and FFmpeg is missing.
- On Wayland, VPinFE only adds to a Sway or Hyprland config you already have, and says "None found" when there is none.  If you set a window to a screen the desktop does not report, the page says so and leaves your existing rules alone.
