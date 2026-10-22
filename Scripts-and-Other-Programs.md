# Scripts and Other Programs

You want a script, a home-automation system or another program to use VPinFE, from launching a game to editing the library.  It signs in with a token, a long secret that you create under **Tokens** in **VPinFE > Security** in [Settings](Settings), which takes a minute.  [For-Integrators](For-Integrators) lists every call the program can make.

## Creating a token

1. Open **VPinFE > Security** in [Settings](Settings), and find **Tokens**.
2. Choose **New Token**, give it a **Name**, and pick its **Access**.
3. Choose **Create**.
4. Copy the token.  The window is titled with the token's name and says **Copy it now.  It is not shown again.**
5. Set up the program to send the token with each request, in a header: `Authorization: Bearer <token>`.

Creating a token is a change that needs a Confirm, so from another device it asks for a second code.  [Confirming-a-Change](Confirming-a-Change) explains it.

To check the token works, ask for the games from any device that can reach the VPinFE device:

```
curl -H "Authorization: Bearer <token>" http://game-room.local:8001/api/v1/games
```

A list of games means the token works.

## Which kind

The **Access** field offers two kinds, and the window describes the one you pick.

| Kind | What it can do |
|---|---|
| **Play** | Browse, launch, stop, press buttons and rate |
| **Full Control** | All of that, and edit the library: game data, media, collections, players and matching.  It also changes ordinary settings |

Pick **Play** for a program that only starts and stops tables, such as a button.  Pick **Full Control** for one that keeps the library up to date.

**Tokens** shows when each token was last used, with **Revoke** on each, which stops it working at once.  Create one token for each program, so you can revoke one without touching the rest.

![Settings > Security > Tokens with three tokens, the kind of access each has and when it was last used](images/security-tokens.png)

## What a token cannot do

A token never signs in to the Manager, and never makes a change that needs a Confirm by itself.  Creating a token, changing who has access, running programs, installing an update and restoring a backup are all done at the Manager, with a code.  A stolen token cannot hand itself more access.

Adding and removing games and tables is ordinary library work, so a Full Control token does it without asking.  **Delete from Disk** is not, and a token cannot do it.

## Letting a program ask first

A **Full Control** token can ask you to approve one change that needs a Confirm, such as running a program or installing an update.  You decide each time.  A **Play** token cannot ask, because it cannot edit the library either.

1. The program sends the change it wants to make, as `method`, `path` and `body`, to `/api/v1/auth/asks`.  VPinFE answers with the ask's `id`.
2. VPinFE shows **“<program>” wants to make a change**, with the change itself, in two places: a row in **Needs You** at the Manager, and a prompt on the VPinFE device's screen.  Choose **Approve** or **Decline**.
3. After **Approve**, the program sends the same request again, this time with the `id` in an `X-VPinFE-Approval` header.  VPinFE runs it.  The program can check where its ask stands at `/api/v1/auth/asks/<id>`.

![Needs You on Overview with a program asking to make one change, and Decline and Approve beside it](images/security-ask.png)

Things worth knowing:

- An approval works once, for that one request, and lapses after an hour.  If the second request fails for any reason, the approval is used up and the program asks again.
- The change has to be the same.  A request that differs from the one you approved is refused.
- Only you, signed in, see asks.
- Anything to do with signing in, tokens and who has access can never be asked for, so a program cannot ask its way into more access.

## If a program is turned away

- It gets a refusal on a call that changes the library.  It has a **Play** token.  Create a **Full Control** one.
- It gets a refusal on a call that runs something, or that creates a token.  Neither kind can.  Let it ask first, or do it at the Manager.
- It stopped working.  Someone may have chosen **Revoke** on its token.  Look under **Tokens** for its name.

## Less common cases

- A **Full Control** token can have **Can Shut Down and Restart** switched on, for a program that turns the device off at night.  It covers shutting down, rebooting and quitting VPinFE.  It is off by default, and the worst a stolen token can then do is switch the device off.
- A program can have 5 asks waiting, and VPinFE holds 20 in all.
- On the VPinFE device's screen, a change longer than 160 characters says it is too long to approve there.  Approve it at the Manager, where it fits.  **Decline** is the first choice on the screen, and **Close** leaves the ask in **Needs You** for later.
- Revoking a token drops every ask it has waiting.  VPinFE does not save asks, so restarting it clears them.
