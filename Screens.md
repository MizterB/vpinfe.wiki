# Screens

VPinFE shows the frontend on up to four screens: the **Playfield**, the **Backglass**, the **Score View** (the DMD) and the **Topper**.  Say which screen is which once, and every window opens where it belongs.  A desk with one screen has nothing to set, and a desk with several can give each its part.

A window on the wrong screen, a screen you have added and a playfield that is sideways all have the same fix: put each screen on the part it is behind.  The parts are shown next to the screens the device has, and you drag one onto the other.

On a cabinet the screens are drawn where they sit in it, and you drag each one to its place:

![Settings > Hardware > Displays on a cabinet, with the topper, backglass and score view above the playfield](images/screens-displays-cabinet.png)

At a desk the same page lists the screens in a row and the parts under them:

![Settings > Hardware > Displays on a desktop with four screens](images/screens-displays.png)

You set them in two places, which are the same controls: the **Screens** step of [Setup](Setup), asked as "Which screen is which?", and **Settings > Hardware > Displays**.  A change is saved as you make it.  The playfield's takes effect when the windows reopen, and the others after VPinFE restarts, and the page says so beside the setting.

## Presets

**Presets** sits beside **Identify Screens** on Displays, and in the same place on the Visual Pinball page of a launcher.  It starts you from one of two set-ups, so you do not have to find each setting.  The window is headed "Start from a preset":

- **Cabinet** is "A pinball cabinet, played with flipper buttons".
- **Desktop** is "At a desk, on one screen or several".

Pick one and the window lists **What changes**, only the settings that would be different.  The preset your settings already match is marked **Current**, and picking it says "Your settings already match" and its name.  When neither fits, the window says so and offers both.  **Apply** makes the change, and the notice that follows, such as "Set up for Desktop: 2 settings changed", has an **Undo**.

A preset sets two things together: **Cabinet Mode** (under **Frontend**, in **Presentation**) and the **View Mode** of Visual Pinball, for your default launcher, or for this one when you opened it there.  A preset leaves the rest alone.  Any View Mode that is not **Cabinet** counts as Desktop and is left as it is when you apply Desktop.

VPinFE shows the change when its windows reopen, and Visual Pinball uses it from the next table you play.

## The picture

What you see follows **Cabinet Mode**.  With it on, the picture is the cabinet: four boxes stand for the parts, from the top **Topper**, **Backglass**, **Score View** and **Playfield**.  Beside them is a list of the screens this device has, each with its number, its model name if it reports one, and its size.  Each screen says which part uses it, or **Not Used**.  The hint reads "Drag each screen to its place in your cabinet, or click a part to pick one".

To put a screen on a part, drag the screen from the list onto the part, or click the part and pick from the list.  The menu names each screen with a small drawing of its shape.  A part with **No screen** gets no window, so with no topper, leave **Topper** as it is.  The small cross in a part's box takes its screen away again.

| Part | What it shows |
|---|---|
| **Playfield** | The wheel and the menus |
| **Backglass** | The game's backglass picture or video |
| **Score View** | The DMD, or the screen the score shows on |
| **Topper** | The game's topper picture or video.  VPinFE opens a window for it only where it has a screen, and shows it unless the theme shows its own |

With **Cabinet Mode** off, the picture is the desk.  The screens are drawn as your system arranges them, each in its own shape, with its number and the part it shows, or **Not Used**.  The hint reads "Drag each part onto a screen".  Click a screen and pick its part from its menu, drag a part from the list beside the picture onto a screen, or click a part's row and pick a screen.

A screen is on one part and a part holds one screen.  Put a screen on a part that already has one and the two swap: the part you took it from gets the one you displaced.  If the backglass and score view are the wrong way round, drag one onto the other.

### Which screen is which

Screens are numbered the way a person counts them, from 1.  The numbers are the device's order, which is not always where the screens are on the cabinet or the desk.  **Identify Screens** puts each screen's number on that screen for a few seconds, with the part it shows under it, or **Not Used**, and it settles which screen is which when two look alike.  The button reads **Showing** while it is up.

