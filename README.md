# Routine

A lightweight interactive command-line tool for managing workout groups, weekly schedules, and workout logs using Python and SQLite.

## Features

* **Interactive CLI shell** built on Python's `cmd.Cmd` with prompt indicators for the active group (e.g., `(Routine) [Push Day] `).
* **Workout group management** (`add`, `edit`, `index`) with per-exercise targets (`SETSxREPS` and optional `lb`/`kg` weights) and scheduled days (`Mon`–`Sun` or full weekday names).
* **Schedule & group inspection** (`layout`) supporting weekday names, rolling calendar dates, single-group detail views, and timestamped text exports.
* **Workout logging** (`log`) to append completed sessions, view the log, or open it in your preferred terminal/GUI editor.
* **Local persistence** storing groups and exercises in SQLite (`~/.local/share/routine/routine.db`) and session entries in `~/.local/share/routine/routine.log`.

## Requirements

* Python 3.8+ (uses standard library modules only: `cmd`, `contextlib`, `datetime`, `os`, `re`, `shlex`, `shutil`, `sqlite3`, `subprocess`).
* Optional: `$VISUAL` or `$EDITOR` set to your preferred text editor (falls back to `nano`, `vim`, or `vi` if available).

## Installation & Running

Save the script (for example as `routine.py`), make it executable, and run it:

```bash
chmod +x routine.py
./routine.py
```

On first run, Routine creates `~/.local/share/routine/` and initializes `routine.db` automatically.

## Commands

Type `help` or `?` inside the shell for a command list, or `help <command>` for usage details.

| Command | Usage | Description |
| :--- | :--- | :--- |
| `add` | `add` | Interactively create a workout group, exercises, targets, and days; selects the new group. |
| `edit` | `edit [idx]` | Edit a group's name, exercises/targets, and days (uses selected group if `idx` is omitted). |
| `index` | `index [idx \| remove idx]` | List groups with 1-based indices, select a group (`*`), or remove groups (`1`, `1,3`, or `1-3`). |
| `layout` | `layout [NUM \| date 1-4 \| export]` | Show the weekly schedule, inspect group `NUM`, change date format (`1`–`4`), or export a schedule file. |
| `log` | `log add [idx] \| log layout \| log edit` | Append a group's exercises to `routine.log`, print the log, or open it in an editor. |
| `exit` | `exit` (or `Ctrl+D`) | Close the database connection and exit the shell (`Ctrl+C` cancels prompts or returns to the prompt). |

### Date Formats (`layout date 1-4`)

* `1`: Abbreviated weekday (`Mon`, `Tue`, ...) starting Monday of the current week.
* `2`: Full weekday (`Monday`, `Tuesday`, ...) starting Monday of the current week.
* `3`: `MM/DD` starting from today.
* `4`: `MM/DD/YYYY` starting from today.

## Input Rules & Limits

* **Group & exercise names:** Up to 40 characters; must start with an alphanumeric character. Exercise names cannot contain commas or duplicate names within the same group (up to 20 exercises per group).
* **Targets:** Format as `SETSxREPS` with optional `lb` or `kg` weight (e.g., `3x8`, `6x5 25lb`, `4x10 12.5kg`). Sets are `1`–`99`, reps are `1`–`999`, and weights must be greater than `0` up to `9999`.
* **Days:** Comma- or space-separated days from `Mon`–`Sun` or `monday`–`sunday`.
* **Exports:** `layout export` writes `schedule_YYYY-MM-DD_HHMMSS.txt` inside `~/.local/share/routine/`.