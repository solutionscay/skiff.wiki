`skiffd` is the Skiff daemon. It owns the terminals and processes of all sessions. The desktop app connects to it through a local Unix socket.

You can close the window and leave agents at work. When you open Skiff again, it connects to the same daemon.

## Session lifetime

| Action | Result |
|---|---|
| Close or reload the window | Sessions keep running. |
| Open the window again | Terminals show their screen and history. |
| An agent exits | Its terminal returns to a shell. |
| Close a session | Its processes get a hangup signal. `skiffd` kills those that still run after 3 seconds. |
| Restart `skiffd` | Running sessions stop. Saved sessions return as new shells. |
| Reboot the computer | Processes stop. Skiff restores the saved workspace when the daemon starts. |

The daemon keeps up to 2,000 lines of scrollback for each session.

On Linux with a systemd user manager, each session runs in its own scope in `skiff-sessions.slice`. All sessions together have a limit of 8,192 tasks. The system slows them when they use more than 70% of memory.

## Background work

- **[Schedules](Schedules).** `skiffd` starts the runs that are due, also while the app is closed.
- **Watcher.** While a Skipper runs, `skiffd` keeps `skiff watch` running.

Both need the `skiff` CLI in the same folder as `skiffd`.

## Workspace restore

`skiffd` saves groups, layouts, themes and each session's name, folder and size. After a restart, each saved session starts a shell in its folder with its previous ID. If the folder no longer exists, the shell starts in your home folder.

Running processes, screens and scrollback are not saved. A pane offers to resume its last agent, and you select the conversation. Only Admiral continues without a prompt, and only when **Continue on restore** is on. Admiral and the Skippers keep their roles. See [Skiff agent](Skiff-agent).

## Logs on disk

`skiffd` keeps two logs beside the workspace file:

| File | Contents | Kept |
|---|---|---|
| `session-log.db` | Each session's start, exit and state changes. The [Recorder](Mission-control#session-log) reads it. | 30 days. Set `log_days` under `[sessions]` in `projects.toml`. `0` keeps everything. |
| `events.db` | Session events and task changes. Read them with `skiff events --from` or `--sub`. | 14 days. Set `days` under `[events]` in `projects.toml`. |

### Full disk

Sessions keep running when the disk is full.

- `skiffd` drops the log lines that it cannot write. A `log.gap` event shows where events are missing.
- `skiff ledger` says that the disk is full and exits with code 13.
- `skiff status` shows the state of the event log. It exits with code 3 when the log does not write.

Free some disk space. The logs start to write again.

## Startup and updates

The app starts `skiffd` when it cannot connect to one. `skiff skipper` does the same. You do not need to start it yourself.

The app looks for the daemon binary in this order:

1. The path in `SKIFF_DAEMON`.
2. `skiffd` next to the app.
3. `skiffd` on `PATH`.

`skiffd` has its own version and protocol number. The app checks both when it connects.

| Daemon state | App behavior |
|---|---|
| Same version and protocol | Uses the daemon. |
| Older version that can hand over its sessions | Moves it to the new `skiffd` in place. Every session keeps running. |
| Older, or a different protocol, with no live sessions and not newer | Stops it and starts the new one. |
| Older, with sessions that it cannot hand over | Shows **Update needs a restart**. Sessions keep running on the old version. |
| Older with a different protocol, with sessions that it cannot hand over | Shows **skiffd incompatible**. Parts of the app can fail. |
| Newer | Keeps it. Shows **skiffd newer**, or **skiffd incompatible** if the protocol is different. |
| The daemon does not come back from an update | Shows **Reload failed**. |
| No answer in 2 seconds | Shows **skiffd not responding**. |

A badge in the top bar shows the warning.

1. Save your work.
2. Select the badge.
3. Select **Restart skiffd…**.
4. If sessions run, select **Restart now**, or **When idle** to wait until no agent works.

The restart stops running sessions. Panes return as shells in their folders.

