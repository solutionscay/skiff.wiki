# Skiff CLI

`skiff` is the command-line client for one Host's `skiffd`. It controls the
sessions and groups owned by the socket it reaches. The desktop can select This
Mac or an SSH Host; run `skiff` on the Host that owns the sessions, or use the
desktop's remote attach command. See [Hosts](Hosts).

## Install

`skiff` ships with the app and updates with it.

- The `.deb` and `.rpm` packages install it to `/usr/bin`.
- The AppImage copies it to `~/.local/bin` when it starts.
- The macOS app links it into `/usr/local/bin`, or `/opt/homebrew/bin` when it can write there. Otherwise, run Help › Install skiff command… once. That command asks for an administrator password and links `/usr/local/bin`.

To build it from a checkout, run `cargo install --path crates/skiff-cli`.

Every build uses the same daemon. See [skiffd › Files and paths](skiffd#files-and-paths).

Run `skiff status` first. If it reports that `skiffd` is not running, open Skiff or start the daemon. Its first line shows the version and the path of the `skiff` you ran. It warns when another `skiff` comes first on `PATH`, or when the running `skiffd` is not the version this `skiff` was built for.

## Session names

Most session commands accept a full session ID, a unique ID prefix, or the name shown in the sidebar. Use a full ID in scripts. Names can change.

Inside a Skiff terminal, `.` means the current session. For commands that accept a group, `.` means the group that contains the current session.

`skiffd` sets two variables in every terminal it starts:

| Variable | Value |
|---|---|
| `SKIFF_SESSION` | The terminal's session ID. |
| `SKIFF_SOCKET` | The socket of the daemon that started the terminal, so `skiff` reaches that daemon. |

`skiffd` also puts the folder of its own binary first on `PATH`. In a pane, `skiff` is then the CLI that ships with the daemon.

## Terminal commands

| Command | Description |
|---|---|
| `skiff ls [--json]` | List sessions. STATE adds what a program reports about itself (OSC 7501): `waiting (permission)`, `waiting (question)` or `waiting (auth)`, `idle (done)` or `idle (failed)`, `working 40%`, and `working (no output)` after 5 minutes without output. `--json` adds `program_status` while the program reports, and `waiting_cause` while the session waits. See [Waiting causes](#waiting-causes). |
| `skiff new [--name NAME] [--cwd DIR]` | Start a shell session. From a Skipper, `new` needs `--name`. Without it, the command exits 2 and starts nothing. |
| `skiff new -- CMD [ARGS...]` | Start a program in a terminal. |
| `skiff new --agent ID [--name NAME] [--model MODEL]` | Start an installed agent. Use `skiff agents` to list IDs. `--model` adds the agent's model flag to its command. A custom agent, `opencode` and `hermes` take their model in the command, so they refuse `--model`: the command exits 1 and starts nothing. |
| `skiff new --type TYPE [--model MODEL] [--cwd DIR]` | Start a [task type](Skiff-agent#task-types): its agent, its model and its instruction file. Without `--name`, the session takes the type's name: `review`, then `review 2`. `--model` replaces the type's model. A type that has no row exits 1 and starts nothing. `gemini`, `hermes` and custom agents cannot take an instruction file, so `--type` with them exits 1 and starts nothing. An empty file counts as no file. |
| `skiff new ... --role ROLE` | Set the role of the session: `agent`, `task`, `server` or `shell`. The default is `agent` with `--agent` or `--type`, else `shell`. |
| `skiff new ... --group GROUP [--split SIDE]` | Put the new session in a group. Without `--cwd`, it starts in the group's folder. A full group refuses, and nothing starts. |
| `skiff new ... --json` | Print the new session as JSON. |
| `skiff send SESSION TEXT [--enter] [--raw] [--shell]` | Type text into a terminal. `--enter` sends Enter after the text. `--raw` sends the bytes as they are. Without it, each newline becomes Enter. With `--raw`, `send` does not read the screen and does not give exit 8 or 11. |
| `skiff send SESSION - --enter < FILE` | Send standard input to a terminal. |
| `skiff peek SESSION [-n LINES]` | Print the terminal screen. `-n` includes recent history. For a known agent, `peek` does not print gray suggestion text in the input box. |
| `skiff attach SESSION` | Run a session in this terminal. Press `Ctrl+\` to detach. |
| `skiff attach SESSION --host HOST` | Attach to a session on a remote Host from Settings › Hosts: its name, ID or ssh destination. Open the Host in the app once first. A file that you paste goes to the Host, and the session gets the Host path. See [Hosts](Hosts). |
| `skiff rename SESSION NAME` | Set the session name. An empty name clears it. |
| `skiff seen SESSION` | Clear the session unread state. |
| `skiff unblock SESSION` | End a wait that a send set (exit 8 or 11 of `send`). The command types nothing. See [Unblock](#unblock). |
| `skiff wait SESSION... --for STATE [--any] [--timeout SECONDS]` | Wait for `idle`, `waiting`, `done`, `any-not-working` or `turn`. |
| `skiff events [SESSION...] [--json] [--timeout SECONDS] [--until KIND[,KIND]]` | Print one line for each state change, exit, removal, change of what the program reports, and turn end. Without a session, it follows every session, also sessions that start later. |
| `skiff kill SESSION... [--force]` | Stop sessions and remove them. A session with an open ledger task (`pending`, `sent`, `blocked` or `interrupted`) is refused, from any Skipper. The command names each such session with the uid and the title of the task, and stops none of the sessions. Exit 10. Close the task with `skiff ledger update UID --state done`, or add `--force`. With a terminal, `kill` asks y/N for each Skipper in the list: Admiral, a project Skipper or a fleet Skipper. The question names the Skipper and counts its open ledger tasks. A no stops none of the sessions, and the command exits 1. Without a terminal, `kill` does not ask. |

`skiff send` checks the session before it types anything. A refusal types nothing.

| Exit | Meaning |
|---|---|
| 0 | Sent and confirmed. |
| 1 | Error, for example no such session. |
| 3 | The session is waiting for a person. The message gives the cause. See [Waiting causes](#waiting-causes). No flag overrides this. |
| 4 | The session is working, or a known agent shows its busy line ("esc to interrupt"). |
| 5 | A shell, or a program Skiff cannot identify, is in front. `--shell` sends anyway. A program started with `skiff new -- CMD`, or a custom agent, shows its launch shell, so a send to it needs `--shell`. |
| 6 | The session is done. |
| 7 | The session is your own (`SKIFF_SESSION`). |
| 8 | Send not confirmed: enter. Enter went to a known agent, but no turn started within 10 seconds. The text can be in its input box. |
| 9 | The session took input after the check. Nothing was typed. |
| 11 | Send not confirmed: paste. The agent's input box did not show the pasted text within 5 seconds. Enter was not pressed. The message tells what the screen showed: `(the input box changed)` or `(nothing showed)`. |

To a known agent, `send` types in two steps. First it pastes the text and reads the screen until the input box shows it. Then, with `--enter`, it presses Enter and waits for a turn to start. It never presses Enter a second time. A step that is not confirmed (exit 8 or 11) sets the pane to `waiting`, with the step as its cause, and shows a desktop notification. Read the pane with `skiff peek`, then end the wait with `skiff unblock`.

`send` types only if no key reached the session since its check, so text a person types at the same time is never mixed with it.

`skiff wait` exits with code 0 when every session reaches the selected state. It exits with code 1 on timeout, 2 if a session ends or is removed first, 3 if a session is waiting for a person, and 4 with `--for turn` when a turn ended in an error that the program reported. With `--any`, `wait` stops when one session reaches the state, and prints its ID, name and state. Then exit 2 means that every session ended first.

`--for turn` waits until each turn ends with a result to read: the program reported done or error (OSC 7501), or the pane's turn ended and is unread. A session whose turn already ended and is unread counts at once. With `--for idle`, `done`, `any-not-working` or `turn`, `wait` stops at once with exit 3 when any session is waiting. `--for waiting` is not changed.

`skiff events` prints these lines: a state change prints the new state, an exit prints `exit` and the code, and a closed session prints `removed`. A `status` line prints when what the program reports (OSC 7501) changes its state, what it waits for or its message. A `turn` line prints when a turn ends with a result to read. With `--json`, each line is one JSON object with the key `event`: `state`, `exit`, `removed`, `status` or `turn`. No output or screen text prints.

`--until KIND[,KIND]` prints the first line of one of those kinds, from any of the sessions, then exits 0. The kinds are `turn` (a `turn` line), `exit`, `removed`, `blocked` (a `status blocked` line) and `waiting` (a `waiting` state line). Only changes after the start count: a session that is already waiting or blocked prints nothing.

`skiff events` stops when its standard output closes, also when it has no line to write. Thus `| head -n1`, or a read loop that stops, ends it.

| Exit | Without `--until` | With `--until` |
|---|---|---|
| 0 | `--timeout` ended, every named session was removed, or standard output closed. | A line matched, or standard output closed. |
| 1 | Error. | Error, or `--timeout` ended first. |
| 2 | A name matches no session. | A name matches no session, or every named session was removed first. |

A wrong flag or argument exits with code 2 and prints the usage.

With `--for idle`, a known agent that is quiet but still shows its busy line does not count as idle. `wait` reads its screen again every 2 seconds until the line goes.

In a Skiff terminal (`SKIFF_SESSION` is set), or when standard output is not a terminal, `wait` stops after 45 seconds when you give no `--timeout`, and a longer `--timeout` is cut to 60 seconds. An agent's shell tool stops a call after about a minute.

`idle` means the terminal has been quiet for a short time. Read the screen with `skiff peek` before you treat an agent as complete. A program started in a terminal returns to an interactive shell when it exits, so it normally becomes `idle`. A terminal becomes `done` only when its shell exits.

### Unblock

`skiff unblock SESSION` ends a wait whose cause starts with `send not confirmed` (exit 8 or 11 of `send`). It types nothing into the pane, so it cannot answer a prompt or submit a draft. Read the pane with `skiff peek` first: the text can be in its input box. The session goes to the state that the program reports, or to `idle`. The person's next input in the pane also ends such a wait. A ledger task sent to the pane stays `blocked`. Send it again with `skiff ledger send UID --enter`.

A wait with another cause (a bell, a prompt, a title or a report) stays. A person answers it in the pane.

| Exit | Meaning |
|---|---|
| 0 | The wait ended, or the session is not waiting. |
| 1 | Error, or a `skiffd` without unblock. Run `skiff daemon reload`. Every session keeps running. |
| 3 | The session waits for another cause. Nothing changed. |

### Waiting causes

A session that waits has a cause. `skiffd` records it when the session goes to `waiting`. `skiff ls --json` shows it as `waiting_cause` while the session waits. A session that does not wait, or a daemon that is older than the field, has none.

| Cause | Meaning |
|---|---|
| `bell` | The program rang the bell. |
| `prompt` | A prompt on screen asks for an answer. |
| `title` | The title of the terminal asks for an action. |
| `report` | The program reported that it is blocked (OSC 7501). |
| `send not confirmed: paste (the input box changed)`, `send not confirmed: paste (nothing showed)` or `send not confirmed: enter` | A `skiff send` step was not confirmed (exit 11 or 8). `skiff unblock` ends this wait. See [Unblock](#unblock). |

`skiff wait` and `skiff send` print the cause with exit 3, for example `reviewer (3f2a9c1b) is waiting: it rang the bell. Check its pane in Skiff.` For a wait that a send set, the message names `skiff peek` and `skiff unblock`. `skiffd` also writes one log line when a session goes to `waiting`. It has the session ID, the program in front, the cause and a detail: the title, or the kind and message of the report.

## Attach and detach

`skiff attach SESSION` runs a session in this terminal. The session keeps running in `skiffd`. `attach` needs a terminal on standard input and standard output. `skiff skipper` attaches in the same way. See [Skiff agent commands](#skiff-agent-commands).

Press `Ctrl+\` to detach. The session continues.

### Detach hint

After the session's screen first draws, `attach` shows one line on the bottom row, in reverse video:

```
attached to NAME (ID). Ctrl-\ detaches.
```

`ID` is the first 8 characters of the session ID. After 3 seconds, `attach` gets a new screen from `skiffd`, and the redraw removes the line. The line does not go to the session.

### Terminal size

While you are attached, the session takes the size of this terminal. The pane in the app shows the same size. When this terminal changes size, the session changes with it.

`attach` records the pane's size before it starts. It sets that size again when the attach ends in one of these ways:

- You press `Ctrl+\`.
- `attach` gets SIGTERM, SIGHUP, SIGINT, or SIGQUIT. For example, you close the terminal or the SSH connection drops.
- An error stops `attach`.

`attach` does not set the size again in these cases:

- The session exits, or someone removes it.
- `skiffd` stops.
- The last size that `skiffd` reported is not a size that this `attach` set. Another client, such as the app, sized the pane, and the pane keeps that size.
- The size did not change.

### Ctrl+C guard

`Ctrl+C` goes to the session. A second `Ctrl+C` within 2 seconds of the last one that went through is held back, so a quick double press does not stop the agent. The bottom row then shows this line for 3 seconds:

```
Ctrl-C held back. Ctrl-\ detaches. Press Ctrl-C again to send it.
```

The next `Ctrl+C` goes through, at any time. After that, the count starts again. The guard also applies to `Ctrl+C` in the kitty keyboard protocol form.

## Group commands

A group is a named layout with up to four terminal panes. A terminal can belong to one group at a time.

| Command | Description |
|---|---|
| `skiff group ls [--json]` | List groups and their terminal layouts. `skiff g ls` is an alias. |
| `skiff group new [--name NAME] [SESSION...]` | Create a group and print its ID. Without `--name`, it takes its agents' names. From a Skipper, `group new` needs `--name`: without it, the command exits 2 and makes nothing. An empty group needs `--name`, and starts its sessions in `--cwd DIR` or the current folder. |
| `skiff group new SESSION... --dir row` | Create a side-by-side group. Use `--dir col` for a vertical layout. |
| `skiff group add GROUP SESSION [--split SIDE] [--of SESSION]` | Move a terminal into a group. |
| `skiff group rm GROUP SESSION` | Remove a terminal from a group. The terminal keeps running. |
| `skiff group rename GROUP NAME` | Rename a group. |
| `skiff group delete GROUP...` | Delete groups. Their terminals keep running. |

`skiff group add` and `skiff new --group` follow the group layout of the app: 2 side by side, then 1 and 2, then 2 by 2. A session fills an empty pane first. `--split` splits a pane in half on that side.

`SIDE` is `left`, `right`, `up`, or `down`. `--of SESSION` selects the pane to split. Adding a terminal to another group removes it from its previous group.

## Daemon commands

| Command | Description |
|---|---|
| `skiff status [--json]` | Show the version and path of this `skiff`, and the daemon version, protocol, process ID, reload support, socket path, and watcher. Warn on a `PATH` or version mismatch, and give the command that reloads the daemon. Warn about each Skipper instruction file that is edited while its template changed. `--json` prints one object and no warnings, and exits 1 when no daemon answers. |
| `skiff daemon reload [--binary PATH]` | Move `skiffd` onto a new binary. Every session keeps its process, screen, and scrollback. The command then checks that each session survived. |
| `skiff daemon stop` | Stop `skiffd`. It saves the workspace and ends every session. The command waits until the socket stops answering. |

`skiffd` ignores SIGTERM and SIGINT from a process in one of its own sessions, and logs the sender's process ID and command line. So a `pkill` or `kill` in a pane cannot stop the daemon that runs the pane. From a pane, use `skiff daemon stop`. A signal from outside the session tree, such as from systemd or a shell outside Skiff, stops the daemon as before.

## Skiff agent commands

The Skiff agent is one agent session in a folder of its own. It sends tasks to other sessions and records them in a ledger. See [Skiff agent](Skiff-agent) for the folder, the watcher, and the ledger.

| Command | Description |
|---|---|
| `skiff skipper` | Attach to the Skiff agent. If it does not run, start it first. Press `Ctrl+\` to detach. The agent keeps running. |
| `skiff skipper --no-attach` | Find or start the Skiff agent, then print its session ID. |
| `skiff skipper --project PROJECT` | Attach to the project Skipper of `PROJECT`. If it does not run, start it in the project's folder. Its first message names `AGENTS.md` and `SKIPPER.md`. Refused when the project's fleet has a fleet Skipper. |
| `skiff skipper --fleet FLEET [--yes]` | Attach to the fleet Skipper of `FLEET`. If it does not run, start it in `fleets/<fleet>/`. Its first message names `AGENTS.md` and `SKIPPER.md`. When project Skippers run in the fleet, the command names them and asks y/N; the fleet Skipper then takes them over. `--yes` does not ask. See [Skiff agent › Fleet Skippers](Skiff-agent#fleet-skippers). |
| `skiff skipper --move-to PATH [--dry-run]` | Move the Skiff agent's folder to `PATH`, as Settings › Disk use › Folder › Move… does. A relative `PATH` is resolved against this shell's folder. `PATH` must be new or empty. The folder moves whole: nothing stays at the old path. The command refuses while ledger work is open or an agent session works. The Skipper sessions end first, and Admiral starts a new conversation in the new folder. `--dry-run` runs the checks and changes nothing. The command asks before it moves the folder, so it needs a terminal. See [Skiff agent › The folder](Skiff-agent#the-folder). |
| `skiff skipper template ls` | List each Skipper instruction file with its scope and status: `none`, `template`, `edited` or `edited-template-changed`. |
| `skiff skipper template diff SCOPE` | Show how a file differs from its template. `-` lines are the file, `+` lines the template. The command changes nothing. |
| `skiff skipper template apply SCOPE` | Replace a file with its template. The old file goes to `<name>.bak`. `SCOPE` is `agents`, `project:NAME` or `fleet:NAME`. |
| `skiff watch SESSION [--no-notify]` | Follow the open tasks in the ledger for the Skiff agent in `SESSION`. Skiff starts it for you. |
| `skiff ledger add --pane PANE --task TEXT [options]` | Add a task and make its work folder. It prints the row ID, the uid, the folder and the result path. For a task in a plan, it also prints the plan's uid. |
| `skiff ledger add --pane PANE --task TEXT --send [--enter] [--shell] [--replace]` | Add the task as `pending` and send it at once, as `ledger send` does. |
| `skiff ledger handoff SCOPE TASK [--title TEXT] [--parent ID] [--expect EVIDENCE] [--no-brief]` | Give a task to a project Skipper or a fleet Skipper: add a hand-off row, start that Skipper if none runs, and send it the task. The command writes `brief.md` in the hand-off's folder, unless `--no-brief`. `SCOPE` is a project or a fleet. A name that is both is refused: use `project:NAME` or `fleet:NAME`. Exits with the code of `send`. See [Project Skippers](Skiff-agent#project-skippers) and [Fleet Skippers](Skiff-agent#fleet-skippers). |
| `skiff ledger send ID [--enter] [--shell] [--replace] [TEXT \| -]` | Send a `pending` or `interrupted` task to its pane, then mark it `sent`. |
| `skiff ledger add --plan --task TEXT [options]` | Add a plan: a row with no pane that holds tasks. |
| `skiff ledger update ID [options]` | Change a row. Only the given fields change. |
| `skiff ledger ls [--state STATE] [--all \| --closed \| --unreported] [--json]` | List the work that is not closed: working first, then open, oldest first. Each plan's tasks show under it. The task text shows on one line. |
| `skiff ledger show ID [--json]` | Show one row, with the full task text and each attempt to deliver it. `--json` adds `deliveries`. |
| `skiff ledger brief ID [--json]` | Print the brief of a hand-off as of now. The command writes nothing. |
| `skiff ledger stale [--older-than AGE] [--json]` | List the work that stays open, and why. The default age is `7d`. The command closes nothing. |
| `skiff ledger report ID... \| --all` | Mark done tasks as told to the person. A plan's ID marks its done tasks. |
| `skiff ledger close ID...` | Close work on the person's word: a plan, or a task with no plan. Every task must be `done`. Work whose tasks are all done and reported closes by itself. |
| `skiff ledger reopen ID...` | Open closed work again, and keep it open until one of its tasks changes state. Use it for work that waits on the person. |
| `skiff ledger prune [--older-than AGE] [--yes] [--flush]` | Remove closed work and its tasks. The default age is `7d`. Without `--yes`, print the rows and the size of their work folders, and change nothing. The work folders stay. `--flush` needs `--yes`. It also removes the folders that Settings › Disk use would flush. |
| `skiff ledger rm ID [--flush]` | Remove one row now. Its work folder and result file stay. `--flush` also removes the folder by the Disk use rule. For complete work, use `close`, then `prune`. |
| `skiff ledger dir ID` | Print a row's work folder. A row from before work folders has none: the command exits 1 and names its result path. |

`skiff skipper` reads `[skiff_agent]` in `projects.toml`. The command does these steps:

1. It connects to `skiffd`. If no daemon runs, it starts one, as the app does. A lock beside the socket lets only one `skiff skipper` start the daemon.
2. It finds the Skiff agent's session. `skiffd` marks that session, so the app and the CLI find the same one. Two calls at the same time start one session.
3. If no session runs, it sets up the folder and starts the configured agent and model with the configured name.
4. If the session is a bare shell, it starts the agent again. When Settings continues on restore, the agent continues its last conversation. Otherwise it starts a new one.
5. It starts `skiff watch` for the session, unless a watcher already runs for this daemon.
6. It attaches, unless you give `--no-attach`.

`skiff skipper` works from an SSH login. The daemon and the watcher that it starts do not belong to the login, so a logout does not stop them. See [Skiff agent](Skiff-agent#runs-apart-from-the-login).

When `skiff skipper --project`, `skiff skipper --fleet` or `skiff ledger handoff` finds or starts a Skipper, it recovers hand-offs that a restart interrupted. Each `sent` or `blocked` hand-off whose pane restarted goes to the new Skipper pane as `pending`. Admiral gets one `[watch]` line that names them. Send each again with `skiff ledger send UID --enter`.

A project or fleet Skipper cannot hand off. A hand-off to a project in a fleet with a running fleet Skipper is refused: hand off to the fleet.

## Schedule commands

`skiff schedule add | edit | ls | show | rm | pause | resume | run-now` adds and changes schedules. See [Schedules › Commands](Schedules#commands).

## Daemon version check

Most commands check the daemon first. If `skiffd` speaks another protocol, the command exits with code 1 and does nothing. The message gives the path of the `skiff` that matches the daemon. Use that `skiff`, or run `skiff daemon reload`. If only the version is different, the command prints one warning and continues. `status`, `daemon`, `projects`, `projects add`, `theme ls`, `theme app`, `theme project`, `open-with`, `skill` and `skipper template` do not do this check.

### Ledger options

| Option | Command | Meaning |
|---|---|---|
| `--pane PANE` | `add`, `update` | The pane that has the task: an ID, a unique prefix, or a name. The pane must exist. |
| `--task TEXT` | `add`, `update` | The task text. |
| `--plan` | `add` | Make a plan. A plan has no pane. |
| `--parent ID` | `add`, `update` | The work the task joins: a plan, a task in a plan, or a task with no plan. A task with no plan gets a new plan around it. Closed work opens again. Give the row ID or uid. |
| `--title TEXT` | `add`, `update` | A short title for the Ledger panel, 3 to 6 words. The default comes from the task text. |
| `--type TYPE` | `add`, `update` | The task type, from `skiff agents`. Skiff stores it and never acts on it. |
| `--state STATE` | `add`, `update`, `ls` | `sent`, `pending`, `blocked`, or `done`. For `add`, a task defaults to `pending` and a plan to `sent`. `ls` also takes `interrupted` and `gone`. |
| `--all` | `ls` | Every row, closed work included. |
| `--closed` | `ls` | Only closed work. |
| `--unreported` | `ls` | Only done tasks not reported yet, under their plans. |
| `--json` | `ls`, `show`, `brief`, `stale` | Print JSON. `ls --json` adds `bucket` (`working`, `open` or `finished`), `closed_at` and `gone_at`. |
| `--person` | every `ledger` command | From a shell outside Skiff: the caller is a person, not an agent. See [The owner](Skiff-agent#the-owner). |
| `--project NAME` | `add`, `update` | The default is the project that holds the pane's folder. |
| `--result PATH` | `add`, `update` | Where the child writes its result. The default is `result.md` in the row's work folder. |
| `--expect EVIDENCE` | `add`, `update`, `handoff` | The evidence the task should leave: `result` (its result file) or `commit`. `update --state done` checks it. |
| `--commit REF` | `update` | The commit the task leaves, for `--expect commit`. |
| `--outcome OUTCOME` | `update` | How the task ended: `succeeded`, `failed`, `interrupted` or `unobserved`. It sets the task `done`. With `--state done`, the default is `succeeded`, or `unobserved` when the expected evidence is missing. |
| `--ref TEXT` | `add`, `update` | Free text that names the work somewhere else, such as a URL or a ticket key. Skiff stores it and never reads it. |
| `--send` | `add` | Add the task as `pending` and send it. It cannot go with `--plan` or `--state`. |
| `--enter` | `add --send`, `send` | Press Enter after the text. |
| `--shell` | `add --send`, `send` | As `skiff send --shell`. |
| `--replace` | `add --send`, `send` | Close the `sent` or `blocked` task that holds the pane as `done`, outcome `interrupted`, and reported, after the new task is sent. |

`ID` is the row number or the 8-character uid that `add` prints. Skiff never gives a row number or a uid again, also after `rm`.

`ls` and `show` print `interrupted` in place of `sent` or `blocked` when the task's pane restarted after the send. `LIVE` stays `yes`. A restore runs a new shell under the old pane ID, so the task's process is gone.

They print `gone` when the task's pane no longer exists. `ls` sets such a task `done` first. `LIVE` is `no`. A task sent on another daemon shows `elsewhere` in `LIVE`, with its socket. It is never `gone` here, and `send` refuses it.

A plan with tasks shows `done` when every task is `done`, and `sent` while one is open. A plan with no task shows the state it was given. Neither `interrupted`, `gone`, nor a plan's state is stored. `--json` keeps the stored `state` of a task, with `live` and `interrupted` beside it.

### Ledger send

`skiff ledger send` sends only a `pending` task, or one that shows `interrupted`, whose pane exists. In other cases it exits with code 1 and sends nothing. With no text, it sends the task text and its result path on one line. `-` reads the text from standard input.

It runs every `skiff send` check and exits with the same code. Then it records the outcome:

| `send` exit | The task becomes |
|---|---|
| 0 | `sent`, with the pane's current program recorded |
| 8 | `blocked`: the text can be in the input box |
| any refusal | no change |

A pane works on one task. A send to a pane that holds another of your tasks, `sent` or `blocked`, exits 1, names that task and sends nothing. Set that task `done` first, or add `--replace`. `add --send` refuses in the same way and adds no row. A hand-off and a schedule step hold no pane.

`rm` refuses a plan that still has tasks. Remove the tasks first.

### Ledger owner

`add`, `send`, `update`, `report`, `close`, `reopen`, `prune` and `rm` refuse a caller that does not own the row: the Skiff agent's session that owns the ledger for Admiral's rows, the project Skipper for its project's rows, or the fleet Skipper for the rows of `fleet:<fleet>`. A fleet Skipper's `add --pane` and `update --pane` refuse a pane outside its fleet. A project Skipper that a fleet Skipper took over is refused. The refusal names the owner and its socket and exits with code 1. A shell pane in Skiff can change rows. A shell outside Skiff, such as an SSH login, needs `--person`. A project or fleet Skipper can also set the state and the result of a hand-off that it got. See [Skiff agent › The owner](Skiff-agent#the-owner).

## Configuration commands

| Command | Description |
|---|---|
| `skiff agents [--json]` | List known agents and whether each is installed and enabled, then the task types with the size of each instruction file and the command each one starts. `--json` adds `path`, where Skiff found the program, and `skip_approvals`, the flags that the Flags menu of Settings › Agents knows. |
| `skiff projects [--json]` | List the projects in `projects.toml`, closed projects too. KIND is `git` or `folder`. `--json` adds `kind`. This command does not need a running daemon. |
| `skiff projects add PATH [--name NAME] [--fleet FLEET] [--json]` | Add the Git repository that holds `PATH`. If `PATH` is in no repository, add the folder itself. A folder in a linked worktree adds the main worktree. A folder that is a project already exits 1. A closed project opens again with its own settings. |
| `skiff projects remove NAME [--end-sessions]` | Remove the project and its settings. The folder and its worktrees stay on disk. If sessions run in the project, the command names them and changes nothing. `--end-sessions` stops them first. `rm` is an alias. |

`projects add` and `projects remove` write `projects.toml`, as Add project and Remove do in the app. The app shows the change in one or two seconds.

## Open with commands

These commands read and set the rows of Settings › Open with. See [Open with](Open-with).

| Command | Description |
|---|---|
| `skiff open-with ls [--json]` | List each key, its command, and where it opens (OPENS IN). `--json` adds `opens`, and `program` for a key with a program under `[open.commands]`. |
| `skiff open-with set KEY [COMMAND] [--peek \| --app]` | Set a key's command line, where it opens, or both. An empty command is refused: use `clear`. |
| `skiff open-with clear KEY` | Clear a key: its command line and its program. The default applies. |

`KEY` is `diff`, `text`, `markdown`, `html` or `image`. Quote the command as one argument.

OPENS IN tells what a selection does. `peek` runs the command in the peek. `app` shows an Open button. An explicit open always runs the command. A `diff` command always starts in the peek and `image` always opens an app, so `set diff` and `set image` refuse `--peek` and `--app`. Each key has one setting, as in Settings › Open with. A program saved under `[open.commands.<key>]` shows as its words. `set KEY COMMAND` saves the command line under `[open]` and removes the program. `--peek` or `--app` alone changes where the key opens and keeps its command. In the `diff` command, `{target}` decides what it gets: with `{target}`, the Git target goes there; without it, the command gets the patch on standard input. In the other keys, the file goes at `{path}`, or at the end. A command that fails shows its error, and nothing runs in its place. See [Open with › What a diff command gets](Open-with#what-a-diff-command-gets). A change applies to the next file or diff that the app opens.

## Theme commands

`skiff theme ls [--json]` lists available built-in and imported themes. Use the theme ID, such as `builtin:ember`, in the commands below.

| Command | Description |
|---|---|
| `skiff theme app set THEME` | Set the app theme. |
| `skiff theme app clear` | Clear the app theme. The default applies. |
| `skiff theme project set PROJECT THEME` | Set a project's theme. |
| `skiff theme project clear PROJECT` | Clear a project's theme. The app theme applies. |
| `skiff theme session set SESSION THEME` | Set a terminal theme override. `terminal` is an alias for `session`. |
| `skiff theme session clear SESSION` | Clear a terminal theme override. The project or app theme applies. |

A terminal theme overrides its project theme. A project theme overrides the app theme. Theme commands that change app or project settings write `client.toml` (app theme) or `projects.toml` (project theme). Terminal overrides are saved by `skiffd`. The app applies a new app or project theme when its window gets focus.

## Socket selection

Use `--socket PATH` before any command to select a daemon socket. Without it, `skiff` uses `SKIFF_SOCKET`, then the normal `skiffd` socket path. A socket other than the normal one uses its own settings, workspace and ledger. See [skiffd › Files and paths](skiffd#files-and-paths).

The normal socket path is the same from the desktop and from an SSH login. On Linux, Skiff uses `$XDG_RUNTIME_DIR`. If that variable is not set, it uses `/run/user/<uid>` when that folder exists. On macOS, it uses the per-user temporary folder that the desktop gets as `$TMPDIR`. See [skiffd](skiffd#files-and-paths).

## Examples

Start a Codex agent next to the current terminal:

```sh
skiff new --agent codex --group . --split right
```

Send a prompt and read the result:

```sh
skiff send SESSION "Review the current diff." --enter
skiff wait SESSION --for idle --timeout 1800
skiff peek SESSION -n 80
```

## Agent skill

The [skiff-cli skill](https://github.com/solutionscay/skiff/tree/main/.agents/skills/skiff-cli) teaches any agent that reads skills to use the CLI. With it, you can ask an agent to "open a codex next to me" or "wait for the reviewer and summarize what it found".

Skiff gives the skill to Admiral and the Skippers in the Skiff agent's folder. It does not install the skill for other agents. To use it there, copy the `skiff-cli` folder into the agent's skills folder, such as `~/.claude/skills/` for Claude Code or `~/.codex/skills/` for Codex.

`skiff skill path` prints the path of the `SKILL.md` that this `skiff` keeps. It needs no daemon.
