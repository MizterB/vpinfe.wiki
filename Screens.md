# Screens

VPinFE shows the frontend on up to four screens: the **Playfield**, the **Backglass**, the **Score View** (the DMD) and the **Topper**.  Say which screen is which once, and every window opens where it belongs.  On a desktop with one screen there is nothing to set.

You come here when you build or change a cabinet, when you add a screen, when a window turns up on the wrong one, or when the playfield is sideways.  The page shows your cabinet as its parts next to the screens the computer has, and you put one on the other.

![Settings > Hardware > Displays on a cabinet with four screens](images/screens-displays.png)

You set them in two places, which are the same controls: the **Screens** step of [Setup](Setup), asked as "Which screen is which?", and **Settings > Hardware > Displays**.  A change is saved as you make it.  The playfield's takes effect when the windows reopen, and the others after VPinFE restarts, and the page says so beside the setting.

## The picture

The page shows your cabinet as four boxes, from the top: **Topper**, **Backglass**, **Score View** and **Playfield**.  Beside them is a list of the screens this computer has, each with its number, its model name if it reports one, and its size.  Each screen says which part uses it, or **Not used**.

To put a screen on a part, drag the screen from the list onto the part, or click the part and pick from the list.  The menu names each screen with a small drawing of its shape.  A part with **No screen** gets no window, so a cabinet without a topper simply leaves **Topper** there.  The small cross in a part's box takes its screen away again.

| Part | What it shows |
|---|---|
| **Playfield** | The wheel and the menus |
| **Backglass** | The game's backglass picture or video |
| **Score View** | The DMD, or the screen the score shows on |
| **Topper** | The game's topper picture or video.  VPinFE opens a window for it only where it has a screen, and shows it unless the theme shows its own |

A screen sits on one part and a part holds one screen.  Put a screen on a part that already has one and the two swap: the part you took it from gets the one you displaced.  To fix a cabinet whose backglass and score view are the wrong way round, drag one onto the other.

A part can show **Not connected** when it was given a screen the computer no longer reports, such as a screen that is switched off.  Nothing is lost.  Turn the screen back on, or put the part on another.  The playfield has screen 1 unless you say otherwise, and opens on the first screen when its own is missing.  The other windows are not opened while their screen is missing, and VPinFE notes it in [Logs](Logs).

### Which screen is which

Screens are numbered the way a person counts them, from 1.  The numbers are the computer's order, which is not always where the screens are on the cabinet.  **Show Numbers** puts each screen's number and name on that screen for a few seconds, and it settles which box is which when two look alike.  The button reads **Showing** while it is up.  If the computer cannot show them, the page says "Could not show the numbers on the screens" and gives the reason.

### My screen is sideways

The playfield screen of a cabinet is often a monitor mounted on its side, and the picture has to turn to match.  How it turns depends on two things: how the screen is mounted, and whether the operating system already turns the display.

With **Cabinet Mode** on, the playfield's box carries four arrows, and **Show Numbers** puts an arrow on the playfield screen too.  Pick the arrow that matches where the top of the picture points in the room, as you stand at the front of the cabinet:

| Arrow | The top of the picture points | What VPinFE does |
|---|---|---|
| **Toward the backglass** | Away from you, toward the backglass | Nothing to turn |
| **Left** | To the left | Turns the playfield 90 degrees |
| **Toward me** | At you, so the picture is upside down from where you stand | Turns it 180 degrees |
| **Right** | To the right | Turns it 270 degrees |

If you choose wrong, the picture is still sideways, so pick the opposite arrow.

Either the operating system or VPinFE can turn the display.  If the operating system's own display settings already turn the monitor so the desktop is upright on it, choose **Toward the backglass** and VPinFE adds no turn of its own.  If the desktop is sideways on that monitor, the operating system is not turning it, and choosing **Left** or **Right** makes VPinFE do it for the frontend.  VPinFE turns only its own playfield window.

Pick the arrow, and **Rotation** and **Mounting** are set for you.

![the numbers and the arrow on the playfield screen of a cabinet](images/screens-show-numbers.png)

Without **Cabinet Mode** the arrows are not shown, because a computer on a desk has no cabinet to point anywhere in.

## A window's place

