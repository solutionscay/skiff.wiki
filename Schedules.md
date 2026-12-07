A schedule sends a prompt to a Skipper at set times. The Skipper does the work or gives it to another agent. Schedules run while the app is closed. Each run is a row in the [ledger](Skiff-agent#the-ledger).

![Settings › Schedules: four schedules with their When, target, next run and last run. One schedule is paused.](images/schedules-list.png)

## What a schedule is

A schedule has a name, a time (**When**), a Skipper and a prompt.

- **Name.** Use letters, digits, `.`, `_` and `-`. Start with a letter or a digit. The limit is 60 characters.
- **Skipper.** Admiral, a fleet Skipper or a project Skipper. The run goes there as a hand-off.
- **Prompt.** A file, `schedules/<uid>.md`, in the Skiff agent's folder. Skiff reads it at each run. A first line `# <name>` is a heading and is not part of the prompt.

[`skiff schedule`](#commands) can also add a command, a task type or a pane. The app shows these but does not set them.

### Which Skipper takes the run

When the Skipper does not run, Skiff starts it first.

- A project in a fleet whose fleet Skipper runs gives its run to the fleet Skipper.
- A run for a fleet Skipper that does not run fails when a project Skipper of that fleet runs.

These are the rules of [`skiff ledger handoff`](Skiff-agent#the-ledger).

## When

Times are in the local time of the computer that runs the schedule.

| When | Example | Cron |
|---|---|---|
| Every day | Every day at 01:30 | `30 1 * * *` |
| Weekdays | Weekdays at 08:00 | `0 8 * * 1-5` |
| Every week | Every Mon, Thu at 09:00 | `0 9 * * 1,4` |
| Every month | Every month on day 1 at 06:00 | `0 6 1 * *` |
| An interval | Every 30 min, 09:00–18:00, Mon–Fri | `*/30 9-17 * * 1-5` |
| Custom | 09:00 on day 1 and 15 | `0 9 1,15 * *` |

- The intervals are 5, 10, 15, 20 and 30 minutes, and 1, 2, 3, 4, 6, 8 and 12 hours.
- An interval runs all day, or between two whole hours. No run starts at the end hour.
- The day of the month is 1 to 28.
- Custom takes a 5-field cron line, `@hourly`, `@daily`, `@weekly` or `@monthly`.

## Runs

- A schedule has at most one open run. If a run is still open at the next time, Skiff skips that time.
- Skiff does not make up a missed run. This applies when the computer sleeps or `skiffd` does not run.
- If the Skipper's pane is busy or waits for you, the run stays pending. Skiff tries again every 30 seconds.
- If the project, fleet, task type or pane no longer exists, the run fails with that reason. The schedule stays active.

A schedule belongs to its computer. On a [Host](Hosts), the Host's `skiffd` runs the Host's schedules. `skiffd` needs the `skiff` CLI in its own folder.

## The Ledger panel

The Ledger panel has two tabs: **Tasks** and **Schedules**. Beside a fleet Skipper, the Schedules tab shows the schedules of that Skipper and of the fleet's projects. Run rows do not show on the Tasks tab.

![The Ledger panel's Schedules tab with the runs of one schedule, next to the fleet Skipper that reads the scheduled hand-off.](images/schedules-ledger.png)

Each schedule shows its name, next run, last result, When and Skipper. The next run is in the app's time zone.

The dot shows the last run: grey for succeeded, blue for running, red for failed. A hollow dot means pending, skipped, no run yet or paused.

- Click a schedule, or press Enter, to see its runs, newest first.
- Click a run to open its result.
- Click a hand-off to open the Skipper's pane while it is open, and its result after that.
- Press ← or Esc to go back.

## Settings › Schedules

This page lists the schedules of the selected Host.

| Action | Result |
|---|---|
| **Add…** | Makes a new schedule. It goes to Admiral unless you change it. |
| **Run now** | Starts a run now. It is off while a run is open. |
| **Pause** / **Resume** | Stops the runs, or starts them again from the next time. |
| **Edit** | Opens the edit page. It also has **Run now**, **Pause** or **Resume**, and **Delete…**. |
| **−** | Deletes the schedule after you confirm. Its runs and prompt file stay. |

![The edit page of a schedule, with its When sentence, its Skipper and its prompt file.](images/schedules-edit.png)

- **When** is a sentence. Click an underlined value to change it. Type the time as HH:MM. The next 3 runs show at the end of the row.
- **Skipper** lists Admiral, the fleet Skippers, then the Skippers of projects in no fleet.
- **Prompt** shows the file and its size. Select **Edit** to open it with [Open with](Open-with) › Text files. A new schedule has no file until it saves.
- A command, task type or pane from `skiff schedule` shows in a read-only row.

![The Skipper picker: Admiral, the fleet Skippers, then the project Skippers, each with its face.](images/schedules-skipper-picker.png)

Each field saves when you leave it. A new schedule saves when its name and When are valid.

## Commands

| Command | Description |
|---|---|
| `skiff schedule add NAME WHEN [options]` | Adds a schedule and writes its prompt file. |
| `skiff schedule edit NAME [--name NEW] [options]` | Changes the given values. An empty value clears a text field. |
| `skiff schedule ls [--json]` | Lists the schedules. |
| `skiff schedule show NAME [--json]` | Shows a schedule, its prompt file and its last 20 runs. |
| `skiff schedule rm NAME` | Deletes a schedule. Its runs and prompt file stay. |
| `skiff schedule pause NAME` | Stops the runs. |
| `skiff schedule resume NAME` | Starts the runs again from the next time. |
| `skiff schedule run-now NAME` | Starts a run now. It refuses while a run is open. |

`WHEN` is one of these:

| When | Flags |
|---|---|
| Every day | `--every day --at 02:00` |
| Weekdays | `--every weekday --at 08:00` |
| Every week | `--every week --on mon,thu --at 09:00` |
| Every month | `--every month --day 1 --at 06:00` |
| An interval | `--every 30m` or `--every 2h`. Add `--between 09:00-18:00` or `--on mon-fri` to limit it. |
| Custom | `--cron "0 9 1,15 * *"` |

The other options:

| Option | Description |
|---|---|
| `--to skipper\|type\|pane\|none` | Where the prompt goes: a Skipper, a new session of a task type, a session by name, or nowhere. A new schedule without `--to` sends no prompt. |
| `--skipper NAME` | With `--to skipper`: `Admiral` (default), a project or `fleet:NAME`. Use `project:NAME` or `fleet:NAME` when both have the name. |
| `--text TEXT` | Writes TEXT to the prompt file. `-` reads from stdin. |
| `--type TYPE` | With `--to type`: the task type. It also needs `--project`. |
| `--project PROJECT` | The project folder for the command and the new session. |
| `--pane NAME` | With `--to pane`: the session's name. |
| `--command CMD` | A command that runs first, in the project folder or your home folder. Its output is the run's result. |
| `--timeout SECS` | The command's time limit. The default is 600. |
| `--gate always\|on-fail\|on-output` | When the prompt goes after the command: always (default), only if the command fails, or only if it prints something. |

From a shell outside Skiff, add `--person`, as with `skiff ledger`.

Admiral looks at the backlog at 02:00 each day:

```
skiff schedule add backlog-sweep --every day --at 02:00 --to skipper \
  --text "Look at the backlog, pick the features you can take, and work on them."
```

The Harbor fleet Skipper writes release notes each Monday and Thursday:

```
skiff schedule add release-notes --every week --on mon,thu --at 09:00 \
  --to skipper --skipper fleet:Harbor \
  --text "Write the release notes from the pull requests merged since the last tag."
```
