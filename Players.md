# Players

_Players_ are the people who play on this install.  **Players**, under **Frontend** in the left menu of the [Manager](The-Manager), is where you:

- Add the family
- Put a visitor on for the evening
- Set whose turn the next game counts for
- Bring a VPinPlay account over from another device, once the VPinPlay extension is installed

Each player has a name, initials and a picture, and what they play, rate and score is kept under them.  [Players and High Scores](Players-and-High-Scores) explains how a play or a score reaches a player.

![the Players page with a player open on its Details section](images/players-page.png)

## Owner, regulars and guests

- The **Owner** is whoever set VPinFE up.  There is always one and it cannot be removed.  Its plays and ratings are kept with the library itself, which is why it has no **Plays** section.
- A regular player stays until you remove them.  Family and friends who come round are regulars.
- A **Guest** is a visitor.  A guest is forgotten when VPinFE closes, along with what they played and any account they added.

**Up** means the next game counts for them.  When nobody is up it counts for the owner.

## The grid

One row per player, with their picture, a **Name** and their **Initials**, in a single view, **Everything**.  The owner and guests have an **Owner** or **Guest** mark, and whoever is **Up** has an **Up** mark.  A guest also shows how many games they have played this session.  **Search players** filters the list as you type, and the count under it says how many there are, or how many you have selected.  A player with no name is shown by their initials, and one with neither reads "No name".

### Same initials

A score finds its player by the three initials entered on a high score table.  Two players with the same initials make that impossible, so VPinFE keeps it from happening where it can.

- Two regular players cannot share initials.  The second is refused on the field, naming the player who already has them.
- A guest can share initials with someone, because a guest cannot know who is already a regular.  Both rows then carry a **Same initials** mark, and the panel opens with "Same initials as {player} - their scores go to neither".  Change one of them and the mark is removed.

Initials are exactly three characters, and are kept in capitals however you type them.  A regular player may have none, which is how you add someone before you know what they use.  A guest must have them.

## Adding someone

The plus button offers two choices.

**Add Player** asks for a **Name** and **Initials** and keeps them.  The new player opens in the panel when you press **Add**, and they are not up until you say so.

**Add Guest** is for a visitor.  The dialog reminds you that a guest is forgotten when VPinFE closes.  There are two ways in:

- **Use a Card** takes a card file saved on another device, so the guest arrives with the account they already have on a service.  Choose the file, and the guest is added with the card's initials, which may be one to three characters.  Sharing for that service starts on.
- **Just Initials** opens a spot for initials, then joins as a guest under them.

A guest is up as soon as they join, and up alone: anyone who was up before stops being up.  That is the point of a guest, who takes the next game without anyone going near the Manager.

## The panel

Select a player and their panel opens beside the grid.

### Details

- **Name** is what their plays, ratings and scores are kept under.  It saves from the field.
- **Initials** is what they enter on a high score table.  A refusal is said on the field.
- **Up** appears once there is more than one player.  The owner cannot be switched off while they are the only one up, because nobody up means the owner counts.
- **Picture** is shown beside their name.  Without one, the circle shows their initials.

### Pictures

**Add** chooses a picture, and **Replace** chooses a different one.  It is cropped to a square.  **Remove** returns to the initials.  Each saves at once and offers an **Undo** that restores what was there, even after you select someone else.  A file that is not an image VPinFE can read, or is empty, is not accepted, and the message says why.  A guest has no picture to set, because a guest leaves and a file would outlive them.

When an extension offers an account that has a picture for this player, the picture chooser also offers "Use {service}'s Picture".  It copies the picture once, and does not follow later changes on the service.

### Plays

**Plays** lists each game the player played or scored on.  Each row gives the game, how many times they played it, for how long, when they last did, and their best score where they have one.  Either part can stand alone, because a score reaches its player whether they were up or not.  The game name links to the game.  A game since removed reads "A game no longer in the library", and an empty list reads "Nothing played yet".  The owner has no **Plays** section, as above.

