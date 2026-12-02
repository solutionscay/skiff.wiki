`skiffd` is the Skiff daemon. It owns the pseudo-terminals (PTYs) and the processes for all sessions. The desktop app connects through a local Unix socket.

You can close the window and leave agents at work. When you open Skiff again, it connects to the same daemon.

## Session lifetime

| Action | Result |
|---|---|
| Close or reload the window | Sessions keep running in `skiffd`. |
| Open the window again | Terminals show their current screen and available history. |
| An agent exits | Its terminal returns to an interactive shell. |
| Restart `skiffd` | Running sessions stop. Saved sessions return as new shells. |
| Reboot the computer | Processes stop. Skiff restores the saved workspace when the daemon starts again. |

The daemon keeps a terminal screen and up to 2,000 lines of scrollback per session in memory. A client first receives a snapshot, then live output.

## Schedules

Every 30 seconds, `skiffd` runs `skiff schedule tick` with the `skiff` beside its own binary. That command starts the runs that are due and sends the pending agent steps again. Thus schedules run while the app is closed. A daemon with no `skiff` beside it runs no schedules. A tick that takes more than 120 seconds stops. See [Schedules](Schedules).

## Workspace restore

`skiffd` saves groups, layouts, session IDs, names, folders, terminal sizes, and themes in a workspace file. It saves after changes and on normal shutdown.

After a daemon restart, each saved session starts a shell in its folder with its previous ID. If the folder no longer exists, the shell starts in the home folder.

