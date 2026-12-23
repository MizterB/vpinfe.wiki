# Controls

What each key or controller button does while you choose a game is yours to set: moving along the wheel, jumping a page, selecting, going back, opening a menu and quitting.  If a button does the wrong thing, or you want the wheel on keys that suit your hands, change it on **Settings > Hardware > Input**.  The **Controls** step of [Setup](Setup), titled "Moving around VPinFE", sets the same thing the first time.  An action can be a key, a controller button or both.

Flipper and start buttons wired to a button board work the same way, because a board appears to the device as a keyboard or a controller.

| Board | Appears as | Its buttons arrive as |
|---|---|---|
| Keyboard-mode encoder, such as an I-PAC | A keyboard | Whichever keys you wired them to: Left Shift and Right Shift for the flippers in a standard Visual Pinball layout |
| Joystick-mode board, such as a Pinscape or a Zero Delay | A controller | Controller buttons |
| Open Pinball Device board, such as a Pinscape Pico | VPinFE reads it itself | Named by what each button is for, such as **Left Flipper** or **Start** |



![Settings > Hardware > Input with a row being changed](images/controls-input.png)

These keys move around VPinFE.  The keys a table uses while you play it belong to Visual Pinball, and live on [Launchers](Launchers) under its **Input** page.

## The page

The page lists the actions in groups, **Navigation**, **Menus** and **During Play**, one row each.  A controller button has a controller symbol on its chip.  A row with nothing bound says **Nothing mapped**, and a note that nothing triggers it.

## Changing a key

Click a row.  It says "Press what should do {row}" and listens.  Press the key or button that should do it, and it is added to the row.  Click away to stop listening.  Pressing something else adds that too, so one action can have as many keys as you like.  The cross on a chip removes it.  The arrow at the end of a row resets that row to the key VPinFE comes with.

Changes take effect when the frontend windows reopen.  Nothing needs a restart.

### Chords and holds

- A _chord_ is two keys pressed together, such as a modifier and a letter.  The row shows it as the two names joined with a plus.  A modifier such as Shift can also be a button on its own, and the shipped defaults use Left Shift and Right Shift that way.
- A _hold_ is a key kept down.  Keep the key down while you bind and the row keeps it as a hold.
  - The chip shows its length, and clicking the chip opens a menu to change it: **No hold**, 0.5s, 1s, 1.5s, 2s or 3s.
  - **No hold** turns it back into an ordinary press.  A binding has one hold length, whatever else it does.
- Holds exist for actions where a short press would be an accident.  **Quit** is the shipped example: Esc held for 1.5 seconds, so a press of Esc alone only goes **Back**, which closes a menu or goes up to your collections.

### When a key already does something

Press a key that another row already uses and the page asks whether to move it to this row.  Pressing **Move** takes it off the other row and puts it on this one.  Cancel leaves both alone.  The chip of a key that more than one row uses is marked, and hovering it says which rows share it.

### Trying a key

At the top of the page, **Press anything to see what it does** names the row a press is bound to, and changes nothing.  Use it to check a button board: press each button and read the row it names.  It reads the device showing the Manager, so try buttons wired to the VPinFE device by opening the Manager on that device.

## What comes with VPinFE

