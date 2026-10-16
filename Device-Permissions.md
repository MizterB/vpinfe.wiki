# Device Permissions

DOF, the lights and shakers that react to a game, and some extensions talk to hardware plugged into the VPinFE device, such as a USB board or a serial adapter, and the system has to let VPinFE use it.  If one of them says it cannot open the board, or its author gave you a line to add, this is where it goes.  On Windows and macOS you usually do nothing.  On Linux and VPinOS it is a one-time step.

## Linux and VPinOS

The steps are the same on both, and they apply to the account VPinFE runs as.

A board VPinFE drives directly over USB needs a udev rule, a line that tells Linux who may open it, because the device is a file that only root may open.  The extension's author gives you the line.  For DOF boards, `lsusb` prints one line per device that ends in the board's two ids, vendor then product, such as `1209:eaea`.  Put the line in `/etc/udev/rules.d/60-vpinfe-board.rules`, with your ids:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="1209", ATTR{idProduct}=="eaea", MODE="0660", TAG+="uaccess"
```

Then run these two commands, and unplug the board and plug it back in:

```
sudo udevadm control --reload-rules
sudo udevadm trigger
```

DOF drives Ultimarc PacDrive and PacLed boards (vendor id `d209`) this way, so they need this rule.

A board that shows up as a serial port (`/dev/ttyACM0` or `/dev/ttyUSB0`) belongs to a group.  `ls -l /dev/ttyACM0` shows which.  It is `dialout` on Debian, Ubuntu and Fedora and `uucp` on Arch.  Add the account to it, then sign out and back in:

```
sudo usermod -aG dialout $USER
```

On a desktop, ModemManager sometimes holds a new serial board for a few seconds after you plug it in.  If the first try fails, wait and try again.

## Windows

A keyboard-style or game-controller board needs nothing.  A board that appears as a COM port needs a driver, which Windows 10 and 11 include for most and which the maker supplies for FTDI, Silicon Labs and WCH adapters.  Only one program can hold a COM port at a time, so close any other that has it open.  A board driven directly over USB needs the WinUSB driver, which Zadig installs for one device at a time.

## macOS

Serial ports and most USB boards need nothing.  A keyboard-style board may need VPinFE switched on under System Settings, then Privacy & Security, then Input Monitoring, and then a restart of VPinFE.

## When it still fails

Plug the board in again after any change, and check that no other program has it open.  The extension's page under [Extensions](Extensions) shows what it asked for, and [Logs](Logs) has the reason it gave.  For a DOF board, [DOF and Real DMD](DOF-and-Real-DMD) has the first-run checks.
