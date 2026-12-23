# The Remote

The **Remote** is a page for your mobile device.  It works the frontend's wheel like a set of buttons, finds a game and starts it, and shows what is playing, with the keys of the running table under your thumb.  It needs no app, only a browser on the same network as VPinFE.

It is for when you are across the room from the VPinFE device: pick the next game without getting up, end a table that is stuck, press a coin or a flipper, rate what you just played, or let a visitor join in.  It is made to be used with a thumb.

![the Wheel tab on a mobile device, with the game on the wheel and the keys under it](images/remote-wheel.png)

## Opening it

There are three ways to the address, and they open the same page:

- On the frontend's Main Menu, the **Remote Control** QR code.  Point the mobile device's camera at it.  The code appears when the frontend has an address a mobile device can reach.
- In the Manager, the **On your mobile device** entry in the side drawer shows the same address as a code, headed "VPinFE on your mobile device", with the address written under it for when a camera is not the way.
- By typing the Manager's address followed by `/remote`.  The address is the one other devices use for the Manager, not `localhost`.  Its port is **Port** under **Settings > VPinFE > Network**, 8001 unless you changed it.

The Remote is separate from the VPX Mobile pages in [Playing on a Mobile Device](Playing-on-a-Mobile-Device).

The code lets a mobile device browse, launch, stop, press the table's keys and rate, and nothing more, so it cannot change the library or confirm anything.  Anyone who can see the code can scan it, which is how a visitor joins.  **New Remote Code**, on the same sheet, makes the old one stop working and signs out the mobile devices that used it.  [Signing In](Signing-In) explains why a mobile device does not sign in with a code, and [Security](Security) covers the rest.

The header names the device you are driving on every screen, with the person icon for who is playing and a three-dot button for the menu.  At the foot of the page, three tabs switch between **Frontend**, **Games** and **Now**.  A green dot on **Now** shows a table is starting or up.

The page opens on the tab that fits the moment.  A table that is up opens **Now**.  A closed frontend opens **Games**.  Anything else opens **Frontend**.

To keep it a tap away, open the address in Safari, choose Share, then Add to Home Screen.  It opens full screen with no address bar.  The Home Screen app may need to sign in once more.

## Following the frontend

While the frontend is up on the device you are driving, the mobile device and the screen show the same collection and the same game.

- The Remote opens on the collection the frontend is showing, and a collection picked on the mobile device switches the frontend to it.
- Move the wheel on the VPinFE device and the mobile device follows, and the other way round.
- The game on the wheel is shown on **Frontend**, with **Launch**.  It is not shown while a table is up.

## Wheel

The **Frontend** tab is the frontend's wheel in your hand.

- The game on the wheel is a picture with its name over it, a heart for the owner's favorites, the star rating and a filled **Launch**.  Tap the picture to open the game's sheet.
- Under it are the keys.  **Page Back** and **Page Forward**, then **Previous**, a round **Select** and **Next**, then **Back**, **Menu** and **Collection Menu**.  Each does what the matching key does, whatever you have set on [Controls](Controls).
- A held key keeps sending for as long as a finger stays on it, with the same speed-up a held key has.  Lift the finger, or let the screen lock, and the wheel stops.

The keys drive the frontend only.  Inside a game, the keys belong to Visual Pinball, and the wheel waits.  While a table is up, **Frontend** says "The frontend is not listening while a table is running", and the table's own card is on **Now**.

## Games

**Games** is for finding a game.

- **Search** looks as you type and says how many it is searching.  It lists forty at a time and then says how many more, "{left} more - keep typing", since two more letters reach one game faster than paging does.
- A row of collection chips sits under it, **All Games** first.  On a device with a frontend it is the collection the frontend is showing, in both directions.
- **Games** and **Tables** switch between one row per game and one row per file.  A table row shows its own picture and rating, and the sheet it opens launches that file.
- **List** and **Tiles** switch between rows and two tiles across with the picture first.  The mobile device remembers which you chose.
- Each row has the game's picture, its name, its maker and year, small stars where it is rated and a heart for a favorite.  The picture follows the frame, shape and height set under **Media** in the Manager.

With the frontend up, the row the wheel is on has a lit edge and **On the Frontend**.  Tap another row and the wheel moves to that game, and the list stays where it is.  Tap the row already on the wheel, or the arrow at its end, and the game's sheet opens.  A row never launches when you tap it.

A game's sheet comes up from the bottom of the screen:

- The rating, in stars.
- **Favorite**, or **Remove Favorite**, for the owner.
- **Add to Collection**, which lists the collections you keep yourself.
- **Record Media**, on a device that records, with **Missing Only** and **Replace**.  See Recording below.
- **Launch**, the main button.  It starts the table and the mobile device moves to **Now**.

## Now

**Now** answers one question, what this device is doing.  What it shows depends on the moment:

| When | What it shows |
|---|---|
| A table is playing | The table's playfield picture with the game's name over it, **Playing** or **Paused** on it, and a clock for the session.  Under it are **Pause** (or **Resume**), **Take Picture** and **Table Controls**, with **Back** while the table is paused, and **Quit Table** in red. |
| Nothing is playing | The game played last, with its picture, when it was played and its rating, which a tap changes.  **Play Again** and **Show on the Frontend** sit under it.  If nothing has been played, it says "Nothing playing". |
| A table has been played this session | A card with the game, the new score where one was made, and what each player's sharing account did with it: "Sent to {service}" or "Waiting to send". |
| A recording is running | Its card replaces the table, with the game, how far the run has come, **Pause** and **Stop**.  A paused run says why, and offers **Resume**. |
| Recordings are waiting for a decision | A card says how many, with **Review**. |
| Jobs are running on the device, such as an import | They are listed. |

**Take Picture** and **Back** do what the key of that name does, and they work without any key bound to them.

When more than one player is kept, **Now** also shows who is up, a switch each, so a game counts for the right people.

### Table Controls

**Table Controls** opens a sheet of the keys the running table answers to, so you can drop a coin or hold a flipper without walking to the cabinet.  The list comes from the table, so a table that maps fewer keys shows fewer buttons.

- **Play** leads the sheet.  **Left Flipper**, **Launch Ball** and **Right Flipper** run across the top, with **Left Magna Save** and **Right Magna Save** under the flippers.  Left controls sit on the left, right ones on the right, and **Launch Ball** is in the middle.
- **Game** holds **Start**, **Show Rules**, **Reset**, **Extra Ball**, **Fire** and **Pause**.  **Coins** holds **Credit 1** to **Credit 4**.  **Sound** holds **Volume Down** and **Volume Up**.
- A fold headed **Nudge, Service and Debug** holds **Nudge Left**, **Nudge Center** and **Nudge Right**, then the **Service Menu** (**Coin Door**, **Menu Up**, **Menu Down**, **Menu Enter** and **Menu Cancel**), then the **Service Switches**, **Service 1** to **Service 8**, and **Debug**.

The flippers, **Launch Ball** and the magna saves stay pressed for as long as a thumb is on them, so a flipper stays up and the plunger stays pulled back until the thumb lifts.  If the page stops hearing from your thumb, such as when the screen locks, the device lets go on its own after a moment.  **Volume Down** and **Volume Up** repeat about five times a second while held.  Everything else is one short tap.

A control is drawn only where the table's settings map it to a single key the device can press, and a control that cannot be pressed right now is dimmed with the reason under it.  If the device cannot send keys at all, every control is dimmed and says why.  On a Mac, VPinFE asks for the permission it needs to send keys the first time it starts.

The sheet scrolls, with its title and a close button held at the top.

## Recording

The mobile device can start a recording of a game's media on the device, and judge the result.  The sheet names what the game lacks, and the device offers only the kinds it can record.  **Missing Only** records the kinds the game does not have, and **Replace** records them again and keeps each result for a decision rather than replacing what is there at once.

When a run has results waiting, **Now** says how many and offers **Review**.  The recording plays on the frontend, on the screen it belongs to, and the mobile device is the controller.  Nothing asks for confirmation, since you choose while watching.

| Button | What it does |
|---|---|
| **Before**, **After** | Switch between the file there now and the recording |
| **Use This** | Puts the recording in the slot, replacing what is there |
| **Discard** | Throws the recording away |
| **Skip** | Leaves the recording waiting |
| **Stop** | Ends the review and leaves the rest waiting |

[Filling Media](Filling-Media) covers recording from the Manager.

## The three-dot menu

The three dots in the header open a sheet named for the device you are driving.  It holds what a mobile device seldom needs:

- **Tutorial**, which shows the frontend's tutorial on its screen.
- **Who's Playing**, the same sheet the person icon opens.
- **Restart VPinFE** and **Quit VPinFE**, each asking once.
- **Reboot** and **Power Off**, under **The Device**, each asking once.

**Restart VPinFE**, **Quit VPinFE**, **Reboot** and **Power Off** are drawn only where the device lists them as available.  A mobile device that joined with the Remote code may only close the table, so it does not see them, and a browser signed in to the Manager does.  [Shutdown and Reboot](Shutdown-and-Reboot) covers what each one does.