**Backglass** and **Score View** each have a **Window Override**: the position and size as `x,y,width,height`.  Empty means no override, and the window fills its screen.  Use it when the picture should sit in part of a screen, such as a DMD in a corner of a larger display.  It takes effect when the windows reopen.

## Visual Pinball's screens

Visual Pinball keeps screens of its own for the same parts.  Each launcher for Visual Pinball X has them on its **Displays** page, which says "The same as VPinFE's screens until one is changed here or in Visual Pinball", and where VPinFE's are.  It shows the same picture, with an extra choice on a part's menu, **In the playfield**, for a part that sits inside the playfield's window instead of on a screen of its own.  A **Screen Size** row holds the playfield screen's **Long side** and **Short side**.

Three things keep the two in step:

- Setup sets Visual Pinball's to match, including the **Topper**.  It leaves a part where it was, and says why, when Visual Pinball has no name for that screen yet or the playfield has no screen to hold a part.
- When you change VPinFE's screens, each launcher that still matched moves with them.  One you set apart on purpose stays where you put it.
- Where a launcher differs, its page says **Different from VPinFE**, names the parts, and offers **Match VPinFE**, which moves the launcher's screens to where VPinFE has them.  A part that differs is marked in the picture.

[Launchers](Launchers) covers the rest of a launcher's page.

On Windows, VPinFE minimizes its windows when a table starts so that Visual Pinball gets the foreground, and brings them back when the table ends.

## A real DMD

A cabinet can have an LED panel of its own in place of a screen.  The settings are on the Displays page under **Real DMD**.  Setup asks it as a switch, **DMD panel**, described as "An LED panel of its own, rather than a screen", and then **Which panel**: **PIN2DMD**, **Pixelcade** or **ZeDMD**.  The answer is carried to Visual Pinball's launcher, which shows nothing on a panel until it knows which kind to look for.  Setup warns "Videos need FFmpeg, which was not found" when a panel is on and FFmpeg is missing.  [DOF-and-Real-DMD](DOF-and-Real-DMD) covers them.

## Linux with Wayland

A Wayland desktop decides where windows go, not the application.  Under **Window Placement**, the Displays page shows what your desktop allows:

- **Sway** and **Hyprland**: VPinFE writes a rules file, shown as **Rules file**, that sends each window to its screen and keeps the backglass from taking focus.  **Your config** names the file it belongs in.  **Add It** puts the one line it needs in your config and reloads the desktop.  **I'll Add It Myself** shows the line to copy.  VPinFE only adds to a config you already have, and says "None found" when there is none.  Once the line is added, the rules are written again whenever you change the screens, so they keep up.
- **GNOME** and **KDE Plasma**: they do not let VPinFE place windows on screens.  **Use XWayland** adds `--ozone-platform=x11` to the Chromium options, which lets VPinFE place them.  Remove it from **Browser** under Frontend in Settings to undo.

A screen set for a window that the desktop does not report says so, and no rules are written, since rules that place nothing would replace working ones.  On X11, Windows, macOS and VPinOS this section is not shown.

## Common jobs on a cab

To set up a new cabinet, open **Settings > Hardware > Displays**, press **Show Numbers**, and drag each screen onto the part it sits behind.  Then pick the arrow for the playfield.

To swap the backglass and the score view, drag one onto the other.

To use a screen for something else, drag it onto the part.  The one that was there swaps to where it came from.

To take a topper out of use, click its box and pick **No screen**.

To put the DMD in a corner of a screen, set **Score View** to that screen and give it a **Window Override**.

To bring Visual Pinball back in line, open the launcher's **Displays** and press **Match VPinFE**.

## When a screen is wrong

- A window opens on the wrong screen.  Press **Show Numbers** and compare.  The numbers are the computer's order, and a screen can take another number when the cabling changes.
- The playfield is on its side or upside down.  Turn **Cabinet Mode** on and pick the arrow that matches how the top of the picture points.  If it is still wrong, pick the opposite arrow.
- A part says **Not connected**.  The screen it names is not reported by the computer now.
- A change to the backglass does nothing yet.  It takes effect after VPinFE restarts.
- Visual Pinball shows its windows elsewhere.  Open its launcher's **Displays**.  **Different from VPinFE** and **Match VPinFE** appear when they disagree.
- No arrows.  They show only with **Cabinet Mode** on.
- On Wayland the windows will not go where you put them.  See **Window Placement** above.