### My screen is sideways

The playfield screen of a cabinet is often a monitor mounted on its side, and the picture has to turn to match.  The panel under the screen list asks **Is the Playfield Rotated Correctly?**, and you answer by looking at the screen.

1. Press **Show Test Card**.  A card opens on the playfield screen, with **TOP** at one edge and **BOTTOM** at the other.
2. Stand where you play.  **TOP** should be toward the backglass.
3. If it is not, press **Turn Left**, **Turn Around** or **Turn Right** and watch the card turn.
4. When **TOP** is toward the backglass, press **Looks Right**.  The panel says **Rotated Correctly**, and **Check Again** starts over.  **Close Test Card** takes the card down without answering.

![the Is the Playfield Rotated Correctly? panel while checking, with the three turns](images/screens-rotation-check.png)

Each turn adds to the one before, and **Turn Right** is a quarter turn clockwise.  Once the playfield is turned, a chip beside the question says **Turned Right**, **Turned Around** or **Turned Left**, and the playfield's box in the picture carries a small card turned the same way.  With no chip the screen is not turned.

The card opens with whatever turn is already set.  With none, it follows your system's display settings: if they already turn the monitor so the desktop is upright on it, the card is upright and there is nothing to do, and if the desktop is sideways on that monitor, turn the card until **TOP** is toward the backglass.  VPinFE turns only its own playfield window.

The turn sets **Rotation** and **Mounting** for you.  Everything VPinFE itself draws over the playfield turns with it: the menus, the quit question, the hold ring and the loading screen.

![the numbers on the screens of a cabinet](images/screens-show-numbers.png)

## A window's place

**Backglass** and **Score View** each have **Theme Window Bounds**: the window's position and size as **Left**, **Top**, **Width** and **Height**.  Empty means the theme measures the window itself.  Use it on a high-DPI screen when a theme draws the picture at the wrong size.  It tells the theme and does not move or resize the window, which always fills its screen.  Nothing is saved until all four boxes are filled or all are cleared, and **Width** and **Height** must be 1 or more.  It takes effect when the windows reopen.

## Visual Pinball's screens

Visual Pinball keeps screens of its own for the same parts.  Each launcher for Visual Pinball X, the entry that starts it, has them on its **Displays** page, which says "The same as VPinFE's screens until one is changed here or in Visual Pinball", and where VPinFE's are.  It draws the same picture, as a cabinet or as a desk by that launcher's **View Mode** (**Cabinet**, **Desktop, FSS If the Table Has It** or **Desktop, Never FSS**), with an extra choice on a part's menu, **In the playfield**, for a part that is inside the playfield's window instead of on a screen of its own.  The check for a sideways playfield shows there only while **View Mode** is **Cabinet**.  A **Screen Size** row holds the playfield screen's **Long side** and **Short side**.

Three things keep the two in step:

- Setup sets Visual Pinball's to match, including the **Topper**.
- When you change VPinFE's screens, each launcher that still matched moves with them.  One you set apart on purpose stays where you put it.
- Where a launcher differs, its page says **Different from VPinFE**, names the parts, and offers **Match VPinFE**, which moves the launcher's screens to where VPinFE has them.  A part that differs is marked in the picture.  While every part matches, one line says "Same as VPinFE's screens" and where they are set.
- Under the screens on VPinFE's own Displays page, **Visual Pinball is using other screens** names the parts that differ and the launchers that differ in that way, each linking to its Displays page.  One **Match VPinFE** moves all of them.  Launchers that differ in another way get a notice of their own.

[Launchers](Launchers) covers the rest of a launcher's page.

## A real DMD

The score can go to an LED panel of its own in place of a screen.  The settings are on the Displays page under **Real DMD**, and Setup asks the same two questions:

- **DMD panel**, a switch: "An LED panel of its own, rather than a screen".
- **Which panel**: **PIN2DMD**, **Pixelcade** or **ZeDMD**.

