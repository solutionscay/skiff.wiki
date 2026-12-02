Mission control shows the whole agent hierarchy of each connected Host as a graph, over the whole window: Admiral at the top, the fleet and project Skippers under it, each project a cluster of session cards, and the connectors between them from the ledger. Use it to see who works, who waits, who gave what to whom, and to go to one of them.

Mission control has two views. **Crew** is the graph. The **Recorder** puts the same sessions on a time axis. See [Recorder](#recorder).

The keys on this page are the defaults. On macOS, Ctrl+Shift is ⌘+Shift. `[keys]` in `client.toml` can change them, and F1 shows the keys in use.

## Open and close

- Press **Ctrl+Shift+A**, or pick **View › Mission control** in the menu bar or the palette (Ctrl+Shift+P). The menu item is off when the Host's `skiffd` cannot send screens.
- Press **Ctrl+Shift+A** again or **Esc** to close it.

**Crew | Recorder**, at the right of the search, switches the view. The focus mode key, **Ctrl+Shift+E**, switches it too. Mission control opens on the last view you picked. Skiff keeps it as `mission_view` under `[appearance]` in `client.toml`.

Crew opens fitted to the whole graph, then closer on the focused session when the fit is small. **Home** fits the graph again.

## What Crew shows

- **Admiral** at the top left, with its hand-offs and tasks.
- **Admiral and each Skipper** are terminal windows. A window has the pane header (the agent icon, the name and the program's note, with no state mark) and a body. The body has two columns with a 1px rule between them. The face is in the left column. The state is in the right column. The body wears the theme of the pane: the session theme, else the project theme, else the app theme.
- The **state column** has three lines. First, the state word in its state color, with a detail: the time in the state when it works, the cause when it waits (bell, approval, action or blocked), or the clock time when it is done. Second, the current ledger task: the open hand-off to the Skipper, else the first open task it owns, else "no task". Third, the counts: Admiral's open hand-offs and tasks, or a Skipper's open tasks, then how many of their panes wait.
- The windows have three sizes, set by the face: Admiral 88 px, a fleet Skipper 72 px and a project Skipper 56 px.
- A Skipper's header shows the number of its 1..9 key. The numbers follow the Skippers list, so a Skipper has the same number in both places. With more than one Host, the numbers go on from one frame to the next, up to 9. The clusters stay in tree order.
- A **cluster** is a tidy tree: a fleet, a project in no fleet, or **Other**. The Skipper's window is on top. Its projects and sessions hang under it, indented, on a rail from the bottom of the face. A fleet is also a frame. A project in a fleet that has its own Skipper hangs its sessions on that Skipper's rail inside the frame. Projects with no sessions are left out. **Other** is the last cluster: the sessions in no project.
- A **card** is one session: a head with a light tint of the project color and the time in its state, then the state mark, the agent icon, the title and a line with its ledger task and uid, or the shell's program, or its state. A waiting card's head fills with the waiting color.
- A **connector** links a parent to a child, from the bottom middle of the parent's face (or a card's foot). It has right angles and rounded corners. Admiral to a Skipper is a hand-off. A Skipper to a pane is a task. Admiral to a pane is its own task. A plain session has no connector. A connector is solid while work runs on the child's side. It is dotted while the parent waits on the child: Admiral on a sent hand-off, or a Skipper on a task whose child ended its turn. A done result that the parent has not reported keeps a dotted line in the done color until the parent reports it. When a result arrives, one dot runs once along the line from the child to the parent. Reduced motion skips the dot. A connector takes the child's state color: blue while it works, amber while it waits, grey when it is idle or done. A child with work under it that needs you draws amber, so the line to its Skipper and to Admiral shows it. Admiral's connectors go down the lane to the left of the target's cluster and come in through the cluster's edge. They cross no card and no cluster head. A connector is 2px wide while it works or waits, and 1.5px when it is idle or done. Where connectors share a run, waiting shows over working, and working over idle.
- A **plan** is a caption above its cards in the cluster, with the number of its tasks that are done.
- The **panel** under the canvas shows the lit card: the last 12 lines of its screen, read-only text from `skiffd` once a second, and its task, owner, state and result, or a Skipper's hand-offs. **Ctrl+Alt+Shift+L**, or the chevron in its head, folds the panel to a rail.
- The top bar counts the sessions on the board and the sessions that wait.
- Each level shows one state signal. A card has its state mark. A connector has its child's state color. A window says its state in words. A frame head (Host, fleet or project) shows only how many sessions wait.
- With more than one Host connected, each Host is a frame with a 40px head: the Host icon, the name, and the count of its sessions that wait. A Host that is not up shows "Connecting to HOST" or "Needs attention" in its head, and its frame is dim and takes no clicks. The frames are in two columns: this computer first, then the other Hosts in the order of the Hosts list. With one Host up, the board has no frame and no head.

A Host whose Skiff has no ledger shows the cards and no connectors, with one line under the top bar that says so.

## Layout

The data sets the layout. Nothing on the board is dragged, and no setting changes it.

- The clusters are in the order of the sidebar.
- The clusters flow left to right in cells of equal size. A row holds min(4, ceil(sqrt(n))) clusters, where n is the number of clusters. Then the row wraps. A row is as tall as its tallest cluster.
- Admiral is at the top left. Its trunk runs down the left edge and turns right into each row.
- The size of the window is not an input. A resize moves nothing. **Home** fits the graph to the new size.
- A new session can change the height of a row. Nothing else moves.
- The background is plain. It has no dot grid.

## Dimming

The board has one view. Idle, working and waiting cards show as they are, and a waiting card keeps its amber head.

- A card dims only when its session is done: its program and its shell exited. Its connector dims with it.
- A cluster or a plan dims only when all its sessions are done.
- The search also dims the cards that do not match. See [Search](#search).

A waiting card out of view shows as an amber square at the edge of the view, toward it. Click the square to bring the card into view.

## Move the view

- Drag empty space, or use the wheel, to pan. Shift+wheel pans sideways.
- Ctrl+wheel (⌘+wheel on macOS) zooms at the pointer. The buttons at the bottom right zoom and fit.
- Cards and clusters do not move. A drag never reorders them.
- Click a cluster head to light its first card. Fleet and project clusters stay open.
- **Ctrl+Shift+M** opens the board menu: **Fit** fits the graph.

Skiff keeps the panel's fold on this computer, for each Host.

## Search

Press **Ctrl+Shift+P** to search the cards on the board. The search matches the project, the agent, the title, the task and the state. With more than one Host, it also matches the Host name. The cards that do not match dim.

On Crew and the Recorder, you can also type: a key that types a character goes into the search, and the board filters at once. The board's own keys go first: the arrows, Enter, Shift+Enter, `=`, `+`, `-`, Home, End, Page Up, Page Down and the action keys. Space and keys with Ctrl, Alt or ⌘ never type. In the search, `=` and `-` type. On the Recorder, the search matches the lane name, the agent and the session id, and the lanes that do not match dim.

- Up, Down, Enter and the action keys work in the search. Left and Right move the cursor in the search text.
- The first **Esc** clears the search and gives the keys back to the lit card, lane or task. The next **Esc** closes mission control.
- The search stays when you close and open mission control again, until Esc clears it.

The board is read-only. Keys do not go to the sessions, and the panes keep their size.

## Keys

These are Crew's keys. The Recorder gives some of them its own meaning. See [Recorder keys](#recorder-keys).

| Key | Action |
| --- | --- |
| Up / Down / Left / Right | Light the nearest card that way on the board: a session, a Skipper or Admiral, in any cluster. A card on the same column (Up/Down) or row (Left/Right) comes first. A run of moves keeps its column or row. At the edge, the light stays. A cluster is never lit. Ctrl+Shift+Arrows do the same. |
| Enter | Close mission control and go to the lit session. |
| Home | Fit the graph. |
| = / - | Zoom in or out. |
| Ctrl+Shift+P, or type | Search the cards on the board. Press Ctrl+Shift+P again to go back to the board. |
| Ctrl+Shift+E | Switch between Crew and the Recorder. |
| Ctrl+Shift+Enter | Go to the lit session, maximized. Press it again to go back to mission control. |
| Ctrl+Shift+J | Light the next waiting card and bring it into view. |
| Ctrl+Shift+1..9 (⌘+Option+1..9 on macOS) | Close mission control and go to the Skipper card with that number. |
| Ctrl+Alt+Shift+L | Fold or open the panel under the canvas. |
| Ctrl+Shift+M | The board menu: Fit. |
| Ctrl+Shift+L | Close mission control and go to Admiral. If it does not run, start it. |
| Ctrl+Shift+, | Close mission control and open Settings. |
| Ctrl+Shift+. (⌘+Shift+. on macOS) | Close mission control and open Settings › Usage. |
| Ctrl+Shift+A or Esc | Close mission control. When the search has text, the first Esc clears it. |
| Ctrl+Shift+Q (⌘+Q on macOS) | Quit. |

Other app keys do nothing while mission control is open.

## Mouse

- Move the pointer over a card to light it. Click a card to go to that session.
- Drag to pan. The wheel pans, Ctrl+wheel zooms.

## Recorder

The Recorder shows the Ledger's work on a time axis, one lane for each session. Use it to see what each session did and when: how long it worked, how long it waited for you, and which tasks it had.

The Recorder has one view, with no presets and no filters. It opens at the live edge and follows now. The first time, the window is about the last hour. Skiff keeps the window's length for the next open.

### Lanes

- The lanes are in the tree's order, in one block for each Host. With more than one Host, each block has a head with the Host's name.
- **Admiral** has the first lane, with a 40px face. Then each fleet Skipper (28px face) and each project Skipper (20px face). A Skipper that restarted keeps its lane, with one bar for each of its sessions.
- Each **agent session** has a lane under its project's head, oldest first. The lane shows the agent icon, the pane name and the first 8 characters of the session id. **Other** is the last group: the sessions in no project. A plain shell gets no lane.
- When the sessions do not fit in the view, all session lanes go thin: 14px, with the agent icon and the pane name at 11px. A thin lane does not show the session id.
- A lane that waits now fills its name cell with the waiting color.
- The lanes are the sessions that run in the window. The set changes only when you move the window, when a session starts (its lane comes at the end of its group), and once a minute while the window follows. The minute check waits while the pointer is over the lanes. Lanes never jump while you read them.
- Nothing folds.

### Marks

Amber shows only waits.

| Mark | Meaning |
| --- | --- |
| Full bar in the working color (blue) | The session works. |
| Full amber bar | The session waits for you, at its true length. Its kind follows it when there is room: "permission: Bash …", "question", "auth", "prompt", "title" or "bell". |
| Flat thin line | The session is idle. |
| Dashed thin line | Shell: the agent exited and the shell runs in front. |
| No bar | The session does not run. |
| Dotted end | The session was lost: `skiffd` stopped and did not bring it back. |
| "stalled" | After the working bar, now only: the agent shows no progress. |
| Bracket under the bar | A task, from its send to its end. It is dotted while the task is not sent. Brackets that overlap stack on up to three lines. |
| Bracket on a Skipper's lane | A hand-off to that Skipper, from its send to its end. |
| Send tick | A thin vertical line at the send, from the sender's lane to the lane of the task or hand-off. Sends close together from one sender merge into one tick. |
| Task words | After the bracket: the title, then what the task needs now (such as "asks approval" or "blocked"), "failed" in red, "interrupted", "unobserved", "pane gone", "elsewhere", "Result flushed", "reported" or "N of M reported" on a hand-off, "sent ×N", and the plan's title on its first task. The words show all or nothing. |
| Commit chip | The first 7 characters of the task's commit. |
| Result chip | The result icon. Click it to open the result. |
| Faint hatch | Time that the Recorder has not read from the session log yet. It goes when the read comes in. |
| Line from top to bottom | Now. |

### The window and the navigator

The foot of the Recorder holds the window's range and length, with "follows now" while it follows, and the navigator.

- The navigator's strip spans 6 hours, 1 day, 7 days or the whole reach. It shows hour or day marks, the session starts, now, and the window as a box. The time outside the box is shaded. The box shows the window's length.
- The strip takes the shortest span in which the window fills less than half the strip. It picks the span when the Recorder opens, when you let go of the box or an edge, after **=** or **-**, and when Ctrl+wheel stops. The span never changes during a drag.
- Drag the box to move the window back or forward. Drag an edge of the box to widen or narrow the window. The shortest window is 1 minute. At an end of the strip, the box pans the strip, and the span stays. When you let go, the strip picks its span.
- Click the strip outside the box to center the window there.
- The window goes back as far as the session log keeps rows: 30 days by default. See [Session log](#session-log).
- A window that ends at now follows now at a fixed scale.

### Recorder keys

| Key | Action |
| --- | --- |
| Up / Down | Light the lane above or below. After each lane, its task brackets in the window. |
| Left / Right | Move the window back or forward by a tenth of its length. |
| Page Up / Page Down | Move the window back or forward by its length. |
| = or + / - | Zoom the window in or out. |
| Home | Go to the start of the session log, with the same length. |
| End | Go back to now and follow it, with the same length. |
| Enter | On a lane, go to its session while it runs. On a task, do what a click on its Ledger row does. |
| Shift+Enter | On a task, do what the icon of its Ledger row does. On a lane, the same as Enter. |
| Ctrl+Shift+Enter | Go to the lit session, maximized. |
| Ctrl+Shift+J | Light the next lane that waits now, the oldest wait first. |
| Type, Ctrl+Shift+P | Search the lanes. |
| Esc | Clear the search. Without a search, close mission control. |

The other keys in [Keys](#keys) work as on Crew. F1 lists the Recorder's keys under Mission control.

### Recorder mouse

- Drag the lanes sideways to move the window. A press that moves less than 4 px is a click.
- Ctrl+wheel (⌘+wheel on macOS) zooms the window at the pointer.
- Shift+wheel, or a sideways scroll on a trackpad, moves the window. The wheel scrolls the lanes up and down.
- Click a lane to light it and go to its session. Click a task bracket to light it and do what a click on its Ledger row does.

### Session log

The Recorder reads each Host's session log. `skiffd` writes each session's state changes to `session-log.db`, beside `workspace.json`. It records:

- each session's start and exit, with its agent, name, folder and Skipper;
- each change of state (working, waiting, idle and shell), with the cause of a wait and the kind of a blocked report.

A change that goes back within 2 seconds is not written. Output, titles and progress write nothing.

The Host serves the log read-only, in bounded windows. The Recorder reads the window first, then the rest of the navigator's span. A part that no read holds yet shows the hatch. The rows stay through a reconnect. The live states that the view saw join the log's rows in order.

Settings › Disk use has a **Session log** row with the log's size and the days it keeps. On keeps 30 days. Off keeps all rows. A prune keeps each session's state at the cutoff, so a wait that began before it still shows. The value is `log_days` under `[sessions]` in the Host's `projects.toml`. A remote Host's page has no Session log row.

A Host with no session log shows its live sessions from the time the Recorder opened. Restart `skiffd` to start the log. See [skiffd › Startup and updates](skiffd#startup-and-updates).

## "Update skiffd to see screens."

The screen in the panel comes from `skiffd`. An older `skiffd` cannot send it, and the panel shows this line. Update `skiffd` to the version of the app. See [skiffd › Startup and updates](skiffd#startup-and-updates).
