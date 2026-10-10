# Players

_Players_ are the people who play on this install.  Each has a name, initials and a picture, and what they play, rate and score is kept under them.  [Players-and-High-Scores](Players-and-High-Scores) explains how a play or a score reaches a player.  This page is about keeping the list of them.

<!-- SCREENSHOT players-page.png | the Players page with a player open on its Details section -->

There are three kinds.

- The **Owner** is whoever set VPinFE up.  There is always one and it cannot be removed.  Its plays and ratings are kept with the library itself, which is why it has no **Plays** section.
- A kept player stays until you remove them.  Family and regulars are kept players.
- A **Guest** is a visitor.  A guest is forgotten when VPinFE closes, along with what they played and any account they brought.

## The grid

One row per player, with their picture, a **Name** and their **Initials**.  The owner and guests wear an **Owner** or **Guest** mark.  Whoever is **Up** wears an **Up** mark.  A guest also shows how many games they have played this session.  **Search players** filters the list as you type, and the count under it says how many there are, or how many of them you have selected.

A player with no name is shown by their initials, and one with neither reads "No name".

### Same initials

A score finds its player by the three initials entered on a high score table.  Two players with the same initials make that impossible, so VPinFE keeps it from happening where it can.

- Two kept players cannot share initials.  The second is refused with "{player} already has these initials, and a score finds its player by them", on the field.
- A guest can share initials with someone, since a guest cannot know who is kept.  Both rows then carry a **Same initials** mark, and the panel opens with "Same initials as {player} - their scores go to neither".  Change one of them and the mark goes.

Initials are exactly three characters, and are kept in capitals however you type them.  A kept player may have none at all, which is how you add someone before you know what they use.  A guest must have them.

## Adding someone

The plus button offers two choices.

**Add Player** asks for a **Name** and **Initials** and keeps them.  The new player opens in the panel when you press **Add**.  They are not up until you say so.

**Add Guest** is for a visitor.  The dialog reminds you that a guest is forgotten when VPinFE closes.  There are two ways in:

- **Use a Card** takes a card file saved on another device, so the guest arrives with the account they already have on a service.  Choose a file, and the guest is added with the card's initials, which may be one to three characters.  Their sharing for that service starts on.
- **Just Initials** opens a spot for initials, then joins as a guest under them.

A guest is up as soon as they join, and they are up alone: anyone who was up before stops being up.  That is the point of a guest, who takes the next game without anyone going near the Console.

## The panel

Select a player and their panel opens beside the grid.

### Details

- **Name** is what their plays, ratings and scores are kept under.  It saves from the field.
- **Initials** is what they enter on a high score table.  A refusal is said on the field.
- **Up** appears once there is more than one player.  The next game counts for whoever is up.  Nobody up means the owner counts, so the owner cannot be switched off while they are the only one up, and the switch says "The next game counts for the owner while nobody else is up" when you hover it.
- **Picture** is shown beside their name.  Without one, the circle shows their initials.

### Pictures

**Add** chooses a picture, and **Replace** chooses a different one.  It is cropped to a square.  **Remove** goes back to the initials.  Each saves at once and shows an **Undo** that puts back what was there, including after you have selected someone else.  A file that is not an image VPinFE can read, or is empty, is refused with the reason.  A guest has no picture to set, because a guest leaves and a file would outlive them.

When an extension offers an account that has a picture for this player, the picture chooser offers "Use {service}'s Picture" as well.  It copies the picture once.  It does not follow later changes on the service.

### Plays

**Plays** lists each game the player played or scored on, in the record's order.  Each row gives the game, how many times they played it, for how long, when they last did, and their best score where they have one.  Either part can stand alone, because a score reaches its player whether they were up or not.  The game name links to the game.  A row reads "A game no longer in the library" when the game has since been removed, and an empty list reads "Nothing played yet".

The owner has no **Plays** section, as above.

## An account on a service

