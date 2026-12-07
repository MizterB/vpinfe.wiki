# Playing on a Mobile Device

VPX Mobile is a separate app that plays Visual Pinball tables on a phone or tablet.  Pair it with VPinFE and your library comes with you: you pick a table in VPinFE and it arrives on the mobile device, ready to play.  VPinFE does not run the game there.  It keeps your library and sends the tables you choose across your network, from **Devices** and **Games** in the [Manager](The-Manager), VPinFE's library and settings pages.

![the Add VPX Mobile dialog with a name, an address and the port 2112](images/mobile-add-device.png)

## Turn on VPX Mobile's web server

VPinFE reaches the device through a web server that VPX Mobile runs.  Open VPX on the device, turn on the web server in its settings, and read off the address and port it shows.  The device has to be awake with VPX open and on the same network as the VPinFE device.

## Add the device

On [Devices](Devices), choose **Add VPX Mobile**.  While the list holds only this device the button carries those words, and afterward it is the plus button.  The dialog asks for:

- **Name**, which is optional.  Left empty, it reads "VPX Mobile".
- **Address**, which is required.
- **Port**, filled with 2112, VPX Mobile's usual port.

VPinFE asks the device before it adds it.  If it answers, the device is added and its panel opens.  If it does not, the dialog says why under **Address** and the button reads **Add anyway**, because a device that is asleep now can still be the right address.  The line says what to check: that the device is awake, VPX is open and its web server is on.

A router can hand a device a new address.  Its panel lets you edit **Address** and **Port** later.  **Forget** takes the device out of the list and changes nothing on it, and adding it again restores it.

## Send tables to it

Send from Games, or from the device's own panel.

**From the library**, select games on [Games](Games) and choose **Send to Device…** from the menu.  It is also on one game's own row menu and panel menu.  If no mobile device is added yet, the dialog says "No mobile devices yet" and offers **Add VPX Mobile** in place.

**From the device**, open it on [Devices](Devices), find **Carrying**, and use **Send a game**.  Type to find a game, pick it, and it goes at once.  Games already on the device are marked and cannot be picked again.

Either way VPinFE first asks each mobile device whether it is listening.  One that does not answer stays in the "Send to which device?" list, in gray, with its reason and **Try Again**.  With one device and it answering, the question is skipped.

Then it confirms with a line like "Send 3 games to “VPX Mobile”?" and says what goes across: "The table, its backglass and ROM go across. Settings and media stay here."

![the confirm dialog for sending three games to a mobile device, with Send and Send with Settings](images/mobile-send-confirm.png)

### What goes across

A send is a job, so [Jobs](Jobs) shows its progress.  The table, its backglass and its ROM go, which is enough to play.  Pictures, videos and the game's settings do not, so the device's list may show a name without its wheel.

A table's settings file mixes two kinds of thing, and Visual Pinball does not mark which is which:

| Kind | For example |
|---|---|
| What should travel | Script options and difficulty |
| What belongs to the device that saved it | The point of view, screen outputs, sound devices and plugins |

So a plain **Send** leaves the device's settings alone.  A view you tuned on the device survives a resend, so try a plain **Send** first.

Choose **Send with Settings** to send the settings file Visual Pinball would read at home.  It replaces the device's copy.

A game can carry a settings file made for mobile devices.  Copy its settings file in the game's folder and put the **Mobile INI Word** before `.ini`, such as `Attack from Mars.mobile.ini`.  Where that file exists and **Send Mobile Settings** is on, it goes to the device whichever button you chose, and the confirm tells you how many of the games do this.

On Visual Pinball X 10.9 a device reads a profile, which is a settings file named for the table and a dot and the profile's name, such as `Attack from Mars.mobile.ini`, read ahead of the table's own settings.  When the device's **Profile Name** is a dot and the **Mobile INI Word**, the file goes across as that profile and the device's own settings stay as they are, and the confirm says "This game's mobile settings file goes across as the profile the device reads".  On a device that reads another profile, or none, the file replaces the device's settings, as it always did, and the confirm says "This device reads {device}, not {word}, so mobile files replace its settings".  A device's panel on [Devices](Devices) shows which profile it reads.

## What it holds

A device's panel on [Devices](Devices) has **Carrying**, the games on the device.  Each is matched to your library by folder.  A folder that matches nothing keeps its folder name and shows **Missing**, meaning it is not in this library.  **Remove** takes a game off the device after asking, and your own copy stays.  An empty device has **Send a game** above it.

If the device is not answering, the list says "Not listed until it answers".

## Sending settings

Under **Carrying**, the device's panel has **Sending**, with the note "Shared by every mobile device".  What you set applies to all of them.

- **Send Mobile Settings** is the switch above.  It is off at first.
- **Mobile INI Word** is the word that marks a copy made for mobile devices, "mobile" at first.  The field shows the file it picks, such as "Example: Attack from Mars.mobile.ini".  On Visual Pinball X 10.9 a dot and this word is the **Profile Name** the device reads.  Without a word, no mobile settings file is sent.
- **Chunk Size** is the size, in bytes, of the pieces a file travels in, 1,048,576 at first.  Lower it if sends fail partway on a weak connection.

## When a send fails

- "Could not send to" a device, with a reason.  The device slept or left the network.  Wake it and send again.
- Sends fail partway on weak wifi.  Lower **Chunk Size**.
- A table looks wrong on the device.  The view belongs to the device, so set it on the device, or send a copy of the settings made for mobile devices.

[Backing Up and Moving](Backing-Up-and-Moving) covers carrying a whole setup to another device, which is a different job.
