Names match the code (`apps/desktop/src`), so a term here should always be grep-able. Read this before changing anything that touches the sidebar, the session tree, or keyboard navigation.

## Screen areas

- **Rail** (`#rail`) — the far-left strip of project icons, with + at the bottom (add a project, or reopen a closed one). One tab stop; Ctrl+Shift+Up/Down steps between projects. Plain arrows do nothing here.
- **Sidebar / session list / tree** (`#sidebar-scroll`) — the panel next to the rail: the project row, then worktrees, groups, sessions, and the Changes and Files sections for the selected project. "The tree" and "the session list" mean this same panel.
- **Terminal area / canvas** (`host`, the layout tree in `layout.ts`) — everything to the right of the sidebar: one pane, or several arranged in a split.

## Tree contents

- **Project row** (`.project-pick`, `data-key="project:<name>"`) — the list's first row: the project name, and a ⋯ button for the project menu. Enter or Space opens or closes all its worktrees (Right opens, Left closes); Delete/Backspace asks to close or remove the project.
- **Worktree** (`.wt-pick`, `data-wt`) — a row for one Git worktree. Enter or Space opens or closes it (Right opens, Left closes). Its + button (`.wt-plus`), shown on hover or on the current row, starts a session; from the keyboard that is Ctrl+Shift+T, or New session in the row's Ctrl+Shift+M menu.
- **Group** (`.group-pick`, `data-group`) — a saved split layout of two or more sessions (what the tree shows as, for example, "2 side by side"). Opening a group is what turns it into a split in the terminal area.
- **Session** (`.session-row`, `data-session`) — one agent/terminal instance, backed by a PTY that `skiffd` owns. A session keeps running even if no pane shows it.
- **Changes / Files** (`.files-head`, `.file-row`) — per-worktree sections listing changed files and the file tree. Enter or Space opens or closes a header or folder; landing on a changed file loads its diff.
- **Closed project** (`S.closedProjects`) — a project kept in `projects.toml` with its settings but taken off the rail. Reopen it from the rail's + menu, File › Open closed project…, or the switcher. **Removing** a project drops it from `projects.toml`. Both end its sessions and leave the folder on disk.

## Terminal area contents

- **Pane** (`.cell` in `layout.ts`) — one rectangle in the terminal area showing one session's live terminal. A single session with nothing else open is "one pane, no split."
- **Split** — two or more panes arranged by a `Layout` tree (`{type:"split", dir, a, b}`). A split is the on-screen form of a group.
- **Focused pane** (`S.focused`) — which pane currently owns the keys, as app state, drawn with a frame (`.cell.focused`). This can be true even when DOM focus is elsewhere (e.g., resting on a tree row) — see "Row keeps the keys" below. The frame is hidden while a group row is picked (`.group-picked`) or the keys are on the rail (`.at-rail`), since typing then does not reach the pane.
- **Focus mode** (`S.focusMode`, `modes.ts`) — the rail, the tree, the top bar and the status bar hide; the panes of the current view fill the window. Keys that move in the rail or tree do nothing. Going to another view (Next waiting, the palette, Back, a project key) ends it.
- **Maximize** (`S.maximized`, `modes.ts`) — only the focused pane shows, with the same chrome hidden. Ctrl+Shift+Up/Down step to the next or previous pane of the view and maximize it in its place; Ctrl+Shift+Left/Right do nothing. Going to another view ends it.

## Keyboard concepts

- **Region** — one of the three Tab stops F6/Shift+F6 cycle through: rail, the session list, the terminal. The + and ⋯ buttons are not stops; their actions are in the Ctrl+Shift+M menus. A keyboard-navigation concept, not a visual container — the sidebar is one region even though it holds worktrees, groups, and sessions.
- **Current row / roving item** (`S.roveKey`, `.current`, `currentRow()`) — the one highlighted row in the tree, which also holds the list's one tab stop (roving tabindex pattern). Ctrl+Shift+Up/Down moves it and opens what it lands on right away.
- **Rail level** (`S.atRail`) — after Ctrl+Shift+Left, the keys are on the rail: no row is lit, no pane is framed, the panes stay as they were. Ctrl+Shift+Up/Down then steps projects; Ctrl+Shift+Right goes back into the list. Focus landing anywhere outside the rail, its menus and its dialogs ends it.
- **Row keeps the keys** — after opening a session from the tree (by click, Enter, or Ctrl+Shift+Up/Down), DOM focus stays on the tree row, not the terminal. Typed characters, plain arrows included, still reach the terminal: `passToTerminal()` in `keyboard.ts` forwards them and moves the keys there. This is deliberate, so Delete/Escape/F2 keep acting on the row.
- **Highlighted target** — keys that act on "this" (Ctrl+Shift+M, R, X, T) act on the current row. On the rail level they act on the project; with no row, on the focused pane. Ctrl+Shift+W follows the row with DOM focus, so a highlight left on a session row does not pull a session out of its group.
- **Menu hint keys** (`hintKey()` in `ui/menu.ts`) — a menu shows each item's key on the right. While the menu is open, that key picks the item for the menu's own target. Enter always picks the lit item, so Ctrl+Shift held from the opening key does not run Maximize.
- **Palette / switcher** (`switcher`, `commands.ts`) — Ctrl+Shift+P: every command, session and project by name. While it is open, it holds every app key except its own.

