# Players and High Scores

Pinball is better with company.  VPinFE keeps the people who play as **Players**, so a game you play counts for you, a game a friend plays counts for them, and a score goes to whoever earned it.  An install with one player never meets any of this.  The owner is there from the start and everything counts for the owner.  You add the others on [Players](Players), under **Frontend** in the left menu, the menu down the left of the [Manager](The-Manager).

![the Main Menu with Who's Up open beside a game's High Scores](images/players-and-scores-flow.png)

## Who a game and a score count for

- The next game counts for whoever is up.  A play, how long it lasted and when it was last played go to the player who was up when it started.
- A score goes to the player whose initials it has.  The machine asks for initials at the end of a game, and VPinFE matches those to a player.  It makes no difference who was up.  Someone who forgot to switch still gets their score.

## Add the people who play

On [Players](Players), the plus button adds a **Player** with a **Name** and **Initials**, and the picture is set afterward in the panel.  A kept player stays until you remove them.  The initials are the part that matters.  They are what a score finds a player by, so use the three letters that player types on a machine.  A second kept player with the same initials is refused, because a score with those initials would go to neither.  A guest can share them, and both rows then carry a **Same initials** mark.

The owner is the first player and cannot be removed.  The owner's plays and ratings are kept with the library itself.  Other players have a record of their own: their plays, how long, when they last played and their best scores.  Select a player on [Players](Players) and the panel's **Plays** lists the games they have played, with their best score on each.

## Say who is up

In the frontend, **Who's Up** on the Main Menu picks the player, and appears once there is more than one.  The menu shows "Player: " and the name, or "Players: " and the names when more than one is up, so you can see who the next game will count for.  See [The-Frontend](The-Frontend).

From a phone, the Remote's header opens a sheet that asks **Who is this?**  A kept player taps their name and then **I'm Up** on a game.  Someone who isn't a kept player uses **Join as a guest**.  [The-Remote](The-Remote) shows both.

On [Players](Players), **Up** is the same thing as a button, and the next game counts for them.  The owner counts when nobody else is up.

Joining makes the newcomer the only one up, not an addition to the owner.  A visitor's half hour is not credited to the owner.  Two people sharing a game can both be up, and then it counts for both.  When the last guest leaves, it goes back to the owner.

## Guests

A guest is for a visitor.  **Add Guest** on [Players](Players) has two ways in:

- **Use a Card** imports a guest from a card saved on another device, so a friend's own account follows them to your device.
- **Just Initials** opens a spot for initials and joins under them.

VPinFE does not keep a guest.  Their plays last for the session, and **Sign Out** or closing VPinFE forgets them.  A guest's plays do not touch the owner's numbers.

## Where scores come from

When a table with a ROM ends, VPinFE reads the machine's saved high scores before the game and again after it, so it knows which entries are new.  A new entry goes to the player whose initials it carries.

Where the machine keeps no initials, or an entry shows only question marks, the entry goes to the one player who was up.  With several up it goes to nobody, because crediting the wrong person is worse than leaving it out.

A table can be set to wipe its saved scores when it exits (**Clear NVRAM on Exit** on its [Tables](Tables) panel).  Its scores are then read at the end of each game and cleared with it, and the panel says so.

## Reading them

Open a game's **Play** section on [Games](Games) and look for **High Scores**.  Each entry shows its rank, initials and score.  New means it came in after the last game, and hovering says which day.  A line above says when the table was last read: "Read just now", or how long ago.

When a game shows nothing, the line says why:

- **None yet**, with "Saved as each game ends" under it.  Nothing has been read, and the first game's end will fill it.
- **VPinFE can't read this game's high scores yet**.  The community map has no entry for that ROM, and the detail names the ROM.
- **Couldn't read the high scores**.  The file was there but unreadable, and the line gives the reason.

A game without a ROM and a score file shows no High Scores at all.  A game with tables that use different ROMs says which table the scores came from.

## Ratings and favorites

A rating a player makes belongs to them.  The owner's goes to the library, and every other player's goes to their own record.  Only the owner can mark a favorite.  The Main Menu's **Rating** asks **Whose rating?** first when more than one is up.

## Sharing

A player can share their plays and scores with a community service such as VPinPlay.  It is off until that player turns it on, and sharing asks first and says what will be public.  A game marked **Private** is never sent.  [Community](Community) covers it.

## Removing someone

**Remove** on a kept player takes their plays, ratings and accounts with them, and asks first.  What the service already has stays there.
