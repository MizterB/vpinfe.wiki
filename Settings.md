# Settings

Settings is the page in the [Manager](The-Manager) where you change how VPinFE behaves on this device, from its name and language to which screen each part of the frontend, the part you play on, uses.  Find the group below and follow its link.  A change saves the moment you make it, so there is no Save button and no Apply.  When a change alters what else on the page shows, only that part updates, and focus and what you have typed stay on the control you were using.

**Search settings**, above the list, finds a setting by what it is called, by what its choices are called or by the page it is on.  Typing shows the matching settings themselves, with their controls, under the page each belongs to, and a change saves on the spot.  Every word you type has to match.  "Sound" finds **Sound**, **Mute Frontend Audio** and **Launch Audio**.  **Outside Settings**, under the results, lists what else you may have meant: launchers with a matching setting of their own, which open with the search filled in, and pages outside Settings such as Backups, Logs and Themes.  When nothing matches it says **No setting matches**.  Pressing a page, the clear button or Escape ends the search.

Only the groups for what this install does are listed.  A device that only plays games has no **Library** pages to curate, and a device that only manages a library has no **Hardware** pages.  **Features** on **VPinFE > This Device** decides which.  Every setting with its default is in [Settings Reference](Settings-Reference).

![Settings with the groups listed on the left and a page open](images/settings-page.png)

Most installs run on the defaults for **Network**, **Tools** and **Browser** and never open them.

## When a change takes effect

Most settings apply the moment you change them.  A few cannot, and a chip beside the setting says which wait for what:

- **Restart needed** is for ports, addresses and the like.  It waits for VPinFE to restart.
- **Frontend restart needed** is for the browser, the screens and the keys the frontend listens for.  It waits for the Frontend to restart.

A bar over the page asks for the restart or the reopen.  The chip stays until the change has taken effect, and goes away if you change the setting back.  That chip is how you tell a setting that has not applied yet from one that did nothing.  A command, and a setting a table reads as it opens, take effect the next time a table starts and show neither chip nor bar, because the setting's label already says when it runs.

A setting you have changed shows its default underneath, such as "Default: 8001".  A few, such as the recording ones, say **Community standard**, which means the default is the one the virtual pinball community usually uses.

## VPinFE

The install itself.

| Page | What is on it |
|---|---|
| **This Device** | Its **Name**, the **Language**, **Features**, what opens **When VPinFE Starts** and the way back into **Setup**.  [This Device](Settings-This-Device) also covers **Logging** and **Backups**. |
| **Network** | The addresses and ports VPinFE serves on, and which device this one reads its library from.  [Network](Settings-Network) |
| **Security** | Who is signed in, the authenticator app, tokens for scripts, the proxies and networks that skip the second code for a bigger change, and HTTPS.  [Security](Security) |
| **Logging** | How much VPinFE writes down, and whether it also prints to the terminal.  The records themselves are under [Logs](Logs). |
| **Backups** | The folder **Back Up Now** keeps its copies in, and moving the copies already made.  A red mark on it means the folder cannot be written to.  See also [Backups](Backups). |
| **Manager** | How the Manager looks here.  [Manager Settings](Settings-Manager) |
| **Commands** | Commands to run when VPinFE starts and when it exits.  [Commands](Settings-Commands) |
| **Tools** | The programs VPinFE runs for a job.  [Tools](Settings-Tools) |

## Hardware

| Page | What is on it |
|---|---|
| **Displays** | Which screen each part of the frontend uses, set by dragging it to where it sits.  [Screens](Screens) |
| **Input** | What each key or button does.  [Controls](Controls) |
| **Output** | DOF, for the solenoids, shakers and lights a table drives.  [DOF and Real DMD](DOF-and-Real-DMD) |
| **Recording** | The length, frame rate, size and format **Record** uses.  [Filling Media](Filling-Media) shows where it is used. |

## Library

| Page | What is on it |
|---|---|
| **Folders** | Where this device finds your games. |
| **Media** | The **Kinds** you collect, and the playfield and wheel pictures you use. |
| **Assets** | The kinds of supporting file you keep. |
| **Checks** | What the library is checked for. |
| **Automatic** | What VPinFE does without asking. |
| **Discovery** | Where VPinFE looks online, and how often. |

All six are on [Library Settings](Settings-Library).  **Folders** is the same list that [Your Game Library](Your-Game-Library) walks through.

## Frontend

| Page | What is on it |
|---|---|
| **Presentation** | What the frontend shows on each screen. |
| **Behaviors** | How the frontend moves and what it opens on. |
| **Themes** | Which theme runs, and where it looks for more. |
| **Table Commands** | Commands to run when any table starts or exits. |
| **Browser** | The browser the frontend opens its windows in, and the flags it starts with. |

**Presentation**, **Behaviors** and **Themes** are on [Frontend Settings](Settings-Frontend).  The table commands are on [Commands](Settings-Commands) and **Browser** is on [Browser](Settings-Browser).  [The Frontend](The-Frontend) shows what each setting changes on screen, and [Themes](Themes) covers installing a theme.

## Extensions

Extensions are not on the Settings pages.  They have a page of their own on **System > Extensions**, and each extension's settings are on its panel there.  See [Extensions](Extensions).

## Quick answers

- To keep the Manager to this device, set **Reachable From** to This Device Only on **Network** and restart.
- To stop the frontend asking before it quits, turn off **Ask Before Quitting or Powering Off** under **Frontend > Behaviors**.
- To download media for new games in the background, turn on **Download Media for New Games** under **Library > Automatic**.
- To stop hearing about a check you do not care about, turn it off under **Library > Checks**.

## When something looks wrong

- A change has not happened.  Look for **Restart needed** or **Frontend restart needed** beside it.
- A setting or a whole group is missing.  The feature it belongs to is off, under **Features** on **This Device**.
- A port is refused.  Another program has it, or another VPinFE setting does.  Choose a different number.
- The frontend does not start after you changed **Browser**.  Check **Effective Options** for a flag you added, and remove it.