| Action | Keyboard | Controller | Open Pinball Device board |
|---|---|---|---|
| **Previous** | Left Arrow, Left Shift | D-pad Left, Left Trigger | Left Flipper |
| **Next** | Right Arrow, Right Shift | D-pad Right, Right Trigger | Right Flipper |
| **Page Previous** | Page Up, Up Arrow | D-pad Up, Left Shoulder | Left MagnaSave |
| **Page Next** | Page Down, Down Arrow | D-pad Down, Right Shoulder | Right MagnaSave |
| **Select** | Enter | Button 0 | Start, Launch Ball |
| **Back** | Esc, B | Button 1 | Exit |
| **Quit** | Esc held for 1.5 seconds, Q | Button 1 held for 1.5 seconds | Exit held for 1.5 seconds |
| **Menu** | M | Button 9 | Fire |
| **Collection Menu** | C | Button 8 | Extra Ball |
| **Tutorial** | T | none | none |
| [**Take Picture**](#take-picture) | none | none | none |

A controller's face buttons read by number, **Button 0** to **Button 3**, because makers letter them differently and the browser reports no names for them.  Select and Start read by number too, as **Button 8** and **Button 9** on a standard-layout controller.  The action called **Select** is Button 0.  What each action does is on [The Frontend](The-Frontend).

On a Mac, where [Browser](Settings-Browser#engine) is on its default **WebKit**, VPinFE reads the game pads itself.  Every button after the standard seventeen can be mapped, such as **Share**, **Touchpad**, the paddles and the bumpers, and the Input page hears a pad with no frontend window open.  Elsewhere the browser reads the pad.

Hold **Previous**, **Next**, **Page Previous** or **Page Next** and the wheel keeps going, faster the longer you hold.

## An Open Pinball Device board

A board that speaks Open Pinball Device, such as a Pinscape Pico, needs nothing turned on.  VPinFE reads it itself, so the board's keyboard and gamepad parts can stay off.  It works on Linux, a Mac and Windows, and the buttons above are bound when you first plug it in.  An install that already had a settings file gets them added once, and a button you already use for something else is left alone.

- Press a board button on the **Input** page, as you would a key, and its row shows the button by name, such as **Left Flipper** or **Pinball Button 3**.  It hears the board with the frontend closed too.
- The board is let go while a table plays, as DOF is, so Visual Pinball can use it.  A board button does nothing in VPinFE until the table exits.  Map what each button does during play in Visual Pinball's own **Input** page on [Launchers](Launchers).
- On Linux, the user running VPinFE has to be able to read the board.  VPinOS sets this up.  On another Linux, VPinFE writes the rule to add to [Logs](Logs) once, with the board's numbers filled in.
- On a Mac, macOS may ask to allow Input Monitoring for the app that started VPinFE.  Allow it in System Settings, Privacy & Security, Input Monitoring.

## Take Picture

**Take Picture** is in **During Play**, and nothing is bound to it.  Bind a key and, while a table plays, pressing it pauses the game, pressing it again takes a picture of the screens, and **Back** resumes.  The row explains itself in a line under its name.  The pictures are kept on [Pictures](Pictures).

While a table plays on a Mac drawn with WebKit, the page cannot read a game pad, so VPinFE reads the pads itself, and only while a pad button is bound to **Take Picture**.  Then **Take Picture** and **Back** answer from a USB pad and from the pads macOS handles itself, such as Xbox, PlayStation and Switch pads.  The screens are grabbed one at a time on a Mac, and a picture is kept even if the table closes while it is being taken.

VPinFE only listens for keys during a game once this has a key, because on some systems that asks for a permission.  When this device cannot do it, the row says why, under the row, with what to do:

| What it says | What to do |
|---|---|
| VPinFE doesn't have Input Monitoring | On macOS, allow it in System Settings, Privacy & Security, Input Monitoring |
| This device's user isn't in the input group | On Linux, add the user to the input group and sign in again |
| No desktop session to hear keys in | The frontend needs a desktop session on this device |
| ydotool's service isn't running | Start ydotoold, the service ydotool presses keys through |
| Needs {tool} | Install the tool it names |

## From a mobile device

[The Remote](The-Remote) has a **Frontend** tab with the same actions as buttons, for a mobile device in your hand.  A button on it does what the matching key does, whatever you have bound.

## Fixes by task

| To | Do this |
|---|---|
| Set up a button board | Press each flipper and start button on the page's "Press anything" line and see which row it names.  Then rebind any that are wrong, by clicking the row and pressing the button. |
| Use the magna buttons for paging | Bind them to **Page Previous** and **Page Next**. |
| Stop an accidental quit | Hold the key for longer: click the hold on **Quit** and pick 2s or 3s. |
| Use a key that is already in use | Click the row you want it on, press it, and confirm **Move**. |
| Reset a row to what it was | Press the arrow at its end. |
| Have a button take the picture during play | Bind it on **Take Picture**. |

## When a button misbehaves

- A key does nothing.  Check the row it is on with "Press anything", and check the windows have reopened since you changed it.
- The wheel moves one game at a time.  A key that is a hold on another row is also **Previous** or **Next**.  Change the hold or the key.
- A press does two things.  The key is on two rows.  Hover the chip to see which.
- A controller button is missing.  The face buttons read as **Button 0** to **Button 3**, not A and B.
- **Take Picture** does nothing in play.  Read the note under its row.
- Nothing saves.  The page says it is read-only on this device when the file cannot be written.
- Buttons wired to the VPinFE device do not register.  Open the Manager on that device and try them there.

## Less common cases

- If the page says it is read-only on this device, the settings file cannot be written and nothing will save.
- A key that is a hold on one row can slow a movement row that uses the same key.  The wheel scrolls while **Previous** or **Next** is held, and a key that is a hold elsewhere cannot do both, so the movement row moves one game at a time instead.  The page says so before it happens.
- Removing a modifier or a controller axis asks first, because the page cannot bind it again by pressing it.  A key that can be pressed is removed at once, and pressing it again adds it back.
- Reverting a row asks only when it would take a key from another row or leave one with nothing, and lists what moves back.
- Under **Take Picture**, when it is on a key the table also pauses on, the row says "{key} also pauses the table" and then "The table hears this key too.  Use another key or a controller button."  The line appears as you bind the key.
- Under **Take Picture**, two notes can stand over the rows.  One says keys cannot be heard while a table is running, so a press during play will not reach VPinFE.  The other says VPinFE cannot pause a running table, so it hears the key but cannot pause the game.
