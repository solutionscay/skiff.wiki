Mission control shows the whole agent hierarchy of each connected Host as a graph, over the whole window: Admiral at the top, the fleet and project Skippers under it, each project a cluster of session cards, and the connectors between them from the ledger. Use it to see who works, who waits, who gave what to whom, and to go to one of them.

The keys on this page are the defaults. On macOS, Ctrl+Shift is ⌘+Shift. `[keys]` in `client.toml` can change them, and F1 shows the keys in use.

## Open and close

- Press **Ctrl+Shift+A**, or pick **View › Mission control** in the menu bar or the palette (Ctrl+Shift+P). The menu item is off when the Host's `skiffd` cannot send screens.
- Press **Ctrl+Shift+A** again or **Esc** to close it.

The board opens fitted to the whole graph, then closer on the focused session when the fit is small. **Home** fits the graph again.

## What it shows

- **Admiral** at the top left, with its hand-offs and tasks.
- **Admiral and each Skipper** are terminal windows. A window has the pane header (the agent icon, the name, the state mark and the program's note) and a body. The body has two columns with a 1px rule between them. The face is in the left column. The state is in the right column. The body wears the theme of the pane: the session theme, else the project theme, else the app theme.
- The **state column** has three lines. First, the state word in its state color, with a detail: the time in the state when it works, the cause when it waits (bell, approval, action or blocked), or the clock time when it is done. Second, the current ledger task: the open hand-off to the Skipper, else the first open task it owns, else "no task". Third, the counts: Admiral's open hand-offs and tasks, or a Skipper's open tasks, then how many of their panes wait.
- The windows have three sizes, set by the face: Admiral 88 px, a fleet Skipper 72 px and a project Skipper 56 px.
- A Skipper's header shows the number of its 1..9 key. The numbers follow the Skippers list, so a Skipper has the same number in both places. With more than one Host, the numbers go on from one frame to the next, up to 9. The clusters stay in tree order.
- A **cluster** is a tidy tree: a fleet, a project in no fleet, or **Other**. The Skipper's window is on top. Its projects and sessions hang under it, indented, on a rail from the bottom of the face. A fleet is also a frame. A project in a fleet that has its own Skipper hangs its sessions on that Skipper's rail inside the frame. Projects with no sessions are left out. **Other** is the last cluster: the sessions in no project.
- A **card** is one session: a head with a light tint of the project color and the time in its state, then the state mark, the agent icon, the title and a line with its ledger task and uid, or the shell's program, or its state. A waiting card's head fills with the waiting color.
- A **connector** links a parent to a child, from the bottom middle of the parent's face (or a card's foot). It has right angles and rounded corners. Admiral to a Skipper is a hand-off. A Skipper to a pane is a task. Admiral to a pane is its own task. A plain session has no connector. A connector is solid while work runs on the child's side. It is dotted while the parent waits on the child: Admiral on a sent hand-off, or a Skipper on a task whose child ended its turn. A done result that the parent has not reported keeps a dotted line in the done color until the parent reports it. When a result arrives, one dot runs once along the line from the child to the parent. Reduced motion skips the dot. A connector takes the child's state color: blue while it works, amber while it waits, grey when it is idle or done. A child with work under it that needs you draws amber, so the line to its Skipper and to Admiral shows it. Admiral's connectors go down the lane to the left of the target's cluster and come in through the cluster's edge. They cross no card and no cluster head. A connector is 2px wide while it works or waits, and 1.5px when it is idle or done. Where connectors share a run, waiting shows over working, and working over idle.
- A **plan** is a caption above its cards in the cluster, with the number of its tasks that are done.
- The **panel** under the canvas shows the lit card: the last 12 lines of its screen, read-only text from `skiffd` once a second, and its task, owner, state and result, or a Skipper's hand-offs. **Ctrl+Alt+Shift+L**, or the chevron in its head, folds the panel to a rail.
- The top bar counts the sessions on the board and the sessions that wait.
- With more than one Host connected, each Host is a frame with a 40px head: the Host icon, the name, and the counts of its sessions that wait and work. A Host that is not up shows "Connecting to HOST" or "Needs attention" in its head, and its frame is dim and takes no clicks. The frames are in two columns: this computer first, then the other Hosts in the order of the Hosts list. With one Host up, the board has no frame and no head.

A Host whose Skiff has no ledger shows the cards and no connectors, with one line under the top bar that says so.

## Layout

The data sets the layout. Nothing on the board is dragged, and no setting changes it.

- The clusters are in the order of the sidebar.
- The clusters flow left to right in cells of equal size. A row holds min(4, ceil(sqrt(n))) clusters, where n is the number of clusters. Then the row wraps. A row is as tall as its tallest cluster.
- Admiral is at the top left. Its trunk runs down the left edge and turns right into each row.
- The size of the window is not an input. A resize moves nothing. **Home** fits the graph to the new size.
- A new session can change the height of a row. Nothing else moves.
- The background is plain. It has no dot grid.

## Running / All

The search cell in the top bar has two parts at its right: **Running** and **All**.

- **Running** dims every card, cluster and connector that does not work or wait. Nothing moves. Running is the default.
- **All** shows every card as it is.
- Each part shows how many sessions it has. The count includes only the sessions that the search finds.
- Click a part, or press **Ctrl+Shift+E**, to change it.
- Skiff keeps the choice in `client.toml`, `[appearance] mission_filter`. Mission control opens with the last choice, also after a restart.

A waiting card out of view shows as an amber square at the edge of the view, toward it. Click the square to bring the card into view.

## Move the view

- Drag empty space, or use the wheel, to pan. Shift+wheel pans sideways.
- Ctrl+wheel (⌘+wheel on macOS) and a pinch zoom at the pointer. The buttons at the bottom right zoom and fit.
- Cards and clusters do not move. A drag never reorders them.
- Click a cluster head to light its first card. Fleet and project clusters stay open.
- **Ctrl+Shift+M** opens the board menu: **Fit** fits the graph.

Skiff keeps the panel's fold on this computer, for each Host.

## Search

Press **Ctrl+Shift+P** to search the cards on the board. The search matches the project, the agent, the title, the task and the state. With more than one Host, it also matches the Host name. The cards that do not match dim.

- Up, Down, Enter and the action keys work in the search. Left and Right move the cursor in the search text.
- The first **Esc** clears the search. The next **Esc** closes mission control.
- The search stays when you close and open mission control again, until Esc clears it.

The board is read-only. Keys do not go to the sessions, and the panes keep their size.

## Keys

| Key | Action |
| --- | --- |
| Up / Down / Left / Right | Light the nearest card that way on the board: a session, a Skipper or Admiral, in any cluster. A card on the same column (Up/Down) or row (Left/Right) comes first. A run of moves keeps its column or row. At the edge, the light stays. A cluster is never lit. Ctrl+Shift+Arrows do the same. |
| Enter | Close mission control and go to the lit session. |
| Home | Fit the graph. |
| = / - | Zoom in or out. |
| Ctrl+Shift+E | Running or All. |
| Ctrl+Shift+P | Search the cards on the board. Press it again to go back to the board. |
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

## "Update skiffd to see screens."

The screen in the panel comes from `skiffd`. An older `skiffd` cannot send it, and the panel shows this line. Update `skiffd` to the version of the app. See [skiffd › Startup and updates](skiffd#startup-and-updates).