The `skiff` CLI refuses a daemon with a different protocol. See [CLI › Daemon version check](CLI#daemon-version-check).

## App updates

Skiff checks for an app update at launch. **Help › Check for updates…** checks again. To update, select the tag in the top bar, then **Install and relaunch**. The new app moves `skiffd` to its version, and sessions keep running. A development build, or a Mac app that runs from its disk image, does not update itself.

The status bar shows the daemon version.

## Files and paths

One daemon runs on each computer.

| File | Path |
|---|---|
| Socket | `<runtime dir>/skiff/skiffd.sock` |
| Daemon log, when the app starts the daemon | Beside the socket: `skiffd.log`. The previous log is `skiffd.log.1`. |
| Workspace | `<state dir>/skiff/workspace.json` |
| Session and event logs | Beside `workspace.json`: `session-log.db`, `events.db` |
| Settings | `<config dir>/skiff/projects.toml` |
| Keys, appearance and Open with | Beside `projects.toml`: `client.toml` |
| Watcher log and lock | Beside the socket: `skiffd.watch.log`, `skiffd.watch.lock` |
| Start lock for `skiff skipper` | Beside the socket: `skiffd.start.lock` |
| Projects service socket and log | Beside the socket: `skiffd-host.sock`, `skiffd-host.log` |
| Host identity | Beside `projects.toml`: `local-host-id` |
| Known Hosts | Beside `projects.toml`: `hosts.toml` |

The runtime directory is:

- Linux: `$XDG_RUNTIME_DIR`, or `/run/user/<uid>`.
- macOS: the per-user temporary folder (`$TMPDIR` on the desktop).
- Otherwise: `skiff-<uid>` in the temporary directory.

On Linux, the state directory is `$XDG_STATE_HOME` (default `~/.local/state`). The config directory is `$XDG_CONFIG_HOME` (default `~/.config`). On macOS, both are in `~/Library/Application Support/`.

A daemon on another socket (`SKIFF_SOCKET`) has its own settings, workspace and Skiff agent folder, beside the socket: `x.sock` uses `x.state`. Set `SKIFF_REAL_STATE=1` to use your files.

The AppImage runs `skiffd` and `skiff-host` from copies in `<data dir>/skiff/bin/`.

## Stop the daemon

Run `skiff daemon stop`. The daemon saves the workspace and ends every session.

`skiffd` ignores SIGTERM and SIGINT from its own sessions. Thus `pkill skiffd` in a pane does not end your sessions.

## Environment variables

Set these before you start the app or daemon. A running daemon keeps its first environment.

| Variable | Purpose |
|---|---|
| `SKIFF_DAEMON` | The daemon binary. The app, `skiff status` and `skiff daemon reload` read it. |
| `SKIFF_HOST_BIN` | The `skiff-host` binary that the app starts. |
| `SKIFF_SOCKET` | The socket path. The app and daemon must use the same one. |
| `SKIFF_REAL_STATE=1` | On another socket, use your settings, workspace and ledger. |
| `SKIFF_STATE` | The workspace file. |
| `SKIFF_CONFIG` | The `projects.toml` file. |
| `SKIFF_LEDGER` | The Skiff agent's `ledger.db`, for `skiff ledger` and `skiff watch`. |
| `SKIFF_SHELL_ENV=0` | Do not read the login shell's environment and aliases. |
| `SKIFF_SCHEDULES=0` | No schedules run. |
| `RUST_LOG` | The daemon log level, such as `debug`. The default is `info`. |

At startup, the daemon reads the aliases of your login shell. When it starts from a desktop launcher, it also reads the shell's environment, such as `PATH` and `EDITOR`.

Each pane gets `SKIFF_SESSION` and `SKIFF_SOCKET`. Its `PATH` starts with the folder of `skiffd`, so `skiff` in a pane matches the daemon.

## Development

Build the daemon from the repository root:

```sh
cargo build -p skiffd
```

`pnpm tauri dev` also builds it, but only when it starts. A debug build uses the same daemon as the installed app, and updates it when the debug build is newer.

To move a running daemon to a new build, run `skiff daemon reload`. Sessions keep running. Add `--binary PATH` to use another binary. If the new binary cannot take the sessions, the command says why. Then use `skiff daemon stop`, which ends every session.

To run a test daemon beside your own, set `SKIFF_SOCKET` to another path:

```sh
SKIFF_SOCKET=/tmp/skiff-test.sock RUST_LOG=debug target/debug/skiffd
```

It runs in the foreground. The `skiff` CLI takes `--socket PATH` to connect to it. `skiffd --version` and `skiffd --help` print and exit.

## Settings › Sessions

This page lists every session in `skiffd`, with the daemon's version, uptime, session count and memory. A value that is not available shows "—". macOS shows no memory. A remote Host without these metrics shows no uptime and no memory.

- Click a column head to sort. Click it again to reverse the order.
- Sessions outside the workspace come first. Their Workspace cell shows "owner missing", "closed: <project>" or "no project".
- **Reveal** shows the session.
- Click, Shift+click or Ctrl+click (⌘ on macOS) to select rows. Ctrl+A (⌘A) selects all. Esc clears the selection.
- **Sink…** kills the selected sessions after you confirm. Unsaved work in those terminals is lost.