## An account on a service

An extension that offers accounts, such as VPinPlay once you install it, adds a section to the panel named for the service.  Every service looks the same, so you learn one panel.

### No account yet

The section reads "No {service} account", with two buttons.

- **Choose a User ID** picks the player's name on that service.
  - The field takes exactly what you type, and the dialog checks it after a short pause and shows **Available**, "Taken. If it's yours, use your card." or "Can't reach {service}".
  - **Choose** works only for an available one, and the ID is saved in lowercase.  Nothing is sent to the service yet.
- **Use a Card** takes an account from a card saved on another device.  This is how you carry an account to a second device, or recover your own after taking it off the first.

### Chosen, not shared

The section shows the **User ID**, a note that it is not on the service until you share, and the **Share** switch, off.  **Change User ID** picks a different name, and is free until the first time you share.  **Use a Card** replaces it with the one on a card.

Turning **Share** on asks first.  The dialog, "Share as “{id}” on “{service}”?", lists what the service makes public, and says that the service cannot rename or delete an account.  The player needs initials, and the dialog says "Add initials in Details first to share" if they have none.  Pressing **Share** claims the ID on the service.  If that fails, because the ID was taken meanwhile or the service cannot be reached, you are told why and **Share** stays off.

### Shared

Once claimed, the section has **Account** with:

- The **User ID**, and **Your Page**, a link to the public page on the service.
- **Share**, which switches sending on and off.  What was already sent stays with the service.
- **Waiting**, when games have not been sent yet, such as "3 games waiting", with **Send Now** to try again.
- **Card**, a tile with the note "Anyone holding this card can play as you on {service}. Keep it like a password."  **Show** makes it large, to scan with a mobile device.  **Save Card** downloads it as an image.  **Use a Card** replaces this account with the one on a card.

Replacing asks first, and says it replaces the account they hold here.  If the current account has a card, **Save Card** is offered beside the answer, because without the old card that account can never be used again.

## Taking someone out

The row menu, and the one for a selection, depend on who is chosen.

- **Sign Out** is for guests.  It asks first, and says what they played this session and their accounts are forgotten, which cannot be undone.  **Sign Out Guests** in the grid's bar does the same for every guest at once, including any who joined after the page opened.
- **Remove** is for regular players.  It asks first and says their plays, ratings and accounts are deleted with them.  For the owner it is unavailable, with "The owner cannot be removed".
- **Disconnect {service}** forgets the ID and the key on this device.  It asks first, and offers **Save Card**.  The service keeps what was shared, and only this device forgets.
- **Remove {service} User ID** is for an ID chosen but never shared.  Nothing was sent, so nothing remains on the service.

When a player you are removing holds a card, the question offers **Save Card** beside **Remove**.  With several selected, it counts how many hold one.  Take the card first if the account matters.

## Doing the usual things

- _Add the family._  **Add Player** for each, with a name and three initials that no one else has.
- _Put a visitor on._  **Add Guest**, **Just Initials**, type theirs.  When they leave, **Sign Out**, or let VPinFE closing do it.
- _Bring your own account to this device._  Open your player, press **Use a Card** in the service's section, and choose the card file you saved elsewhere.
- _Keep a score from going to the wrong person._  Give each player different initials, and clear any **Same initials** mark.

## When something looks wrong

- _A Same initials mark is showing._  Change one player's initials.  Their scores go to neither until you do.
- _Initials are refused._  They must be three characters, and not another regular player's.
- _Share will not turn on._  The player needs initials first, and the ID must be free on the service.
- _"Can't reach {service}" in the ID dialog._  The service or the internet is out of reach.  Nothing is lost, and you can choose again.
- _A score is not under the player you expected._  [Players and High Scores](Players-and-High-Scores) explains how a score finds its player.
- _The card is lost._  Without it the account can never be used again, so save it from the panel before removing the player or disconnecting.
