# Settings

**Settings** is how VPinFE behaves on this device.  Pages are grouped on the left, and a change saves as you make it.  There is no Save button and no Apply.

Only the groups for what this install does are shown.  A device that only plays games has no **Library** pages to curate, and a device that only manages one has no **Hardware** pages.  **Features** under **VPinFE > This Device** decides which, and [Setup](Setup) asks the first time.  Every setting, with its key and its default, is in [Settings-Reference](Settings-Reference).  This page says what each page is for and how to read it.

<!-- SCREENSHOT settings-page.png | Settings with the groups listed on the left and a page open -->

## When a change takes effect

Most settings apply the moment you change them.  A few cannot, and the page says so rather than leaving you to find out.

- _Takes effect after VPinFE restarts_, for the ports, addresses and the like.
- _Takes effect the next time a table starts_, for the commands and the settings a table reads as it opens.
- _Takes effect when the windows reopen_, for the browser, the screens and the keys the frontend listens for.

When every setting on a page waits for the same thing, the page says it once under its name.  Where they differ, each setting says its own.  After you change one that waits, a tag appears beside it: **Restart needed** or **Reopen needed**.  It stays until the change has taken effect, and it goes away if you put the setting back.  The tag is how you tell a setting that has not applied from one that has.

Under a setting is a line saying what it does.  A setting that has a default also carries a reminder of it: **Default** while the setting is left there, and "Default: 8001" when yours differs.  A few settings, such as the recording ones, say **Community standard** and "Community standard: 30" instead, meaning the default is the one the virtual pinball community usually uses.  A setting with no such reminder has no single default to point to.

## VPinFE

The install itself.  Each page has a page of its own here with every control on it.

| Page | What is on it |
|---|---|
| **This Device** | Its **Name**, the **Language**, **Features** and the way back into **Setup**.  [Settings-This-Device](Settings-This-Device) also covers **Logging** and **Backups** below. |
| **Network** | The addresses and ports VPinFE serves on, and which device this one reads its library from.  [Settings-Network](Settings-Network). |
| **Logging** | How much VPinFE writes down, and whether it also prints to the terminal.  The records are under [Logs](Logs).  [Settings-This-Device](Settings-This-Device). |
| **Backups** | The folder **Back Up Now** keeps its copies in, and moving the copies already taken.  [Settings-This-Device](Settings-This-Device) and [Backups](Backups). |
| **Console** | How the Console looks here.  [Settings-Console](Settings-Console). |
| **Commands** | Commands to run when VPinFE starts and when it exits.  [Settings-Commands](Settings-Commands). |
| **Tools** | The programs VPinFE runs for a job.  [Settings-Tools](Settings-Tools). |

## Hardware

| Page | What is on it |
|---|---|
| **Displays** | Which screen each part of the frontend uses, by dragging it to where it sits. |
| **Input** | What each key or button does. |
| **Output** | DOF, for solenoids, shakers and lights driven by the table. |
| **Recording** | How **Record** captures media. |

[Screens](Screens) covers **Displays** in full, [Controls](Controls) covers **Input**, and [DOF-and-Real-DMD](DOF-and-Real-DMD) covers **Output** and the Real DMD.  **Recording** holds the length, frame rate, size and format that [Filling-Media](Filling-Media) uses when it records a game.

## Library

| Page | What is on it |
|---|---|
| **Folders** | Where this device finds your games. |
| **Media** | The **Kinds** you collect and the **Online Sources** searched for them. |
| **Assets** | The kinds of supporting file you keep. |
| **Audit** | What the library is checked for. |
| **Automatic** | What VPinFE does without asking. |

All five are on [Settings-Library](Settings-Library).  **Folders** is the same list [Your-Game-Library](Your-Game-Library) walks through.

## Frontend

| Page | What is on it |
|---|---|
| **Presentation** | What the frontend shows on each screen. |
| **Behaviors** | How the frontend moves and what it opens on. |
| **Themes** | Which theme runs, and where it looks for more. |
| **Commands** | Commands to run when any table starts or exits. |
| **Browser** | The browser the frontend opens its windows in, and the flags it starts with. |

**Presentation**, **Behaviors** and **Themes** are on [Settings-Frontend](Settings-Frontend), the table commands are on [Settings-Commands](Settings-Commands), and **Browser** is [Settings-Browser](Settings-Browser).  [The-Frontend](The-Frontend) shows what each setting changes on screen, and [Themes](Themes) covers installing a theme.

## Extensions

One page for each extension.  See [Extensions](Extensions).

## Jobs people do here

To lock the Console to this device, set **HTTP Address** to 127.0.0.1 on **Network**, then restart.

To make the frontend stop asking before it quits, turn off **Confirm Before Exit** under **Frontend > Behaviors**.

To fetch media in the background, turn on **Get Media for New Games** under **Library > Automatic**.

To stop hearing about a check you do not care about, turn it off under **Library > Audit**.

## When something looks wrong

- A change has not happened.  Look for **Restart needed** or **Reopen needed** beside it.
- A setting is missing.  The feature its page belongs to is off, under **Features** on **This Device**.
- A port is refused.  Another program has it, or another VPinFE setting does.  Choose a different number.
- The frontend does not start after you changed **Browser**.  Check **Effective Options** for a flag you added or the "Unmatched quote" line, and remove it.
