# Commands

A _command_ is a program VPinFE runs for you at a set moment, so the room can be ready before the game is.  Dim the lights when VPinFE starts, mount a network drive before a table, switch a power strip off when you are done.  There are two **Commands** pages in Settings and both are covered here, because they work the same way.  Back to [Settings](Settings).

- **Settings > VPinFE > Commands** runs commands when VPinFE itself starts and when it exits.
- **Settings > Frontend > Commands** runs commands around every table, whichever launcher plays it.

A single launcher can add its own commands as well, on its page in [Launchers](Launchers).  Those are described further down.

<!-- SCREENSHOT settings-commands.png | Settings > Frontend > Commands with the "Names you can use" list open -->

## What a command is

Each command is one line.  VPinFE splits the line into a program and its arguments the way a shell does, so quotes keep a path with a space in it together, and then runs the program directly.  No shell is involved.  That has four consequences.

- A pipe (`|`), a redirect (`>`), `&&` and `;` mean nothing.  They are handed to the program as plain text.  When you need one, put it in a script and point the line at the script.
- `~` and `$HOME` are not expanded.  Write the whole path.
- A blank line is skipped.  A line that starts with `#` is a comment and is skipped, and a `#` outside quotes ends the line there, even in the middle of a word, so a URL with a `#` in it needs quotes.
- The program has to be something the account VPinFE runs as is allowed to run, so a script needs its executable bit set (and a first line such as `#!/bin/sh`).

On Windows, take care with backslashes.  The line is split the way a POSIX shell splits it, which treats an unquoted backslash as _take the next character as it is_, so `C:\Scripts\dim.bat` becomes `C:Scriptsdim.bat` and nothing is found.  Write the path with forward slashes, `C:/Scripts/dim.bat`, or inside double quotes, `"C:\Scripts\dim.bat"`.  A network path loses one backslash even in double quotes, so write it with forward slashes, `//server/share/dim.bat`.

### Who they run as

Both pages carry the same warning: "These run as whoever VPinFE is running as, so anyone who can reach this page can run anything that account can."  A command is not sandboxed and not limited to a folder.  Anyone who can open the Console and change these fields can run a program on the machine, so treat access to this page accordingly.

### Waiting, and the limit

VPinFE waits for each command to finish before it runs the next, and before it carries on with whatever came after it.  A start command that takes ten seconds delays the start by ten seconds.

**Give Each Command** is the limit: "Seconds to wait for a command before giving up".  It is 15 by default, a smaller whole number is used as given down to 1, and 0 is read as 15.  A command still running when the limit passes is stopped and counted as a failure, noted as "{command}: still running after {seconds}s".

**Give Each Command** is on the VPinFE page, but it is the one limit for the table commands as well.  Raise it there if a table command needs longer.  A command that has to keep running, such as a program that stays open, should start the real work in the background from a script and return at once.

## What a failure looks like

A command fails in one of three ways, and the log says which.

| Failure | What the log shows after the command |
|---|---|
| The program ends with an error | "exited 3 - " and the last line the program wrote to its error output, or to its output if the error output was empty |
| The program cannot be started | The reason the system gives, such as "No such file or directory" or "Permission denied" |
| The program is still running at the limit | "still running after 15s" |

What happens next depends on where the command sits and whether a failure is allowed to stop anything.  The rule for each page is below.  The text is written to the [Logs](Logs) page as a warning, "Command failed and was allowed to: ..." when nothing was stopped.

### One bad line spoils the whole box

The lines of one setting are all read before any of them runs.  If one of them cannot be read, none of that setting's lines runs.  Two things make a line unreadable.

- A quote that is never closed.  The log says "Ignoring a command that could not be read:" with the line and "No closing quotation".
- A name in braces that is not on the list.  The log says "Ignoring a command that could not be read:" and "{name} is not something this can stand for".

Nothing checks this when you type, so you find out when the command should have run.  Read the log when a command does nothing.  On the one setting where a failure stops a table, an unreadable line stops the table as well, which is the safe way round.

## Settings > VPinFE > Commands

The note at the top is the warning above.  There are three fields.

| Field | What it does |
|---|---|
| **Give Each Command** | The limit, in seconds.  Also used by the table commands. |
| **When VPinFE Starts** | "One command per line, run as VPinFE starts and before its services do. Arguments split the way a shell splits them; for a pipe, point at a script." |
| **When VPinFE Exits** | "Run last. These run even if VPinFE is stopping because something went wrong." |

**When VPinFE Starts** carries the tag "Takes effect after VPinFE restarts", because it is read once when VPinFE starts.  **When VPinFE Exits** does not, because it is read when VPinFE is on its way out, so a change made today applies to the next exit.

