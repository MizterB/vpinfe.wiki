# Tools

VPinFE leans on a few other programs for jobs it cannot do itself, such as unpacking a RAR archive, recording the screen or reading a graphics card.  Each is a _tool_.  When a program is reported missing, a feature picks the wrong copy of one, or you want to know what a feature needs before you rely on it, **Settings > VPinFE > Tools** shows each one and lets you point VPinFE at another copy.

![Settings > VPinFE > Tools with a found program and the Download FFmpeg block](images/settings-tools.png)

Most people never type anything here, because VPinFE looks on its own.

## How a tool is found

VPinFE looks in the places programs normally live on your system, and on macOS and Windows it checks its own folder for FFmpeg too.  Each field on this page is an _override_.  Leave it blank and VPinFE uses what it found.  Type a path and VPinFE uses that instead.

A program only counts as found if it starts and answers.  VPinFE runs it once to find out, and waits ten seconds.  A path you typed that exists but does not run is passed over for one that does, and the page says so.

### Where VPinFE looks

- **macOS**: the system search path, `/opt/homebrew/bin` and `/usr/local/bin`.  For RAR the names tried are unrar, unar, 7z, 7zz and bsdtar.  bsdtar comes last, and macOS ships one.
- **Windows**: the system search path, and for RAR the WinRAR and 7-Zip folders under Program Files.  For FFmpeg, VPinFE's own folder as well.  For nvidia-smi, the NVIDIA folder under Program Files.
- **Linux**: the system search path and `/usr/local/bin`.  GStreamer is found by its `gst-launch-1.0`, with `gst-inspect-1.0` beside it.

## What is listed

The page shows only the tools that make sense on this device.  A tool for another system has no row, and the graphics card tools appear only when they can matter.  The wtype and ydotool rows appear on every Linux device.

| Tool | What needs it | macOS | Windows | Linux |
|---|---|---|---|---|
| **RAR Tool Path** | Importing RAR archives.  unar, unrar, 7-Zip or bsdtar will do; any one is enough. | yes | yes | yes |
| **FFmpeg Path** | Recording media.  Also turning a video, and showing videos on a DMD. | yes | yes | yes |
| **grim Path** | Recording pictures of the screens | no | no | yes |
| **wf-recorder Path** | Recording video of the screens | no | no | yes |
| **GStreamer Path** | Recording on KDE Plasma and GNOME | no | no | yes |
| **wtype Path** | Pressing a table's keys on Wayland | no | no | yes |
| **ydotool Path** | Pressing a table's keys on Wayland | no | no | yes |
| **nvidia-smi Path** | Reading NVIDIA graphics cards | no | when an NVIDIA card is listed | when an NVIDIA card is listed |
| **nvtop Path** | Reading graphics cards VPinFE cannot read itself | no | no | when such a card is listed |

The graphics card tools feed the figures on [Metrics](Metrics) and the cards listed on [About](About).

FFmpeg is the one most features lean on.  Without it, Recording does not work, the DMD panel says "Videos need FFmpeg, which was not found", and turning a video says FFmpeg is not available.

## Reading a row

What the field shows tells you where you stand.

_Found._  The field is empty and shows the path VPinFE found, in quiet gray.  Hover it for "Found on this device", with the version when the program reports one.  **Copy Path** puts the path on the clipboard.  The folder button opens a picker so you can browse to a different copy instead of typing it.

_Not found._  The field reads "Not found" in the same gray.  Hover it for what to do, which depends on the system.  On Linux it says to install the tool from your package manager.  On macOS it names `brew install unar` for RAR, and on Windows it suggests WinRAR or 7-Zip.  On macOS and Windows, FFmpeg's hint points at **Download FFmpeg** below.

_Found but unusable._  A program can be there and still not work.  The row marks it, and the hover says why.

| The hover says | What happened |
|---|---|
| "Couldn't be started" | The file is there and the system refused to run it. |
| "Ran but failed" | It started and ended with an error when VPinFE tried it. |
| "Didn't answer in time" | It was still running ten seconds later. |
| "Too old to take a reading" | An nvtop too old to give a one-off reading. |

