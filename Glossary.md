Names match the code (`apps/desktop/src`), so a term here should always be grep-able. Read this before changing anything that touches the sidebar, the session tree, or keyboard navigation.

## Screen areas

- **Rail** (`#rail`) — the far-left strip of project icons. One tab stop; Up/Down moves between icons.
- **Sidebar / session list / tree** (`#sidebar-scroll`) — the panel next to the rail: worktrees, groups, and sessions for the selected project. "The tree" and "the session list" mean this same panel.
- **Terminal area / canvas** (`host`, the layout tree in `layout.ts`) — everything to the right of the sidebar: one pane, or several arranged in a split.

## Tree contents

- **Worktree** (`.wt-pick`, `data-wt`) — a row for one Git worktree. Enter on it starts a new session there.
- **Group** (`.group-pick`, `data-group`) — a saved split layout of two or more sessions (what the tree shows as, for example, "2 side by side"). Opening a group is what turns it into a split in the terminal area.
- **Session** (`.session-row`, `data-session`) — one agent/terminal instance, backed by a PTY that `skiffd` owns. A session keeps running even if no pane shows it.

## Terminal area contents

- **Pane** (`.cell` in `layout.ts`) — one rectangle in the terminal area showing one session's live terminal. A single session with nothing else open is "one pane, no split."
- **Split** — two or more panes arranged by a `Layout` tree (`{type:"split", dir, a, b}`). A split is the on-screen form of a group.
- **Focused pane** (`S.focused`) — which pane currently owns the keys, as app state. This can be true even when DOM focus is elsewhere (e.g., resting on a tree row) — see "Row keeps the keys" below.

## Keyboard concepts

- **Region** — one of the four Tab stops F6/Shift+F6 cycle through: rail, the "new worktree" button, the session list, the terminal. A keyboard-navigation concept, not a visual container — the sidebar is one region even though it holds worktrees, groups, and sessions.
- **Roving item / `S.roveKey`** — which single row in the tree currently holds the list's one tab stop (roving tabindex pattern). Plain Up/Down/Home/End move this within the sidebar region.
- **Row keeps the keys** — after opening a session from the tree (by click, Enter, or the reveal pause below), DOM focus stays on the tree row, not the terminal. Typed characters still reach the terminal: `passToTerminal()` in `keyboard.ts` forwards them. This is deliberate, so Delete/Escape keep acting on the row's selection state.
- **Reveal pause / debounce** — pausing on a tree row (no key for ~150 ms) opens it, without needing Enter. Moving again within the pause cancels it, so scanning past several rows doesn't flicker the terminal area. Enter opens the current row immediately, skipping the pause.

## The current keybinding scheme

- **Plain Up/Down/Home/End**, focus in the session list: move the roving item in the tree; opening follows after the reveal pause, or immediately on Enter.
- **Left/Right** on a worktree row: collapse or expand it.
- **Shift+Up/Down** on a session row: extend a multi-selection. Enter splits the selection into a group; Escape clears it.
- **Delete/Backspace** on a session or group row: ask to end or remove it.
- **F2**, focus on a session or group row: rename it in place. Enter saves and Escape cancels; either one gives the keys back to the row.
- **Ctrl+Shift+Up/Down** (`session-next`/`session-prev`): step to the next or previous session in the tree from anywhere, and give the keys to its terminal. Use this to move and type.
- **Ctrl+Shift+R** (`rename`): rename from anywhere. In the session list it renames the row with the keys; in a terminal it renames the focused pane's session. After Enter or Escape the keys go back to where they were.
- **Ctrl+Shift+J** (`next-waiting`): jump to the next session that waits for input.
- **Ctrl+Arrow** (`focus-left/right/up/down` in `keys.ts`): move the focused pane to its geometric neighbor within a split. Works from any region, but its natural use is inside a split, panning between panes. Chosen over Ctrl+Alt+Arrow because GNOME and KDE bind that combo to workspace-switching and eat it before the app sees it — see [issue #22](https://github.com/solutionscay/skiff/issues/22) for the fuller keybinding audit this left open. Ctrl+Left/Right does shadow the shell's own word-jump inside a pane; `[keys]` in `projects.toml` can remap it.
- **F6 / Shift+F6** (`region-next`/`region-prev`): step through the four regions above, in order.
- **Ctrl+Shift+L** (`focus-list`): jump into the session list, or back to the terminal — a two-region shortcut for keyboards without F6.
- **F1** (`shortcuts`): the shortcut sheet, built from the live keymap, so `[keys]` overrides show there.
