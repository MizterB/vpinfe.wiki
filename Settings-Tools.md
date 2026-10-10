# Tools

A _tool_ is a program VPinFE runs to do a job it cannot do itself: unpack a RAR archive, record the screen, read a graphics card.  **Tools** lists the ones this device could use, says whether each was found, and lets you point at a different copy.  Most people never type anything here, because VPinFE looks on its own.  Back to [Settings](Settings).

You come here for one of three reasons: something told you a tool is missing, a tool was found but the wrong copy is in use, or you want to know what a feature needs before you rely on it.

<!-- SCREENSHOT settings-tools.png | Settings > VPinFE > Tools with a found program and the Get FFmpeg block -->

## How a tool is found

VPinFE finds every tool on its own first.  It looks in the places programs normally live on your system, and on macOS and Windows for FFmpeg also in its own folder.  Each field on this page is an _override_: leave it blank and VPinFE uses what it found, type a path and VPinFE uses that instead.

A program is only counted as found if it starts and answers.  VPinFE runs it once to find out, and gives it ten seconds.  A path you typed that exists but does not run is passed over for one that does, and the page says so.

The note at the top of the page reads "Programs VPinFE runs to do a job. Each is found on this device automatically; name one here only when that finds nothing or picks the wrong one."

## What is listed

The page shows only the tools that make sense on this device.  A tool for another system has no row, and a row for a graphics card tool appears only when it can matter.  The wtype and ydotool rows appear on every Linux device.

| Tool | What needs it | macOS | Windows | Linux |
|---|---|---|---|---|
| **RAR Tool Path** | "Needed to import RAR archives: unar, unrar, 7-Zip or bsdtar".  Any one of them will do. | yes | yes | yes |
| **FFmpeg Path** | "Needed to record media".  Also needed to turn a video and to show videos on a DMD. | yes | yes | yes |
| **grim Path** | "Needed to record pictures of the screens" | no | no | yes |
| **wf-recorder Path** | "Needed to record video of the screens" | no | no | yes |
| **GStreamer Path** | "Needed to record on KDE Plasma and GNOME" | no | no | yes |
| **wtype Path** | "Needed on Wayland to press a table's keys" | no | no | yes |
| **ydotool Path** | "Needed on Wayland to press a table's keys" | no | no | yes |
| **nvidia-smi Path** | "Needed to read NVIDIA graphics cards" | no | when an NVIDIA card is listed | when an NVIDIA card is listed |
| **nvtop Path** | "Needed to read graphics cards VPinFE cannot read itself" | no | no | when a card VPinFE cannot read itself is listed |

The graphics card tools feed the graphics figures on [Metrics](Metrics) and the cards listed on [About](About).

### Where VPinFE looks

- **macOS**: the system search path, `/opt/homebrew/bin` and `/usr/local/bin`.  For RAR the names tried are unrar, unar, 7z, 7zz and bsdtar.  bsdtar is the last name tried, and macOS ships one.
- **Windows**: the system search path, and for RAR the WinRAR and 7-Zip folders under Program Files.  For FFmpeg, VPinFE's own folder as well.  For nvidia-smi, the NVIDIA folder under Program Files.
- **Linux**: the system search path and `/usr/local/bin`.  GStreamer is found by its `gst-launch-1.0`, with `gst-inspect-1.0` beside it.

On macOS and Windows FFmpeg is also looked for in VPinFE's own folder, where **Get FFmpeg** puts it.

### Which feature needs FFmpeg

- Recording, which is the **Recording** page in Settings.
- Showing videos on a DMD.  Without FFmpeg the DMD panel says "Videos need FFmpeg, which was not found".
- Turning a video.  Without FFmpeg the refusal reads "FFmpeg is not available, so videos cannot be turned".

## Reading a row

Each row has the setting's name, a short description of what needs it, and a field.  The field says one of the following.

### Found

The field is empty, and in the place of your text it shows the path of the program VPinFE found, in a quiet gray.  There is no tick and no badge.  Hover over it for what it is: "Found on this device", with ", version" and the number after it when the program reports a version, as "Found on this device, version" followed by the version.  Two small buttons sit at the end of the field.

- **Copy Path** puts the path on the clipboard.
- The folder button opens a picker titled "Choose a program" so you can browse to a different copy instead of typing it.  See below.

### Not found

When nothing was found and the field is blank, it reads "Not found" in the same quiet gray.  Hover over it for what to do, which depends on the system.

| System | The hint |
|---|---|
| Linux | "Install grim from your package manager, or set grim Path in Settings", with the tool's own name in place of grim |
| Linux, RAR | "Install unar or unrar from your package manager, or set RAR Tool Path in Settings" |
| VPinOS | "VPinOS doesn't include grim yet. Set grim Path in Settings to use your own.", with the tool's own name in place of grim |
| macOS, RAR | "Install unar (brew install unar), or set RAR Tool Path in Settings" |
| Windows, RAR | "Install WinRAR or 7-Zip, or set RAR Tool Path in Settings" |
| macOS, Windows, FFmpeg | "Get FFmpeg under Tools in Settings, or set FFmpeg Path there" |
| nvidia-smi | "Install the NVIDIA driver, which includes nvidia-smi, or set nvidia-smi Path in Settings" |

