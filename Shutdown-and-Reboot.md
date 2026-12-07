# Shutdown and Reboot

You want to turn the VPinFE device off after a night's play, restart it when something is behaving oddly, or just close VPinFE and return to the system.  You can do it from the frontend's own menu or from the Manager on another device, and a mobile device running the Remote can close VPinFE.

![the Manager's power menu open at the foot of the left menu, with Reboot and Power off in red](images/shutdown-power-menu.png)

## The short version

- On the VPinFE device, open **Menu**.  **Shutdown** powers the device off and **Quit** closes VPinFE and leaves the device on.  [The Frontend](The-Frontend) describes the menu and [Controls](Controls) lists the keys.
- From another room, open the Manager on another device at the VPinFE device's address, then use the power icon at the foot of the left menu.  It offers **Restart VPinFE**, **Quit VPinFE**, **Reboot** and **Power off**.  The Main Menu has no reboot, so this is the way to get one.
- From the Remote, **Quit VPinFE** in the three-dot menu closes VPinFE, and **Power off** under **The Device** turns the device off.  Both are there for a browser signed in to the Manager, not for a mobile device that joined with the Remote code.  [The Remote](The-Remote) covers it.

Close the table first if one is running.  The next section says why.

## If a table is running

**Quit VPinFE**, **Reboot** and **Power off** do not close a running table for you.  VPinFE goes down, or the device does, and Visual Pinball is left running with no one to manage it.  The play may not be counted, and Visual Pinball may not get to write its state.

The way to close a table cleanly is **Close the Table** on the **Playing** row of [Devices](Devices), or **Quit Table** in the Remote.  VPinFE asks Visual Pinball to stop, gives it up to 5 seconds to save, and ends it if it is still there.  The play is counted as it would be after any normal quit of the table.

A running table also owns the VPinFE device's buttons.  While it is up, **Menu** and the **Quit** keys do nothing, so close the table from the Manager or the Remote.

## The power icon in the Manager

The icon at the foot of the left menu has the tooltip "Power".  Its menu is headed by the name of this install and acts on the install that serves the Manager.  Open the Manager from another device at the VPinFE device's address and the icon is the VPinFE device's.

- **Restart VPinFE** closes and starts VPinFE again, and the Manager follows it back up, even to a new port.
- **Restart the Frontend** closes and opens the frontend's screens again without restarting anything else.  **Open the Frontend** and **Close the Frontend** do either half of it, and whichever does not apply is left out, so a headless install shows **Open the Frontend** until you open the windows.
- **Quit VPinFE** closes VPinFE, and it has to be started again manually.
- **Reboot** and **Power off**, under a rule and in red, act on the whole device.  **Power off** needs switching on again manually.

Closing the frontend from its own screen, with **Quit** in the Main Menu or the **Quit** keys, does what **When the Frontend Quits** says under **Settings > Frontend > Behaviors**.  It is **Quit VPinFE** by default, and with **Keep VPinFE Running** only the screens close and the Manager stays up.

The Manager asks first before all of these except restarting the Frontend, with a question that names the entry and the device and a **Cancel**.  If you have the page open on another device, every other window shows a notice that the device is going, so nobody is left clicking at a dead page.  The icon is missing if the install can do none of these.

[The Manager](The-Manager) describes the rest of the left menu.

## Other devices

[Devices](Devices) has a menu for every device on the list with the same entries, and you can select several and run one entry on all of them.  Each is asked in turn, a device that fails is named, and the rest go on.  This device is asked last, and its own row cannot be selected into a bulk run.  [Several Devices](Several-Devices) covers running more than one install.

## Being asked first

The Manager always asks before **Restart VPinFE**, **Quit VPinFE**, **Reboot** and **Power off**.  The frontend's own menu only asks if you tell it to.

**Ask Before Quitting or Powering Off**, under **Settings > Frontend > Behaviors**, makes the frontend ask before **Shutdown** or **Quit** in the Main Menu, and before the **Quit** keys and the Remote's button.  It is off by default, so **Shutdown** powers the device off at once.  If other people can press its buttons, turn it on.  When it asks, **Select** says yes and **Back** says no, on the VPinFE device's buttons and on the Remote.

**Hide Quit from the Main Menu**, in the same place, takes **Quit** out of the menu.  **Shutdown** stays, and the Esc, Q and controller bindings for **Quit** still work.  It keeps a visitor from closing VPinFE, not from powering the device off.

While a media recording run is going, **Quit** asks "Stop recording?" whatever **Ask Before Quitting or Powering Off** says, because leaving would end the run.

## Switching things off with VPinFE

To turn off the room lights or another device along with VPinFE, put a command in **When VPinFE Exits** under [Commands](Settings-Commands).  It runs on every quit, power off and reboot.  The device is closing at the same time, so keep the command short.

## When it will not

- **Power off** closed VPinFE and the device stayed on.  The system refused the request, and VPinFE does not hear the answer or show it.  On Linux the account VPinFE runs as needs permission to power off and reboot.  [For Integrators](For-Integrators#power-and-lifecycle) has a rule to try.  Until it is sorted, power off from the system itself.
- **Reboot** works and **Power off** does not, or the other way round.  The system treats them as separate permissions.
- **Shutdown** powered off with no question.  **Ask Before Quitting or Powering Off** is off.
- The Main Menu has no **Quit**.  **Hide Quit from the Main Menu** is on, and **Shutdown** is still there.
- The Remote's three-dot menu has no **Quit VPinFE**.  A mobile device that joined with the Remote code can only close the table, with **Quit Table** on **Now**.  Open the Remote from a browser signed in to the Manager and the entry is there.
- The Remote's **Quit VPinFE** seems to do nothing.  The question is on the VPinFE device's screen, waiting for **Select** or **Back**, which work on the Remote too.
- There is no power icon in the Manager.  This install cannot do any of the entries.
- There is no **Restart the Frontend** until the windows are open.  The install is headless and starts with no windows, and **Open the Frontend** opens them.
- A game's play was not counted after a power off with a table up.  Close the table first next time.
- The Manager says a device could not do it.  The request failed, usually because the device could not be reached, and the reason is beneath.
- You want to know who asked.  Open [Logs](Logs) and look for a line such as "Power off, asked for by frontend".  The name after "by" says what asked, such as the frontend, the API or a signal.

If VPinFE itself will not close, ending it from the system works too, and it shuts down in order.  Developers who send signals will find the details in [For Integrators](For-Integrators#power-and-lifecycle).

## Keep the doors shut

The web server on **Port** listens on every interface by default, which is what lets the Remote and the Manager on other devices reach it.  A device that has signed in can power the VPinFE device off through it, after a Confirm.  A phone with the Remote code cannot, and a token can only if **Can Shut Down and Restart** is switched on for it.  [Confirming a Change](Confirming-a-Change) explains the Confirm, and [Security](Security) has the rest.

On a network you do not trust, set **Reachable From** to This Device Only and restart, and the Remote and other devices lose it too.  [Network](Settings-Network) lists both.
