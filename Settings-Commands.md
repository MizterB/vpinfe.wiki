# Commands

Use commands to get the room ready before the game is.  Dim the lights when VPinFE starts, mount a network drive before a table, switch a power strip off when you are done.  A _command_ is a program VPinFE runs for you at a set moment.

[Settings](Settings) has a **Commands** page and a **Table Commands** page, and they work the same way:

- **Settings > VPinFE > Commands** runs commands when VPinFE itself starts and when it exits.
- **Settings > Frontend > Table Commands** runs commands around every table, whichever launcher plays it.

A single launcher can add its own commands as well, on its page in [Launchers](Launchers).  They are described near the end.

![Settings > Frontend > Table Commands with the Names you can use list open](images/settings-commands.png)

## Writing a command

Each command is one line.  VPinFE splits the line into a program and its arguments the way a shell does, so quotes keep a path with a space in it together, and then runs the program directly.  No shell is involved, which has four consequences.

- A pipe (`|`), a redirect (`>`), `&&` and `;` are handed to the program as plain text and do nothing.  When you need one, put it in a script and point the line at the script.
- `~` and `$HOME` are not expanded.  Write the whole path.
- A blank line is skipped.  A line that starts with `#` is a comment, and a `#` outside quotes ends the line there, even in the middle of a word, so a URL with a `#` in it needs quotes.
- The account VPinFE runs as has to be allowed to run the program.  On macOS and Linux a script needs its executable bit set and a first line such as `#!/bin/sh`.

### Windows

The line is split the way a POSIX shell splits it, which takes an unquoted backslash to mean _use the next character as it is_.  So `C:\Scripts\dim.bat` turns into `C:Scriptsdim.bat` and nothing is found.  Write the path with forward slashes, `C:/Scripts/dim.bat`, or inside double quotes, `"C:\Scripts\dim.bat"`.  A network path loses one backslash even in double quotes, so write it with forward slashes, `//server/share/dim.bat`.

A batch file works as a command on its own, so a start line can be just:

```
C:/Scripts/dim.bat
```

For a PowerShell script, start PowerShell and name the file:

```
powershell -NoProfile -File C:/Scripts/dim.ps1
```

Put the pipes and redirects inside the script, as above.

### Who they run as

Both pages carry the same warning: "These run as whoever VPinFE is running as, so anyone who can reach this page can run anything that account can."  A command is not sandboxed and not limited to a folder.  Anyone who can open the Manager and change these fields can run a program on the VPinFE device, so treat access to this page that way.  [Network](Settings-Network) covers who can reach the Manager.

### Waiting, and the limit

VPinFE waits for each command to finish before it runs the next, and before it carries on with whatever came after it.  A start command that takes ten seconds delays the start by ten seconds.

**Give Each Command** is the limit, in seconds.  It is 15 by default, any whole number from 1 up is used as given, and 0 is read as 15.  A command still running when the limit passes is stopped and counted as a failure, and the log says "still running after" with the number.

**Give Each Command** is on the VPinFE page, but it is the one limit for the table commands too.  Raise it there if a table command needs longer.  A command that has to keep running, such as a program that stays open, should start the real work in the background from a script and return at once.

## When a command fails

A command fails in one of three ways, and the log says which.

| Failure | What the log shows after the command |
|---|---|
| The program ends with an error | "exited 3 - " and the last line the program wrote to its error output, or to its output if the error output was empty |
| The program cannot be started | The reason the system gives, such as "No such file or directory" or "Permission denied" |
| The program is still running at the limit | "still running after 15s" |

What happens next depends on where the command is listed and whether a failure is allowed to stop anything.  The log on the [Logs](Logs) page gets a warning, "Command failed and was allowed to", when nothing was stopped.  Make the last line your script prints say what went wrong, since that line is what you read.

### One bad line spoils the whole box

All the lines of one setting are read before any of them runs.  If one cannot be read, none of that setting's lines runs.  Two things make a line unreadable.

- A quote that is never closed.  The log says "Ignoring a command that could not be read" with the line and "No closing quotation".
- A name in braces that is not on the list.  The log says "{name} is not something this can stand for".

Nothing checks this when you type, so you find out when the command should have run.  Read the log when a command does nothing.  On the one setting where a failure stops a table, an unreadable line stops the table too, which is the safe way round.

## Settings > VPinFE > Commands

There are three fields.