FFmpeg on Linux uses the Linux row above.

### Found but unusable

A program can be there and still not work.  The row marks it and says why on hover.

| What the hover says | What happened |
|---|---|
| "Couldn't be started" | The file is there and the system refused to run it |
| "Ran but failed" | It started and ended with an error when VPinFE ran it to check it |
| "Didn't answer in time" | It was still running ten seconds later |
| "Too old to take a reading" | An nvtop that is too old to give a one-off reading |

### Doesn't work - using a different one

If you typed a path and that program does not work, but VPinFE found another that does, the field shows a warning mark.  The hover reads "Doesn't work - using {path} instead", with the program VPinFE has fallen back to.  The typed path is kept, so a fixed or reinstalled program takes over again without you typing it a second time.

### Marks beside a typed path

A path you have typed is checked, and the field says what it finds.

- "Nothing is at that path"
- "That is a folder, and this wants a program"
- "That file is not executable"
- "Its share is not mounted on this device" - the path is on a network drive that is not connected
- "No answer in time. Check that the server or drive holding it is on." - the drive is mounted and not responding

A path that exists and runs raises nothing.

## Choosing a path

Type a full path, paste one, or press the folder button.  The picker titled "Choose a program" browses this device's disk, because that is where the program has to be.

Leave the field blank to go back to the program VPinFE finds.  Clearing the field is how you undo an override.

## Get FFmpeg

On macOS and Windows, when FFmpeg is not found, a block at the top of the page says "FFmpeg isn't on this device" and offers **Get FFmpeg**.  Hover over the button to read "Downloads FFmpeg and keeps it in VPinFE's own folder, after asking".  On Linux the block does not appear; the "Not found" hint tells you to install it with your package manager.

Pressing **Get FFmpeg** does not start a download.  It asks first, with a dialog titled "Get FFmpeg?" and a line saying exactly what it will fetch: "FFmpeg {version} from {source}, about {size}, kept in VPinFE's own folder".  The build is fixed for each system, so you see the same figures every time.

| System | Version | From | Size |
|---|---|---|---|
| Windows | 9.0.2 | gyan.dev | about 33.8 MB |
| macOS, Apple silicon | 9.0.2 | martin-riedl.de | about 27.1 MB |
| macOS, Intel | 9.0.2 | martin-riedl.de | about 32.2 MB |

Pressing **Get FFmpeg** in the dialog is the permission.  Pressing anything else leaves nothing downloaded.

What happens then:

1. The download runs as a job, kind "Tool download", on the [Jobs](Jobs) page, with progress "Getting FFmpeg - {done} of {total}".  Running it twice at once is refused with "FFmpeg is being downloaded already".
2. VPinFE checks the download against the size and checksum it expects.  If they differ, nothing is kept: "The download wasn't the FFmpeg VPinFE expects, so nothing was kept".
3. It unpacks the file, then runs the program once.  If that fails, nothing is kept: "The FFmpeg VPinFE got doesn't run on this device".
4. A toast says "FFmpeg 9.0.2 is ready", and the block disappears.

On a failure the toast reads "Couldn't get FFmpeg" with the reason beneath it.

FFmpeg is kept in a folder of its own under VPinFE's configuration folder, in a place it looks on every scan, so there is nothing to set afterwards.  Nothing is installed system-wide.

## Jobs people do here

### Import a RAR archive and get "no tool"

**RAR Tool Path** says "Not found".  Install unar (macOS: `brew install unar`; Linux: your package manager) or 7-Zip or WinRAR (Windows), come back, and the field fills itself.  Any one of them is enough.  See [Importing a Library](Importing-a-Library).

### Record media with no FFmpeg

On macOS or Windows press **Get FFmpeg**, read the dialog and confirm.  On Linux install `ffmpeg` with your package manager.

### Use a particular copy of a tool

A newer build you installed beside the system one, or one on a drive that is not on the search path.  Press the folder button on that tool's row, pick the program, and save.  The field then shows your path, and a warning mark if it does not work.

### Go back to the automatic choice

Clear the field.  The quiet path VPinFE found comes back.

## When something looks wrong

- A row says "Not found" for a program you installed.  The program is not in a place VPinFE looks, or it did not run when VPinFE tried.  Type its full path.  If the program is a shell command from a package manager that places it somewhere unusual, `which` or `where` in a terminal gives the path.
- The Console says the tool is found and the feature still fails.  Read [Logs](Logs).  A feature that needs a tool names it when it cannot run.
- A warning mark says "Doesn't work - using {path} instead".  The path you typed is not working.  Fix it, or clear the field to use the automatic one.
- A tool you expect has no row.  Rows appear only for tools that apply to this system and, for graphics cards, to a card that is listed.
- **Get FFmpeg** fails with "The download wasn't the FFmpeg VPinFE expects".  Something between you and the download changed it, or the connection was cut.  Nothing was kept.  Try again later, or install FFmpeg yourself and name it in **FFmpeg Path**.
- The dialog and block are gone on Linux.  They are macOS and Windows only.
