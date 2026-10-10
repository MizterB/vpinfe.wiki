# Controls

The frontend is driven by a short list of actions: move along the wheel, jump a page, select, go back, open a menu, quit.  Each one can be a key, a game controller button or both, and you set them on **Settings > Hardware > Input**, or on the **Controls** step of [Setup](Setup), which is titled "Moving around VPinFE".  A cabinet's flipper and start buttons work the same way, because a button board shows up to the computer as a keyboard or a controller.

You come here when you set up a new cabinet, when a button does the wrong thing, or when you want the wheel to move on keys that suit your hands.

<!-- SCREENSHOT controls-input.png | Settings > Hardware > Input with a row being changed -->

These keys move around VPinFE.  The keys a table uses while you play it belong to Visual Pinball, and live on [Launchers](Launchers) under its **Input** page.

## The page

The page lists the actions in groups, **Navigation**, **Menus** and **During Play**, one row each.  A row shows its name and the keys and buttons that do it, as small chips.  A controller button has a controller symbol on its chip.  A row with nothing bound says **Nothing mapped**, with the note "Nothing triggers this - map something to it".

The page reads "Click a row and press what should do it. Two together makes a chord, and keeping it down makes a hold - click a hold to change how long."  If the page says "Read-only on this device", the settings file cannot be written, and nothing here will save.

## Changing a key

Click a row.  It says "Press what should do {row}" and listens.  Press the key or button that should do it, and it is added to the row.  Click away to stop listening.  Pressing something else adds that too, so one action can have as many keys as you like.  The cross on a chip removes it.  The arrow at the end of a row puts that row back to what VPinFE ships.

Changes take effect when the frontend windows reopen.  Nothing needs a restart.

### Chords and holds

- A _chord_ is two keys pressed together, such as a modifier and a letter.  The row shows it as the two names joined with a plus.  A modifier such as Shift can also be a button on its own, and the shipped defaults use Left Shift and Right Shift that way.
- A _hold_ is a key kept down.  Keep the key down while you bind and the row keeps it as a hold.  The chip shows its length, and clicking the chip opens a menu to change it: **No hold**, 0.5s, 1s, 1.5s, 2s or 3s.  **No hold** turns it back into an ordinary press.  A binding has one hold length, whatever else it does.
- Holds exist for actions where a short press would be an accident.  **Quit** is the shipped example: Esc held for 1.5 seconds, so a press of Esc alone only goes **Back**.

A key that is a hold on one row can slow a movement row that uses the same key.  The wheel scrolls while **Previous** or **Next** is held, and a key that is a hold elsewhere cannot do both, so the movement row moves one game at a time instead.  The page tells you before it happens: "{row} will move one at a time on {binding} instead of scrolling."

### When a key already does something

Press a key that another row already uses and the page asks "Move “{binding}” to “{row}”?"  Pressing **Move** takes it off the other row and puts it on this one, with a line "Moved from {source} to {target}".  Cancel leaves both alone.  The chip of a key that more than one row uses is marked, and hovering it says which: "Also does {others}".  A key pressed on a row that already holds it is not added twice: the row says "Already does {row}".

Removing a modifier or a controller axis asks first, "Remove “{shown}”?", because the page cannot bind it again by pressing it.  A key that can be pressed is removed at once, and pressing it again puts it back.

Reverting a row asks only when it would take a key from another row or leave one with nothing: "Revert “{row}”?", with the list of what moves back.

### Trying a key

At the top of the page, **Press anything on this computer to see what it does** names the row a press is bound to, and changes nothing.  Use it to check a button board: press each button and read the row it names.  It reads the computer showing the Console.  To try a cabinet's own buttons, open the Console on the cabinet.  Opened from elsewhere, the page says "A cabinet's buttons are tried on the cabinet".

## What ships

| Action | Keyboard | Controller |
|---|---|---|
| **Previous** | Left Arrow, Left Shift | D-pad Left, Left Trigger |
| **Next** | Right Arrow, Right Shift | D-pad Right, Right Trigger |
| **Page Previous** | Page Up, Up Arrow | D-pad Up, Left Shoulder |
| **Page Next** | Page Down, Down Arrow | D-pad Down, Right Shoulder |
| **Select** | Enter | South |
| **Back** | Esc, B | East |
| **Quit** | Esc held for 1.5 seconds, Q | East held for 1.5 seconds |
| **Menu** | M | Start |
| **Collection Menu** | C | Select |
| **Tutorial** | T | none |
| **Take Picture** | none | none |

A controller button is named by where it sits, **South** for the bottom face button and so on, because makers letter them differently.  The controller's own **Select** button opens the Collection Menu, and the action called **Select** is South.  What each action does is on [The-Frontend](The-Frontend).

Hold **Previous**, **Next**, **Page Previous** or **Page Next** and the wheel keeps going, faster the longer you hold.

## Take Picture

**Take Picture** is in **During Play**, and nothing is bound to it.  Bind a key and, while a table plays, pressing it pauses the game, pressing it again takes a picture of the screens, and **Back** resumes.  The row explains itself as "Pauses the game. Press again to take a picture of the screens; Back resumes."

VPinFE only listens for keys during a game once this has a key, because on some systems that asks for a permission.  When this device cannot do it, the row says why, under the row, with what to do:

| What it says | What to do |
|---|---|
| VPinFE doesn't have Input Monitoring | On macOS, allow it in System Settings, Privacy & Security, Input Monitoring |
| This device's user isn't in the input group | On Linux, add the user to the input group and sign in again |
| No desktop session to hear keys in | The frontend needs a desktop session on this device |
| ydotool's service isn't running | Start ydotoold, the service ydotool presses keys through |
| Needs {tool} | Install the tool it names |

Two summaries stand over those.  "Keys can't be heard while a table is running on this device" means a press during play will not reach VPinFE.  "VPinFE can't pause a running table on this device" means it hears the key but cannot pause the game. 

## From a mobile device

[The-Remote](The-Remote) has a **Control** screen with the same actions as buttons, for a phone in your hand.  A button on it does what the matching key does, whatever you have bound.

## Jobs people do here

To set up a cabinet, press each flipper and start button on the page's "Press anything" line and see which row it names.  Then rebind any that are wrong, by clicking the row and pressing the button.

To use the magna buttons for paging, bind them to **Page Previous** and **Page Next**.

To stop an accidental quit, hold the key for longer: click the hold on **Quit** and pick 2s or 3s.

To use a key that is already taken, click the row you want it on, press it, and confirm **Move**.

To get a row back to what it was, press the arrow at its end.

To have a button take the picture during play, bind it on **Take Picture**.

## When something looks wrong

- A key does nothing.  Check the row it is on with "Press anything", and check the windows have reopened since you changed it.
- The wheel moves one game at a time.  A key that is a hold on another row is also **Previous** or **Next**.  Change the hold or the key.
- A press does two things.  The key is on two rows.  Hover the chip to see which.
- A controller button is missing.  VPinFE names buttons by position: look for **South** and **East** rather than A and B.
- **Take Picture** does nothing in play.  Read the note under its row.
- Nothing saves.  The page says "Read-only on this device" when the file cannot be written.
- A cabinet's buttons do not register.  Open the Console on the cabinet and try them there.