| Field | What it does |
|---|---|
| **Give Each Command** | The limit, in seconds.  The table commands use it too. |
| [**When VPinFE Starts**](#when-vpinfe-starts) | Commands to run as VPinFE starts, one per line. |
| [**When VPinFE Exits**](#when-vpinfe-exits) | Commands to run last, one per line.  They run even if VPinFE is stopping because something went wrong. |

**When VPinFE Starts** is read once, when VPinFE starts, so a change shows **Restart needed** beside it.  **When VPinFE Exits** is read on the way out, so a change you make today applies at the next exit.

### When VPinFE Starts

These run after the commands a table run left unfinished (see below), and before the services start: the API, the bridge and the windows.  VPinFE has already read the library by then.  Nothing is listening yet, so a command here cannot call VPinFE back.  What it can do is get the room, the network or a drive ready for the tables VPinFE is about to play.

Every line is tried.  If the first one fails, the second still runs, and VPinFE carries on starting.  The failure is written to the log twice, once with the command and once with the reason.

### When VPinFE Exits

These run last, after the windows, the services and everything else have stopped, and before a restart if one was asked for.  They run when VPinFE is stopping because something went wrong too.  That is the point: whatever you switched on for VPinFE gets switched off even if it crashed.

A command that fails here is logged and the rest still run.  There is nothing left to stop.

### No names on this page

The names listed further down are for table commands.  A VPinFE start or exit has no table, so there is nothing to put in them, and one used by mistake is refused.

## Settings > Frontend > Table Commands

These run around every table, whichever launcher plays it.  Changes take effect the next time a table starts.

| Field | What it does |
|---|---|
| [**When Any Table Starts**](#when-any-table-starts) | Runs before every table, and before that launcher's own commands. |
| [**When Any Table Exits**](#when-any-table-exits) | Runs after every table.  They run whenever the ones above ran, even if the table never started. |
| [Names you can use](#names-you-can-use) | A list, closed until you open it.  Below. |
| [**A Failure Stops the Launch**](#a-failure-stops-the-launch) | On, a command that fails before a table starts stops it launching.  Off, the failure is noted and the table starts anyway. |

### The order

For one table, in this order:

1. The commands in **When Any Table Starts**.
2. The commands in **Before a Table Starts** on the launcher that plays the table.
3. The table plays.
4. The commands in **After a Table Exits** on the launcher.
5. The commands in **When Any Table Exits**.

Exit runs in reverse: the launcher's commands first, then the settings' ones.

### When Any Table Starts

Each line runs in turn, and the table starts after the last one finishes.  **A Failure Stops the Launch** decides what a failure does.

### A Failure Stops the Launch

- **Off** (the default): a failing command is noted in the log and the next one runs.  The table starts anyway.
- **On**: the first command that fails ends the set.  The commands after it do not run, and the table does not start.  The frontend says "A command run before every table did not work", and the log names the command and why it failed.

Turn it on for a command the table cannot do without, such as mounting the drive the table lives on.  Leave it off for a courtesy, such as dimming a light, that you would not want to stop a game over.

This switch decides about the settings' commands.  Each launcher has its own **A Failure Stops the Launch** for its own **Before a Table Starts**.

### When Any Table Exits

These run once the table has ended, whether the player quit it, it finished or it crashed.  Each line runs whether or not an earlier one failed, because there is nothing left to stop.  Failures are only noted.

Two things decide whether they run at all.

- They run only if at least one start command ran.  An exit command with no start command beside it never runs, however it is written.
  - If you only want something after a table, put a harmless start command in the start box.
  - On macOS and Linux that is `true`, a program that does nothing.  On Windows use `cmd /c exit 0`, or a script that exits at once.
- They run even if the table never started.  A start command that ran and a table that then failed to open still gets its exit commands, so what was switched on is switched off.

### Names you can use

A name is written in braces and replaced with a value just before the command runs.  The list opens under "Names you can use (14)".  A name not on it is refused.

| Name | What it stands for |
|---|---|
| `{game_dir}` | The folder the game is in |
| `{table}` | The full path of the table being played |
| `{table_stem}` | The table's filename without its extension |
| `{game_name}` | The name of the game's folder |
| `{id}` | The table's id |
| `{key}` | The app's own name for the entry, where it has one |
| `{rom}` | The ROM the table declares, where it declares one |
| `{program}` | The program this launcher runs |
| `{settings_file}` | The settings file this launcher starts tables with |
| `{location}` | The id of the library folder the game was found under |
| `{player}` | The initials of the player up, blank when none or several |
| `{exit_code}` | What the program exited with, only after it has finished |
| `{duration}` | How long it ran, in whole seconds, only after it has finished |
| `{tag:Name}` | Yes or no: whether the table has that tag.  Write the tag's own name after the colon, such as `{tag:Quiet}`, and quote a name with spaces |

A few things about them.

- The replacement happens after the line is split, one argument at a time.  A path with spaces in it stays a single argument without any quotes: `/usr/local/bin/log-play {table}` receives one argument however many spaces the path has.
- A name that does not apply to this table stands for an empty argument.  A table with no ROM gives an empty `{rom}`, and the command still runs.
- `{exit_code}` and `{duration}` exist only once the table has ended, so they work in **When Any Table Exits** and are refused in **When Any Table Starts**.  `{exit_code}` is empty when the program never started.
- Extensions can add names of their own, written `{extension.name}`, and they show up in this list.
- A name that is not here, a typo or a name from a different page, is refused as the unreadable-line case above: nothing in that box runs.  With **A Failure Stops the Launch** on, it also stops the launch.

## Launcher commands

Every launcher has its own pair, **Before a Table Starts** and **After a Table Exits**, and its own **A Failure Stops the Launch**.  They use the same names and rules as on this page.  Use them for a command that belongs to one kind of table, such as starting an emulator's helper only for the tables a particular launcher plays.  See [Launchers](Launchers).

## Examples

### Dim the room while VPinFE is running

Make a script that takes one word.  Save it as `/usr/local/bin/room-lights` and make it executable with `chmod +x /usr/local/bin/room-lights`.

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

In **When VPinFE Starts**, enter `/usr/local/bin/room-lights dim`.  In **When VPinFE Exits**, enter `/usr/local/bin/room-lights bright`.

If the lights are slow to answer, the `-m 5` in the script gives up after five seconds, inside the 15 that **Give Each Command** allows.  If the lights are off the network, the start still goes ahead and the log shows the failure.  One script serves both lines, since they differ only in the word.

### Make sure a drive is there before a table

Put this in **When Any Table Starts**, and turn **A Failure Stops the Launch** on:

```
/usr/local/bin/ensure-mounted /Volumes/Tables
```

If the drive is not there and the script ends with an error, the table does not start, and the frontend says a command did not work instead of opening a table that cannot load.

### Keep a record of what was played

In **When Any Table Starts**, enter:

```
/usr/local/bin/log-play start {game_name} {table_stem}
```

and in **When Any Table Exits**:

```
/usr/local/bin/log-play end {game_name} {table_stem} {exit_code} {duration}
```

The exit line runs only because the start line ran.  `{exit_code}` is 0 for a normal quit, and `{duration}` is the number of whole seconds the program ran.  A game name with spaces in it is passed as one argument.

## When something looks wrong

- A command did not run.  Open [Logs](Logs) and look for "Command failed and was allowed to" or "Ignoring a command that could not be read".  The second means the whole box was skipped, so look for a quote that never closes or a misspelled name in braces.
- An exit command never runs.  Check that the same page has a start command.  Exit commands run only when at least one start command did.
- A path with a backslash is wrong on Windows.  Use forward slashes, or put the whole path in double quotes.
- A pipe or redirect was passed as text.  Commands are not run through a shell.  Put the pipeline in a script and run the script.
- A command is cut off with "still running after".  It ran longer than **Give Each Command** allows.  Raise the limit, or start the long work in the background from a script and return at once.
- A table did not start and the message says a command did not work.  **A Failure Stops the Launch** is on and a start command failed.  The log names the command and the reason.  Fix the command, or turn the switch off if it is only a courtesy.
- A start command works in a terminal and not here.  Programs started by VPinFE do not have your terminal's settings, and a program your shell finds on its search path may not be on the one VPinFE has.  Write the full path to the program.

## Less common cases

- A name an extension adds is offered under **When VPinFE Exits** when there is one, even though that page takes no names otherwise.
- When a start command that is required to succeed refuses a launch, the exit commands do not run then.  They run at the next VPinFE start, before **When VPinFE Starts**, and the log says "Finishing the commands a previous run left".  The same happens if VPinFE is killed while a table is running.
