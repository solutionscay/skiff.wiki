Mission control shows the Host's whole agent hierarchy as a graph, over the whole window: Admiral at the top, the fleet and project Skippers under it, each project a cluster of session cards, and the strings between them from the ledger. Use it to see who works, who waits, who gave what to whom, and to go to one of them.

The keys on this page are the defaults. On macOS, Ctrl+Shift is ⌘+Shift. `[keys]` in `projects.toml` can change them, and F1 shows the keys in use.

## Open and close

- Press **Ctrl+Shift+A**, or pick **View › Mission control** in the menu bar or the palette (Ctrl+Shift+P). The menu item is off when the Host's `skiffd` cannot send screens.
- Press **Ctrl+Shift+A** again or **Esc** to close it.

The board opens fitted to the whole graph, then closer on the focused session when the fit is small. **Home** fits the graph again.

## What it shows

- **Admiral** at the top, with its hand-offs and tasks. Its mark is the watcher.
- A Skipper's card shows its face, its model icon, and the number of its 1..9 key. The numbers go down each fleet: the fleet Skipper, then its project Skippers. The Skippers of projects in no fleet come last.
- A **fleet** is a frame. Its Skipper's card is at the top of the frame, and its projects are clusters in a row under it. A project in no fleet is a cluster with its Skipper's card above it. Projects with no sessions are left out. **Other** is the last cluster: the sessions in no project.
- A **card** is one session: a head in the project color with the time in its state, then the state mark, the agent icon, the title and a line with its ledger task and uid, or the shell's program, or its state. A Skipper's card shows how many of its panes work, wait and are open.
- A **string** runs from a parent's foot to a child's pin. Admiral to a Skipper is a hand-off, with the hand-off's title on the string. A Skipper to a pane is a task; Admiral to a pane is its own task. A plain session has no string. The string takes the child's state color: blue with dashes that march while it works, amber while it waits, grey when it is done.
- A **plan** is a caption above its cards in the cluster, with the number of its tasks that are done.
- The **panel** under the canvas shows the lit card: the last 12 lines of its screen, read-only text from `skiffd` once a second, and its task, owner, state and result, or a Skipper's hand-offs. **Ctrl+Alt+Shift+L**, or the chevron in its head, folds the panel to a rail.
- The top bar counts the sessions on the board and the sessions that wait.

A Host whose Skiff has no ledger shows the cards and no strings, with one line under the top bar that says so.

## Running / All

The search cell in the top bar has two parts at its right: **Running** and **All**.

- **Running** dims every card, cluster and string that does not work or wait. Nothing moves. A project with no running session folds to one card with its counts, and opens again when a session in it starts. Running is the default.
- **All** shows every card as it is.
- Each part shows how many sessions it has. The count includes only the sessions that the search finds.
- Click a part, or press **Ctrl+Shift+E**, to change it.
- Skiff keeps the choice in `projects.toml`, `[appearance] mission_filter`. Mission control opens with the last choice, also after a restart.

A waiting card out of view shows as an amber square at the edge of the view, toward it. Click the square to bring the card into view.

## Move things

- Drag empty space, or use the wheel, to pan. Shift+wheel pans sideways.
- Ctrl+wheel (⌘+wheel on macOS) and a pinch zoom at the pointer. The buttons at the bottom right zoom and fit.
- A thing moves only inside its parent. Drag a card to reorder it in its cluster: the other cards make room, and the card snaps into a slot. A card never leaves its frame.
- Drag a project cluster by its head, or by its Skipper's card. In a fleet, the cluster moves inside the fleet frame, and the frame grows to hold it. The cluster cannot leave the fleet.
- A fleet frame, a project in no fleet, Other and Admiral move freely on the canvas.
- A drop outside the parent springs back to the last valid place. A drop never changes the project or the fleet of a session: a session's project comes from its folder.
- A moved cluster keeps its offset from its automatic place, and a cluster keeps the order of its cards, so a new session or a fold does not undo a move.
- Click the chevron in a cluster head, or double-click the head, to fold the cluster to one card. Its strings then tie to that card.
- **Ctrl+Shift+M** opens the board menu: **Arrange** puts everything back on the grid, **Fit** fits the graph, **Fold all** and **Open all** fold or open every project.

Skiff keeps the moves, the folds and the panel's fold on this computer, for each Host.

## Search

Press **Ctrl+Shift+P** to search the cards on the board. The search matches the project, the agent, the title, the task and the state. The cards that do not match dim.

- Up, Down, Enter and the action keys work in the search. Left and Right move the cursor in the search text.
- The first **Esc** clears the search. The next **Esc** closes mission control.
- The search stays when you close and open mission control again, until Esc clears it.

The board is read-only. Keys do not go to the sessions, and the panes keep their size.

## Keys

| Key | Action |
| --- | --- |
| Up | Light the parent: a card's cluster, a cluster's Skipper, a Skipper's Admiral. Ctrl+Shift+Up does the same. |
| Down | Light the first card under the lit one. Ctrl+Shift+Down does the same. |
| Left / Right | Light the card beside the lit one, under the same parent. Ctrl+Shift+Left/Right do the same. |
| Enter | Close mission control and go to the lit session. On a cluster, its first session. |
| Space | Fold or open the lit cluster. On a fleet, fold or open every project in it. |
| Home | Fit the graph. |
| = / - | Zoom in or out. |
| Ctrl+Shift+E | Running or All. |
| Ctrl+Shift+P | Search the cards on the board. Press it again to go back to the board. |
| Ctrl+Shift+Enter | Go to the lit session, maximized. Press it again to go back to mission control. |
| Ctrl+Shift+J | Light the next waiting card and bring it into view. |
| Ctrl+Shift+1..9 (⌘+Option+1..9 on macOS) | Close mission control and go to the Skipper card with that number. |
| Ctrl+Alt+Shift+L | Fold or open the panel under the canvas. |
| Ctrl+Shift+M | The board menu: Arrange, Fit, Fold all, Open all. |
| Ctrl+Shift+L | Close mission control and go to Admiral. If it does not run, start it. |
| Ctrl+Shift+, | Close mission control and open Settings. |
| Ctrl+Shift+A or Esc | Close mission control. When the search has text, the first Esc clears it. |
| Ctrl+Shift+Q (⌘Q on macOS) | Quit. |

Other app keys do nothing while mission control is open.

## Mouse

- Move the pointer over a card to light it. Click a card to go to that session. Click a folded cluster to go to its first session.
- Drag to pan. Drag a card to reorder it in its cluster. Drag a cluster head to move the cluster inside its fleet, or on the canvas. The wheel pans, Ctrl+wheel zooms.

## "Update skiffd to see screens."

The screen in the panel comes from `skiffd`. An older `skiffd` cannot send it, and the panel shows this line. Update `skiffd` to the version of the app. See [skiffd › Startup and updates](skiffd#startup-and-updates).
