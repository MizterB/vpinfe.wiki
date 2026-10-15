# Shutdown and Reboot

You want to turn the cabinet off after a night's play, restart it when something has gone odd, or just close VPinFE and get back to the desktop.  You can do it from the cabinet's own menu or from the Console on another computer, and a mobile device running the Remote can close VPinFE.

![the Console's power menu open at the foot of the rail, with Reboot and Power off in red](images/shutdown-power-menu.png)

## The short version

- At the cabinet, open **Menu**.  **Shutdown** powers the machine off and **Quit** closes VPinFE and leaves the machine on.  [The-Frontend](The-Frontend) describes the menu and [Controls](Controls) lists the keys.
- From the couch, open the Console on a computer or mobile device at the cabinet's address, then use the power icon at the foot of the rail.  It offers **Restart VPinFE**, **Quit VPinFE**, **Reboot** and **Power off**.  The Main Menu has no reboot, so this is the way to get one.
- From the Remote, the red **Quit VPinFE** button on **Control** closes VPinFE.  The Remote cannot power the machine off.  [The-Remote](The-Remote) covers it.

Close the table first if one is running.  The next section says why.

## If a table is running

**Quit VPinFE**, **Reboot** and **Power off** do not close a running table for you.  VPinFE goes down, or the machine does, and Visual Pinball is left to fend for itself.  The play may not be counted, and Visual Pinball may not get to write its state.

The way to close a table cleanly is **Close the Table** on the **Playing** row of [Devices](Devices), or **Quit Table** in the Remote.  VPinFE asks Visual Pinball to stop, gives it up to 5 seconds to save, and ends it if it is still there.  The play is counted as it would be after any normal quit of the table.

A running table also owns the cabinet's buttons.  While it is up, **Menu** and the **Quit** keys do nothing, so close the table from the Console or the Remote.

## The power icon in the Console

The icon at the foot of the rail has the tooltip "Power".  Its menu is headed by the name of this install and acts on the install that serves the Console.  Open the Console from a laptop at the cabinet's address and the icon is the cabinet's.

- **Restart VPinFE** closes and starts VPinFE again, and the Console follows it back up, even to a new port.
- **Reopen the frontend windows** closes and reopens the cabinet's screens without restarting anything else.  A headless install leaves this one out.
- **Quit VPinFE** closes VPinFE, and it has to be started again by hand.
- **Reboot** and **Power off**, under a rule and in red, act on the whole machine.  **Power off** needs switching on again by hand.

The Console asks first before all of these except reopening the windows, with a question that names the entry and the device and a **Cancel**.  If you have the page open on another computer, every other window shows a notice that the machine is going, so nobody is left clicking at a dead page.  The icon is missing if the install can do none of these.

[The-Console](The-Console) describes the rest of the rail.

## Other machines

[Devices](Devices) has a menu for every machine on the list with the same entries, and you can select several and run one entry on all of them.  Each is asked in turn, a machine that fails is named, and the rest go on.  This machine is asked last, and its own row cannot be selected into a bulk run.  [Several-Machines](Several-Machines) covers running more than one install.

## Being asked first

The Console always asks before **Restart VPinFE**, **Quit VPinFE**, **Reboot** and **Power off**.  The cabinet's own menu only asks if you tell it to.

**Ask Before Quitting or Powering Off**, under **Settings > Frontend > Behaviors**, makes the cabinet ask before **Shutdown** or **Quit** in the Main Menu, and before the **Quit** keys and the Remote's button.  It is off by default, so **Shutdown** powers the machine off at once.  If you share the cabinet with people who press things, turn it on.  When it asks, **Select** says yes and **Back** says no, on the cabinet's buttons and on the Remote.

**Hide Quit from the Main Menu**, in the same place, takes **Quit** out of the menu.  **Shutdown** stays, and the Esc, Q and controller bindings for **Quit** still work.  It keeps a visitor from closing VPinFE, not from powering the machine off.

While a media recording run is going, **Quit** asks "Stop recording?" whatever **Ask Before Quitting or Powering Off** says, because leaving would end the run.

## Switching things off with the cabinet

To turn off the room lights or another device with the cabinet, put a command in **When VPinFE Exits** under [Settings-Commands](Settings-Commands).  It runs on every quit, power off and reboot.  The machine is closing at the same time, so keep the command short.

## When it will not

- **Power off** closed VPinFE and the machine stayed on.  The system refused the request, and VPinFE does not hear the answer or show it.  On Linux the account VPinFE runs as needs permission to power off and reboot.  [For-Integrators](For-Integrators#power-and-lifecycle) has a rule to try.  Until it is sorted, power off from the system itself.
- **Reboot** works and **Power off** does not, or the other way round.  The system treats them as separate permissions.
- **Shutdown** powered off with no question.  **Ask Before Quitting or Powering Off** is off.
- The Main Menu has no **Quit**.  **Hide Quit from the Main Menu** is on, and **Shutdown** is still there.
- The Remote has no **Quit VPinFE** button.  While a table is up, **Control** shows the playing card with **Quit Table** instead, and while the frontend windows are closed it says the frontend is closed.  Close the table, or reopen the windows from [Devices](Devices), and the button is back.
- The Remote's **Quit VPinFE** seems to do nothing.  The question is on the cabinet's screen, waiting for **Select** or **Back**, which work on the Remote too.
- There is no power icon in the Console.  This install cannot do any of the entries.
- There is no **Reopen the frontend windows**.  The install is headless and has no windows.
- A game's play was not counted after a power off with a table up.  Close the table first next time.
- The Console says a machine could not do it.  The request failed, usually because the machine could not be reached, and the reason is beneath.
- You want to know who asked.  Open [Logs](Logs) and look for a line such as "Power off, asked for by frontend".  The name after "by" says what asked, such as the frontend, the API or a signal.

If VPinFE itself will not close, ending it from the system works too, and it shuts down in order.  Developers who send signals will find the details in [For-Integrators](For-Integrators#power-and-lifecycle).

## Keep the doors shut

The web server on **HTTP Port** listens on every interface by default, which is what lets the Remote and the Console on other computers reach it.  A computer that has signed in can power the machine off through it, after a second code.  A phone with the Remote code cannot, and a token can only if **Can Shut Down and Restart** is switched on for it.  [Security](Security) has the details.  On a network you do not trust, set **HTTP Address** to 127.0.0.1 and restart, and the Remote and other computers lose it too.  [Settings-Network](Settings-Network) lists both.