An extension that offers accounts, such as VPinPlay, adds a section for it to the panel, named for the service.  Every service looks the same, so you learn one panel.  The panel has three states.

### No account

The section reads "No {service} account", with two buttons.

- **Choose a User ID** picks the player's name on that service.  The dialog checks it as you type, after a short pause, and shows **Available**, "Taken. If it's yours, use your card." or "Can't reach {service}".  **Choose** is enabled only for an available one, and it saves the ID in lowercase.  Nothing is sent to the service yet.
- **Use a Card** takes an account from a card saved on another device.  This is how you carry an account to a second machine, or recover your own after taking it off the first.

### Chosen, not shared

The section shows the **User ID**, a note that it is not on the service until you share, and the **Share** switch, off.  **Change User ID** picks a different name, and is free until the first time you share.  **Use a Card** replaces it with the one on a card.

Turning **Share** on asks first.  The dialog, "Share as “{id}” on “{service}”?", lists under "Anyone can see:" what the service makes public, and adds that the service cannot rename or delete an account.  It needs the player to have initials, and says "Add initials in Details first to share" if they have none.  Pressing **Share** claims the ID on the service.  If that fails, because the ID was taken meanwhile or the service cannot be reached, you are told why and **Share** stays off.

### Shared

Once claimed, the section has **Account** with:

- The **User ID**, and **Your Page**, a link to the public page on the service.
- **Share**, which switches sending on and off.  What was already sent stays with the service.
- **Waiting**, when games have not gone yet, such as "3 games waiting", with **Send Now** to try again.  They are games that did not go through.
- **Card**, a tile and a note, "Anyone holding this card can play as you on {service}. Keep it like a password."  Press **Show** to see it large, to scan with a mobile device.  **Save Card** downloads it as an image.  **Use a Card** replaces this account with the one on a card.

Replacing asks first, "Use this card for “{name}”?", and says it replaces the account they hold here.  If the current account has a card, **Save Card** is offered beside the answer, because without the old card that account can never be used again.

## Taking someone out

The row menu, and the one for the selection, depend on who is chosen.

- **Sign Out** is for guests.  It asks "Sign out “{name}”?" and says what they played this session and their accounts are forgotten.  It cannot be undone.  **Sign Out Guests** in the grid's bar does the same for every guest at once, including any who joined after the page was drawn.
- **Remove** is for kept players.  It asks "Remove “{name}”?" and says their plays, ratings and accounts go with them.  For the owner it is disabled, with "The owner cannot be removed".
- **Disconnect {service}** forgets the ID and the key on this device.  It asks first, and offers **Save Card**.  The service keeps what was shared, and only this device forgets.
- **Remove {service} User ID** is for an ID chosen but never shared.  It asks "Remove this user ID?" and says nothing was sent.

When a player to be removed holds a card, the question says without it the account can never be used again, and offers **Save Card** beside **Remove**.  With several selected, it counts how many hold one.  Take the card first if the account matters.

## Jobs people do here

To add the family: **Add Player** for each, with a name and three initials that no one else has.

To put a visitor on: **Add Guest**, **Just Initials**, type theirs.  When they leave, **Sign Out**, or let VPinFE closing do it.

To bring your own account to this machine: open your player, then in the service's section press **Use a Card** and choose the card file you saved elsewhere.

To keep a score from going to the wrong person: give each player different initials, and clear any **Same initials** mark.

## When something looks wrong

- A **Same initials** mark is showing.  Change one player's initials.  Their scores go to neither until you do.
- Initials are refused.  They must be three characters, and not another kept player's.
- **Share** will not turn on.  The player needs initials first, and the ID must be free on the service.
- "Can't reach {service}" in the ID dialog.  The service or the internet is out of reach.  Nothing is lost, and you can choose again.
- A score is not under the player you expected.  See [Players-and-High-Scores](Players-and-High-Scores) for how a score finds its player.
- The card is lost.  Without it the account can never be used again, so save it from the panel before removing the player or disconnecting.
