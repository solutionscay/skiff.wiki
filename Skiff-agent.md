The Skiff agent is one agent session in a folder of its own. It sends tasks to sessions in your Skiff projects, follows them, and reports the results to you. It is the main Skipper. Its default name is Admiral. A project can also have a Skipper of its own. See [Project Skippers](#project-skippers).

Its row is always at the top of the tree. No Skipper starts by itself. The first click on the row, or Ctrl+Shift+L, starts Admiral. After a restore, when Continue on restore is on, Skiff continues Admiral's last conversation in its restored pane. Settings › Skippers sets the main name, the project and fleet name, its agent and model, and whether it continues its last conversation after a restore.

## Settings › Skippers

The page is one table, with one row for each Skipper. Task types have their own page, after Skippers. See [Task types](#task-types).

| Column | Content |
|---|---|
| Skipper | The face and the name. A click on a fleet or project Skipper's face changes it. Admiral wears the Skiff mascot's head. A remote Host's faces do not change here. See [Glossary › Skipper face](Glossary#screen-areas). |
| Agent | The agent. |
| Model | One word. Empty: the agent's default. A custom agent takes its model in its command. A change applies at the next start. |
| Instructions | The state of the Skipper's file, **Edit** and **Reset…**. See [Instructions](#instructions). |

| Row | Content |
|---|---|
| Admiral | The main Skipper's name, agent, model and file. The default name is Admiral. Admiral's pane, the menus, the palette and the Ledger show the name from this row. When Admiral's session has another name, such as an old "Skipper", Skiff renames the session to this name, once for each session. A rename that did not take goes again after 30 s. |
| Continue on restore | Under Admiral. The continue line and its switch. |
| all | Under **Project and fleet Skippers**. The name for every project and fleet Skipper, and the default agent and model for them. The default name is Skipper. A project session is `<project> Skipper`; a fleet session is `<fleet> Skipper`. The default agent is Same as Admiral: Admiral's agent, with the model in this row. |
| Each fleet and project Skipper | The Skipper's own agent and model. A row with no agent of its own shows the all row's agent and model dim, and follows the all row and Admiral when they change. Select an agent to give the row its own. The row then shows it in normal text. A change to the all row or to Admiral does not change it. The new agent starts with its default model. **Same as all** in the picker removes the row's own agent. A model typed on a dim row gives the row the all row's agent with that model. If the row's agent is off or removed, the Skipper starts the all row's agent. |

The Skiff agent's folder is on Settings › Disk use. See [The folder](#the-folder).

The keys are `name`, `skipper_name`, `agent`, `model`, `continue_on_restore`, `project_agent`, `project_model`, `skippers_order`, `folder`, `cache_days` and `cache_max_mb` under `[skiff_agent]` in the Host's `projects.toml`. `[skiff_agent.tasks]` holds the [task types](#task-types). `[skiff_agent.skippers]` holds each Skipper's own agent and model, by project name or `fleet:<fleet>`:

```toml
[skiff_agent.skippers]
gesher = { agent = "codex", model = "gpt-5.5" }
"fleet:Harbor" = { agent = "claude" }
```

A `skipper_agent` key under a `[[project]]` moves into this table the next time Skiff saves `projects.toml`. Rename fleet… moves the fleet's row. A setting change never starts or stops a Skipper. A project or fleet Skipper starts with its row from the app, from `skiff skipper --project` or `--fleet`, from a hand-off and from a schedule run.

## Settings › Agents

The page shows the agents of the Host in the window, one row for each.

| Column | Content |
|---|---|
| Switch | Offers the agent in the + menu. An agent that is not found stays off. |
| Agent | The name. |
| Program | Where the Host found the program. **Change…** or **Choose…** picks another. On this computer, it opens the file picker. On a remote Host, it opens the folder picker, then a menu of the programs in that folder. |
| Flags | **Ask for approvals** or **Skip approvals**, for an agent that Skiff knows the flag of: claude, codex, gemini, grok and opencode. Any other flag stays in `projects.toml`, and the row shows it. |
| Status | Installed or Not found, and what starts the agent. An agent in use has its − off. |

Every installed agent is on by default, Antigravity (`agy`) too. `[agents] enabled` in `projects.toml` holds the list once you change a switch.

The Flags menu uses these flags:

| Agent | Flags |
|---|---|
| claude | `--dangerously-skip-permissions`, `--permission-mode bypassPermissions` |
| codex | `--dangerously-bypass-approvals-and-sandbox`, `--yolo`, `--ask-for-approval never`, `-a never` |
| gemini | `--dangerously-skip-permissions`, `-dangerously-skip-permissions` |
| grok | `--always-approve`, `--yolo`, `--permission-mode bypassPermissions` |
| opencode | `--auto` |

**Skip approvals** adds the first flag in the row. Each flag in the row shows as Skip approvals. **Ask for approvals** removes these flags. hermes, kimi and custom agents have no Flags menu, unless their command has other flags.

**Add agent…** opens the same picker. The file's name is the agent's name, and the row can rename it. **Restore defaults** shows when a default agent is gone.

**Agent titles** and **Agent names** hold the words of the names of new agent sessions. Each word has its − and each list has **Add…**. They stay in this app, whichever Host is in the window.

## Instructions

Each Skipper reads one file that you own. Skiff writes it once from a template and never writes over your edit.

| Scope | File | Read by |
|---|---|---|
| Admiral, and every Skipper | `AGENTS.md` | Admiral, from its folder. A project or fleet Skipper, on its first message. |
| A fleet | `fleets/<fleet>/SKIPPER.md` | The fleet Skipper, on its first message. |
| A project | `projects/<project>/SKIPPER.md` | The project Skipper, on its first message. |

`AGENTS.md` is the base of every Skipper. A `SKIPPER.md` holds only the section for its fleet or project. The first message of a project or fleet Skipper names the `skiff-cli` skill file, `AGENTS.md` and its `SKIPPER.md`. It says that `SKIPPER.md` wins where the two differ, and to do the First steps. When `AGENTS.md` or its `SKIPPER.md` shows edited · template changed, the message also tells the Skipper to tell the person, and not to apply a template unless the person says so. When a hand-off starts the Skipper, the first message ends with the hand-off, so it takes it in the same turn. The fleet file names no project. The fleet Skipper reads its projects from `skiff projects --json` at the start of each turn.

The table lists Admiral, then each fleet, then each open project, in tree order. Each row has a status. A hover shows the file:

| Status | Meaning |
|---|---|
| none | There is no file. |
| template | The file is what Skiff last wrote. |
| edited | You changed the file. |
| edited · template changed | You changed the file, and the template is newer than Skiff's last write. |

Skiff keeps the hash of each file as it last wrote it, in the `.skiff-agent` marker. A file that Skiff did not write and that is not the template shows edited · template changed.

- **Edit** opens the file as Settings › Open with › Text files says. When there is no file, Edit writes it from the template first, with its folder. In the peek, Settings closes, and it opens again on the Skippers page when the peek ends. With an app, the status updates when you come back to Skiff.
- **Reset…** shows on an edited file only. It asks first, with the file's date and size. Reset writes the template again and keeps the old file as `<name>.bak`. The next reset replaces the `.bak`. A running Skipper reads the file at its next start.
- `skiff skipper template ls`, `diff` and `apply` do the same from a terminal. See [CLI](CLI#skiff-agent-commands).
- `skiff status` prints one warning for each file that shows edited · template changed, with the `skiff skipper template diff` command for it.
- At a Skipper's next start, Skiff writes again each of its files whose status is template, so a new template reaches them. An edited file stays as it is.

## Open it

- In the app, select its row above the projects, or press Ctrl+Shift+L. If it does not run, Ctrl+Shift+L starts it. From Admiral's pane, Ctrl+Shift+L switches the side panel between the tree and the Skippers list.
- From any terminal, run `skiff skipper`. This includes an SSH login.

`skiff skipper` attaches to the Skiff agent's session. If the session does not run, the command starts it first. If `skiffd` does not run, the command starts `skiffd` too. Press `Ctrl+\` to detach. The agent keeps running. While you are attached, the session takes this terminal's size, also in the app. After you detach, the pane gets its own size back. See [CLI](CLI#skiff-agent-commands) for each step.

`skiffd` marks the Skiff agent's session. The mark stays in the workspace through a reload and a restore. The app and the CLI find the session by this mark. Two opens at the same time start one session.

A session that an older Skiff started has no mark. On the first open, Skiff adopts it if it is a live agent session with the configured name in the Skiff agent's folder.

If the session is a bare shell, an open starts the agent in it again. This occurs after a restore, or after the agent quit. When Settings continues on restore, the agent continues its last conversation in the folder:

| Agent | Line |
|---|---|
| Claude Code, opencode, Grok, gemini | `<command> --continue` |
| Codex | `<command> resume --last` |
| Hermes | `<command> --resume latest --in .` |
| Kimi, or a custom agent | No continue line. A new conversation starts. |

For 15 seconds after Skiff types a start line, a second open types nothing.

## The folder

The default folder is `~/skiff-agent`. Skiff makes it when the app starts. At start, Skiff makes only the folder, the `.skiff-agent` marker, `cache/` and `avatar.toml`. The first start of a Skipper adds its files to the same folder. A line under the path shows only when the folder cannot be used.

To move the folder, select **Move…** in Settings › Disk use › Folder, or run `skiff skipper --move-to PATH`. In the dialog, **Choose…** selects a folder, and the agent folder moves into it with its own name. `--move-to` takes the new path itself. Add `--dry-run` to run the checks and change nothing. `--move-to` asks first, so it needs a terminal. You can also set `folder` under `[skiff_agent]` in `projects.toml` by hand.

Skiff refuses the move while ledger work is open or an agent session works. The new path must be new or an empty folder. A folder with files in it is refused, also a Skiff folder. The move ends the Skipper sessions first, because they work in the folder.

The folder moves whole: nothing stays at the old path. To a different disk, Skiff copies the folder, then removes the old one. Then Skiff writes the new path to `projects.toml`, runs `git worktree repair` in each Git checkout in the folder, and gives the panes in the folder the new path. If the move fails before Skiff writes `projects.toml`, the folder stays where it was. The conversation does not move: Admiral starts a new one in the new folder.

Skiff refuses a folder that is the root, the home folder, in the config folder, a project or in or above a project, or in a Git repository. A move also refuses a folder in or above the agent folder. An agent reads instruction files in the folders above its own, so these folders would mix with other work. Skiff also refuses an agent's own home (such as `~/.claude` or `~/.codex`) and a Hermes profile, because Skiff does not write in an agent's setup. A dot-folder such as `~/.skiff-agent` is a usual folder.

Setup writes only the parts that are missing. It keeps your edits.

| Path | Content |
|---|---|
| `AGENTS.md` | Admiral's instructions, with its name, and the base of every Skipper. See [Instructions](#instructions). |
| `CLAUDE.md`, `GEMINI.md` | Links to `AGENTS.md`. |
| `.agents/skills/skiff-cli` | A link to Skiff's copy of the `skiff-cli` skill. |
| `.claude` | A link to `.agents`, for Claude Code's skills. |
| `results/` | One work folder for each ledger row, with the result of the child session. See [Work folders](#work-folders). |
| `cache/` | The [Images](Images) library: images dropped or pasted on a pane, and `images.json` with their names and pins. |
| `types/` | One instruction file per [task type](#task-types): `types/<type>.md`. Edit in Settings › Task types makes it. |
| `schedules/` | One prompt file per [schedule](Schedules): `schedules/<uid>.md`. |
| `ledger.db` | The task ledger. Skiff makes it on first use. |
| `avatar.toml` | Admiral's face. Each `fleets/<fleet>/` and `projects/<project>/` has its own. Skiff writes a random face the first time the app reads the folder. |
| `projects/<project>/`, `fleets/<fleet>/` | A project or fleet Skipper's `SKIPPER.md`, `results/` and `avatar.toml`. |
| `.skiff-agent` | The marker that tells Skiff the folder is the agent's, and the hash of each instruction file as Skiff last wrote it. Skiff writes it when it makes the folder. |

Skiff keeps its copy of the skill in `skills/skiff-cli` beside `projects.toml`. Each open replaces the copy when the skill built into Skiff is different.

## The Skippers list

Tree | Skippers at the top of the side panel switches the panel between the tree and the Skippers list. Ctrl+Alt+Shift+S, View › Show Skippers, and Ctrl+Shift+L on Admiral's pane do the same. Skiff keeps the choice on this computer.

The list has Admiral first, then each fleet Skipper and project Skipper that runs, in the list's own order. A mouse drag moves a fleet or project Skipper row. Admiral stays first. A row with no stored place goes after the stored rows, in tree order. `skippers_order` stores the order.

A row has two lines. Line 1 shows the Skipper's face, its agent icon, its name and its fleet. Line 2 shows one state word, then its newest open hand-off or task. The number key shows only while Ctrl+Shift is held. The tooltip shows the time of the last output. The Skippers tab shows the number of Skippers that wait.

The state word is the most urgent state:

| Word | Meaning |
|---|---|
| Needs you | The Skipper waits for the person. |
| Watcher failed | The Skipper's watcher does not run or failed, and Skiff's own tries to start it again failed. |
| Working | The Skipper works. |
| Waiting on N | The Skipper is idle, its watcher runs, and N of its tasks are sent or pending. Done tasks and needs do not count. |
| Done | The Skipper ended its turn, and you did not read it yet. |
| Idle | The Skipper is idle. |
| Agent exited | The agent exited. A shell is left. |
| Not running | Admiral does not run. |

A click or Enter opens the pane. Ctrl+Shift+1 to 9 opens fleet or project Skipper 1 to 9. Admiral has no number. See [Glossary › Skippers list](Glossary#screen-areas).

## The ledger

The ledger is the agent's record of tasks. It is a SQLite file, `ledger.db`, in the agent's folder. `SKIFF_LEDGER` sets a different path. On a socket other than the live one, the ledger is in that socket's private state. The agent reads and changes it only with `skiff ledger`. See [CLI](CLI#skiff-agent-commands) for the commands and options.

Each row has a row ID and an 8-character uid. Skiff never gives either one again, also after `rm`. Each command that takes an ID also takes the uid.

| State | Meaning |
|---|---|
| `sent` | The task went to the pane. |
| `pending` | The task is not delivered yet. For example, the pane was working. `skiff ledger send` sends it. |
| `blocked` | The pane needs the person. `ledger send` sets it when the text went in but no turn started. |
| `done` | The task is complete. |
| `interrupted` | Shown only, never stored. The pane restarted after the send. `ledger send` can send the task again. |
| `gone` | The task was open, and its session closed: the pane no longer exists, or its program and shell exited. `ls`, `show` and the watcher set the task `done` with the outcome `unobserved`, and stamp it gone. The Ledger panel shows "pane gone". |

A done task also has an outcome: `succeeded`, `failed`, `interrupted` or `unobserved`. `unobserved` means that nobody saw how the task ended, for example when its pane was gone. `ledger update --outcome` sets it, and sets the task `done`. See [CLI](CLI#skiff-agent-commands).

A task can name the evidence it must leave: `--expect result` (its result file) or `--expect commit` (a commit). `add`, `handoff` and `update` take `--expect`. `update --commit REF` names the commit. `update --state done` checks the evidence on this Host: the result file exists, or the commit is in the project's repository. With no `--outcome`, the task is then `succeeded`, or `unobserved` when the evidence is missing. The check does not show that the result is right or that the commit was pushed.

Each pane has a process generation: the start time of its process. A reload keeps it. A restore runs a new shell under the old pane ID, so the generation changes. `ledger add` stores the generation. `ledger send` stores it again after a send, and `ledger update` when it sets the state `sent` or a new pane. When the generation of a `sent` or `blocked` task is old, `ls` and `show` print `interrupted`.

A plan is a row with no pane. Use `--parent` to put tasks under it. `--parent` takes the plan or any task in it. It also takes a task with no plan: Skiff then puts a new plan around that task. `ls` shows each plan's tasks under it. A plan with tasks shows `done` when every task is `done`, and `sent` while one is open. The watcher ignores plans.

### Work

Work is a plan with its tasks, or a task with no plan. Each piece of work is in one of three groups:

| Group | Meaning |
|---|---|
| Working | An agent is on one of its tasks: the task is `sent`, and its pane works or ended its turn. |
| Open | The work is not closed, and no agent is on it. |
| Finished | The work is closed. |

Skiff closes work by itself when every task in it is closed. A task is closed when it is `done` and reported, `done` and flushed by a person, or set `done` because its session closed. Auto flush takes only closed work. A hand-off with tasks stays open until its Skipper reports it or its Skipper's session closes. Then it follows its tasks. A hand-off with no tasks follows its Skipper's session. This applies to the tasks of a plan, a hand-off and its tasks, and a task with no plan. A plan with no task stays open. The close has the same effect as `skiff ledger close`. Skiff checks after each `skiff ledger` command that changes the ledger, and prints one line to stderr for each piece of work it closes.

`skiff ledger close ID` closes work when the person says it is complete, also before its tasks are reported. It takes a plan, or a task with no plan. It refuses work with a task that is not `done`, and then changes nothing. It refuses a task in a plan: close the plan. Close also marks the work's done tasks as reported.

`skiff ledger reopen ID` opens closed work again. The work then stays open, also when every task in it is done and reported. Use it for work that waits on the person. Reopen also works on open work, so that it does not close by itself. The work can close by itself again after one of its tasks changes state, or after you add a task to it or move a task into it. Closed work opens again when you add a task to it, move a task into it, or set one of its tasks from `done` to a different state.

`ls` lists the work that is not closed: working first, then open. `ls --closed` lists only closed work. `ls --all` lists every row. `--json` adds `bucket` (`working`, `open` or `finished`), `closed_at` and `gone_at` to each row.

`skiff ledger report ID` marks a done task as told to the person. A plan's ID marks its done tasks. A hand-off's ID also marks the done tasks under it, and names on stderr each one that failed, was interrupted or is unobserved. `--all` marks every done task. `ls --unreported` lists the done tasks that the agent did not report yet.

`skiff ledger stale` lists the work that stays open with no change for 7 days, and why. `--older-than` sets a different age. It closes nothing and writes nothing.

`skiff ledger prune` removes closed work and its tasks. Open work stays. By default it removes work closed more than 7 days ago. `--older-than` sets a different age, such as `12h`. Without `--yes`, it prints the rows and changes nothing. Prune keeps the result files. Each Skipper prunes only its own rows. A person can prune any row.

### The owner

Each row has an owner: Admiral, a project for a project Skipper's rows, or `fleet:<fleet>` for a fleet Skipper's rows. Only the owner can change a row. Admiral's rows belong to the Skiff agent's session that owns the ledger. A project's rows belong to its project Skipper, and a fleet's rows to its fleet Skipper. A project or fleet Skipper can also set the state and result of a hand-off that it got.

The rest of this section names Admiral's rows. `add`, `send`, `update`, `report`, `close`, `reopen`, `prune` and `rm` refuse other callers. The refusal names the owner and its socket. `ls` and `show` work from anywhere.

A shell pane in Skiff is a person, so it can change rows. A shell outside Skiff, such as a plain terminal or an SSH login, has no `SKIFF_SESSION`. Skiff cannot tell a person there from an agent, so it refuses that shell too. A person there adds `--person`. Inside Skiff, `--person` has no effect.

### Sending a task

`skiff ledger add --pane PANE --task TEXT --send --enter` adds a task and sends it in one step. `skiff ledger send UID --enter` sends a `pending` or `interrupted` task. Both send the task text with its result path, run every `skiff send` check, and exit with the same code. The task becomes `sent` on exit 0 and `blocked` on exit 8. A refusal leaves it as it was. See [CLI](CLI#ledger-send).

A pane works on one task. A send to a pane that holds another of your `sent` or `blocked` tasks exits 1, names that task and sends nothing. Set that task `done` first, or add `--replace`: after the new task is sent, the old one becomes `done`, with the outcome `interrupted`, and reported. `add --send` refuses the same way and adds no row.

Each send records an attempt in the ledger before the text goes in, then what came of it: turn started, text accepted, no turn, refused, or uncertain. A report that the watcher types into a parent Skipper is recorded on its hand-off the same way. Skiff never sends an attempt again by itself. `skiff ledger show ID` lists the attempts.

`--ref` stores free text, such as a URL or a ticket key. Skiff does not read it. The ledger does not need a tracker, git, or a network.

### Work folders

Each row has a work folder in `results/` beside the ledger. `add` and `handoff` make it. Everything for the task goes in it. The name is `<uid>-<slug>`. The slug is the title, or the task text when there is no title, as lowercase ASCII words joined by `-`, at most 40 characters. The name never changes.

When `add` gets no `--result`, it stores and prints `result.md` in the work folder. A plan has `plan.md`.

| Row | Folder |
|---|---|
| A task with no plan, a plan, or a hand-off | `results/<uid>-<slug>/` |
| A task in a plan, or under a hand-off | `<uid>-<slug>/` in the folder of that plan or hand-off |
| A hand-off to a project, or a project Skipper's row | The same names in `projects/<project>/results/` |
| A hand-off to a fleet, or a fleet Skipper's row | The same names in `fleets/<fleet>/results/` |

`add` makes the folder and no file in it. `handoff` writes `brief.md` in the hand-off's folder, unless you add `--no-brief`. See [Project Skippers](#project-skippers). `skiff ledger dir ID` prints a row's folder. A row from before work folders keeps its result path and has no folder. `rm` and `prune` keep the files. With `--flush`, they also remove the work folders that Settings › Disk use would flush. See [Disk use](#disk-use).

### Older ledgers

- A ledger from before version 3 moves aside to `ledger.db.old` on first use. A new, empty ledger starts. Skiff prints one line that says so.
- A ledger from version 3 on gets each new column and table in place, with its rows, on the first `skiff ledger` command. A row from before work folders keeps its result path and has no folder.
- Version 13 adds the `deliveries` table: the send attempts. See [Sending a task](#sending-a-task).
- Version 14 adds the `schedules` table and the `schedule` column of a task. See [Schedules](Schedules).
- Version 15 moves the prompt of each schedule to its file, `schedules/<uid>.md`. A file that is already there stays.
- The app reads a ledger from version 10 on. With an older file, the panel shows an error until a `skiff ledger` command updates the file.

## The Ledger panel

The Ledger panel shows the ledger at the right of the Skiff agent's pane. It shows only while that pane is the one pane on screen, or the left pane of its [Skipper split](#the-skipper-split). Focus mode keeps it. Maximize hides it. When you maximize from focus mode, a second press goes back to focus mode.

The panel has two tabs: **Tasks** and **Schedules**. Each tab shows its count. This section is about the Tasks tab. See [Schedules › The Ledger panel](Schedules#the-ledger-panel) for the other tab.

The Tasks tab has three sections: Working, Open and Finished. A section shows only when it has work. While rows need the person, the head shows "N need you". Click it to go to the first such row.

- **Working** holds work with a `sent` task whose pane works or ended its turn.
- **Open** holds the rest of the work that is not closed. Rows that need the person come first and turn amber. Done tasks come next.
- **Finished** holds the last 100 pieces of closed work, newest first. A plan counts as one.

Each row goes in the section of its work, as `skiff ledger ls` gives it in `bucket`. The tasks of closed work show in Finished under their plan or hand-off.

A click on a row opens its pane or its result. A live pane opens in the Skipper split, so the Skipper's pane and the panel stay on screen. The panel does not change the ledger. Only the agent changes rows.

Ctrl+Shift+Right from a Skipper's pane gives the keys to its panel, and opens a folded panel. Ctrl+Shift+Up/Down, or the plain arrows, light a row. Enter or Ctrl+Shift+Enter opens the lit row. Ctrl+Shift+Left or Esc gives the keys back to the pane.

The panel also shows beside a project Skipper's pane and a fleet Skipper's pane. Each panel shows the scope of the Skipper next to it, on both tabs. Admiral's panel shows all projects. A fleet Skipper's panel shows its fleet. A project Skipper's panel shows its project. A fleet shows its Skipper's rows, the hand-offs to it, and the rows of its projects. A hand-off shows under its plan with the project's letters, and its tasks show one step in. A hand-off to a fleet shows the fleet's letters with no color. Its tasks show their project's letters.

In an open workspace, the panel shows only that workspace's work and work with no project. The scope button in its head shows the workspace's name. Click it to show every row: it then reads **All work**. Click it again to show only the workspace's work.

### The Skipper split

The Skipper split shows one child pane at the right of a Skipper's pane. The Ledger panel stays at the right. The children depend on the Skipper's scope:

- A project Skipper: every live session of its project, in all its worktrees and groups, in tree order. A shell that you open counts.
- A fleet Skipper: every live session of the projects in its fleet, in tree order.
- Admiral: the live panes of the Ledger rows that it owns, also the Skippers it handed off to. They come in Ledger order: Working, then Open, then Finished, most recent first. Then each live shell, in tree order.

The Skipper's own pane is not a child. Admiral and Skippers of another scope are not children of a project or fleet Skipper. A click on a Ledger row shows its pane in the split also when that pane is not a child. Then the children list shows that pane in its head, not as a child.

The split button on the Skipper's head shows the number of children, for example "◫ 4". With no children, it shows "◫ 0" and does nothing.

These open the split:

- The split button. It opens the split on the first child.
- Ctrl+Shift+PageDown (⌘+Shift+PageDown on macOS). With the split closed, it opens the split on the first child.
- A click on a Ledger row with a live pane, also a Finished row. The split shows that pane.

The child's head shows its session title with a chevron, its newest Ledger task title and ×. Click the session title to open the children list. Each child shows its agent, name, state and newest task title, in the order above. The shown child has a bar at the left. Click a child, or press Enter, to show it in the split. The arrow keys move in the list. Type to filter the list by name. Esc closes the list.

Ctrl+Shift+PageDown shows the next child, and Ctrl+Shift+PageUp the previous child. They wrap. The keys stay where they are.

You can move the panes in the split. Drag a pane's head to the other pane or to an edge, or drag the divider. The split keeps the new shape, and the Ledger stays. A session that you drag or split into the split becomes the child. When you drag the child to a group or to a session row in the tree, the split closes and the Skipper view stays.

These close the split: × on the child's head, Ctrl+Shift+W in the child's pane, and the split button. The split also closes at once when the last child pane goes. When the shown child pane goes, the next child takes its place. The child session keeps running in each case.

Each Skipper keeps its own split while the app runs: open or closed, the shown child and the divider. When you go to another Skipper, its own split shows, or its pane alone. When you come back, the same child shows if it is still a live child. Otherwise the first child shows. With no child, the split closes.

Press `Ctrl+Alt+Shift+L` to fold the panel to a rail, and again to open it. The View menu, the palette and the Skiff agent's menu do the same. They work only while the panel is on screen. The rail shows a chevron and the amber count of tasks that need the person. Skiff keeps the fold on this computer.

## The watcher

`skiff watch` follows the panes of the open tasks in the ledger: rows in the state `sent`, `pending`, or `blocked`. Skiff starts it when it starts or finds Admiral, a project Skipper or a fleet Skipper. You do not start it yourself.

The agent icon on the Skiff agent's row shows the watcher. While the watcher runs, the icon is teal. It turns slowly only while the agent is idle and the watcher follows at least one pane with an open ledger task (sent, pending or blocked): the turn means the watcher has work to watch. Panes you started by hand are not followed. With nothing to follow, the icon is teal and still. An older `skiff watch` does not report what it follows, so its icon stays still too. When no watcher runs, or its last line failed, the icon is red and still. With reduced motion, the icon does not turn. The icon on each project and fleet Skipper's row shows the watcher in the same way.

| The pane | Result |
|---|---|
| Waits for an approval or rings the bell | You get a desktop notification. The agent gets nothing. |
| Ends a turn | The agent gets a line. |
| Goes idle after a prompt, with no turn | The agent gets a line. |
| Is idle with a `pending` task | The agent gets a line that names the oldest pending uid and the command that sends it. This occurs once for each idle stretch. |
| Exits, or its agent exits | The agent gets a line. |
| Is gone | Skiff sets its open tasks `done`. The owner gets a line that names them. It tells the person, then runs `skiff ledger report`. |
| Is a project or fleet Skipper that is idle, with a `pending` hand-off | Admiral gets a line that names the hand-off and the command that sends it. |
| Is a project or fleet Skipper that waits for the person, with a `sent` or `blocked` hand-off | You get a desktop notification. Admiral gets one line for each wait, that names each open hand-off. Admiral tells the person that the Skipper needs them in its pane. |
| Is a project or fleet Skipper that exits or restarts, with a `sent` or `blocked` hand-off | Admiral gets one line that names each open hand-off and the command that starts the Skipper again. Admiral tells the person. It does not start the Skipper itself. Turn ends and idle time of the Skipper give no line. |
| Restarted after the send | The agent gets a line that names the task's uid as interrupted. This occurs once for each watcher run. The watcher then stops following that pane for the task. |
| A project or fleet Skipper's hand-off is open, has at least one task, and every task is `done` | That Skipper gets one line for each such hand-off. It tells the Skipper to write its result and run `skiff ledger update UID --state done --result PATH`. When a task did not succeed, the line also tells the Skipper to say which and why. Tasks inside a plan under the hand-off count. The line comes once. If the hand-off opens again, the Skipper gets it again. Admiral gets no line for it. |

A line looks like this:

```
[watch] pane reviewer 3f2a9c1b is idle. Read it, then mark it seen.
```

A line for a hand-off whose tasks are all done looks like this:

```
[watch] hand-off 7c2e91ab: every task is done (2 succeeded). Write your result to PATH, then run skiff ledger update 7c2e91ab --state done --result PATH
```

A line for a project Skipper that waits for the person looks like this:

```
[watch] the gesher Skipper is waiting: hand-off 7c2e91ab is open. Tell the person it needs them in its pane.
```

A line for a pending task looks like this:

```
[watch] pane reviewer 3f2a9c1b is idle: task 7c2e91ab is pending: skiff ledger send 7c2e91ab --enter. Read it, then mark it seen.
```

A line for a Skipper that exited with a hand-off open looks like this:

```
[watch] the gesher Skipper exited: hand-off 7c2e91ab is open. Tell the person. Start it again with skiff skipper --project gesher --no-attach, then resend it with skiff ledger send 7c2e91ab --enter.
```

Each line goes to the Skipper that owns the task: Admiral, or a project or fleet Skipper. Admiral also gets these lines:

- At the start of each watcher run, one line with the number of done tasks not reported.
- When a project or fleet Skipper reports a hand-off, one line. Admiral reads the result, tells the person, then runs `skiff ledger report UID`.
- After a Skipper restart, one line that names the recovered hand-offs. See [Project Skippers](#project-skippers).

The watcher holds the idle line of a pane whose task is in a plan until every sent task of the plan ended. Then the agent gets one line for the plan, such as `plan 5d1e8f20: 3 of 3 tasks ended: …`. It tells the agent to read the results, mark each pane seen, set each task `done`, then run `skiff ledger report` for the plan. When tasks of the plan are pending or wait for the person, the line names them, and comes again later.

Lines that wait are joined into one line. A newer fact for a pane replaces an older one. An idle line is dropped when its pane works or waits again.

`skiffd` sends an event at the end of each turn. The watcher uses this event, so a rename, a theme change, or a resize does not wake the agent. A pane stays unread until the agent or the person marks it seen. So a new watcher run tells the agent again.

### Guarded wakes

The watcher types a line only when all of these are true:

- The agent's session is idle.
- A known agent is in front. A shell in front holds the line.
- The agent's input box shows and is empty. A draft holds the line.
- No busy line, such as "esc to interrupt", shows.

Just before it types a line, the watcher reads the ledger again and drops a pending line whose task is no longer pending. `ledger send` refuses a task that is not pending, so a row that changes after that read is safe.

The watcher types the line and presses Enter in one request. `skiffd` refuses the request if the person typed in the pane after the watcher checked it. Then the line stays held. Keys that arrive during the Enter delay wait until after the Enter.

After a wake, the watcher waits for a turn to start. If no turn starts, it logs the wake as undelivered. It does not press Enter again, because that could submit the line twice. The line can stay in the input box.

### Lifetime

- One watcher runs for each daemon. A lock beside the socket, such as `skiffd.watch.lock`, enforces this.
- The watcher logs one line for each action to a file beside the socket, such as `skiffd.watch.log`. The log of the last run stays as `skiffd.watch.log.1`.
- When a new build of `skiff` is at its path, the watcher runs the new build in its place.
- It continues after an app restart.
- The lock records the build of `skiff` that runs the watcher. When the app finds a watcher from another build, it starts its own watcher in its place. This also occurs when the two builds have the same version. A watcher of a newer version stays.
- `skiff status` shows a watcher line. While Admiral runs, the app tries to start a watcher every 30 seconds.
- When the watcher of a Skipper is missing or failed, Skiff tries to bring it back three times, after 5, 15 and 45 seconds. A failed watcher is stopped and started again. On a remote Host, its `skiff-host` does this. When the three tries fail, the Skipper's row shows Watcher failed, and the row menu has **Restart watcher**. Before that, the Skiff agent's menu has **Start watcher** when no watcher runs.
- The Skiff agent's menu has **Open watch log** when no watcher runs or its last line failed. The log opens in the peek.
- After a daemon reload or restart, it connects again. It stops if `skiffd` does not come back within 10 minutes.
- It stops when no Skipper runs: not Admiral, and no project or fleet Skipper.
- It keeps no state of its own. The ledger, the session list, and each pane's unread flag are its input.
- `--no-notify` turns off desktop notifications. Notifications use `notify-send` on Linux and `osascript` on macOS. If the tool is missing, the log line is the only record.

## Project Skippers

A project Skipper is a Skipper for one project. It works in the project's folder and sends tasks only through `skiff`.

In the project menu or the session launch menu (the + on a worktree, or Ctrl+Shift+T), select **Start project Skipper**. It is the first item in the launch menu. Key 1 selects it. A hand-off from Admiral also starts one when none runs. Settings › Skippers › Project and fleet Skippers selects the agent and model of each project and fleet Skipper.

While one runs, the project menu has **Open project Skipper** and **Stop project Skipper…**. The launch menu has **Open project Skipper**.

A new project Skipper starts in the project's folder. Its first message names `AGENTS.md` and its `SKIPPER.md`. Its `SKIPPER.md` and its results are in `projects/<project>/` in the Skiff agent's folder. See [Instructions](#instructions).

A project in a fleet whose fleet Skipper runs has no project Skipper. Its project menu and launch menu have **Open fleet Skipper** in place of Start project Skipper. See [Fleet Skippers](#fleet-skippers).

Its session has the name `<project> Skipper`, for example `gesher Skipper`, so `skiff send` finds it. Settings › Skippers can replace `Skipper` for every project and fleet Skipper. The default spelling in `skiff send "gesher Skipper"` still reaches the marked project Skipper. Skiff makes this name, so a project Skipper has no Rename. In its project block it is the first row and reads the Project/Fleet name from Settings, by default Skipper. The row shows its face, its agent icon, its newest work, and the counts of its tasks that need the person and that work. Everywhere else it reads that name with `· gesher`: the pane header, the window title, group headers, the Ledger, search and Mission control.

Admiral gives work to a project Skipper with `skiff ledger handoff PROJECT TASK`. The command adds a hand-off row, starts the project Skipper if none runs, and sends it the task. A busy project Skipper keeps the row `pending`, and the watcher names it when the project Skipper is idle. `--parent` can name an earlier hand-off for a follow-up: the new hand-off joins its plan, or a new plan holds both. The project Skipper adds its own tasks under the hand-off with `--parent UID`, and reports with `skiff ledger update UID --state done --result PATH`. A project Skipper cannot hand off. See [CLI](CLI#skiff-agent-commands).

`handoff` writes `brief.md` in the hand-off's folder: the state of the rows that the hand-off cites or joins, and the open work of the scope, at most 8 KiB. The message names the brief when it differs from the last brief that this Skipper got, and always for a new Skipper. `skiff ledger brief UID` prints the brief as of now. `--no-brief` writes no brief.

A restore brings a project or fleet Skipper back as a plain shell, so its open hand-offs are interrupted. When Skiff next finds or starts that Skipper, it moves each `sent` or `blocked` hand-off whose pane restarted to the new Skipper, and sets it `pending`. If the Skipper's pane is a bare shell, after a restore or after its agent quit, Skiff starts the agent in that shell, and sets each `sent` or `blocked` hand-off of the Skipper `pending`. Admiral gets one `[watch]` line that names the hand-offs and the command that sends them again: `skiff ledger send UID --enter`.

## Fleet Skippers

A fleet Skipper is a Skipper for all the projects of one fleet. It sends tasks to panes in any project of its fleet. It does not hand off.

In the fleet menu, select **Start fleet Skipper**. The fleet head's ⋯, a right-click on the head and Ctrl+Shift+M open the fleet menu.

While one runs, the fleet menu has **Open fleet Skipper** and **Stop fleet Skipper…**.

The fleet menu also has **Hide projects**. It hides the project rows of the fleet. These rows stay under the head: the fleet Skipper, each session that waits, and the session on screen. Each session row shows its project's name. The head shows the number of hidden sessions, for example "· 3". The fleet Skipper is not counted. While the projects are hidden, the item reads **Show projects**. Click it, or click the count, to show the projects again.

| Item | Value |
|---|---|
| Folder | `fleets/<fleet>/` in the Skiff agent's folder, with `SKIPPER.md`, `results/` and `avatar.toml`. The session starts there. |
| Row owner | `fleet:<fleet>` |
| Session name | `<fleet> Skipper`, for example `Harbor Skipper` |
| Agent | The agent and model on its row in Settings › Skippers. A row with no agent of its own takes the all row's. |
| In the tree | The first row under its fleet head. It reads "Skipper". |
| Everywhere else | "Skipper · Harbor": the pane header, the window title, the Ledger and search. In Mission control, its window is at the top of its fleet's frame. |

The scope is the fleet as `projects.toml` has it now. The ledger refuses a fleet Skipper's `add --pane` and `update --pane` when the pane is in a project outside the fleet. When a project joins or leaves the fleet, the fleet Skipper gets one line:

```
[watch] Harbor changed: harbor-cli joined. Read SKIPPER.md again.
```

Open tasks in a project that left the fleet stay with the fleet Skipper.

Admiral gives work to a fleet Skipper with `skiff ledger handoff FLEET TASK`. A name that is a project and a fleet is refused. Then use `project:NAME` or `fleet:NAME`.

### One Skipper per project

While a fleet Skipper runs, no project of its fleet has a project Skipper.

| Action | Result |
|---|---|
| `skiff ledger handoff PROJECT` for a project in that fleet | Refused. The message names the fleet and the command to use. |
| `skiff skipper --project PROJECT` for a project in that fleet | Refused. The message gives `skiff skipper --fleet FLEET`. |
| `skiff ledger handoff FLEET` while project Skippers run in the fleet and no fleet Skipper runs | Refused. The message names the project Skippers. |

### Takeover

A takeover occurs when a project with a project Skipper comes under a running fleet Skipper:

- The project joins the fleet: **Add to fleet…**, **Move to fleet…**, or a drop on the fleet.
- **Start fleet Skipper** in a fleet where project Skippers run.

The confirm names each project Skipper, its open tasks and its hand-offs. Cancel changes nothing. On the confirm, Skiff does these steps in this order:

1. The ledger. Each row of the project Skipper, open or closed, gets the owner `fleet:<fleet>`. Each open hand-off to the project gets the fleet Skipper as its pane, and the fleet as its scope. A `pending` or `blocked` hand-off becomes `pending`.
2. The daemon. `skiffd` removes the project Skipper's mark and ends the session when it is idle. A bare shell ends at once. An agent that waits for the person ends after the person answers and its turn ends. Until then, it is a plain session in its project, and the ledger refuses its changes.
3. `projects.toml`, when the project joins the fleet.

The fleet Skipper gets one line that names the project, the open tasks and the hand-offs. The panes that the project Skipper started keep running. `projects/<project>/` keeps its files, and the result paths do not change.

If a step fails, do the same move again.

When a project leaves the fleet, it has no Skipper. Its rows stay with the fleet Skipper.

`skiff skipper --fleet FLEET` in a terminal asks the same question, with y/N. `--yes` does not ask. With no terminal and no `--yes`, the command refuses.

### Rename and remove

**Rename fleet…** moves the folder, the owner of the rows, the result paths under the folder, the session name and the mark in one step. The fleet Skipper gets one line.

**Remove fleet…** asks first when the fleet Skipper runs. The fleet Skipper stops. Its rows stay with the owner `fleet:<fleet>`.

A fleet whose Skipper runs does not dissolve when a drag leaves one project in it.

## Task types

Settings › Task types is the page after Settings › Skippers. It names the agent and the model that Admiral starts for each kind of task. **Add task type…** in the page head asks for the name. Admiral picks the type and runs `skiff new --type TYPE --name NAME`. From a Skipper, `skiff new` needs `--name`. Skiff reads no task text. `skiff ledger add --type TYPE` stores the type on the task. Skiff does not act on it. A [schedule](Schedules) can also start a session of a type with `skiff schedule --to type`.

The types are under `[skiff_agent.tasks]` in the Host's `projects.toml`, in the order the page shows:

```toml
[skiff_agent.tasks]
review = { agent = "claude", model = "opus" }
fix = { agent = "codex" }
```

| Column | Content |
|---|---|
| Type | The name of the type: lowercase letters, digits and `-`. |
| Agent | An agent from Settings › Agents. |
| Model | Empty: the agent's default. A custom agent takes its model in its command. |
| Instructions | The size of the type's instruction file, or none. **Edit** is at the end of the row. |

Each type has one instruction file, `types/<type>.md` in the agent folder. You own the text. Skiff owns the name:

- **Edit** opens the file as Settings › Open with › Text files says. When there is no file, Edit first writes one line, `# <type>`. That line alone counts as none.
- An empty file is none. To remove the instructions, empty the file.
- A rename of the type renames the file. A remove of the type keeps the file, and a new type with the same name finds it again.

The agent gets the file when the type starts. The file adds to the agent's own prompt. The project's `AGENTS.md` or `CLAUDE.md` still applies, and Skiff writes nothing into the project or the agent's config.

| Agent | How it gets the file |
|---|---|
| claude | `--append-system-prompt-file <file>` |
| codex | `-c developer_instructions=<text of the file>`. 64 KiB at most. |
| grok | `--rules <text of the file>`. 64 KiB at most. |
| opencode | `OPENCODE_CONFIG_CONTENT='{"instructions":["<file>"]}'`. opencode adds it to the `instructions` of its own config. |
| kimi | `--agent-file <wrapper>`. Skiff writes the wrapper in `cache/types/`: kimi's own prompt, then the file. |
| gemini, hermes, custom agents | None. `skiff agents --json` gives the row the error "hermes cannot take an instruction file. Empty the file or change the agent." `skiff new --type` exits 1 and starts nothing. |

`skiff agents --json` gives each type its `command`, with the flag and the file, not the text. A type with no file starts the plain command.

## Disk use

Settings › Disk use shows the Skiff agent's folder, then **Auto flush**, then **Session log**, then the folder as a tree. The columns are Name, Size, Can flush and State. A folder opens and closes. A work folder shows its ledger title.

One rule gives each file its state:

| State | Meaning |
|---|---|
| Protected | Skiff's own files, pinned images, files Skiff cannot read, and a Git checkout that is dirty, ahead of its upstream, has no upstream, or that Git cannot read. The work folder that holds such a checkout is protected too. |
| In use | A file in the folder of a live pane. A work folder whose task is not done, whose pane works, or where a file changed in the last 15 minutes. |
| Held | A file outside the work folders that changed in the last 24 hours. |
| Stale | All the rest. A flush can remove it. |

A file in a work folder takes the state of its folder, and the folder goes as one unit. Without the session list or the ledger, nothing is stale.

**Flush…** on a row shows what goes and what stays, and asks. Then Skiff counts again and removes only the items that are on both lists. It tells how many items stayed because they changed after the count. A ledger row whose folder went shows "Result flushed". Open and working work stays. The ledger, `SKIPPER.md` and `AGENTS.md` stay.

If the daemon or the ledger cannot be read, Disk use shows one line that says so.

**Auto flush** removes stale items whose last change is older than a number of days when Skiff starts. The default is 30 days. The value is `cache_days` under `[skiff_agent]` in `projects.toml`, and 0 turns it off. It uses the same rule.

**Session log** shows the size of `session-log.db` and the days it keeps. On keeps 30 days. Off keeps all. See [Mission control › Session log](Mission-control#session-log).

## On a Host

On a Host, Admiral runs on the server, in a folder on the server. Settings › Skippers, Settings › Task types and Settings › Disk use show that Host's settings and files, under a band with the Host's name. Disk use shows only the Host's image cache there, and has no Auto flush or Session log row. In the Move… dialog, **Choose…** opens the folder picker on the Host. The Folder row has no Show in file manager. **Edit** opens a copy of the Host's file on this computer, and each save goes back to the Host. See [Hosts › Skipper and agents on a Host](Hosts#skipper-and-agents-on-a-host).

## Runs apart from the login

A daemon or a watcher that `skiff skipper` starts from an SSH login must not belong to that login. If it did, a logout could stop it, and programs in its sessions would lose the login's session keyring.

On Linux with a systemd user manager, Skiff starts each one through `systemd-run --user --scope`:

| Process | Unit |
|---|---|
| `skiffd` | `skiffd-<socket name>-<hash>`, for example `skiffd-skiffd-1a2b3c4d.scope` |
| `skiff watch` | `skiff-watch-<socket name>-<hash>` |

The hash is 8 hex digits of the socket path, so two sockets with one name get different units.

Both get `DISPLAY`, `WAYLAND_DISPLAY`, `DBUS_SESSION_BUS_ADDRESS`, and `XDG_RUNTIME_DIR` from `systemctl --user show-environment`, so their sessions can use the desktop. Without a user manager, they start without a scope.

Both also get a session keyring of their own, linked to the user keyring, as `pam_keyinit` does.

The daemon that `skiff skipper` starts writes its log beside the socket, as the app does.
