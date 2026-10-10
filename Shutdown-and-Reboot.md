# Shutdown and Reboot

VPinFE can close itself, restart itself, or ask the operating system to power the machine off or reboot it.  This page says where each of those is, what it asks the system to do on Linux, macOS and Windows, what it does to a table that is running, and when it asks you first.

You come here to power off or restart the cabinet from the frontend, or from the Console on another computer when the cabinet is across the room.  [The-Frontend](The-Frontend) shows the menu this starts from, and [Controls](Controls) shows the keys that open it.

<!-- SCREENSHOT shutdown-power-menu.png | the Console's power menu open at the foot of the rail, with Reboot and Power off in red -->

## What can be asked for

VPinFE has eight things it can be asked to do, and the API lists all of them.  The names are the ones the Console and the API show.  No single surface offers every one, so the last column says where each is found.

| Entry | What it does | Where it is offered |
|---|---|---|
| **Close the table that is running** | "Ends the game being played there. VPinFE keeps running." | The **Playing** row on [Devices](Devices) as **Close the Table**, **Quit Table** in the Remote, the API |
| **Close the frontend windows** | "Closes the frontend windows. VPinFE keeps running." | The API only |
| **Open the frontend windows** | "Opens the frontend windows" | The API only |
| **Reopen the frontend windows** | "Closes and reopens the frontend windows. VPinFE keeps running." | The Console's power menu, the menu on Devices, the API |
| **Restart VPinFE** | "Restarts VPinFE on that device. Anything running there stops until it is back." | The Console's power menu, the menu on Devices, the API |
| **Quit VPinFE** | "Quits VPinFE on that device. It has to be started again there." | **Quit** in the Main Menu, the keys and controller button bound to the **Quit** action, the Remote, the Console's power menu, the menu on Devices, the API |
| **Reboot** | "Reboots the whole device. Everything on it stops until it is back." | The Console's power menu, the menu on Devices, the API |
| **Power off** | "Powers the whole device off. It has to be switched on again by hand." | **Shutdown** in the Main Menu, the Console's power menu, the menu on Devices, the API |