_Doesn't work - using a different one._  If you typed a path that does not work and VPinFE found another that does, the field shows a warning mark, and the hover names the program in use instead.  Your typed path is kept, so a fixed or reinstalled program is used again without you typing it a second time.

_A typed path that is wrong._  The field says what it finds: nothing is at that path, it is a folder and this wants a program, or the file is not executable.  A path that exists and runs raises nothing.

## Choosing a path

Type a full path, paste one, or press the folder button.  The picker browses this device's disk, because that is where the program has to be.  Leave the field blank to go back to what VPinFE finds.  Clearing the field is how you undo an override.

## Download FFmpeg

On macOS and Windows, when FFmpeg is not found, a block at the top of the page says "FFmpeg isn't on this device" and offers **Download FFmpeg**.  On Linux the block does not appear, and the "Not found" hint tells you to install it with your package manager.

Pressing **Download FFmpeg** does not start the download yet.  It asks first, with a dialog titled "Download FFmpeg?" that says what it will download, where from, and how big it is, and that it is kept in VPinFE's own folder.  The build is fixed for each system, so you see the same figures every time.

| System | From | Size |
|---|---|---|
| Windows | gyan.dev | about 33.8 MB |
| macOS, Apple silicon | martin-riedl.de | about 27.1 MB |
| macOS, Intel | martin-riedl.de | about 32.2 MB |

Pressing **Download FFmpeg** in the dialog is the permission.  Pressing anything else leaves nothing downloaded.

What happens then:

1. The download runs as a job, "Tool download", on the [Jobs](Jobs) page.  Starting it twice at once says "FFmpeg is being downloaded already".
2. VPinFE checks the download against the size and checksum it expects.  If they differ, nothing is kept.
3. It unpacks the file, then runs the program once.  If that fails, nothing is kept.
4. A notice says FFmpeg is ready, and the block disappears.

On a failure, a notice gives the reason.  FFmpeg is kept in a folder of its own under VPinFE's configuration folder, in a place it looks on every scan, so there is nothing to set afterwards.  Nothing is installed system-wide.

## Common jobs

### Import a RAR archive and get "no tool"

**RAR Tool Path** says "Not found".  Install unar (macOS: `brew install unar`; Linux: your package manager), or 7-Zip or WinRAR on Windows, then come back.  The field fills itself, and any one of them is enough.  See [Importing a Library](Importing-a-Library).

### Record media with no FFmpeg

On macOS or Windows press **Download FFmpeg**, read the dialog and confirm.  On Linux install `ffmpeg` with your package manager.

### Use a particular copy of a tool

You may want a newer build installed beside the system one, or one on a drive that is not on the search path.  Press the folder button on that tool's row, pick the program, and it is saved.  The field then shows your path, with a warning mark if it does not work.

### Go back to the automatic choice

Clear the field.  The path VPinFE found on its own returns.

## When something looks wrong

- A row says "Not found" for a program you installed.  The program is not in a place VPinFE looks, or it did not run when VPinFE tried.  Type its full path.  If the program came from a package manager and is somewhere VPinFE does not look, `which` (macOS and Linux) or `where` (Windows) in a terminal gives the path.
- The Manager says the tool is found and the feature still fails.  Read [Logs](Logs).  A feature that needs a tool names it when it cannot run.
- A warning mark says "Doesn't work - using {path} instead".  The path you typed is not working.  Fix it, or clear the field to use the automatic one.
- A tool you expect has no row.  Rows appear only for tools that apply to this system and, for graphics cards, to a card that is listed.
- **Download FFmpeg** fails with "The download wasn't the FFmpeg VPinFE expects".  Something between you and the download changed it, or the connection was cut.  Nothing was kept.  Try again later, or install FFmpeg yourself and name it in **FFmpeg Path**.
- The **Download FFmpeg** block is missing on Linux.  It is for macOS and Windows only.

## Less common cases

- A typed path on a network drive can also say "Its share is not mounted on this device", which means the drive is not connected, or "No answer in time. Check that the server or drive holding it is on.", which means it is mounted and not responding.
- On VPinOS, some tools are not shipped yet, and the "Not found" hint says to set the path to your own.
