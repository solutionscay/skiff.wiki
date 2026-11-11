A schedule runs work at set times: a command, an agent step, or both. `skiffd` starts each run, also while the app is closed. Each run is a row in the [ledger](Skiff-agent#the-ledger).

## What a schedule is

A schedule has a name, a time (**When**), an optional command and an optional agent step.

- **Command.** `skiffd` runs it in the project folder, with the login shell's environment that panes use. No agent takes part. The whole output is the run's result.
- **Agent step.** A prompt goes to an agent. When a command ran first, the prompt also names how the command ended and a file with the end of its output, at most 16 KB.

The **gate** decides if the agent step runs after the command:

| Gate | The agent step runs |
|---|---|
| `always` | After each run of the command. This is the default. |
| `on-fail` | Only when the command exits with a code other than 0. |
| `on-output` | Only when the command prints something. |

So a command, which uses no tokens, can decide if an agent starts.

The agent step goes to one of three targets:

| Target | What happens |
|---|---|
| Task type | Skiff starts a new session of the [task type](Skiff-agent#task-types) in the project's folder. Each run starts a new session. |
| Pane | Skiff sends the prompt to a session with that name. The session keeps its conversation. |
| Skipper | Skiff hands the prompt to Admiral, or to a project's Skipper as a hand-off. Skiff starts the Skipper first if it does not run. |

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

- The intervals are 5, 10, 15, 20 and 30 minutes, and 1, 2, 3, 4, 6, 8 and 12 hours. Each one divides the hour or the day evenly.
- An interval runs all day, or between two whole hours. No run starts at the end hour.
- The day of the month is 1 to 28, so that each month has that day.
- Custom takes any 5-field cron line, and `@hourly`, `@daily`, `@weekly` and `@monthly`.

## Runs

- **One open run.** A schedule has one open run at most. When a run is still pending or working at the next time, Skiff skips that time and counts the skip.
- **Missed runs.** When the computer sleeps, or `skiffd` does not run, at a run's time, that run does not happen. Skiff does not run it later. The schedule waits for its next time.
- **A busy pane.** When the pane is working or waits for the person, the run stays pending. Skiff sends it again every 30 seconds until the pane is idle.
- **Time limit.** The command stops after its time limit: 600 seconds by default. The agent work has no time limit.
- **The run row.** The run is a task row with the schedule's name as its title. Its result has the command and its output. The agent step is a row under the run. The run row says how the command ended, such as `exit 101`.
- **A gate that says no.** The run ends `done` with the outcome `succeeded` and no row under it.
- **A missing target.** When the pane, the project or the task type no longer exists, the run fails with that reason. The schedule stays active.

`skiffd` checks for due schedules every 30 seconds. It runs `skiff schedule tick` with the `skiff` CLI that is in the same folder as `skiffd`. When that folder has no `skiff`, no schedule runs. `SKIFF_SCHEDULES=0` stops the checks.

A schedule belongs to the computer that runs it. With the app on a [Host](Hosts), the Host's `skiffd` runs the Host's schedules.

## The Ledger panel

The Ledger panel has two tabs: **Tasks** and **Schedules**. Each tab shows its count. The project filter applies to both tabs. The Tasks tab does not show the run rows. It shows an agent step until its run closes.

The Schedules tab shows each schedule in two lines:

| Line 1 | Line 2 |
|---|---|
| A dot for the last run, the name, the next run, the last outcome | The When words, the project and the target |

The dot is grey for succeeded, blue for running, red for failed, and hollow for no run yet or skipped. A paused schedule shows dim, with "paused" in place of the next run.

A click or Enter opens the schedule's runs, newest first. A click on a run opens its result. A click on an agent step opens its pane while it runs, and its result after that. ← or Esc goes back to the list. The tab changes nothing.

## Settings › Schedules

Settings › Schedules is a page of the Host. It lists each schedule with its state, name, When, target, next run and last run.

| Action | Result |
|---|---|
| **Add…** | Open the edit page for a new schedule. |
| **Run now** | Start a run now. It is off while a run is open. |
| **Pause** / **Resume** | Stop the runs, or start them again from the next time. |
| **Edit** | Open the edit page. |
| **−** | Delete the schedule. Skiff asks first. The runs stay in the ledger. |

The edit page has three bands:

| Band | Row | Content |
|---|---|---|
| When | Name | The schedule's name. |
| When | When | A sentence, such as "Every week on Mon, Thu at 09:00". The end column shows the next 3 runs. |
| Command | Command | The command. The end column sets its project folder. Empty: no command. |
| Command | Time limit (s) | The command's time limit. |
| Agent step | Agent | A sentence: the gate, the target, then the task type, the pane or the Skipper. A task type also has its project. |
| Agent step | Prompt | The prompt. It shows when the agent step has a target. |

In a sentence, each value with a faint underline is a picker. A click opens its menu. The first picker of When sets the rest of the sentence. The days menu stays open while you select days. Type the time as HH:MM. A bad time gets a red underline and an error line in the end column. Custom shows the cron line as a text field.

Each field saves when you leave it. A new schedule saves when its name and its When are valid. Each change runs `skiff schedule` on the Host.

## Commands

| Command | Description |
|---|---|
| `skiff schedule add NAME WHEN [options]` | Add a schedule. |
| `skiff schedule edit NAME [--name NEW] [options]` | Change a schedule. Only the given flags change. An empty value clears a text field. |
| `skiff schedule ls [--json]` | List the schedules with When, target, next run and last run. |
| `skiff schedule show NAME [--json]` | Show a schedule and its last 20 runs, newest first. |
| `skiff schedule rm NAME` | Delete a schedule. Its runs stay in the ledger. |
| `skiff schedule pause NAME` | Stop the runs. |
| `skiff schedule resume NAME` | Start the runs again from the next time. |
| `skiff schedule run-now NAME` | Start a run now. Refused while a run is open. |

`WHEN` is one of these:

| When | Flags |
|---|---|
| Every day | `--every day --at 02:00` |
| Weekdays | `--every weekday --at 08:00` |
| Every week | `--every week --on mon,thu --at 09:00` |
| Every month | `--every month --day 1 --at 06:00` |
| An interval | `--every 30m --between 09:00-18:00 --on mon-fri`. Also `--every 2h`. With no `--between`, it runs all day. With no `--on`, it runs every day. |
| Custom | `--cron "0 9 1,15 * *"` |

The other options:

| Option | Description |
|---|---|
| `--command CMD` | The command. It runs in the project folder, or in the home folder when the schedule has no project. |
| `--timeout SECS` | The command's time limit. The default is 600. |
| `--gate always\|on-fail\|on-output` | When the agent step runs after the command. |
| `--to type\|pane\|skipper\|none` | The agent step's target. |
| `--type TYPE` | With `--to type`: the task type. It also needs `--project`. |
| `--project PROJECT` | The project folder for the command and for a new session. |
| `--pane NAME` | With `--to pane`: the session's name. |
| `--skipper SCOPE` | With `--to skipper`: `grand` for Admiral, or a project. The default is `grand`. |
| `--text TEXT` | The prompt. `-` reads it from stdin. |

From a shell outside Skiff, add `--person`, as with `skiff ledger`.

Example: a backlog sweep at 02:00 each day.

```
skiff schedule add backlog-sweep --every day --at 02:00 --to skipper \
  --text "Look at the backlog, pick the features you can take, and work on them."
```

Example: run the tests each night, and start an agent only when they fail.

```
skiff schedule add nightly-tests --every day --at 01:30 --project api \
  --command "cargo test --workspace" --gate on-fail --to type --type fix \
  --text "The nightly tests failed. Find the cause and fix it."
```
