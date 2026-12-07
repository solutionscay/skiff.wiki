# Skiff CLI

`skiff` is the command-line client for one Host's `skiffd`. It controls the
sessions and groups of the socket that it reaches. Run `skiff` on the Host that
owns the sessions, or use `skiff attach --host`. See [Hosts](Hosts).

## Install

`skiff` ships with the app and updates with it.

- The `.deb` and `.rpm` packages install it to `/usr/bin`.
- The AppImage copies it to `~/.local/bin` when it starts.
- The macOS app links it into `/usr/local/bin`, or `/opt/homebrew/bin` when it can write there. Otherwise, run Help › Install skiff command… once. That command asks for an administrator password and links `/usr/local/bin`.

To build it from a checkout, run `cargo install --path crates/skiff-cli`.

Every build uses the same daemon. See [skiffd › Files and paths](skiffd#files-and-paths).

Run `skiff status` first. If `skiffd` does not run, open Skiff. See [Daemon commands](#daemon-commands).

## Session names

Most session commands accept a full session ID, a unique ID prefix, or the name in the sidebar. Use the full ID in scripts, because names can change.

`NAME Skipper` selects the running Skipper of the project or fleet `NAME`. For a project in a fleet, it can select the fleet Skipper. A session that only has that name does not match.

Inside a Skiff terminal, `.` means the current session. For a group argument, `.` means the group that contains the current session.

`skiffd` sets two variables in every terminal that it starts:

| Variable | Value |
|---|---|
| `SKIFF_SESSION` | The terminal's session ID. |
| `SKIFF_SOCKET` | The socket of the daemon that started the terminal. |

`skiffd` also puts the folder of its own binary first on `PATH`. In a pane, `skiff` is then the CLI that ships with the daemon.

## Terminal commands

| Command | Description |
|---|---|
| `skiff ls [--json]` | List sessions. STATE also shows what a program reports about itself (OSC 7501), for example `waiting (permission)`, `idle (failed)` or `working 40%`. `working (no output)` means 5 minutes without output. `--json` adds `program_status` and `waiting_cause`. |
| `skiff new [--name NAME] [--cwd DIR]` | Start a shell session and print its ID. From a Skipper, `new` needs `--name`. Without it, the command exits 2 and starts nothing. |
| `skiff new -- CMD [ARGS...]` | Start a program in a terminal. |
| `skiff new --agent ID [--model MODEL]` | Start an installed agent. `skiff agents` lists the IDs. A custom agent, `opencode` and `hermes` refuse `--model`: put the model in the command. |
| `skiff new --type TYPE [--model MODEL]` | Start a [task type](Skiff-agent#task-types): its agent, model and instruction file. Without `--name`, the session takes the type's name (`review`, then `review 2`). `--model` replaces the type's model. `gemini`, `hermes` and custom agents cannot take an instruction file that has text. |
| `skiff new ... --role ROLE` | Set the role: `agent`, `task`, `server` or `shell`. The default is `agent` with `--agent` or `--type`, else `shell`. |
| `skiff new ... --group GROUP [--split SIDE]` | Put the new session in a group. Without `--cwd`, it starts in the group's folder. A full group refuses, and nothing starts. |
| `skiff new ... --json` | Print the new session as JSON. |
| `skiff send SESSION TEXT [--enter] [--raw] [--shell]` | Type text into a terminal. `--enter` presses Enter after the text. Without `--raw`, the text goes as a paste. `--raw` sends the bytes as they are, with no screen check. See [Send](#send). |
| `skiff send SESSION - --enter < FILE` | Send standard input. Put text that starts with `-` after `--`. |
| `skiff peek SESSION [-n LINES]` | Print the screen. `-n` prints the last lines of history and screen. For a known agent, `peek` omits gray suggestion text in the input box. |
| `skiff attach SESSION [--host HOST]` | Run a session in this terminal. See [Attach and detach](#attach-and-detach). |
| `skiff rename SESSION NAME` | Set the session name. An empty name clears it. |
| `skiff seen SESSION` | Clear the unread state. |
| `skiff unblock SESSION` | End a wait that a send set. See [Unblock](#unblock). |
| `skiff wait SESSION... --for STATE [--any] [--timeout SECONDS]` | Wait for `idle`, `waiting`, `done`, `any-not-working` or `turn`. See [Wait](#wait). |
| `skiff events [SESSION...] [--json] [--timeout SECONDS] [--until KIND[,KIND]]` | Print one line for each change. See [Events](#events). |
| `skiff kill SESSION... [--force]` | Stop sessions and remove them. See [Kill](#kill). |

### Send

`skiff send` checks the session before it types. A refusal types nothing.

| Exit | Meaning |
|---|---|
| 0 | Sent and confirmed. |
| 1 | Error, for example no such session. |
| 3 | The session waits for a person. The message gives the [cause](#waiting-causes). No flag overrides this. |
| 4 | A turn is open in the session. |
| 5 | A shell, or a program that Skiff cannot identify, is in front. `--shell` sends anyway. A custom agent, and a program from `skiff new -- CMD`, also need `--shell`. |
| 6 | The session is done. |
| 7 | The session is your own. |
| 8 | Enter not confirmed. No turn started within 10 seconds, or the pane changed after the paste. The text can be in the input box. |
| 9 | The session took input after the check. Nothing was typed. |
| 11 | Paste not confirmed. The screen did not show the text within 5 seconds. Enter was not pressed. |

To a known agent, `send` first pastes the text and reads the screen until the text shows. With `--enter`, it then presses Enter and waits for a turn to start. It never presses Enter a second time. After exit 8 or 11, the pane usually goes to `waiting` and Skiff shows a desktop notification. Read the pane with `skiff peek`. Then run `skiff unblock`.

### Wait

| Exit | Meaning |
|---|---|
| 0 | Every session reached the state. |
| 1 | Timeout or error. |
| 2 | A session ended or was removed first, or a name matches no session. |
| 3 | A session waits for a person. This does not apply to `--for waiting`. |
| 4 | With `--for turn`, a turn ended in an error. |

- `--any` stops when one session reaches the state, and prints its ID, name and state.
- `--for turn` waits for a turn to end with a result to read. A session with an unread, ended turn counts at once.
- In a Skiff terminal, or when standard output is not a terminal, the default timeout is 45 seconds. The maximum is 60 seconds.
- `idle` means that the terminal is quiet. Read the screen with `skiff peek` before you decide that an agent is done.
- A terminal becomes `done` only when its shell exits.

### Events

`skiff events` prints a line for each state change, exit (`exit CODE`), removal (`removed`), program report (`status`) and turn end (`turn ended`). It prints no screen text. Without a session, it follows all sessions, also new ones. With `--json`, each line is an object with the key `event`: `state`, `exit`, `removed`, `status` or `turn`.

`--until KIND[,KIND]` stops at the first `turn`, `exit`, `removed`, `blocked` or `waiting` line. Only changes after the start count.

The command also stops when its standard output closes.

| Exit | Without `--until` | With `--until` |
|---|---|---|
| 0 | Timeout, all named sessions removed, or output closed. | A line matched, or output closed. |
| 1 | Error. | Error, or timeout. |
| 2 | A name matches no session. | A name matches no session, or all named sessions were removed. |

### Event log

`skiffd` keeps session and task events on disk. Use these forms to read them:

| Command | Description |
|---|---|
| `skiff events --sub NAME` | Follow the log under a name. `skiffd` keeps your place, and a later run continues there. |
| `skiff events --from SEQ` | Follow the log from after this number. |

`--kind KIND[,KIND]` selects the kinds: `daemon.started`, `daemon.reloaded`, `log.gap`, `session.created`, `session.restored`, `session.exited`, `session.removed`, `turn.ended`, `wait.began`, `wait.ended`, `task.changed`. `--json` and `--timeout` also apply. After a `log.gap` or `reset` line, events are missing: read the current state again.

### Kill

`skiff kill` refuses a session that has an open ledger task (`pending`, `sent`, `blocked` or `interrupted`). It names the task and stops none of the sessions. Close the task with `skiff ledger update UID --state done`, or add `--force`.

In a terminal, `kill` asks y/N for each Skipper in the list.

| Exit | Meaning |
|---|---|
| 0 | Stopped. |
| 1 | Error, or you answered no. |
| 10 | A session has an open task. Nothing was stopped. |

### Unblock

`skiff unblock SESSION` ends a wait that has a `send not confirmed` cause. It types nothing. Read the pane with `skiff peek` first, because the text can be in the input box. Your next input in the pane also ends such a wait.

A ledger task sent to the pane stays `blocked`. Send it again with `skiff ledger send UID --enter`. A wait with a different cause stays, and a person answers it in the pane.

| Exit | Meaning |
|---|---|
| 0 | The wait ended, or the session does not wait. |
| 1 | Error, or a `skiffd` without unblock. Run `skiff daemon reload`. |
| 3 | The session waits for a different cause. Nothing changed. |

### Waiting causes

`skiff wait` and `skiff send` print the cause with exit 3. `skiff ls --json` shows it as `waiting_cause`.

| Cause | Meaning |
|---|---|
| `bell` | The program rang the bell. |
| `prompt` | A prompt on screen asks for an answer. |
| `title` | The terminal title asks for an action. |
| `report` | The program reported that it is blocked (OSC 7501). |
| `send not confirmed: enter` | `send` exit 8. |
| `send not confirmed: paste (the input box changed)` or `(nothing showed)` | `send` exit 11. The text in parentheses tells what the screen showed. |

## Attach and detach

`skiff attach SESSION` runs a session in this terminal. It needs a terminal on standard input and output. Press `Ctrl+\` to detach. The session continues.

`--host HOST` attaches to a session on a remote Host from Settings › Hosts. `HOST` is its name, ID or ssh destination. Open the Host in the app once first. A file that you paste goes to the Host, and the session gets the Host path.

### Detach hint

At the start, `attach` shows this line on the bottom row for 3 seconds:

```
attached to NAME (ID). Ctrl-\ detaches.
```

### Terminal size

While you are attached, the session and its pane in the app take the size of this terminal. When you detach, or the connection drops, the pane gets its earlier size. If a different client sized the pane after you, the pane keeps that size.

### Ctrl+C guard

A second `Ctrl+C` within 2 seconds is held back, so that a double press does not stop the agent. The bottom row shows:

```
Ctrl-C held back. Ctrl-\ detaches. Press Ctrl-C again to send it.
```

The next `Ctrl+C` goes through.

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
| `skiff status [--json]` | Show this `skiff` (version and path) and the daemon (version, protocol, process ID, reload support, socket). Also show the event log, the watcher and open Skipper notices. |
| `skiff daemon reload [--binary PATH]` | Move `skiffd` onto a new binary. Every session keeps its process, screen and scrollback. |
| `skiff daemon stop` | Save the workspace, end every session and stop `skiffd`. |

`status` warns about these conditions:

- Another `skiff` comes first on `PATH`, or no `skiff` is on it.
- `skiffd` is not the version that this `skiff` was built for.
- A Skipper instruction file is edited and its template changed.
- The disk that holds the ledger has less than 32 MiB free.

| `status` exit | Meaning |
|---|---|
| 0 | No fault. |
| 1 | No daemon answers, or an error. |
| 3 | Something is stuck, for example no watcher runs for a Skipper, a notice is not delivered, or the event log does not write. |

`status --json` prints one object and no warnings. It exits 0, or 1 when no daemon answers.

`skiffd` ignores SIGTERM and SIGINT from a process in its own sessions. From a pane, use `skiff daemon stop`.

## Daemon version check

Most commands check the daemon first. If `skiffd` has another protocol, the command exits 1 and does nothing. The message names the `skiff` that matches the daemon. Use that `skiff`, or run `skiff daemon reload`. If only the version is different, the command prints one warning and continues.

These commands do not do the check: `status`, `daemon`, `projects`, `projects add`, `theme ls`, `theme app`, `theme project`, `open-with`, `skill`, `skipper template` and `skipper takeover`.

## Skiff agent commands

The Skiff agent (Admiral) sends tasks to other sessions and records them in a ledger. See [Skiff agent](Skiff-agent).

| Command | Description |
|---|---|
| `skiff skipper` | Attach to the Skiff agent. If it does not run, start it first. Press `Ctrl+\` to detach. The agent keeps running. |
| `skiff skipper --no-attach` | Find or start the Skiff agent, then print its session ID. |
| `skiff skipper --project PROJECT` | Attach to the [project Skipper](Skiff-agent#project-skippers). Start it first if it does not run. Refused when the project's fleet has a fleet Skipper. |
| `skiff skipper --fleet FLEET [--yes]` | Attach to the [fleet Skipper](Skiff-agent#fleet-skippers). Start it first if it does not run. If project Skippers run in the fleet, the command asks before the fleet Skipper takes them over. `--yes` does not ask. |
| `skiff skipper takeover --project PROJECT` or `--fleet FLEET` | Admiral takes over that Skipper. All its ledger rows become Admiral's, and open hand-offs to it close. An idle Skipper ends now. A busy one ends at its next idle. Run it from Admiral's pane or a shell pane. |
| `skiff skipper --move-to PATH [--dry-run]` | Move the Skiff agent's folder to a new or empty folder. Refused while ledger work is open or an agent session works. The Skipper sessions end. The command asks first, so it needs a terminal. `--dry-run` only checks. See [The folder](Skiff-agent#the-folder). |
| `skiff skipper template ls` | List each Skipper instruction file with its scope and status: `none`, `template`, `edited` or `edited-template-changed`. |
| `skiff skipper template diff SCOPE` | Show how a file differs from its template. `-` lines are the file, `+` lines the template. The command changes nothing. |
| `skiff skipper template apply SCOPE` | Replace a file with its template. The old file goes to `<name>.bak`. `SCOPE` is `agents`, `project:NAME` or `fleet:NAME`. |
| `skiff watch SESSION [--no-notify]` | Follow the open ledger tasks for the Skiff agent in `SESSION`. Skiff starts it for you. |
| `skiff inbox [--wait [SECONDS]]` | In a Skipper session, print its open notices and mark them delivered. `--wait` waits for a notice, 45 seconds by default and 60 at most. Exit 1 when none comes. |
| `skiff inbox ack ID...` | Mark notices as processed. |

`skiff skipper` also does these steps as needed:

- It starts `skiffd` if no daemon runs.
- It sets up the folder and starts the configured agent.
- If the Skipper's pane shows only a shell, it starts the agent again.
- It starts `skiff watch` if no watcher runs.

It works from an SSH login. A logout does not stop the daemon or the watcher.

When `skiff skipper --project`, `--fleet` or `ledger handoff` finds a restarted Skipper, that Skipper's interrupted hand-offs go back to `pending`. Admiral gets a notice. Send each one again with `skiff ledger send UID --enter`.

### Ledger commands

| Command | Description |
|---|---|
| `skiff ledger add --pane PANE --task TEXT [options]` | Add a task and make its work folder. Print the row ID, uid, folder, result path and plan uid. `--task -` reads standard input. |
| `skiff ledger add --pane PANE --task TEXT --send [--enter] [--shell] [--replace]` | Add the task as `pending` and send it at once, as `ledger send` does. |
| `skiff ledger add --plan --task TEXT [options]` | Add a plan: a row with no pane that holds tasks. |
| `skiff ledger handoff SCOPE TASK [--title TEXT] [--parent ID] [--expect EVIDENCE] [--no-brief]` | Give a task to a project or fleet Skipper, and start it if none runs. `SCOPE` is a project or fleet name. For a name that is both, use `project:NAME` or `fleet:NAME`. `--no-brief` writes no `brief.md`. Exits with the code of `send`. |
| `skiff ledger send ID [--enter] [--shell] [--replace] [TEXT \| -]` | Send a `pending` or `interrupted` task to its pane, then mark it `sent`. |
| `skiff ledger update ID [options]` | Change a row. Only the given fields change. |
| `skiff ledger ls [--state STATE] [--all \| --closed \| --unreported] [--json]` | List open work: working first, then open, oldest first. A plan's tasks show under it. |
| `skiff ledger show ID [--json]` | Show one row, with the full task text and each attempt to deliver it. `--json` adds `deliveries`. |
| `skiff ledger brief ID [--json]` | Print the brief of a hand-off as of now. The command writes nothing. |
| `skiff ledger stale [--older-than AGE] [--json]` | List the work that stays open, and why. The default age is `7d`. The command closes nothing. |
| `skiff ledger report ID... \| --all` | Mark done tasks as told to the person. A plan's ID marks its done tasks. |
| `skiff ledger close ID...` | Close work on the person's word: a plan, or a task with no plan. Every task must be `done`. Work whose tasks are all done and reported closes by itself. |
| `skiff ledger reopen ID...` | Open closed work again, and keep it open until one of its tasks changes state. Use it for work that waits on the person. |
| `skiff ledger prune [--older-than AGE] [--yes] [--flush]` | Remove closed work older than `7d`, or `AGE`. Without `--yes`, only print what it removes. Work folders stay unless you add `--flush`, which removes them by the Disk use rule. |
| `skiff ledger rm ID [--flush]` | Remove one row now. Its work folder and result file stay. `--flush` also removes the folder by the Disk use rule. `rm` refuses a plan that has tasks. For complete work, use `close`, then `prune`. |
| `skiff ledger dir ID` | Print a row's work folder. A row with no folder exits 1 and names its result path. |

If the disk that holds the ledger is full, `skiff ledger` exits 13 and changes nothing.

### Ledger options

| Option | Command | Meaning |
|---|---|---|
| `--pane PANE` | `add`, `update` | The pane that has the task: an ID, a unique prefix, or a name. The pane must exist. |
| `--task TEXT` | `add`, `update` | The task text. |
| `--plan` | `add` | Make a plan. A plan has no pane. |
| `--parent ID` | `add`, `update`, `handoff` | The work the task joins: a plan, a task in a plan, or a task with no plan. A task with no plan gets a new plan around it. Closed work opens again. Give the row ID or uid. |
| `--title TEXT` | `add`, `update`, `handoff` | A short title for the Ledger panel, 3 to 6 words. The default comes from the task text. |
| `--type TYPE` | `add`, `update` | The task type, from `skiff agents`. Skiff stores it and never acts on it. |
| `--state STATE` | `add`, `update`, `ls` | `sent`, `pending`, `blocked`, or `done`. For `add`, a task defaults to `pending` and a plan to `sent`. `ls` also takes `interrupted` and `gone`. |
| `--all` | `ls` | Every row, closed work included. |
| `--closed` | `ls` | Only closed work. |
| `--unreported` | `ls` | Only done tasks not reported yet, under their plans. |
| `--json` | `ls`, `show`, `brief`, `stale` | Print JSON. `ls --json` adds `bucket` (`working`, `open` or `finished`), `closed_at` and `gone_at`. |
| `--person` | every `ledger` command | Say that a person, not an agent, runs the command from a shell outside Skiff. |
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

`ID` is the row number or the 8-character uid that `add` prints. Skiff does not use a row number or uid again.

`ls` and `show` can show these values:

- `interrupted`: the task's pane restarted after the send.
- `gone`: the pane no longer exists. `ls` sets such a task `done`.
- `elsewhere` in `LIVE`: the task went out on another daemon. `send` refuses it.

A plan with tasks shows `done` when every task is `done`, else `sent`. With `--json`, a task keeps its stored `state`, with `live` and `interrupted` beside it.

### Ledger send

`skiff ledger send` sends a `pending` or `interrupted` task whose pane exists. It also sends a `blocked` task again if the last send was not confirmed. With no text, it sends the task text and its result path. `-` reads the text from standard input.

It runs every [send check](#send) and exits with the same code:

| `send` exit | The task becomes |
|---|---|
| 0 | `sent` |
| 8 or 11 | `blocked` |
| a refusal | no change |

A pane works on one task. A send to a pane that holds another of your `sent` or `blocked` tasks exits 1 and sends nothing. Set that task `done` first, or add `--replace`. `add --send` also refuses, and adds no row. A hand-off and a schedule step hold no pane.

### Ledger owner

Each row belongs to Admiral, a project Skipper or a fleet Skipper. The commands that change a row refuse other agents. A shell pane in Skiff can change any row. A shell outside Skiff, such as an SSH login, needs `--person`. `ls`, `show`, `brief`, `stale` and `dir` work from anywhere. See [The owner](Skiff-agent#the-owner).

## Schedule commands

`skiff schedule add | edit | ls | show | rm | pause | resume | run-now` adds and changes schedules. See [Schedules › Commands](Schedules#commands).

## Configuration commands

| Command | Description |
|---|---|
| `skiff agents [--json]` | List known agents and whether each is installed and enabled, then the task types and the command that each one starts. `--json` adds `path`, where Skiff found the program, and `skip_approvals`, the flags that the Flags menu of Settings › Agents knows. |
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

OPENS IN tells what a selection does: `peek` runs the command in the peek, and `app` shows an Open button. `diff` always uses the peek and `image` always opens an app, so they refuse `--peek` and `--app`. `--peek` or `--app` alone keeps the command. A change applies to the next file or diff that the app opens. For `{path}` and `{target}` in a command, see [Open with](Open-with#what-a-diff-command-gets).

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

A terminal theme overrides its project theme. A project theme overrides the app theme. The app theme is in `client.toml`, a project theme is in `projects.toml`, and `skiffd` keeps terminal themes. The app shows a new project theme in a second or two.

## Socket selection

Add `--socket PATH` to any command to select a daemon socket. Without it, `skiff` uses `SKIFF_SOCKET`, then the normal socket. The normal socket is the same from the desktop and from an SSH login. Another socket has its own settings, workspace and ledger. See [skiffd › Files and paths](skiffd#files-and-paths).

## Examples

Start a Codex agent next to the current terminal:

```sh
skiff new --agent codex --group . --split right
```

Send a prompt and read the result:

```sh
skiff send SESSION "Review the current diff." --enter
skiff wait SESSION --for turn
skiff peek SESSION -n 80
```

## Agent skill

The [skiff-cli skill](https://github.com/solutionscay/skiff/tree/main/.agents/skills/skiff-cli) teaches any agent that reads skills to use the CLI. With it, you can ask an agent to "open a codex next to me" or "wait for the reviewer and summarize what it found".

Skiff gives the skill to Admiral and the Skippers in the Skiff agent's folder. It does not install the skill for other agents. To use it there, copy the `skiff-cli` folder into the agent's skills folder, such as `~/.claude/skills/` for Claude Code or `~/.codex/skills/` for Codex.

`skiff skill path` prints the path of the `SKILL.md` that this `skiff` keeps. It needs no daemon.
