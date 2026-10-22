# The Remote

The **Remote** is a page for your phone.  It shows what is playing, finds a game and starts it, and works the wheel like a set of buttons.  It needs no app, only a browser on the same network as VPinFE.

It is for when you are across the room from the VPinFE device: pick the next game without getting up, end a table that is stuck, rate what you just played, or let a visitor join in.  It is made to be used with a thumb.

![the Remote's Now screen on a phone, with the game on the wheel, who is up and the last game played](images/remote-now.png)

## Opening it

There are three ways to the address, and they open the same page:

- On the frontend's Main Menu, the **Remote** QR code.  Point the phone's camera at it.  The code appears when the frontend has an address a phone can reach.
- In the Manager, the **On your phone** entry in the side drawer shows the same address as a code, headed "VPinFE on your phone", with the address written under it for when a camera is not the way.
- By typing the Manager's address followed by `/remote`.  The address is the one other devices use for the Manager, not `localhost`.  Its port is **Port** under **Settings > VPinFE > Network**, 8001 unless you changed it.

The Remote is separate from the VPX Mobile pages in [Playing-on-a-Mobile-Device](Playing-on-a-Mobile-Device).

The code lets a phone browse, launch, stop and rate, and nothing more, so a phone cannot change the library or confirm anything.  Anyone who can see the code can scan it, which is how a visitor joins.  **New Remote Code**, on the same sheet, makes the old one stop working and signs out the phones that used it.  [Signing-In](Signing-In) explains why a phone does not sign in with a code, and [Security](Security) covers the rest.

The header names the device you are driving on every screen.

At the foot of the page, three tabs switch between **Now**, **Play** and **Control**.

## Following the frontend

While the frontend is up on the device you are driving, the phone and the screen show the same collection and the same game.

- The Remote opens on the collection the frontend is showing, and a collection picked on the phone switches the frontend to it.
- Move the wheel on the VPinFE device and the phone follows, and the other way round.
- Under the header, on every screen, a strip headed "On the wheel" names the game on the wheel, with **Launch** beside it.  Tap the name to open the game's sheet.  The strip is hidden while a table is up, since the screen is showing the game then.

## Now

**Now** answers one question, what this device is doing.  What it shows depends on the moment:

| When | What it shows |
|---|---|
| A table is playing | Its name under **Playing**, or **Paused**, with **Quit Table** in red.  It also has **Take Picture**, and **Back** while the table is paused.  Each does what the key of that name does, and they work without any key bound to them. |
| Nothing is playing | The game played last, under "Last played", with its rating, which a tap changes.  If nothing has been played, it says "Nothing playing". |
| A table has been played this session | A card with the game, the new score where one was made, and what each player's sharing account did with it: "Sent to {service}" or "Waiting to send". |
| A recording is running | Its card replaces the table, with the game, how far the run has come, **Pause** and **Stop**.  A paused run says why, and offers **Resume**. |
| Recordings are waiting for a decision | A card says how many, with **Review**. |
| Jobs are running on the device, such as an import | They are listed. |

When more than one player is kept, **Now** also shows who is up, a switch each, so a game counts for the right people.

## Play

**Play** is for finding a game.

- **Find a game** searches as you type.  It lists forty at a time and then says how many more, "{left} more - keep typing", since two more letters reach one game faster than paging does.
- A select above the list switches collection, starting with **All Games**.  On a device with a frontend it is the collection the frontend is showing, in both directions.
- Tap a game and the wheel on the frontend moves to it.  Tap the game already there and its sheet opens.  A game never launches from a tap on its row.

A game's sheet comes up from the bottom of the screen:

- The rating, in stars.
- **Favorite**, or **Remove Favorite**, for the owner.
- **Add to Collection**, which lists the collections you keep yourself.
- **Record Media**, on a device that records, with **Missing Only** and **Replace**.  See Recording below.
- **Launch**, the main button.  It starts the table and the phone moves to **Now**.

## Recording

The phone can start a recording of a game's media on the device, and judge the result.  The sheet names what the game lacks, and the device offers only the kinds it can record.  **Missing Only** records the kinds the game does not have, and **Replace** records them again and keeps each result for a decision rather than replacing what is there at once.

When a run has results waiting, **Now** says how many and offers **Review**.  The recording plays on the frontend, on the screen it belongs to, and the phone is the controller.  Nothing asks for confirmation, since you choose while watching.

| Button | What it does |
|---|---|
| **Before**, **After** | Switch between the file there now and the recording |
| **Use This** | Puts the recording in the slot, replacing what is there |
| **Discard** | Throws the recording away |
| **Skip** | Leaves the recording waiting |
| **Stop** | Ends the review and leaves the rest waiting |

[Filling-Media](Filling-Media) covers recording from the Manager.

## Control

**Control** is the buttons.  A directional pad holds **Page Previous** (up), **Previous** (left), **Select** in the middle, **Next** (right) and **Page Next** (down).  The four directions keep going while a thumb is down, with the same speed-up a held key has.  Below the pad are **Back**, **Menu**, **Collections** (the Collection Menu) and **Tutorial**, and **Quit VPinFE** apart from them in red.

Each does what the matching key does, whatever you have set on [Controls](Controls).  Control drives the frontend only.  Inside a game, the keys belong to Visual Pinball.

![the Control screen with the D-pad](images/remote-control.png)

## Who is playing

The person icon in the header opens a sheet that asks "Who is this?"  With nothing chosen, plays count for the owner and nothing needs to be done.  A phone remembers who it is for each device it drives, so it can be one person on your device and another on a friend's.

- Tap your name to pick yourself from the kept players in [Players-and-High-Scores](Players-and-High-Scores).  The sheet then says "You're {name}", and the header shows your initials and picture.  **Not Me** clears it, and forgets nothing on the device.
- **Join as a guest** opens **Join**, where a visitor plays with **Use My Card** or **Just Initials**.  A guest lasts until VPinFE closes, and **Sign Out** on the same sheet ends it sooner, after asking.  The frontend's Main Menu has a **Join** code that opens this screen directly.

This is who the phone answers for, and it changes what is offered:

| Who | Rating goes to | Favorite | Add to Collection |
|---|---|---|---|
| Nobody said, or the owner | The library | Offered | Offered |
| A kept player | Their own record | Not offered | Offered |
| A guest | Their own record | Not offered | Not offered |

Favorite is the owner's alone, and a guest cannot add to a collection.  Nothing here is a lock: anyone with the Remote code can say they are any player.

## Things you will want to do

| To | Do this |
|---|---|
| Start a game from the sofa | Open **Play**, type a few letters, tap the game so the wheel moves to it, and tap it again for its sheet and **Launch**. |
| End a table that is stuck | Open **Now** and press **Quit Table**. |
| Take a picture mid-game | Open **Now** and press **Take Picture**. |
| Page the wheel without getting up | Hold a direction on **Control**. |
| Rate the game you just played | Tap the stars on **Now**. |
| Let a visitor play | Show them the **Join** code on the Main Menu, or open the person icon and choose **Join as a guest**. |
| Judge new recordings | Press **Review** on **Now** and watch them on the frontend. |

## When the Remote misbehaves

- The Remote will not load.  The phone has to be on the same network as VPinFE, and the address has to be the VPinFE device's, not `localhost`.  Check the port under **Settings > VPinFE > Network**.
- "{name} is not answering".  The device you are driving is off or unreachable.  **Try Again** asks once more.
- The buttons do nothing.  Read the line on **Control**.  The frontend may be closed, or a table may be up.
- A tap on a game does not move the wheel.  The theme did not act on the move, so the sheet opens in its place.
- A rating went to the wrong place.  Check who the phone is: the person icon shows it.
- **Add to Collection** cannot be pressed.  Make a collection yourself first, or the phone is a guest's.
- **Record Media** cannot be pressed.  The reason is under it.
- No picture on **Now**.  **Take Picture** shows only while a table is up and the frontend is running.

## Less common cases

- If the phone locks its screen, the page waits several minutes for it to wake and carries on where it was.  If the phone locks or your finger slides off a direction on **Control**, the press ends and the wheel stops.
- With more than one device registered, a picker beside the device name in the header switches between them, and everything below the header is read again from the device you chose, including the library.  See [Several-Devices](Several-Devices).
- With the frontend closed, **Now** and **Control** say "The frontend is closed", since a press has no window to reach.  **Play** still lists the library, and a tap on a game opens its sheet straight away.
- Where several players were up and a score was not the one credited, the card on **Now** says "Not sent: {service} takes one player per game".
- A kept player who has not put themselves up sees **I'm Up** alone instead of the whole list of switches on **Now**.  A guest sees only their own switch.
- **Add to Collection** cannot be pressed when you keep no collections yourself, and says so.  Where the device cannot record, **Record Media** cannot be pressed and has the reason beneath it.
- **Control** says what stops it rather than showing buttons that do nothing:
  - "The frontend is closed".
  - "The wheel is not listening while a table is running", over the card for the table, since the frontend stops listening for the length of a launch.
  - "{name} plays tables but does not run VPinFE, so there is nothing here to drive", for a device that only plays tables for VPX Mobile.
  - "Nothing to drive from here", on an install with no frontend feature, with no pad at all.