Beside the workspace file, `skiffd` writes `session-log.db`: each session's start, exit and state changes. Mission control's Recorder reads it. See [Mission control › Session log](Mission-control#session-log).

The workspace file does not save running processes, terminal screens, or scrollback. It saves the last agent of each pane, the mark of the Skiff agent's session, and the mark of each project or fleet Skipper. A restore marks those panes again, so their ledger writes and their watcher keep working. After a daemon restart, a pane offers to resume its last agent. You select the conversation. Only Admiral continues without a prompt, and only when **Continue on restore** is on. See [Skiff agent](Skiff-agent).

## Startup and updates

The app first tries to connect to the socket. If it cannot connect, it starts `skiffd` and tries again. `skiff skipper` does the same. A daemon that `skiff skipper` starts does not belong to the terminal or SSH login that started it. See [Skiff agent](Skiff-agent#runs-apart-from-the-login).

The app finds the daemon binary in this order:

1. The path in `SKIFF_DAEMON`, if set.
2. A `skiffd` binary next to the app executable.
3. `skiffd` on `PATH`.

Packages include the daemon. You do not need to start it separately for normal use.

`skiffd` has its own version, separate from the desktop app version. On connection, the app checks the daemon version and protocol number.

| Daemon state | App behavior |
|---|---|
| Same version and protocol | Uses the daemon. |
| Older version, and the bundled `skiffd` can adopt its sessions | Moves the daemon onto the bundled `skiffd` in place, with no prompt. The daemon keeps its pid, and every session keeps running. The app tries this one time for each app run. |
| Older version that cannot hand over its sessions | Shows **Update needs a restart**. The panel tells why the handover cannot work. The sessions keep running on the old version until you restart `skiffd`. |
| Older version, or the same version with a different protocol, and no live sessions | Stops the daemon with SIGTERM and starts the bundled one. If the daemon does not stop in 3 seconds, it keeps running, and the app shows a warning. |
| Older version with a different protocol, and live sessions | Shows **skiffd incompatible**. Parts of the app can fail. |
| Newer version, any protocol | Uses the daemon. The app never replaces a newer daemon. With the same protocol, it shows **skiffd newer**. With a different protocol, it shows **skiffd incompatible**. |
| The reload starts, but the daemon does not come back | Shows **Reload failed**. The app does not start a new daemon itself. |
| Accepts connections but does not answer the handshake within two seconds | Shows **skiffd not responding**. |

A badge in the top bar shows the warning. Select it to read the cause. Then select **Restart skiffd…**. When sessions run, a dialog lists the sessions that stop. Select **Restart now**, or **When idle** to restart when no agent works. Save your work first. The restart stops running sessions. Panes return as shells in their folders.

## App updates

Skiff checks for an app update at launch. **Help › Check for updates…** checks again. A tag in the top bar shows an update. Select **Install and relaunch** to download it, then **Relaunch**. When the new app starts, it moves `skiffd` onto its new `skiffd`. Every session keeps running. A development build, or a Mac app that runs from its disk image, does not update itself.

The status bar shows the daemon version. After a move, it shows "(updated from <old version>)".

The AppImage runs `skiffd` and `skiff-host` from copies in `<data dir>/skiff/bin/`. Thus a later reload can still find the binary after the AppImage closes.

## Files and paths

One daemon runs on each computer. Release and debug builds use the same socket and the same files.

| File | Path |
|---|---|
| Socket | `<runtime dir>/skiff/skiffd.sock` |
| Log, when the app starts the daemon | Beside the socket: `skiffd.log` |
| Workspace | `<state dir>/skiff/workspace.json` |
| Settings | `<config dir>/skiff/projects.toml` |
| Settings of this computer: keys, appearance and Open with | Beside `projects.toml`: `client.toml`. Skiff makes it at the first such setting, from a copy of those tables in `projects.toml`. |
| Watcher log and lock | Beside the socket: `skiffd.watch.log`, `skiffd.watch.lock` |
| Start lock for `skiff skipper` | Beside the socket: `skiffd.start.lock` |
| Projects service socket and log | Beside the socket: `skiffd-host.sock`, `skiffd-host.log` |
| Host identity | Beside `projects.toml`: `local-host-id` |
| Known Hosts | Beside `projects.toml`: `hosts.toml` |

A daemon on another socket, set with `SKIFF_SOCKET`, does not use these files. It keeps its settings, workspace and Skiff agent folder in a folder beside its socket: `x.sock` uses `x.state`. A test daemon thus never reads or writes your sessions or your ledger. `SKIFF_REAL_STATE=1` makes it use your files.

The runtime directory is the same from the desktop and from an SSH login:

- On Linux, it is `$XDG_RUNTIME_DIR`. If that variable is not set, it is `/run/user/<uid>` when that folder exists.
- On macOS, it is the per-user temporary folder that the desktop gets as `$TMPDIR`. An SSH login can lack `$TMPDIR`.
- In all other cases, it is a folder `skiff-<uid>` in the system temporary directory.

On Linux, the default state directory is `$XDG_STATE_HOME`, or `~/.local/state` if unset. The default config directory is `$XDG_CONFIG_HOME`, or `~/.config` if unset.

On platforms without a state directory, Skiff uses the local data directory for the workspace. On macOS, the default workspace and settings files are under `~/Library/Application Support/skiff/`.

When the app starts a new daemon, it moves the previous log to `skiffd.log.1`. A daemon started directly writes logs to standard error.

## Stop the daemon

Run `skiff daemon stop`. The daemon saves the workspace and ends every session. The command returns when the socket stops answering.

`skiffd` ignores SIGTERM and SIGINT from a process in one of its own sessions. It logs the sender's process ID and command line. A sender that exits before the daemon can check it counts as a process in a session. So a `pkill skiffd` in a pane cannot end the panes around it. From a pane, use `skiff daemon stop`.

A signal from outside the daemon's sessions stops the daemon as before. Examples are a logout, systemd, the app, or a shell outside Skiff. A reload installs the signal handlers again.

## Environment variables

Set these variables before you start the app or daemon. An existing daemon keeps the environment from its startup.

| Variable | Purpose |
|---|---|
| `SKIFF_DAEMON` | Selects the daemon binary that the app starts. `skiff status` and `skiff daemon reload` read it too. |
| `SKIFF_HOST_BIN` | Selects the `skiff-host` binary that the app starts. |
| `SKIFF_SOCKET` | Selects the Unix socket path. The app and daemon must use the same path. A socket other than the default gets its own state. |
| `SKIFF_REAL_STATE=1` | On another socket, use your settings, workspace and ledger. |
| `SKIFF_STATE` | Selects the workspace file. |
| `SKIFF_CONFIG` | Selects the `projects.toml` settings file. |
| `SKIFF_LEDGER` | Selects the Skiff agent's `ledger.db`. Read by `skiff ledger` and `skiff watch`. |
| `SKIFF_SHELL_ENV=0` | Disables the login-shell environment and alias probe. |
| `SKIFF_SCHEDULES=0` | Stops the schedule clock of the daemon. No schedule runs. |
| `RUST_LOG` | Sets the daemon log level, for example `debug`. The default is `info`. A value that is not one level gives `info`. |

At startup, the daemon probes the shell in `SHELL` as an interactive login shell. The probe reads environment variables and aliases.

If the daemon starts without `TERM`, it imports the shell environment. This gives desktop launches access to shell settings such as `PATH` and `EDITOR`. If `TERM` is set, it keeps the inherited environment and reads aliases only. The probe has a three-second timeout.

Each pane gets `SKIFF_SESSION` (its session ID) and `SKIFF_SOCKET`. Its `PATH` starts with the folder of the `skiffd` binary, so `skiff` in a pane is the CLI that came with the daemon.

## Development

From the repository root, build the daemon with:

```sh
cargo build -p skiffd
```

`pnpm tauri dev` also builds it before the app starts. A debug build uses the same daemon as the installed app. When the debug build is newer, it moves the daemon onto its `skiffd` and keeps every session. A newer daemon stays as it is.

To run a test daemon beside your own, start it with `SKIFF_SOCKET` set to another path. It gets its own state. See [Files and paths](#files-and-paths).

A rebuild does not replace a running daemon. To use a new build, run `skiff daemon reload`. Every session keeps running. To use another binary, add `--binary PATH`. `skiff status` shows if the daemon can reload, and which handover format it writes. If the new `skiffd` cannot read that format, `skiff status` and `skiff daemon reload` tell you why. Then run `skiff daemon stop`. This ends every session.

`pnpm tauri dev` builds `skiffd` only when it starts. When the app rebuilds after that, `target/debug/skiffd` stays as it was. If that `skiffd` is no newer than the daemon that runs, the app keeps the daemon and shows no `Restart skiffd` button, because a restart would start the same old build. The app logs a line that names the binary and tells you to run `cargo build -p skiffd`. If the protocol is different, the app still shows the warning.

The `skiff` CLI takes `--socket PATH` to select a different daemon. `skiffd` has no `--socket` option. Set `SKIFF_SOCKET` instead.

To run the debug daemon directly, use:

```sh
RUST_LOG=debug target/debug/skiffd
```

It stays in the foreground and prints logs to standard error. If another daemon already uses its socket, it exits with `skiffd is already running`. It removes a stale socket if it cannot connect to it.

`skiffd --version` shows the daemon version. `skiffd --help` shows the usage. An unknown option or an extra argument stops `skiffd` with exit code 2. `skiffd` checks these before it starts. `skiff-desktop --version` and `skiff-desktop --help` work the same way.

## Protocol check

The app compares the daemon's protocol number with its own. The `skiff` CLI refuses a daemon with a different protocol, older or newer. The error names the `skiff` that matches the daemon. See [CLI › Daemon version check](CLI#daemon-version-check).

## Settings › Sessions

This page lists every session in `skiffd`. The top line shows the daemon version, its uptime, the number of sessions and its memory use. A value that the daemon does not report shows "—". On macOS, memory shows "—". A Host that sends no daemon metrics, such as a server, shows no uptime and no memory. The list refreshes every 5 seconds.

The columns are State, Session, Program, Workspace, Folder, Out, Age and Actions. Click a column head to sort. The Actions head does not sort. Click it again to reverse the order. By default, sessions outside the workspace come first. Their Workspace cell shows "owner missing", "closed: <project>" or "no project". **Reveal** shows the session.

To select rows, click, Shift+click or Ctrl+click (⌘ on macOS). You can also use the arrow keys, Home, End and Space. Ctrl+A (⌘A) selects all rows. Esc clears the selection. **Sink…** kills the selected sessions. The **Abandon Ship** dialog asks first. Unsaved work in those terminals is lost.

## Source reference

- [Daemon](https://github.com/solutionscay/skiff/tree/main/crates/skiffd): sessions, terminal screens, workspace restore, and socket server.
- [Shared types](https://github.com/solutionscay/skiff/tree/main/crates/skiff-core): protocol, paths, settings, and session model.
- [Client](https://github.com/solutionscay/skiff/tree/main/crates/skiff-client): requests and event subscriptions.
- [Desktop connection](https://github.com/solutionscay/skiff/blob/main/apps/desktop/src-tauri/src/connection.rs): startup, version checks, logs, and restart behavior.
- [App reload](https://github.com/solutionscay/skiff/blob/main/apps/desktop/src-tauri/src/reload.rs) and [handover verdict](https://github.com/solutionscay/skiff/blob/main/crates/skiff-client/src/update.rs): how a new build takes over a running daemon.
- [Daemon reload](https://github.com/solutionscay/skiff/blob/main/crates/skiffd/src/session/reload.rs): the handover file.
- [Sessions](https://github.com/solutionscay/skiff/blob/main/apps/desktop/src/appearance/daemonActivity.ts): the Settings page.