## The current keybinding scheme

Skiff uses Ctrl+Shift+letter (⌘+Shift on macOS) and leaves bare Ctrl to the terminal. `[keys]` in `projects.toml` overrides any action; F1 shows the live keymap.

- **Ctrl+Shift+Up/Down** (`session-next`/`session-prev`): the next or previous row in the tree — project, worktree, group, session, Changes or Files — from anywhere, opening it. On the rail, the next or previous project. In focus mode or maximize, the next or previous pane of the view. Plain Up/Down/Home/End do not move rows.
- **Ctrl+Shift+Left/Right** (`list-project`/`list-back`): to the rail level and back into the list.
- **Enter / Space** on a project, worktree, Changes/Files header or folder: open or close it. **Left/Right** close/open the same rows.
- **Enter** on a session or group row: open it now.
- **Ctrl+Shift+M** (`project-menu`): the menu of the highlighted row (project, worktree, group, session, Changes or Files); on the rail, the project menu. The Menu key and Shift+F10 open the same row menu.
- **Ctrl+Shift+T** (`new-session`): start a session in the highlighted row's worktree, as its + does; else in the focused pane's worktree.
- **Ctrl+Shift+N** (`new-worktree`), **Ctrl+Shift+O** (`add-project`).
- **Shift+Up/Down** on a session row: extend a multi-selection. Enter splits the selection into a group; Escape clears it.
- **Delete/Backspace** on a session or group row: ask to end or remove it. On a project row or rail icon: ask to close or remove the project.
- **F2**, focus on a session or group row: rename it in place. Enter saves and Escape cancels; either one gives the keys back to the row.
- **Ctrl+Shift+R** (`rename`): rename from anywhere. In the session list it renames the row with the keys; in a terminal it renames the focused pane's session. After Enter or Escape the keys go back to where they were.
- **Ctrl+Shift+X** (`theme`): the theme of the highlighted target. A session row or the focused terminal gets a session theme, a group row a group theme; on the rail or a project, worktree, Changes or Files row, the project theme. Each picker names its scope in its title. The app theme is in Settings › Appearance.
- **Ctrl+Shift+W** (`close-pane`): close the focused pane; the session keeps running. With DOM focus on a session row, take it out of its group; on a group row, ungroup.
- **Ctrl+Shift+D / S** (`split-right`/`split-down`): add a pane right of or below the focused one.
- **Ctrl+Shift+E** (`focus-mode`) and **Ctrl+Shift+Enter** (`maximize`): the two modes above.
- **Ctrl+Shift+P** (`palette`): the palette.
- **Ctrl+Shift+Z / Y / K / G / H** (`project-folder`, `project-copy-path`, `project-color`, `project-changes`, `project-files`): show the project in the file manager, copy its path, pick its color, show or hide Changes, show or hide Files.
- **Ctrl+Shift+J** (`next-waiting`): jump to the next session that waits for input. **Ctrl+Shift+B** (`back`): back to the last session.
- **Ctrl+Shift+Alt+Arrow** (`focus-left/right/up/down`): move the focused pane to its geometric neighbor within a split. Alt keeps Ctrl+Shift+Arrow free for list moves and terminal selection, and avoids Ctrl+Alt+Arrow, which GNOME and KDE take for workspace switching — see [issue #22](https://github.com/solutionscay/skiff/issues/22).
- **Ctrl+Shift+1…9**: select project 1 through 9.
- **F6 / Shift+F6** (`region-next`/`region-prev`): step through the three regions above, in order.
- **F1** (`shortcuts`): the shortcut sheet, built from the live keymap, so `[keys]` overrides show there.
- Copy, paste, find, font size, Settings and Quit (`copy`, `paste`, `find`, `font-bigger`, `font-smaller`, `font-reset`, `settings`, `quit`) are Ctrl+Shift+C, V, F, =, -, 0, comma and Q. On macOS, copy and paste are ⌘+C and ⌘+V.