The answer is carried to Visual Pinball's launcher, so it knows which kind of panel to use.  [DOF and Real DMD](DOF-and-Real-DMD) covers them.

## Linux with Wayland

A Wayland desktop decides where windows go, not the application.  Under **Window Placement**, the Displays page shows what your desktop allows:

- **Sway** and **Hyprland**: VPinFE writes a rules file, shown as **Rules file**, that sends each window to its screen and keeps the backglass from taking focus.
  - **Your config** names the file it belongs in.
  - **Add It** puts the one line it needs in your config and reloads the desktop.  **I'll Add It Myself** shows the line to copy.
  - Once the line is added, the rules are written again whenever you change the screens, so they keep up.
- **GNOME** and **KDE Plasma**: they do not let VPinFE place windows on screens.
  - **Use XWayland** adds `--ozone-platform=x11` to the Chromium options, which lets VPinFE place them.
  - Remove it from **Browser** under Frontend in Settings to undo.

On X11, Windows, macOS and VPinOS this section is not shown.

## Common jobs

| To | Do this |
|---|---|
| Start from a cabinet or a desk | Press **Presets**, pick **Cabinet** or **Desktop**, check **What changes** and press **Apply**. |
| Set up the screens | Open **Settings > Hardware > Displays**, press **Identify Screens**, and drag each screen onto the part it sits behind.  Then press **Show Test Card** and turn the card until **TOP** is toward the backglass. |
| Swap the backglass and the score view | Drag one onto the other. |
| Use a screen for something else | Drag it onto the part.  The one that was there swaps to where it came from. |
| Take a topper out of use | Click its box and pick **No screen**. |
| Match Visual Pinball to VPinFE | Press **Match VPinFE** under **Visual Pinball is using other screens** on VPinFE's Displays page, or on the launcher's own **Displays** page. |

## When a screen is wrong

- A window opens on the wrong screen.  Press **Identify Screens** and compare.  The numbers are the device's order, and a screen can take another number when the cabling changes.
- The playfield is on its side or upside down.  Press **Show Test Card** and turn the card until **TOP** is toward the backglass.
- A part says **Not connected**.  The screen it names is not reported by the device now.
- A change to the backglass does nothing yet.  It takes effect after VPinFE restarts.
- Visual Pinball shows its windows elsewhere.  Open its launcher's **Displays**.  **Different from VPinFE** and **Match VPinFE** appear when they disagree.
- No **Is the Playfield Rotated Correctly?** panel.  It shows only with a screen on the playfield.
- On Wayland the windows will not go where you put them.  See **Window Placement** above.

## Less common cases

- A part shows **Not connected** when it was given a screen the device no longer reports, such as a screen that is switched off.
  - Nothing is lost: turn the screen back on, or put the part on another.
  - The playfield has screen 1 unless you say otherwise, and always opens: on the main screen when its own number is past the last screen.  The other windows are skipped.
- A screen is plugged in, switched off or docked while VPinFE is running.  VPinFE follows within a few seconds, once the new set of screens has held steady, on every system.  The list under **Displays**, the names and sizes, the support report and the device list all read the same new list.
  - The other windows stay closed while their screen is missing, and [Logs](Logs) says so.
- If the device cannot open the card, **Show Test Card** says "Could not show the test card" and gives the reason.  The card closes itself when the Manager page is closed.
- If the device cannot show the numbers, **Identify Screens** says "Could not show the numbers on the screens" and gives the reason.
- Setup leaves a part of Visual Pinball's screens where it was, and says why, when Visual Pinball has no name for that screen yet or the playfield has no screen to hold a part.
- Setup warns "Videos need FFmpeg, which was not found" when a DMD panel is on and FFmpeg is missing.
- On Wayland, VPinFE only adds to a Sway or Hyprland config you already have, and says "None found" when there is none.  If you set a window to a screen the desktop does not report, the page says so and leaves your existing rules alone.