Of these, **Restart VPinFE**, **Quit VPinFE**, **Reboot** and **Power off** are the four that end or restart VPinFE or the machine, and they are the ones that can ask first.  Whether one does depends on where the request comes from, and [Being asked first](#being-asked-first) sets it out.  The three that only touch the windows or the table never ask.

A machine started with `--headless` has no frontend windows, so the three window entries are not offered there.  The rest are.  See [Command-Line-Options](Command-Line-Options).

## Where the entries are

### On the cabinet, in the Main Menu

[The-Frontend](The-Frontend) describes the Main Menu, which is opened with **Menu** (M on a keyboard, Start on a controller).  It has two entries for this:

- **Shutdown** powers off the machine.  It asks for **Power off**, the same entry the Console shows, so the question reads "Power off?".
- **Quit** closes VPinFE and leaves the machine on.  The question reads "Quit VPinFE?".

The Main Menu has no reboot.  A reboot is asked for from the Console, the Devices page or the API, described below.

**Hide Quit from the Main Menu**, under **Settings > Frontend > Behaviors**, removes **Quit** from the menu.  It is off by default.  It removes only that entry.  **Shutdown** has no setting to hide it, and the **Quit** action still works from its own bindings.  [Controls](Controls) lists them: Esc held for 1.5 seconds, Q pressed once, and the East button on a controller held for 1.5 seconds.  The hold on Esc and on the controller button is there so that a stray press of Esc only goes **Back**.

While a media recording run is going on that device, the **Quit** action asks "Stop recording?" in place of quitting, whatever **Confirm Before Exit** says.  Leaving would end the run with it, so answering yes ends the run and leaves VPinFE open.  That check belongs to the **Quit** action, so it covers Esc held, Q, the controller's East button held and the Remote's **Quit VPinFE** button.  **Quit** in the Main Menu does not make it, and quits.

A table that is running owns the buttons.  The frontend stops listening for the length of a launch, so neither of these entries can be reached from the cabinet's buttons until the table has closed.  The Console and the API can still reach them.

### In the Console, the power icon

At the foot of the rail, the power icon has the tooltip "Power".  Its menu is headed by the name of this install and offers what this install can do, from a list of five.  A computer with the frontend running offers, in this order:

- **Restart VPinFE**, **Reopen the frontend windows** and **Quit VPinFE**.
- **Reboot** and **Power off**, under a rule and in red.

An install with no frontend windows leaves out **Reopen the frontend windows**.  The icon is not drawn at all when the install can do none of them.  The menu never has the window entries that open or close the windows, or the entry that closes a table.  Those are on the Playing row of [Devices](Devices) and in the API.

The menu always acts on the install that serves the Console.  Open the Console from a laptop at the cabinet's address and the power icon is the cabinet's.  [The-Console](The-Console) describes the rest of the rail.

**Restart VPinFE** goes through the line that waits for settings, so the Console follows it back up, even to a new port.  Once a setting is waiting for a restart, the menu leads with how much is waiting.

### In the Console, on the Devices page

The menu for any machine on the list has the same five entries as the power icon, whichever of them that machine says it can do, and **Forget** for a machine other than this one.  A selection of several machines runs one entry on all of them.  Each machine is asked in turn, and one that fails is named and the rest go on.  This machine is asked last, and its own row cannot be ticked into a selection, so a bulk run leaves it out.  Its row still has a menu of its own when you right-click it.  [Devices](Devices) covers the page, and [Several-Machines](Several-Machines) covers running more than one install.

The **Playing** row of a machine that is playing has **Close the Table**, which is **Close the table that is running** for that machine.

### In the Remote

[The-Remote](The-Remote) has no reboot and no power off.  On **Control**, the red **Quit VPinFE** button sits apart at the foot and presses the **Quit** action on the frontend, exactly as the key does.  It is answered by the frontend, so with **Confirm Before Exit** on, the question appears on the cabinet's screen and **Select** and **Back** on the Remote answer it.

The button is not drawn in every state.  While a table is up, **Control** shows the playing card in its place, with **Quit Table** and the note "The wheel is not listening while a table is up", because the frontend is not listening then.  While the frontend windows are closed, **Control** reads "The frontend is closed" and has no buttons.  If the Main Menu or another overlay is open, the press closes that overlay first and a second press quits.

**Quit Table** on **Now** is **Close the table that is running**.

### Over the API

`GET /api/v1/actions` lists what this install can be asked to do, and `POST /api/v1/actions` does one.  The body names the pair and may give a reason, which goes into the log:

```
{"scope": "system", "action": "stop", "reason": "end of the night"}
```

The scopes are `table`, `frontend`, `vpinfe` and `system`, and the actions are `start`, `stop` and `restart`.  Powering off is `system` with `stop`, and rebooting is `system` with `restart`.  Only the pairs this install performs are listed, so a headless install lists no window action.

Listing needs the `system:read` scope and doing needs `system:admin`, which is its own scope because it is the one that can end someone's game.  The API has no accounts and no tokens, so whoever can reach the port holds both.  See [For-Integrators](For-Integrators).

The answer says `performed` is true when the work has been handed over.  A request that takes VPinFE or the machine down answers first and acts afterward, since a process that is stopping cannot report that it stopped.  For the `table` scope `performed` is false when no table is running, because there was nothing to close.  A pair that does not exist is refused with a 400 and "Not something VPinFE does: {action} the {scope}. GET /actions lists them."  A pair this install does not perform is refused with a 501 and "This device cannot do that".

A caller is never asked to confirm.  The request is over before anything could ask, so whoever sends it puts the question to their own user first.

## Being asked first

**Confirm Before Exit**, under **Settings > Frontend > Behaviors**, in the **Exit** group, reads "Ask before quitting VPinFE or powering off this device. Closing the frontend never asks."  It is off by default.  With it off, **Shutdown** in the Main Menu powers the machine off at once.

| Asked from | Asks first | Who answers |
|---|---|---|
| **Shutdown** or **Quit** in the Main Menu | When **Confirm Before Exit** is on | The cabinet: **Select** says yes, **Back** says no |
| The **Quit** action, from a key, a controller or the Remote | When **Confirm Before Exit** is on, and always "Stop recording?" while a run is being recorded | The same |
| The Console's power icon and the Devices page | Always, for **Restart VPinFE**, **Quit VPinFE**, **Reboot** and **Power off**, and never for **Reopen the frontend windows** | The Console, with a question and a button named for the entry |
| The API | Never | The caller |
| A signal | Never | Nobody |

On the cabinet the question is a card reading "{what}?" with "Select to confirm, Back to cancel", and it takes every button until it is answered.  An unmapped press cannot dismiss it.  A theme that draws its own question can report that it has already asked, and the setting then does not ask a second time.  [For-Theme-Authors](For-Theme-Authors) has the calls.

The Console asks whether **Confirm Before Exit** is on or off.  Its question names the entry, such as "Power off?", with the line "This happens on {device}, now.", a **Cancel** and a button named for the entry.  That is the question for **Restart VPinFE**, **Reboot** and **Power off** on the Devices page, and for **Reboot** and **Power off** from the power icon.  For several machines it asks once, as "“Power off” on 3 devices?" with "This happens on 3 devices, now."

Two entries word the line differently.  **Quit VPinFE**, from the power icon or from Devices, says "VPinFE quits on {device}. It has to be started again on that device."  **Restart VPinFE** from the power icon asks "Restart VPinFE?" and says "VPinFE stops and starts again, and this page follows when it is up."  **Reopen the frontend windows** from the power icon does not ask.

When a request goes ahead, every window that did not ask shows a notice with the name of the entry, such as "Power off".  It cannot be dismissed and takes no input, because the machine is about to go.  The window that asked already has its own answer on screen.

## What it asks the system to do

VPinFE starts one command and does not wait for it.

| System | Power off | Reboot |
|---|---|---|
| Linux | `systemctl poweroff -i` | `systemctl reboot` |
| macOS | `osascript`, telling System Events to shut down | `osascript`, telling System Events to restart |
| Windows | `shutdown /s /t 1` | `shutdown /r /t 1` |

The `-i` on Linux ignores inhibitors, so a program that has asked to delay shutdown does not hold the cabinet on.  The reboot command does not carry it.  Windows starts the shutdown one second out.

### Permissions

Whether the system accepts the command depends on the account VPinFE runs as, and VPinFE changes nothing to make it so.  It neither ships nor checks a permission rule.  On Linux, if the system refuses and the account is not allowed to power off or reboot, a polkit rule is one thing to try.  This is a sketch of one for the standard systemd actions, not something VPinFE needs or reads.  Save it as a file in `/etc/polkit-1/rules.d/`, putting the account's name where `<user>` is:

```
polkit.addRule(function(action, subject) {
    if (
        (
            action.id == "org.freedesktop.login1.power-off" ||
            action.id == "org.freedesktop.login1.power-off-multiple-sessions" ||
            action.id == "org.freedesktop.login1.power-off-ignore-inhibit" ||
            action.id == "org.freedesktop.login1.reboot" ||
            action.id == "org.freedesktop.login1.reboot-multiple-sessions" ||
            action.id == "org.freedesktop.login1.reboot-ignore-inhibit"
        ) &&
        subject.user == "<user>"
    ) {
        return polkit.Result.YES;
    }
});
```

Then run `sudo systemctl restart polkit`.  Which rule your desktop and distribution want varies, so check what the system reports if the command is still refused.

On Linux the command is run with the library and Python search paths that a packaged VPinFE sets for itself removed, so the system's own programs find their own libraries.  macOS and Windows start theirs with VPinFE's environment as it is.

### The order of events

A request for **Power off** or **Reboot** does two things, in this order.

1. The command above is started.
2. VPinFE quits the way **Quit VPinFE** does, in this order:
    1. The frontend loop ends and the windows close.
    2. The services stop: the channel the windows use, the DOF and DMD services, the announcement on the network, and the web servers, including the Console.
    3. Restores from [Backups](Backups) that were waiting for VPinFE to close are carried out.
    4. A request to go back to the earlier version, made from [Backups](Backups), is carried out.
    5. The exit commands under [Settings-Commands](Settings-Commands) run.
    6. A request to restart VPinFE is carried out if one was made.  Only **Restart VPinFE** makes one, so there is none for **Power off** or **Reboot**.

The machine and VPinFE are closing side by side.  Nothing in VPinFE holds the machine back for the exit commands, so keep them short.  They run on the way down, as they do for any quit.

### If the system refuses

VPinFE never reads the command's answer.  If the system says no, such as a missing permission on Linux, VPinFE has already started quitting.  The windows close, VPinFE exits, and the machine stays on.  Nothing on screen reports the refusal.

The one case VPinFE does notice is a command that cannot be started at all, such as a Linux system with no `systemctl`.  The request then fails and VPinFE keeps running.

So the first time on a new machine, try **Reboot** or **Power off** from the Console when nothing needs saving, and start VPinFE again if it was refused.

## A running table, and what is open

**Quit VPinFE**, **Reboot** and **Power off** do not close a running table first.  The one entry that does is **Close the table that is running**.  It ends the table's process gently, waits up to 5 seconds for Visual Pinball to write its NVRAM, and ends it by force if it is still there.  The play is recorded by the same path as an ordinary quit of the table, so its count, last-played date and time played are kept.

Before powering off or rebooting with a table up, close the table first.  From the Remote that is **Quit Table**, and from the Console it is **Close the Table** on the **Playing** row of **Devices**.

A quit also stops the services in order and then runs the exit commands, as described under the order of events above.  Whether Visual Pinball is left to write its state when VPinFE or the machine goes down under a running table is not something VPinFE arranges, which is the reason to close the table first.

## Quitting without a menu

The same exit runs for each of these, and none asks first:

- A `SIGTERM`, a `SIGINT` (Ctrl+C), or a `SIGBREAK` on Windows, sent to VPinFE.  With the frontend up it takes the route a quit takes, so the services stop and the exit commands run.  A second signal of the same kind is left to the system and ends VPinFE outright, because stopping waits on services and one of them can hang.
- A `--headless` run, which says "Press Ctrl+C to stop..." in its terminal and waits for the same event.
- Closing one of the frontend's windows by hand with the operating system's own controls.  One closed window ends the run, and the others go with it.
- A signal that arrives while VPinFE is starting.  It stops at the next step and does not open the frontend.

Those are the only signals VPinFE handles.  A hangup (`SIGHUP`) is not one of them, and the system's default for it applies.

## The bridge

The channel the frontend's windows use to talk to VPinFE can start a game and power the machine off.  That is why **WebSocket Bridge Port** has no address setting and answers on this device only.  [Settings-Network](Settings-Network) lists it.

The web server on **HTTP Port** reaches the same entries through `POST /api/v1/actions`, has no sign-in, and listens on every interface by default.  On a network you do not trust, set **HTTP Address** to 127.0.0.1 and restart.  The Remote and the Console on other computers then cannot reach it either.

## Jobs people do here

To power the cabinet off after a night's play, close the table, open **Menu**, choose **Shutdown**, and press **Select** on the question if **Confirm Before Exit** is on.

To power it off from the sofa, open the Console on a computer or mobile device at the cabinet's address, close any table from the **Playing** row of **Devices** or with **Quit Table** in the Remote, open the power icon and choose **Power off**.  Press the button that confirms.

To reboot the cabinet, use the Console's power icon and choose **Reboot**.  The Main Menu has no entry for it.

To restart VPinFE and leave the machine on, choose **Restart VPinFE** from the power icon.  The Console follows it back.

To be asked before the cabinet's own menu quits or powers off, turn on **Confirm Before Exit**.

To take **Quit** out of reach of a visitor, turn on **Hide Quit from the Main Menu**.  **Shutdown** stays, so this is only about a quit, not about the power.

To switch things off with the cabinet, such as the room lights, put a command in **When VPinFE Exits** under [Settings-Commands](Settings-Commands).  It runs on every quit and power off.

To shut down another machine on the network, select it on [Devices](Devices) and use its menu.

## When something looks wrong

- **Shutdown** powered the cabinet off with no question.  **Confirm Before Exit** is off by default.
- **Power off** closed VPinFE and the machine stayed on.  The system refused the command and VPinFE does not read the answer.  On Linux, check what the system reports about the permission for the account VPinFE runs as.  The polkit rule above is one thing to try.
- **Reboot** worked and **Power off** did not, or the other way round.  The system treats them as separate permissions, and on Linux only power off ignores inhibitors.
- The Main Menu has no **Quit**.  **Hide Quit from the Main Menu** is on.  **Shutdown** is still there.
- There is no **Quit VPinFE** button in the Remote.  While a table is up, **Control** shows the playing card with **Quit Table** instead, and while the frontend's windows are closed it says "The frontend is closed" with no buttons.  Close the table, or reopen the windows from [Devices](Devices), and the button is back.
- The Remote's **Quit VPinFE** asks on the cabinet's screen and nothing seems to happen.  The question is waiting for **Select** or **Back**, and they work on the Remote too.
- No power icon in the Console.  The install offers none of the entries.
- No **Reopen the frontend windows** in the menu.  The install is headless and owns no windows.
- "This device cannot do that" from the API.  This install does not perform that pair.
- The Console says "{label} did not happen" for a machine.  The machine answered that it did not do it.
- The Console says "Could not do that", with the device's name and a reason beneath.  The request itself failed, such as when the machine could not be reached.
- A game's play was not counted after a power off with a table up.  Only **Close the table that is running** goes through the path that records the play.  Close the table first.
- The log needs to say who asked.  Open [Logs](Logs) and look for a line such as "Power off, asked for by frontend" or "Quit VPinFE, asked for by api", and for "was declined at" when someone said no.  The name after "by" is `frontend`, `manager_ui`, `signal`, `extension` or `api`, and the Console's own requests read as `api`.