### When VPinFE Starts

These run after the commands a table run left unfinished (see below), and before the services start: the API, the bridge and the windows.  VPinFE has already read the library by then.  Nothing is listening yet, so a command here cannot call VPinFE back.  What it can do is get the room, the network or a drive ready for the tables VPinFE is about to play.

Every line is tried.  If the first one fails, the second still runs, and VPinFE carries on starting.  Failures are written to the log twice: "Command failed and was allowed to:" with the command, and "A command set to run when VPinFE starts did not work:" with the reason.

### When VPinFE Exits

These run last, after the windows, the services and everything else have stopped, and before a restart if one was asked for.  They also run when VPinFE is stopping because something went wrong.  The point of that is the same one as a start command: whatever you switched on for VPinFE gets switched off even if it fell over.

A command that fails here is logged the same way ("A command set to run when VPinFE exits did not work:") and the rest still run.  There is nothing left to stop.

### No names on this page

The names listed further down are for table commands.  A VPinFE start or exit has no table, so there is nothing to put in them.  They are not offered here and one used by mistake is refused.  The one exception is a name an extension adds, which is listed under **When VPinFE Exits** when there is one.

## Settings > Frontend > Commands

These are the commands that run around every table, whichever launcher plays it.  The note at the top is the warning above followed by "Changes take effect the next time a table starts."

| Field | What it does |
|---|---|
| **When Any Table Starts** | "Run before every table, whichever launcher plays it, and before that launcher's own commands" |
| **When Any Table Exits** | "Run after every table. They run whenever the ones above ran, even if the table never started." |
| Names you can use | A list, closed until you open it.  Below. |
| **A Failure Stops the Launch** | "On, a command that fails before a table starts stops it launching. Off, the failure is noted and the table starts anyway." |

### The order

For one table, in this order:

1. The commands in **When Any Table Starts**.
2. The commands in **Before a Table Starts** on the launcher that plays the table.
3. The table plays.
4. The commands in **After a Table Exits** on the launcher.
5. The commands in **When Any Table Exits**.

Exit mirrors start, so the launcher's commands sit inside the settings' ones.  Whatever the settings set up, the launcher can build on, and the launcher takes its own down first.

### When Any Table Starts

Each line is run in turn, waiting for each.  The table starts after the last one finishes.  A failure is handled by **A Failure Stops the Launch**.

### A Failure Stops the Launch

- **Off** (the default): a failing command is noted in the log and the next one runs.  The table starts anyway.
- **On**: the first command that fails ends the set.  The commands after it do not run, and the table does not start.  The frontend is told the launch was refused, with the reason "A command run before every table did not work".  The log reads "A command before the table failed, so it will not start:" and the command's own failure text.

On is for a command the table cannot do without, such as mounting the drive the table lives on.  Off is for a courtesy, such as dimming a light, that you would not want to stop a game over.

This switch decides about the settings' commands.  Each launcher has its own **A Failure Stops the Launch** for its own **Before a Table Starts**.

### When Any Table Exits

These run once the table has ended, whether the player quit it, it finished or it crashed.  Each line runs, whether or not an earlier one failed, because there is nothing left to stop.  Failures are only noted.

Two things decide whether they run at all.

- They run only if at least one start command ran.  An exit command with no start command beside it never runs, however it is written.  The description says it: "They run whenever the ones above ran".  If you only want something after a table, put a harmless start command, such as `true`, in the start box.  `true` is a program on macOS and Linux that does nothing.  Windows has no equivalent, so use a script that exits at once.
- They run even if the table never started.  A start command that ran and a table that then failed to open still gets its exit commands, so what was switched on is switched off.

A launch that a required start command refused is the exception.  Nothing ran after it, so no exit commands run at that moment.  VPinFE keeps a note that they are owed, and the next time VPinFE starts it runs them first, before the commands in **When VPinFE Starts**, logging "Finishing the commands a previous run left".  The same happens if VPinFE is killed while a table is running: the next start runs the exit half that was owed, the launcher's commands first and then the ones from the settings.

### Names you can use

The names open under "Names you can use (13)", with the note "Each is replaced when the command runs. A name not on this list is refused."  A name is written in braces and replaced with a value just before the command runs.

| Name | What it stands for |
|---|---|
| `{game_dir}` | The folder the game is in |
| `{table}` | The full path of the table being played |
| `{table_stem}` | The table's filename without its extension |
| `{game_name}` | What the game is called |
| `{id}` | The table's id |
| `{key}` | The app's own name for the entry, where it has one |
| `{rom}` | The ROM the table declares, where it declares one |
| `{program}` | The program this launcher runs |
| `{settings_file}` | The settings file this launcher starts tables with |
| `{location}` | The folder the library found this game under |
| `{player}` | The initials of the player up, blank when several are |
| `{exit_code}` | What the program exited with - only after it has finished |
| `{duration}` | How long it ran, in whole seconds - only after it has finished |