## Who is playing

The person icon in the header opens a sheet that asks "Who is this?"  With nothing chosen, plays count for the owner and nothing needs to be done.  A mobile device remembers who it is for each device it drives, so it can be one person on your device and another on a friend's.

- Tap your name to pick yourself from the kept players in [Players and High Scores](Players-and-High-Scores).  The sheet then says "You're {name}", and the header shows your initials and picture.  **Not Me** clears it, and forgets nothing on the device.
- **Join as a guest** opens **Join**, where a visitor plays with **Use My Card** or **Just Initials**.  A guest lasts until VPinFE closes, and **Sign Out** on the same sheet ends it sooner, after asking.  The frontend's Main Menu has a **Join as Player** code that opens this screen directly.

This is who the mobile device answers for, and it changes what is offered:

| Who | Rating goes to | Favorite | Add to Collection |
|---|---|---|---|
| Nobody said, or the owner | The library | Offered | Offered |
| A kept player | Their own record | Not offered | Offered |
| A guest | Their own record | Not offered | Not offered |

Favorite is the owner's alone, and a guest cannot add to a collection.  Nothing here is a lock: anyone with the Remote code can say they are any player.

## Things you will want to do

| To | Do this |
|---|---|
| Start a game from the sofa | Open **Games**, type a few letters, tap the game so the wheel moves to it, and tap it again for its sheet and **Launch**.  Or on **Frontend**, page to it and press **Launch**. |
| End a table that is stuck | Open **Now** and press **Quit Table**. |
| Take a picture mid-game | Open **Now** and press **Take Picture**. |
| Add a credit, or open the service menu | Open **Now**, press **Table Controls**, and choose **Credit 1** or **Coin Door**. |
| Flip from the sofa | Open **Table Controls** and hold **Left Flipper** or **Right Flipper**. |
| Page the wheel without getting up | Hold **Page Back** or **Page Forward** on **Frontend**. |
| Rate the game you just played | Tap the stars on **Now**. |
| Let a visitor play | Show them the **Join as Player** code on the Main Menu, or open the person icon and choose **Join as a guest**. |
| Judge new recordings | Press **Review** on **Now** and watch them on the frontend. |

## When the Remote misbehaves

- The Remote will not load.  The mobile device has to be on the same network as VPinFE, and the address has to be the VPinFE device's, not `localhost`.  Check the port under **Settings > VPinFE > Network**.
- "{name} is not answering".  The device you are driving is off or unreachable.  **Try Again** asks once more.
- The keys on **Frontend** do nothing.  Read the line above them.  The frontend may be closed, or a table may be up.
- **Table Controls** shows nothing, or every button is dimmed.  The reason is under each control.  A table that maps a key to a controller button, or to a combination of keys, cannot have it pressed from here.  On a Mac, VPinFE needs the key permission it asks for at start.
- A tap on a game does not move the wheel.  The theme did not act on the move, so the sheet opens in its place.
- A rating went to the wrong place.  Check who the mobile device is: the person icon shows it.
- **Add to Collection** cannot be pressed.  Make a collection yourself first, or the mobile device is a guest's.
- **Record Media** cannot be pressed.  The reason is under it.
- No **Take Picture**.  It shows only while a table is up and the frontend is running.

## Less common cases

- If the mobile device locks its screen, the page waits several minutes for it to wake and carries on where it was.  If it locks or your finger slides off a held key, the press ends.
- With more than one device registered, a picker beside the device name in the header switches between them, and everything below the header is read again from the device you chose, including the library.  See [Several Devices](Several-Devices).
- With the frontend closed, **Frontend** and **Now** say "The frontend is closed", since a press has no window to reach, and offer **Open the Frontend** where you are allowed to.  **Open Games** opens its windows again.  **Games** still lists the library, and a tap on a game opens its sheet straight away.
- Where several players were up and a score was not the one credited, the card on **Now** says "Not sent: {service} takes one player per game".
- A kept player who has not put themselves up sees **I'm Up** alone instead of the whole list of switches on **Now**.  A guest sees only their own switch.
- **Frontend** and **Now** say what stops them rather than showing buttons that do nothing:
  - "The frontend is closed".
  - "The frontend is not listening while a table is running", since the frontend stops listening for the length of a launch.
  - "{name} plays tables but does not run VPinFE, so there is nothing here to drive", for a device that only plays tables for VPX Mobile.
  - "Nothing to drive from here", on an install with no frontend feature, with no keys at all.
