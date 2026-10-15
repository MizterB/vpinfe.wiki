# Scripts and Other Programs

You open this page to let a script, a home-automation system or another program use VPinFE: list the games, launch one, stop it, press a button, rate a game, or edit the library.

The program talks to VPinFE's web API.  [For-Integrators](For-Integrators) lists every call.  It gets in with a token that you make, which takes a minute.

## Making a token

1. Open **VPinFE > Security** in [Settings](Settings), and find **Tokens**.
2. Choose **New Token**, give it a **Name**, and pick what it may do.
3. Choose **Make**.
4. Copy the token.  VPinFE shows it once, and says **Copy it now.  It is not shown again.**
5. Set up the program to send the token with each request, in a header: `Authorization: Bearer <token>`.

A token comes in two kinds:

- **Play** browses, launches, stops, presses buttons and rates.
- **Full Control** does all of that, edits the library (game data, media, collections, players and matching) and changes ordinary settings.

**Tokens** shows when each token was last used, with **Revoke** on each, which stops it working at once.  Make one token for each program, so you can revoke one without touching the rest.

![Settings > Security > Tokens with three tokens, the kind of access each has and when it was last used](images/security-tokens.png)

## What a token cannot do

A token never signs in to the Console, and never makes a careful change by itself.  Making a token, changing who has access, running programs, installing an update and restoring a backup are all done at the Console, with a code.  A stolen token cannot hand itself more access.

The one exception is power.  A **Full Control** token can have **Can Shut Down and Restart** switched on, for a program that turns the cabinet off at night.  It covers shut down, restart and quit.  It is off by default.  The worst a stolen token can do with it is switch the cabinet off.

Adding and removing games and tables is ordinary library work, so a Full Control token does it without asking.  Deleting a game's folder from the disk is not, and a token cannot do it.

## Letting a program ask first

A **Full Control** token can ask you to approve one careful change, such as running a program or installing an update.  You decide each time.  A **Play** token cannot ask, because it cannot edit the library either.

1. The program sends the change it wants to make, as `method`, `path` and `body`, to `/api/v1/auth/asks`.  VPinFE answers with the ask's `id`.
2. VPinFE shows **"<program>" wants to make a change**, with the change itself, in two places: a row in **Needs You** at the Console, and a prompt on the screen of the computer VPinFE runs on.  Choose **Approve** or **Decline**.
3. After **Approve**, the program sends the same request again, this time with the `id` in an `X-VPinFE-Approval` header.  VPinFE runs it.  The program can check where its ask stands at `/api/v1/auth/asks/<id>`.

![Needs You on Overview with a program asking to make one change, and Decline and Approve beside it](images/security-ask.png)

Things worth knowing:

- An approval works once, for that one request, and lapses after an hour.  If the second request fails for any reason, the approval is used up and the program asks again.
- The change has to be the same.  A request that differs from the one you approved is refused.
- On the computer's own screen, a change longer than 160 characters says it is too long to approve there.  Approve it at the Console, where it fits.
- **Decline** is the first choice on the screen, and **Close** leaves the ask in **Needs You** for later.  Only the person signed in as the owner sees asks.
- Anything to do with signing in, tokens and who has access can never be asked for, so a program cannot ask its way into more access.
- Revoking a token drops every ask it has waiting.  Asks are kept in memory, so restarting VPinFE clears them.