A few things about them.

- The replacement happens after the line is split, one argument at a time.  A path with spaces in it stays a single argument without any quotes: `/usr/local/bin/log-play {table}` receives one argument however many spaces the path has.
- A name that does not apply to this table stands for an empty argument.  A table with no ROM gives an empty `{rom}`, and the command still runs.
- `{exit_code}` and `{duration}` exist only once the table has ended, so they work in **When Any Table Exits** and are refused in **When Any Table Starts**.  `{exit_code}` is empty when the program never started.
- `{game_name}` is the name of the game's folder.
- Extensions can add names of their own, written `{extension.name}`.  They appear in this list when an extension brings them.
- A name that is not here, a typo or a name from a different page, is refused.  The refusal is the unreadable-line case above: nothing in that box runs, and the log says "{name} is not something this can stand for".  With **A Failure Stops the Launch** on, it also stops the launch.

## Launcher commands

Every launcher has its own pair, **Before a Table Starts** ("One command per line, run after the ones in Settings") and **After a Table Exits**, and its own **A Failure Stops the Launch**.  They use the same names and the same rules as on this page.  Use them for a command that belongs to one kind of table, such as starting an emulator's helper only for the tables a particular launcher plays.  See [Launchers](Launchers).

## Jobs people do here

### Dim the room while VPinFE is running

Make a script that takes one word.  Save it as `/usr/local/bin/room-lights`, then make it executable with `chmod +x /usr/local/bin/room-lights`.

```
#!/bin/sh
# Usage: room-lights dim | bright
case "$1" in
  dim)    level=15 ;;
  bright) level=100 ;;
  *)      echo "usage: room-lights dim|bright" >&2; exit 2 ;;
esac
curl -s -m 5 -X POST "http://lights.example/api/brightness" -d "level=$level" > /dev/null
```

In **When VPinFE Starts**, enter:

```
/usr/local/bin/room-lights dim
```

In **When VPinFE Exits**, enter:

```
/usr/local/bin/room-lights bright
```

If the lights are slow to answer, the `-m 5` in the script gives up after five seconds, which is inside the 15 that **Give Each Command** allows.  If the lights are off the network, the start still goes ahead and the log shows the failure.

Because the script is called with an argument, it does not need two separate files.  A start line and an exit line are different only in the word.

### Make sure a drive is there before a table

Put this in **When Any Table Starts**, and turn **A Failure Stops the Launch** on:

```
/usr/local/bin/ensure-mounted /Volumes/Tables
```

If the drive is not there and the script ends with an error, the table does not start, and the frontend says a command did not work instead of opening a table that cannot load.  The text after "exited" in the log is the last line your script printed, so make that line say what was wrong.

### Keep a record of what was played

In **When Any Table Starts**, enter:

```
/usr/local/bin/log-play start {game_name} {table_stem}
```

and in **When Any Table Exits**:

```
/usr/local/bin/log-play end {game_name} {table_stem} {exit_code} {duration}
```

The exit line only runs because the start line ran.  `{exit_code}` is 0 for a normal quit, and `{duration}` is the number of whole seconds the program ran.  A game name with spaces in it is passed as one argument.

## When something looks wrong

- A command did not run.  Open [Logs](Logs) and look for "Command failed and was allowed to:" or "Ignoring a command that could not be read:".  The second means the whole box was skipped.  Look for a quote that opens and never closes, or a name in braces that is misspelled or not on the list.
- An exit command never runs.  Check that the same page has a start command.  The exit commands run only when at least one start command did.
- A path with a backslash is wrong on Windows.  Use forward slashes or put the whole path in double quotes.  See above.
- A pipe or redirect was passed as text.  Commands are not run through a shell.  Put the pipeline in a script and run the script.
- A command is cut off with "still running after".  It ran longer than **Give Each Command** allows.  Raise the limit, or start the long work in the background from a script and return at once.
- A table did not start and the message says a command did not work.  **A Failure Stops the Launch** is on and a start command failed.  The log line "A command before the table failed, so it will not start:" names the command and the reason.  Fix the command, or turn the switch off if the command is only a courtesy.
- A start command works in a terminal and not here.  Programs started by VPinFE do not have your terminal's settings.  A program found through your shell's search path in a terminal may not be on the one VPinFE has, so write the full path to the program.
