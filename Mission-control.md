Mission control fills the window between the top bar and the status bar, so the `skiffd` status stays in view. It shows the agents of each connected Host. Use it to see who works, who waits and who gave a task to whom, and to go to a session.

It has two views. **Crew** is a graph. The **Recorder** puts the sessions on a time axis. See [Recorder](#recorder).

The keys on this page are the defaults. On macOS, Ctrl+Shift is ⌘+Shift. `[keys]` in `client.toml` can change them, and F1 shows the keys in use.

## Open and close

- Press **Ctrl+Shift+A**, or select **View › Mission control** in the menu bar or the palette (Ctrl+Shift+P). The menu item is off when the Host's `skiffd` cannot send screens.
- Press **Ctrl+Shift+A** or **Esc** to close it.

To change the view, select **Crew** or **Recorder** at the right of the search, or press **Ctrl+Shift+E**. Mission control opens on the last view.

## What Crew shows

- **Admiral** is at the top left.
- **Admiral and each Skipper** are small terminal windows. Each shows a face and three lines:
  - the state, with the time at work, the cause of a wait (bell, approval, action or blocked) or the time it ended;
  - the current task, or "no task";
  - the number of open tasks (for Admiral, also open hand-offs) and of panes that wait.
- A number in a Skipper's header is its 1..9 key. It can differ from the number in the Skippers list, which counts [pinned Skippers](Skiff-agent#pinned-skippers) first.
- A **cluster** is a fleet, a project in no fleet, or **Other** (the sessions in no project). The Skipper is on top, with its sessions under it. Projects with no sessions do not show.
- A **card** is one session. It shows the time in its state, the state mark, the agent, the title and the task. A waiting card has an amber head.
- A **connector** links Admiral or a Skipper to the work that it gave out.
  - Solid: the child works on it.
  - Dotted: the parent waits for the child.
  - Dotted in the done color: a result that the parent has not reported.
  - The color is the child's state: blue for working, amber for waiting, grey for idle or done. A line is also amber when work further down needs you.
- A **plan** is a caption above its cards, with the number of tasks that are done.
- The **panel** under the graph shows the lit card: the last 12 lines of its screen (read-only), and its task or a Skipper's hand-offs. **Ctrl+Alt+Shift+L**, or the chevron, folds it.
- With more than one Host, each Host is a frame with its name and the number of sessions that wait. A Host that is not up is dim and takes no clicks.
- A Host with no ledger shows cards and no connectors, with one line that says so.

The clusters follow the sidebar's order. You cannot drag cards or clusters.

## Dimming

A card dims when its program and its shell exit. A cluster or a plan dims when all its sessions are done. The [search](#search) dims the cards that do not match.

A waiting card out of view shows as an amber square at the edge. Click the square to go to the card.

## Move the view

- Drag empty space, or use the wheel, to pan. Shift+wheel pans sideways.
- Ctrl+wheel (⌘+wheel on macOS) zooms at the pointer. The buttons at the bottom right zoom and fit. A trackpad pinch does nothing.
- Click a cluster head to light its first card.
- **Home**, or **Ctrl+Shift+M** and then **Fit**, fits the graph.

## Search

Type, or press **Ctrl+Shift+P**, to search. The cards that do not match dim.

- On Crew, the search matches the project, agent, title, task and state, and the Host name when there is more than one Host.
- On the Recorder, it matches the lane name, agent and session id.
- Space, `=`, `+`, `-` and keys with Ctrl, Alt or ⌘ do not start a search. In the search field, `=` and `-` type.
- Up, Down, Enter and the app keys work in the search field. Left and Right move the text cursor.
- **Esc** clears the search. Press it again to close mission control. The search stays until you clear it.

Mission control is read-only. Your keys do not go to the sessions.

## Keys

These are Crew's keys. See [Recorder keys](#recorder-keys) for the differences.

| Key | Action |
| --- | --- |
| Up / Down / Left / Right | Light the nearest card in that direction. Ctrl+Shift+Arrows do the same. |
| Enter | Go to the lit session. |
| Home | Fit the graph. |
| = / - | Zoom in or out. |
| Ctrl+Shift+P, or type | Search. Press Ctrl+Shift+P again to leave the search field. |
| Ctrl+Shift+E | Switch between Crew and the Recorder. |
| Ctrl+Shift+Enter | Go to the lit session, maximized. Press it again to come back. |
| Ctrl+Shift+J | Light the next waiting card. |
| Ctrl+Shift+1..9 (⌘+Option+1..9 on macOS) | Go to the Skipper with that number. |
| Ctrl+Alt+Shift+L | Fold or open the panel. |
| Ctrl+Shift+M | Open the board menu. |
| Ctrl+Shift+L | Go to Admiral. If it does not run, start it. |
| Ctrl+Shift+, | Open Settings. |
| Ctrl+Shift+. (⌘+Shift+. on macOS) | Open Settings › Usage. |
| Ctrl+Shift+A or Esc | Close mission control. |
| Ctrl+Shift+Q (⌘+Q on macOS) | Quit. |

Other app keys do nothing here.

## Mouse

- Point at a card to light it.
- Click a card to go to its session.

## Recorder

The Recorder shows one lane for each session. Use it to see when a session worked, when it waited for you and which tasks it had.

It opens at now and follows the time. The first window is about one hour.

### Lanes

- With more than one Host, each Host has its own block of lanes.
- **Admiral** has the first lane. Each Skipper has a lane, and keeps it after a restart.
- Each **agent session** has a lane under the Skipper that owns its newest task, or else under its project. Sessions with a task come first, then the oldest. **Other** holds the sessions in no project. A plain shell has no lane.
- The lanes are the sessions that ran in the window.
- When the lanes do not fit, the session lanes become thin.
- A lane that waits now has an amber name.

### Marks

| Mark | Meaning |
| --- | --- |
| Blue bar | The session works. |
| Hatched blue bar | The session is stalled: its agent reports work but printed nothing for 5 minutes. While this is the case now, "stalled" follows the bar. |
| Amber bar | The session waits for you. When there is room, the kind of wait follows it, such as "permission" or "question". |
| Thin line | The session is idle. |
| Dashed thin line | The agent exited and its shell runs. |
| Dotted end | The session was lost: `skiffd` stopped and did not bring it back. |
| Bracket under the bar | A task, from its send to its end. On a Skipper's lane, a hand-off to that Skipper. |
| Colors in a bracket | Each state of the task: not sent (dotted), sent (blue), blocked (amber), done (grey). A task with no recorded history has a plain bracket. |
| Thin vertical line between lanes | A send, from the sender's lane. |
| Words after a bracket | The title and the status, such as "failed" or "blocked". |
| Commit and result chips | The task's commit. Click the result icon to open the result. |
| Faint hatch | Time that the Recorder has not loaded yet. |
| Line from top to bottom | Now. |

### The window and the navigator

The foot shows the window's time range and length, a range control and the navigator strip. The box on the strip is the window.

- Select **6h**, **24h**, **7d** or **All** to set the time that the strip covers.
- Use the arrows to move the strip earlier or later.
- Drag the box to move the window.
- Drag an edge of the box to change the window's length. The shortest window is 1 minute.
- Click the strip outside the box to center the window there.

Skiff keeps the window's length and the strip's range. The window goes back as far as the [session log](#session-log).

### Recorder keys

| Key | Action |
| --- | --- |
| Up / Down | Light the previous or next lane or task. |
| Left / Right | Move the window by a tenth of its length. |
| Page Up / Page Down | Move the window by its length. |
| = or + / - | Zoom the window in or out. |
| Home | Go to the start of the session log. |
| End | Go back to now. |
| Enter | On a lane, go to its session. On a task, do the same as a click on its Ledger row. |
| Shift+Enter | On a task, do the same as the icon of its Ledger row. |
| Ctrl+Shift+Enter | Go to the lit session, maximized. |
| Ctrl+Shift+J | Light the next lane that waits, the oldest wait first. |
| Type, Ctrl+Shift+P | Search the lanes. |
| Esc | Clear the search, or close mission control. |

The other keys in [Keys](#keys) work as on Crew.

### Recorder mouse

- Drag the lanes sideways, use Shift+wheel or scroll sideways to move the window.
- Ctrl+wheel (⌘+wheel on macOS) zooms the window. A pinch does nothing.
- The wheel scrolls the lanes.
- Click a lane to go to its session. Click a task bracket to open it.

### Session log

`skiffd` records each session's start, exit and state changes in `session-log.db`, beside `workspace.json`. It does not record terminal output.

**Settings › Disk use** has a **Session log** row with the log's size. On keeps 30 days. Off keeps everything. The value is `log_days` under `[sessions]` in `projects.toml`. This row does not show for a remote Host.

A Host with no session log shows its sessions from the time that the Recorder opened. Restart `skiffd` to start the log. See [skiffd › Startup and updates](skiffd#startup-and-updates).

## "Update skiffd to see screens."

The Host's `skiffd` is too old to send screens to the panel. Update it to the version of the app. See [skiffd › Startup and updates](skiffd#startup-and-updates).
