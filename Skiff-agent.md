The Skiff agent is one agent session in a folder of its own. It sends tasks to sessions in your Skiff projects, follows them, and reports the results to you. It is the main Skipper. Its default name is Admiral. A project or a fleet can also have a Skipper of its own. See [Project Skippers](#project-skippers) and [Fleet Skippers](#fleet-skippers).

Its row is always at the top of the tree. No Skipper starts by itself. The first click on the row, or Ctrl+Shift+L, starts Admiral.

## Open it

- In the app, select its row above the projects, or press Ctrl+Shift+L. From Admiral's pane, Ctrl+Shift+L switches the side panel between the tree and the Skippers list.
- From any terminal, also an SSH login, run `skiff skipper`.

`skiff skipper` attaches to Admiral's session. It starts the session and `skiffd` if they do not run. Press `Ctrl+\` to detach. The agent keeps running. While you are attached, the session takes the size of your terminal. See [CLI](CLI#skiff-agent-commands).

If the session is a bare shell, an open starts the agent in it again. This also occurs after the agent crashed at start, and after you looked at the pane. A pane where you typed text and did not press Enter stays as it is. After a restore, with **Continue on restore** on, the agent continues its last conversation:

| Agent | Line |
|---|---|
| Claude Code, opencode, Grok, gemini, pi | `<command> --continue` |
| Codex | `codex resume --last`, then the flags of the command |
| Hermes | `<command> --resume latest --in .` |
| Kimi, or a custom agent | No continue line. A new conversation starts. |

## Settings › Skippers

The page is one table, with one row for each Skipper.

| Column | Content |
|---|---|
| Skipper | The face and the name. Click the face of a fleet or project Skipper to change it. This works for a remote Host too. This computer keeps that choice. Admiral wears the head of the Skiff mascot. See [Glossary › Skipper face](Glossary#screen-areas). |
| Agent | The agent. |
| Model | One word. Empty: the agent's default. A custom agent takes its model in its command. |
| Instructions | The state of the Skipper's file, **Edit** and **Reset…**. See [Instructions](#instructions). |

| Row | Content |
|---|---|
| Admiral | The name, agent, model and file of the main Skipper. A change of name also renames its session. |
| Continue on restore | The continue line and its switch. |
| all | Under **Project and fleet Skippers**. The name for all of them (default Skipper), and their default agent and model. The default agent is Same as Admiral. |
| Each fleet and project Skipper | Its own agent and model. A dim row follows the all row. Select an agent to give the row its own. **Same as all** removes it. If that agent is off or removed, the Skipper starts the all row's agent. |

A change of agent or model applies at the next start of the Skipper. A setting never starts or stops a Skipper.

The settings are under `[skiff_agent]` in the Host's `projects.toml`: `name`, `skipper_name`, `agent`, `model`, `continue_on_restore`, `project_agent`, `project_model`, `skippers_order`, `folder`, `cache_days` and `cache_max_mb`. `[skiff_agent.skippers]` holds the agent and model of each Skipper, by project name or `fleet:<fleet>`:

```toml
[skiff_agent.skippers]
gesher = { agent = "codex", model = "gpt-5.5" }
"fleet:Harbor" = { agent = "claude" }
```

## Settings › Agents

The page shows the agents of the Host in the window, one row for each.

| Column | Content |
|---|---|
| Switch | Offers the agent in the + menu. An agent that is not found stays off. |
| Agent | The name. |
| Program | Where the Host found the program. **Change…** or **Choose…** selects another. |
| Flags | **Ask for approvals** or **Skip approvals**, for claude, codex, gemini, grok and opencode. Other flags stay in `projects.toml`, and the row shows them. |
| Status | Installed or Not found, and what starts the agent. You cannot remove an agent that is in use. |

Every installed agent is on by default. After you change a switch, `[agents] enabled` in `projects.toml` holds the list.

**Skip approvals** adds the first flag below. Skiff also reads the other flags as Skip approvals. **Ask for approvals** removes them.

| Agent | Flags |
|---|---|
| claude | `--dangerously-skip-permissions`, `--permission-mode bypassPermissions` |
| codex | `--dangerously-bypass-approvals-and-sandbox`, `--yolo`, `--ask-for-approval never`, `-a never` |
| gemini | `--dangerously-skip-permissions`, `-dangerously-skip-permissions` |
| grok | `--always-approve`, `--yolo`, `--permission-mode bypassPermissions` |
| opencode | `--auto` |

- **Add agent…** adds a program as an agent. The file name is the agent's name, and you can rename it.
- **Restore defaults** shows when a default agent is gone.
- **Agent titles** and **Agent names** hold the words for the names of new agent sessions. They stay in this app, for every Host.

## Instructions

Each Skipper reads a file that you own. Skiff writes it from a template and never writes over your edit.

| Scope | File | Read by |
|---|---|---|
| Every Skipper | `AGENTS.md` | Admiral, from its folder. A project or fleet Skipper, on its first message. |
| A fleet | `fleets/<fleet>/SKIPPER.md` | The fleet Skipper |
| A project | `projects/<project>/SKIPPER.md` | The project Skipper |

Where `SKIPPER.md` and `AGENTS.md` differ, `SKIPPER.md` wins.

Each row in Settings › Skippers shows the status of its file:

| Status | Meaning |
|---|---|
| none | There is no file. |
| template | The file is what Skiff last wrote. |
| edited | You changed the file. |
| edited · template changed | You changed the file, and Skiff has a newer template. |

- **Edit** opens the file as Settings › Open with › Text files says. If there is no file, Skiff writes it from the template first.
- **Reset…** shows on an edited file. It writes the template again and keeps your file as `<name>.bak`. The next reset replaces the `.bak`.
- From a terminal, use `skiff skipper template ls`, `diff` and `apply`. `skiff status` warns about each file whose template changed. See [CLI](CLI#skiff-agent-commands).
- At the next start of a Skipper, a file with the status template gets the new template. A running Skipper reads its file again only at its next start.

## The folder

The default folder is `~/skiff-agent`. Skiff makes it when the app starts.

To move the folder:

1. Select **Move…** in Settings › Disk use › Folder.
2. Select **Choose…**, then a folder. The agent folder moves into it with its own name.

Or run `skiff skipper --move-to PATH`. `PATH` is the new path of the folder. Add `--dry-run` to run the checks only. The command asks first, so it needs a terminal.

- Skiff refuses the move while ledger work is open or an agent session works.
- The new path must be new or an empty folder.
- The move ends the Skipper sessions. Admiral then starts a new conversation.
- The folder moves whole. Nothing stays at the old path.

Skiff refuses these folders: the root, the home folder, the config folder and folders in it, a project and folders in or above it, a folder in a Git repository, an agent's own home (such as `~/.claude`, `~/.codex` or `~/.pi`) and a Hermes profile. A move also refuses a folder in or above the current agent folder.

Skiff writes only the parts that are missing. It keeps your edits.

| Path | Content |
|---|---|
| `AGENTS.md` | The instructions of Admiral, and the base for every Skipper. |
| `CLAUDE.md`, `GEMINI.md` | Links to `AGENTS.md`. |
| `.agents/skills/skiff-cli`, `.claude` | Links that give the agent the `skiff-cli` skill. |
| `results/` | The [work folders](#work-folders) of Admiral's rows. |
| `projects/<project>/`, `fleets/<fleet>/` | The `SKIPPER.md`, `results/` and `avatar.toml` of a project or fleet Skipper. |
| `cache/` | The [Images](Images) library. |
| `types/` | One instruction file for each [task type](#task-types). |
| `schedules/` | One prompt file for each [schedule](Schedules). |
| `ledger.db` | The task ledger. |
| `avatar.toml` | Admiral's face. |
| `.skiff-agent` | The marker that tells Skiff the folder belongs to the agent. |

## The Skippers list

**Tree | Skippers** at the top of the side panel switches between the tree and the list. Ctrl+Alt+Shift+S, View › Show Skippers, and Ctrl+Shift+L on Admiral's pane do the same.

Admiral is first. Then come the fleet and project Skippers that run. Drag a row to move it. Admiral stays first.

A row shows the face, agent, name and fleet of the Skipper. The second line shows its state and its newest open hand-off or task. The tooltip shows the time of the last output. The Skippers tab shows the number of Skippers that wait.

| Word | Meaning |
|---|---|
| Needs you | The Skipper waits for you. |
| Watcher failed | The watcher does not run or failed, and Skiff could not start it again. |
| Working | The Skipper works. |
| Waiting on N | The Skipper is idle, and N of its tasks are sent or pending. |
| Done | The Skipper ended its turn, and you did not read it. |
| Idle | The Skipper is idle. |
| Agent exited | The agent exited. A shell is left. |
| Not running | Admiral or a pinned Skipper does not run. |
| Offline | The Host of a pinned Skipper is not connected. |
| Connecting | Skiff connects to the Host of a pinned Skipper. |

Click a row, or press Enter, to open its pane. Ctrl+Shift+1 to 9 opens fleet or project Skipper 1 to 9. Hold Ctrl+Shift to see the numbers.

### Pinned Skippers

Right-click a Skipper in the list and click **Pin**. It moves to the **Pinned** section at the top. **Unpin** puts it back in its old place. The tree has no pins.

- The section stays at the top while the Host lists scroll. With many pins, its own rows scroll.
- It can hold Skippers of more than one [Host](Hosts). Each row then shows its Host. A click on a Skipper of another Host shows that Host and opens the pane.
- A click on a Skipper that does not run starts it. A click on one whose Host is disconnected connects the Host.
- Ctrl+Shift+1 to 9 counts the pinned Skippers first, then the list of the shown Host. Admiral has no number.
- Drag a row to move it in the section. Every row moves, Admiral too. The lists of the Hosts keep their own order.
- Pins stay on this computer. A new pin goes last. They follow **Rename fleet…**. Remove a Host in Settings and its pins go too.

## The ledger

The ledger is the agent's record of tasks. It is `ledger.db` in the agent's folder. `SKIFF_LEDGER` sets a different path. A socket other than the live one has its own ledger. The agent uses it only through `skiff ledger`. See [CLI](CLI#skiff-agent-commands) for the commands and options.

Each row has a row ID and an 8-character uid. Commands take either one. Skiff never uses one again.

| State | Meaning |
|---|---|
| `sent` | The task went to the pane. |
| `pending` | The task is not delivered yet. For example, the pane was working. |
| `blocked` | The pane needs you. A send sets it when Skiff cannot confirm the text or the turn. |
| `done` | The task is complete. |
| `interrupted` | The pane restarted after the send. You can send the task again. |
| `gone` | The session of an open task closed. Skiff sets the task `done` with the outcome `unobserved`. The Ledger panel shows "pane gone". |

A done task has an outcome: `succeeded`, `failed`, `interrupted` or `unobserved`. `unobserved` means that nobody saw how the task ended.

A task can name the evidence that it must leave: `--expect result` (its result file) or `--expect commit`. Name the commit with `update --commit REF`. `update --state done` checks that the evidence exists. If it is missing, the outcome is `unobserved`. The check does not show that the result is correct.

A plan is a row with no pane that groups tasks. Add a task to it with `--parent`. A plan with tasks shows `done` when every task is `done`.

Each change to a row is also a `task.changed` event. `skiff events --from 0 --kind task.changed` prints these events.

### Work

Work is a plan with its tasks, or a task with no plan. It is in one of three groups:

| Group | Meaning |
|---|---|
| Working | A task is `sent`, and its pane works or ended its turn. |
| Open | The work is not closed, and no agent is on it. |
| Finished | The work is closed. |

Skiff closes work when every task in it is closed. A task is closed when it is `done` and reported, `done` and flushed by a person, or its session closed. A hand-off with tasks stays open until its Skipper reports it or the Skipper's session closes. A plan with no task stays open. If a task closes with no report and did not succeed, Admiral gets a notice.

| Command | Effect |
|---|---|
| `skiff ledger ls` | Lists the work that is not closed. `--closed` lists closed work. `--all` lists every row. `--unreported` lists done tasks that nobody reported. |
| `skiff ledger report ID` | Marks a done task as told to you. A plan or hand-off ID also marks its done tasks. `--all` marks every done task. |
| `skiff ledger close ID` | Closes a plan, or a task with no plan. Every task in it must be `done`. |
| `skiff ledger reopen ID` | Opens closed work again. Use it for work that waits for you. The work can close again after one of its tasks changes. |
| `skiff ledger stale` | Lists the open work with no change for 7 days, and why. `--older-than` sets a different age. |
| `skiff ledger prune` | Removes work that was closed more than 7 days ago. `--older-than` sets a different age. Add `--yes` to remove the rows. Result files stay. |

### The owner

Each row has an owner: Admiral, a project Skipper (by project), or a fleet Skipper (`fleet:<fleet>`). Only the owner can change a row. A project or fleet Skipper can also set the state and result of a hand-off that it got. `ls` and `show` work from anywhere.

You can change any row from a shell pane in Skiff. From a shell outside Skiff, such as an SSH login, add `--person`.

### Sending a task

- To add and send a task in one step, run `skiff ledger add --pane PANE --task TEXT --send --enter`.
- To send a task that is `pending` or `interrupted`, run `skiff ledger send UID --enter`. The same command sends a `blocked` task again if its last send was not confirmed.

The task text goes with its result path. The send runs every `skiff send` check. See [CLI](CLI#ledger-send).

| Result | Task |
|---|---|
| Exit 0 | `sent` |
| Exit 8 (no turn started) or 11 (the paste did not show) | `blocked`. The pane needs you. The Skipper that owns the task, and Admiral, get a notice. Handle the pane, then send the task again. |
| A refusal | No change |

A pane works on one task. A send to a pane that holds another of your `sent` or `blocked` tasks sends nothing. Set that task `done` first, or add `--replace`. `--replace` sets the old task `done` and `interrupted`.

`skiff ledger show ID` lists each send attempt and its result. Skiff never sends a task again by itself.

`--ref` stores free text, such as a URL or a ticket key.

### Work folders

Each row has a work folder. Put everything for the task in it. The folder name is `<uid>-<slug>`, from the title or the task text. `skiff ledger dir ID` prints it.

| Row | Folder |
|---|---|
| A task with no plan, a plan, or a hand-off | `results/<uid>-<slug>/` |
| A task in a plan, or under a hand-off | `<uid>-<slug>/` in the folder of that plan or hand-off |
| A project Skipper's row, or a hand-off to a project | The same names in `projects/<project>/results/` |
| A fleet Skipper's row, or a hand-off to a fleet | The same names in `fleets/<fleet>/results/` |

The default result file is `result.md`, or `plan.md` for a plan. `rm` and `prune` keep the files. With `--flush`, they also remove the folders that [Disk use](#disk-use) can flush.

### Full disk

When the disk that holds the ledger is full, a `skiff ledger` command changes nothing and exits with code 13. With less than 32 MiB free, a command that writes prints a warning. `skiffd` and the watcher continue to run.

## The Ledger panel

The Ledger panel is at the right of a Skipper's pane. It shows while that pane is alone on screen, or is the left pane of its [Skipper split](#the-skipper-split). Focus mode keeps it. Maximize hides it.

- Admiral's panel shows all projects.
- A fleet Skipper's panel shows its fleet.
- A project Skipper's panel shows its project.

In an open workspace, the panel shows only the work of that workspace and work with no project. Click the scope button in its head to change between the workspace and **All work**.

The panel has two tabs: **Tasks** and **Schedules**. See [Schedules › The Ledger panel](Schedules#the-ledger-panel). The Tasks tab has these sections:

- **Working** has the work that an agent is on.
- **Open** has the other work that is not closed. Rows that need you come first, in amber.
- **Finished** has the last 100 pieces of closed work.

While rows need you, the head shows "N need you". Click it to go to the first row.

Click a row to open its pane or its result. A live pane opens in the Skipper split. The panel does not change the ledger.

| Key | Action |
|---|---|
| Ctrl+Shift+Right | From a Skipper's pane, move the keys to the panel. |
| Ctrl+Shift+Up/Down, or the arrows | Select a row. |
| Enter or Ctrl+Shift+Enter | Open the row. |
| Ctrl+Shift+Left or Esc | Move the keys back to the pane. |
| Ctrl+Alt+Shift+L | Fold the panel to a rail, or open it. The View menu, the palette and the Skiff agent's menu do the same. |

The rail shows the number of tasks that need you.

### The Skipper split

The Skipper split shows one child pane between a Skipper's pane and the Ledger panel. The children are:

- For a project Skipper, every live session of its project.
- For a fleet Skipper, every live session of the projects in its fleet.
- For Admiral, the live panes of its Ledger rows, then each live shell.

To open the split, do one of these:

- Click the split button on the Skipper's head. It shows the number of children, for example "◫ 4".
- Press Ctrl+Shift+PageDown (⌘+Shift+PageDown on macOS).
- Click a Ledger row with a live pane. The split shows that pane, also when it is not a child.

In the split:

- Ctrl+Shift+PageDown shows the next child. Ctrl+Shift+PageUp shows the previous child.
- Click the session title in the child's head to open the list of children. Type to filter it. Press Enter to show a child. Esc closes the list.
- Drag a pane's head or the divider to change the shape.
- A session that you drag or split into the split becomes the child.

To close the split, click × on the child's head, press Ctrl+Shift+W in the child's pane, or click the split button. The child session keeps running. Each Skipper keeps its own split while the app runs.

## The watcher

`skiff watch` follows the panes of the open tasks in the ledger. It tells the Skipper that owns each task what happened. You do not start it. It runs while a Skipper runs. It does not follow panes with no task.

The agent icon on a Skipper's row shows the watcher:

| Icon | Meaning |
|---|---|
| Teal, turns slowly | The agent is idle, and the watcher follows open tasks. With reduced motion, the icon does not turn. |
| Teal, still | The watcher runs. |
| Red, still | No watcher runs, or the watcher has a problem. The tooltip says which. |

| The task pane | Result |
|---|---|
| Waits for an approval or rings the bell | You get a notification. The Skipper gets nothing. |
| Ends a turn, or goes idle after a prompt | The Skipper gets a notice. |
| Is idle with a `pending` task | The Skipper gets a notice with the command that sends it. |
| Exits, restarts or is gone | The Skipper gets a notice. |

For the tasks of a plan, the Skipper gets one notice when every sent task ended. Tasks that are pending or that wait for you do not hold it, and the notice names them.

| Other event | Who gets a notice |
|---|---|
| A project or fleet Skipper with a hand-off waits for you | Admiral, and you get a notification |
| A project or fleet Skipper with a hand-off exits or restarts | Admiral. It tells you. It does not start the Skipper itself. |
| A project or fleet Skipper is idle with a `pending` hand-off | Admiral |
| Every task under a hand-off is `done` | The Skipper that got the hand-off, to write its result |
| A project or fleet Skipper reports a hand-off | Admiral, to read the result and tell you |
| The watcher starts, and done tasks have no report | Admiral |

### Notices

A notice reaches a Skipper as a `[watch]` message in its pane:

```
[watch] pane reviewer 3f2a9c1b is idle. Read it, then mark it seen. (notice 12)
```

Several notices go in one message, one bullet for each.

A notice has three states:

| State | Meaning |
|---|---|
| queued | The notice waits for the Skipper. |
| delivered | A `[watch]` message or `skiff inbox` gave it to the Skipper. |
| processed | The fact is no longer true, or the Skipper ran `skiff inbox ack ID`. |

In its own session, a Skipper can read its notices with `skiff inbox`. This works while it is busy or while you have a draft in its pane. `skiff inbox --wait [SECS]` waits for a notice.

A delivered notice that is not processed comes again under "Still open". This occurs 2, 4 and 8 minutes after the Skipper's turn ended. Then Skiff tells you, and the Skipper's pane shows that it needs you. The same occurs when a notice cannot be delivered for 10 minutes.

Notices stay through a restart of the watcher and a reload of `skiffd`. A Skipper that starts again gets its unprocessed notices and a list of its open work.

`skiff status` shows the notices of each Skipper. It exits with code 3 when something is stuck.

### Guarded wakes

The watcher types a message only when all of these are true:

- The Skipper is idle and has no open turn.
- An agent is in front. A shell holds the message.
- You have no draft in its pane.
- You did not type there in the last 5 seconds.

### Lifetime

- One watcher runs for each daemon. It continues after an app restart.
- `skiffd` starts the watcher again if it stops while a Skipper runs.
- It stops when no Skipper runs, or when `skiffd` does not come back within 10 minutes.
- Its log is beside the socket, for example `skiffd.watch.log`.
- When the watcher is missing or has failed, the app tries three times to bring it back. Then the row shows **Watcher failed**, and the row menu has **Restart watcher**.
- The Skiff agent's menu has **Start watcher** when no watcher runs, and **Open watch log** when no watcher runs or it has a problem.

## Project Skippers

A project Skipper is a Skipper for one project. It works in the project's folder and sends tasks through `skiff`.

To start one, select **Start project Skipper** in the project menu or in the session launch menu (the + on a worktree, or Ctrl+Shift+T). A hand-off from Admiral also starts one. While one runs, the project menu has **Open project Skipper** and **Stop project Skipper…**.

Its session name is `<project> Skipper`, for example `gesher Skipper`. It has no Rename. In the tree it is the first row of its project and reads "Skipper". In other places it reads "Skipper · gesher". `skiff send "gesher Skipper"` reaches it. If the project has no Skipper, this reaches the Skipper of its fleet.

Skiff knows a Skipper by its mark, not by its name. A session that you name `gesher Skipper` is a plain session.

Admiral gives it work with `skiff ledger handoff PROJECT TASK`:

1. Skiff adds a hand-off row, starts the Skipper if none runs, and sends it the task. A busy Skipper keeps the row `pending`.
2. The Skipper adds its own tasks with `--parent UID`.
3. It reports with `skiff ledger update UID --state done --result PATH`.

For a follow-up, add `--parent` with the earlier hand-off. A project Skipper cannot hand off.

`handoff` writes `brief.md` in the hand-off's folder, unless you add `--no-brief`. It shows the related rows and the open work of the scope. `skiff ledger brief UID` prints it.

After a restore, or after its agent exits, a project or fleet Skipper is a plain shell. When Skiff next finds or starts it, the agent starts in that shell again, and its open hand-offs become `pending` again. Admiral gets a notice with the command that sends them.

## Fleet Skippers

A fleet Skipper is a Skipper for all the projects of one fleet. It sends tasks to panes in those projects only. It does not hand off.

To start one, select **Start fleet Skipper** in the fleet menu. Open the menu with ⋯ on the fleet head, a right-click, or Ctrl+Shift+M. While one runs, the menu has **Open fleet Skipper** and **Stop fleet Skipper…**.

| Item | Value |
|---|---|
| Folder | `fleets/<fleet>/` in the Skiff agent's folder. The session starts there. |
| Row owner | `fleet:<fleet>` |
| Session name | `<fleet> Skipper`, for example `Harbor Skipper` |
| In the tree | The first row under its fleet head. It reads "Skipper". |
| In other places | "Skipper · Harbor" |

When a project joins or leaves the fleet, the fleet Skipper gets a notice. Open tasks in a project that left stay with the fleet Skipper.

Admiral gives it work with `skiff ledger handoff FLEET TASK`. If a project and a fleet have the same name, use `project:NAME` or `fleet:NAME`.

The fleet menu also has **Hide projects**. The fleet Skipper, the sessions that wait and the session on screen stay visible. The head shows the number of hidden sessions. To show the projects again, select **Show projects** or click the number.

### One Skipper per project

While a fleet Skipper runs, no project of its fleet has a project Skipper. The project menus have **Open fleet Skipper** instead.

| Action | Result |
|---|---|
| `skiff ledger handoff PROJECT` or `skiff skipper --project PROJECT` for a project in that fleet | Refused. Use the fleet. |
| `skiff ledger handoff FLEET` while project Skippers run and no fleet Skipper runs | Refused. Start the fleet Skipper first. |

### Takeover

A fleet Skipper takes over a project Skipper in these cases:

- You add or move its project into the fleet: **Add to fleet…**, **Move to fleet…**, or a drag.
- You select **Start fleet Skipper** in a fleet where project Skippers run.

A confirm names each project Skipper, its open tasks and its hand-offs. After you confirm:

- Its rows belong to the fleet Skipper.
- Open hand-offs to the project go to the fleet Skipper. Those that were `pending` or `blocked` are `pending`.
- The project Skipper ends when it is idle. The panes that it started keep running.
- The files in `projects/<project>/` stay.

If the takeover fails, do the same move again.

From a terminal, `skiff skipper --fleet FLEET` asks y/N. `--yes` does not ask.

### Admiral takes over a Skipper

Admiral can take over a project or fleet Skipper. Run this from Admiral's pane or from a shell pane:

```
skiff skipper takeover --project PROJECT
skiff skipper takeover --fleet FLEET
```

- All rows of that Skipper, open and closed, belong to Admiral.
- Open hand-offs to it close as done and reported. Admiral reports the tasks under them.
- Notices for those panes go to Admiral.
- An idle Skipper ends at once. A working or waiting one ends when it is next idle.

The command prints the open rows, their panes and the last screen lines of the Skipper. It also takes the rows of a Skipper that ended.

### Rename and remove

- **Rename fleet…** also renames the fleet Skipper, its folder and its rows.
- **Remove fleet…** asks first when the fleet Skipper runs, then stops it. Its rows stay with `fleet:<fleet>`.
- A fleet whose Skipper runs stays when a drag leaves one project in it.

## Task types

Settings › Task types sets the agent and the model that Admiral starts for each kind of task. Select **Add task type…** and enter a name. Use lowercase letters, digits and `-`.

Admiral selects the type and runs `skiff new --type TYPE --name NAME`. A [schedule](Schedules) can also start a session of a type. `skiff ledger add --type TYPE` records the type on a task.

| Column | Content |
|---|---|
| Type | The name. |
| Agent | An agent from Settings › Agents. |
| Model | Empty: the agent's default. A custom agent takes its model in its command. |
| Instructions | The size of the instruction file, or none, and **Edit**. |

The types are in the Host's `projects.toml`:

```toml
[skiff_agent.tasks]
review = { agent = "claude", model = "opus" }
fix = { agent = "codex" }
```

Each type can have an instruction file, `types/<type>.md` in the agent folder. Select **Edit** to write it. To remove the instructions, empty the file. A rename of the type renames the file. A remove of the type keeps the file.

The agent gets the file when the type starts. The file adds to the agent's own prompt. The project's `AGENTS.md` or `CLAUDE.md` still applies.

| Agent | How it gets the file |
|---|---|
| claude | `--append-system-prompt-file <file>` |
| codex | `-c developer_instructions=<text>`. 64 KiB maximum. |
| grok | `--rules <text>`. 64 KiB maximum. |
| opencode | The `instructions` list in `OPENCODE_CONFIG_CONTENT` |
| kimi | `--agent-file <wrapper>` |
| pi | `--append-system-prompt <file>` |
| gemini, hermes, custom agents | Not possible. `skiff new --type` starts nothing. Empty the file or change the agent. |

## Disk use

Settings › Disk use shows the Skiff agent's folder, **Auto flush**, **Session log**, and the folder as a tree with Name, Size, Can flush and State.

| State | Meaning |
|---|---|
| Protected | Skiff's own files, pinned images, files that Skiff cannot read, and a Git checkout that is dirty, ahead, without an upstream or unreadable. The work folder that holds such a checkout is also protected. |
| In use | A file in the folder of a live pane. A work folder whose task is not done, whose pane works, or with a change in the last 15 minutes. |
| Held | A file outside the work folders that changed in the last 24 hours. |
| Stale | All other files. A flush can remove them. |

A work folder flushes as one unit. Without the session list or the ledger, nothing is stale.

**Flush…** on a row shows what goes and what stays, then asks. A file that changes after this stays. A ledger row whose folder is gone shows "Result flushed". `AGENTS.md`, `SKIPPER.md` and the ledger stay.

**Auto flush** removes old stale items when Skiff starts. The default age is 30 days. It is `cache_days` under `[skiff_agent]`. 0 turns it off.

**Session log** shows the size of `session-log.db`. On keeps 30 days. Off keeps all. See [Mission control › Session log](Mission-control#session-log).

## On a Host

On a Host, Admiral runs on the server, in a folder on the server. Settings › Skippers, Task types and Disk use show the settings and files of that Host. Disk use shows only the image cache of the Host, with no Auto flush or Session log. **Edit** opens a copy of the file on this computer, and each save goes back to the Host. See [Hosts › Skipper and agents on a Host](Hosts#skipper-and-agents-on-a-host).

## Runs apart from the login

A daemon or a watcher that `skiff skipper` starts from an SSH login does not belong to that login. A logout does not stop it.

On Linux with a systemd user manager, each one runs in its own user scope: `skiffd-<socket name>-<hash>` and `skiff-watch-<socket name>-<hash>`.
