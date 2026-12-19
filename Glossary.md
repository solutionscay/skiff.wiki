Names match the code (`apps/desktop/src`), so a term here should always be grep-able. Read this before changing anything that touches the sidebar, the session tree, or keyboard navigation.

## Screen areas

- **Side panel / sidebar / tree** (`#sidebar-scroll`, `workspace/sidebar.ts`, `workspace/tree.ts`) — the panel on the left. Its tree view is one tree: the Skiff agent row, the **Projects** box, one box for each fleet, then **Other**. "The tree", "the sidebar" and "the session list" mean this panel.
- **Skippers list** (`#sidebar-view`, `workspace/skippersView.ts`) — the side panel's second view: a flat list with the Skiff agent first, then each fleet Skipper and project Skipper. Tree | Skippers at the top of the panel, View › Show Skippers and Ctrl+Alt+Shift+S (`sidebar-view`) switch the views. See [Skiff agent › The Skippers list](Skiff-agent#the-skippers-list).
- **Pinned section** (`.sk-pinned`, `renderPinned()` in `workspace/skippersView.ts`, `workspace/skipperPins.ts`) — the pinned Skippers of every Host, fixed above the Host sections in the Skippers list. A pin is a Host entry and a scope in localStorage. Each row names its Host in `data-host-entry`. See [Skiff agent › Pinned Skippers](Skiff-agent#pinned-skippers).
- **Skipper face** (`.skipper-face`, `workspace/skipperFace.ts`, `appearance/skipperAvatar.ts`) — a Skipper's avatar: a body with a visor and two eyes, in a color near its pane's theme color. Admiral wears a sailor cap. **Avatar…** (the row menu of a project or fleet Skipper, or its face in Settings › Skippers) picks one of twelve faces, **Shuffle**, a color swatch, **Custom color…** or **Reset color**; `avatar.toml` keeps the choice for this computer's Skippers. For a remote Host's Skippers, the app on this computer keeps it (`workspace/remoteAvatars.ts`). The choice follows a fleet rename, and the app removes it when you remove the Host. The agent icon beside the face on a tree row shows the watcher: teal while it runs, red when it failed (for Admiral, also when none runs), and it turns while the Skipper is idle and the watcher follows open work.
- **Settings** (`#settings`, `appearance/settings.ts`) — the screen that covers the side panel and the terminal area. The pages under the focused Host's name read and change that Host; the pages under **App** stay on this computer. See [Settings](Settings).
- **Picker** (`picker()`, `ui/controls.ts`) — a control that shows a value and opens the app's own menu of values. `ui/controls.ts` also holds the switch, the text field, the combo box and the small button.
- **Combo box** (`comboBox()`, `ui/controls.ts`) — a text field with a list. You type a value, or open the list with ▾, Alt+Down (Option+Down on macOS) or F4. Each row of [Settings › Open with](Open-with) is one.
- **Terminal area / canvas** (`host`, the layout tree in `layout.ts`) — everything to the right of the side panel: one pane, or several arranged in a split.

## Tree contents

- **Skiff agent row** (`.skiff-agent-row`, `workspace/skipperRows.ts`) — the fixed row above the Projects head, with the main Skipper's name: Admiral, or the name in Settings › Skippers. With no session, a click or Enter starts one. See [Skiff agent](Skiff-agent).
- **Project Skipper** (`projectSkipperOf()` in `app/skiffAgent.ts`) — a Skipper for one project. It is the first row of the project block and reads "Skipper", or the name in Settings › Skippers. See [Skiff agent › Project Skippers](Skiff-agent#project-skippers).
- **Fleet Skipper** (`fleetSkipperOf()` in `app/skiffAgent.ts`) — a Skipper for all the projects of one fleet. It is the first row in the fleet's box. See [Skiff agent › Fleet Skippers](Skiff-agent#fleet-skippers).
- **Takeover** (`crates/skiff-client/src/fleet.rs`, `takeover.rs`) — the move of a Skipper's ledger rows to another Skipper, which then ends the first Skipper when it is idle. A running fleet Skipper takes over the project Skippers of its fleet after one confirm: see [Skiff agent › Takeover](Skiff-agent#takeover). `skiff skipper takeover --project P` or `--fleet F` gives a Skipper's rows to Admiral.
- **Section head** (`.tree-head`, `treeSections()`) — the head of a box in the tree: **Projects** (the projects in no fleet), each fleet, then **Other**. The + on Projects adds a project; in a workspace, it also puts projects and fleets in it.
- **Fleet** (`fleet` in `projects.toml`, `.fleet-head`) — a named set of projects with one head in the tree and one cluster in Mission control. Set it with **Add to fleet…** or **Move to fleet…** in the project menu, or drag a project onto a project or a fleet head; drag the head to move the whole fleet. The fleet menu (⋯, right-click or Ctrl+Shift+M) has the [fleet Skipper](Skiff-agent#fleet-skippers) items, **Hide projects**, **Rename fleet…** and **Remove fleet**.
- **Fleet picker** (`promptAction` with `options`, `ui/confirm.ts`) — the dialog of Add to fleet…: a name field over the list of fleets. A new name makes a new fleet. For a project in a fleet, **No fleet: back under Projects** takes it out.
- **Project row** (`.project-pick`, `data-key="project:<name>"`) — the row of one project: its badge, name, ⋯ and chevron. A click, Enter or Space folds or opens it; the ⋯ or a right-click opens the project menu, which also starts sessions. The badge is the project's icon, or its initials (`short` in `projects.toml`, Appearance › Initials…).
- **Fold / rollup** (`folded`, `rollup()` in `tree.ts`) — a section head, project row or worktree row with children can fold. Section head and project folds persist. A folded head or project row shows a rollup: the counts of the sessions under it that wait, work or have unread output.
- **Bare worktree** (`bareWorktree()` in `tree.ts`) — a project's only worktree, when it is the main checkout on its usual branch, or a plain folder. It has no row: its content sits under the project row.
- **Plain folder project** (`kind = "folder"`, `isFolder()` in `model.ts`) — a project whose folder is not in a Git repository. It has no Changes and no New worktree, and Files shows by default.
- **Worktree** (`.wt-pick`, `data-wt`) — a row for one Git worktree, shown when the project has more than a bare worktree. Its +, Ctrl+Shift+T and **New session** in its menu open the session launch menu. See [Worktrees](Worktrees).
- **Group** (`.group-pick`, `data-group`) — a saved split layout with session panes or empty slots. Open a group to show its split. Drag a session onto a group to add it, onto a row of its own group to swap the two, or onto a session outside a group to make a group.
- **Session** (`.session-row`, `data-session`) — one agent/terminal instance, backed by a PTY that `skiffd` owns. A session keeps running even if no pane shows it.
- **Changes / Files** (`.files-head`, `.file-row`) — the sections of a worktree with its changed files and its file tree. The current row shows its preview (see **Peek**). Enter goes into the preview, and Shift+Enter on a change opens the file.
- **Other** (the last `.tree-head`) — the sessions whose folder is under no project worktree. It shows only while such a session exists, and it is not a project.
- **Closed project** (`S.closedProjects`) — a project that stays in `projects.toml` but is out of the tree; reopen it from File › Open closed project, the palette or the welcome screen. **Removing** a project drops it from `projects.toml`. Both end its sessions and leave the folder on disk.
- **Workspace** (`.skiffw`, `workspace/profile.ts`) — a file that names some projects and fleets. While one is open, the tree and the Ledger show those; sessions elsewhere show under **Not in this workspace**. The File menu and the status bar item open, make and edit workspaces.

## Terminal area contents

- **Pane** (`.cell` in `layout.ts`) — one rectangle in the terminal area showing one session's live terminal. A single session with nothing else open is "one pane, no split."
- **Split** — two or more panes arranged by a `Layout` tree (`{type:"split", dir, a, b}`). A split is the on-screen form of a group.
- **Focused pane** (`S.focused`) — which pane currently owns the keys, as app state, drawn with a frame (`.cell.focused`). This can be true even when DOM focus is elsewhere (e.g., resting on a tree row) — see "Row keeps the keys" below. The frame is hidden while a group row is picked (`.group-picked`), since typing then does not reach the pane.
- **Peek / preview** (`.peek`, `terminal/peek.ts`) — the overlay over the terminal area for the current change, file, folder, Changes or Files row. It shows a diff, a terminal tool or a card, and it is not a session. Ctrl+Shift+W closes it. See [Open with](Open-with).
- **Files library** (`#images-dialog`, `appearance/imagesDialog.ts`, `terminal/images.ts`) — the files that you dropped or pasted on a pane. **File › Files…** opens it as a dialog, and Settings › Files shows it as a page. See [Images](Images).
- **Empty slot** (`slot:`, `layoutSlots.ts`) — a place in a group layout that has no session yet. Its picker starts a session there.
- **Focus mode** (`S.focusMode`, `modes.ts`, Ctrl+Shift+E) — the side panel, top bar and status bar hide, and the panes of the current view fill the window. The Ledger panel stays. A move to another view ends it.
- **Maximize** (`S.maximized`, `modes.ts`, Ctrl+Shift+Enter) — only the focused pane shows, with the same parts and the Ledger panel hidden. Pressed after focus mode, it goes back to focus mode. With one pane, maximize and focus mode are the same, except on Admiral's pane.
- **Mission control** (`#mission-control`, `workspace/missionControl.ts`) — the agent hierarchy of each Host as a graph, between the top bar and the status bar. It has two views, **Crew** (the graph) and the **Recorder**. See [Mission control](Mission-control).
- **Recorder** (`workspace/missionControl/recorder.ts`) — Mission control's second view: one lane for each session on a time axis. See [Mission control › Recorder](Mission-control#recorder).

## Hosts

These terms come from the Host contract, `docs/v2/Host-API.md`. See [Hosts](Hosts).

- **Host** (`HostId` in `crates/skiff-host-api`) — the machine and account that own host-scoped data: projects, fleets, worktrees, Git, files and images, sessions and groups, the ledger, Skipper, task types and agents. Its opaque `HostId` is its durable identity. It never comes from a hostname, an endpoint, a socket or a PID. If data would differ on another Host, it comes from that Host.
- **Endpoint** (`Endpoint` in `crates/skiff-host-api`) — a way to reach a Host: `Local { socket }` or `Ssh { hostname, account, port, socket }`. A Host can have more than one endpoint.
- **Focused Host / shown Host** (`focusConnection()` in `app/connections.ts`, `shownHost()` in `app/hosts.ts`, `.focused-host`) — the one Host whose panes the terminal area shows and whose pages Settings shows. The side panel shows a tree for each connected Host (see **Host section**). The focused Host is the Host of the last tree that you clicked or moved the keys into. `docs/v2/Host-API.md` calls it the selected Host.
- **Host section** (`.host-section`, `.host-head`, `workspace/sidebar.ts`) — the tree of one connected Host in the side panel. With more than one Host, each section has a head. See [Hosts › Host trees](Hosts#host-trees).
- **Capability** (`Capability` in `crates/skiff-host-api`) — `{ name, version }`, the major contract of one feature, written `name@version`, for example `sessions@1` or `session_terminal@1`. The app shows a feature only when the Host has its capability. Unknown names and majors are kept as metadata and ignored, unless an operation needs them.

## Keyboard concepts

- **Region** — one of the Tab stops F6/Shift+F6 cycle through: the tree and the terminal. The + and ⋯ buttons are not stops; their actions are in the Ctrl+Shift+M menus. A keyboard-navigation concept, not a visual container — the tree is one region even though it holds fleets, projects, worktrees, groups, and sessions.
- **Current row / roving item** (`S.roveKey`, `.current`, `currentRow()`) — the one highlighted row in the tree, which also holds the list's one tab stop (roving tabindex pattern). Ctrl+Shift+Up/Down moves it through every row, fleet heads and project rows included, and opens what it lands on right away.
- **Row keeps the keys** — after you open a session from the tree, DOM focus stays on its row, so Delete, Escape and F2 act on the row. Typed characters and plain arrows still go to the terminal (`passToTerminal()` in `keyboard.ts`).
- **Highlighted target** — the row or pane that a key acts on. See [Design › Interaction rules](Design#interaction-rules).
- **Menu hint keys** (`hintKey()` in `ui/menu.ts`) — a menu shows each item's key on the right. While the menu is open, that key picks the item for the menu's own target. Enter always picks the lit item, so Ctrl+Shift held from the opening key does not run Maximize.
- **Palette / switcher** (`switcher`, `commands.ts`) — Ctrl+Shift+P: every command, session and project by name. While it is open, it holds every app key except its own.

## The current keybinding scheme

Skiff uses Ctrl+Shift+letter (⌘+Shift on macOS) and leaves bare Ctrl to the terminal. `[keys]` in `client.toml` overrides any action. This page names only the keys that move you around. **F1** (`shortcuts`) shows the full live keymap.

- **Ctrl+Shift+Up/Down** (`session-prev`/`session-next`): the previous or next row in the tree, and open it. In focus mode or maximize, the previous or next pane of the view. In Settings, the previous or next page. Plain Up/Down/Home/End do not move rows.
- **Ctrl+Shift+Left** (`list-project`): from the terminal to the current project's row, or to the fleet head for a fleet Skipper. In the side panel, it does nothing. From the Ledger, back to Admiral's pane. In Settings, to the page list.
- **Ctrl+Shift+Right** (`list-back`): from a project row or fleet head back to the row of the session on screen. From Admiral's pane, into the Ledger. In Settings, into the page.
- **Ctrl+Shift+Home** (`list-main`): to the current project's main worktree row. A bare worktree has no row, so the key does nothing there.
- **F6 / Shift+F6** (`region-next`/`region-prev`): step between the tree and the terminal.
- **Ctrl+Shift+M** (`project-menu`): the menu of the highlighted row; with no row, the project menu. On a row, the Menu key and Shift+F10 open the same menu.
- **Ctrl+Shift+P** (`palette`): every command, session and project by name.
- **Ctrl+Shift+A** (`mission-control`): open or close Mission control. See [Mission control › Keys](Mission-control#keys).
- **Ctrl+Alt+Shift+Arrow** (`focus-left/right/up/down`): move pane focus within a split.
