Use the [Skiff agent](Skiff-agent) (Skipper) from a phone. Connect to the computer that runs Skiff over SSH, for example with Termius. Then use the `skiff` CLI in that SSH shell. The CLI talks to the same `skiffd` as the app, so you see the same sessions. A change from the phone shows in the app at once.

Skiff has no remote feature of its own. It does not open a port, and it does not set up SSH. All remote access goes through your SSH login.

## What you need

- SSH access to the computer that runs Skiff, as the same user that runs the app.
- An SSH app on the phone, such as Termius. It must be able to send `Ctrl+\` if you want to detach from a session.
- The `skiff` CLI on `PATH` in the SSH shell. The .deb and .rpm packages install it to `/usr/bin`. With the AppImage or the macOS app, run Help › Install skiff command… in Skiff once. On Linux the AppImage puts it in `~/.local/bin`. On macOS the app puts it in `/usr/local/bin` or `/opt/homebrew/bin`.

To check the connection, run:

```sh
skiff status
```

It prints the CLI's version and path, and the daemon's version, pid and socket. If the command is not found, `skiff` is not on `PATH` in the SSH shell. If it says that `skiffd` does not run, open Skiff on the computer, or run `skiff skipper` (see below).

## Which daemon the CLI reaches

The SSH shell has no `SKIFF_SESSION` and no `SKIFF_SOCKET` from a Skiff pane. The CLI uses the normal socket:

| Build | Socket |
|---|---|
| Installed app | `<runtime dir>/skiff/skiffd.sock` |
| Dev build (`pnpm tauri dev`) | `<runtime dir>/skiff/skiffd-dev.sock` |

The runtime directory is the same from the desktop and from an SSH login. On Linux it is `$XDG_RUNTIME_DIR`. If that variable is not set, Skiff uses `/run/user/<uid>` when that folder exists. On macOS it is the per-user temporary folder that the desktop gets as `$TMPDIR`. See [skiffd](skiffd#files-and-paths).

To reach a different daemon, such as a dev daemon, give its socket:

```sh
export SKIFF_SOCKET=$XDG_RUNTIME_DIR/skiff/skiffd-dev.sock
# or, for one command:
skiff --socket $XDG_RUNTIME_DIR/skiff/skiffd-dev.sock ls
```

## Use IDs, not `.`

From an SSH shell, `$SKIFF_SESSION` is not set. `.` and `--group .` do not mean anything there. Name a session by its full id, a unique id prefix, or the name the sidebar shows. Names can change, so use ids in scripts.

## List sessions

```sh
skiff ls
skiff ls --json
```

For a table that fits a phone screen, run the report script from the Skiff agent's folder with `--mobile`. It draws one column, at most 38 characters wide. It needs Python 3 and Rich.

```sh
python3 ~/skiff-agent/.agents/skills/skiff-cli/scripts/session_report.py --mobile
```

The script only reads. It does not send anything and does not mark output as seen.

States are `working`, `waiting`, `idle` and `done`. `waiting` means an approval prompt or a bell. Only a person answers it.

## Open Skipper

```sh
skiff skipper
```

This attaches the phone's terminal to the Skiff agent's session. You can read its screen and type to it, as in the app pane.

- If the Skiff agent does not run, the command sets up its folder, starts the agent and its `skiff watch`, then attaches.
- If `skiffd` does not run, the command starts it, as the app does.
- If the session is a bare shell (after a restore, or after the agent quit), the command starts the agent in it again.
- Press `Ctrl+\` to detach. The agent keeps running.
- A second `Ctrl+C` within 2 seconds is held back once, so a slip does not stop the agent.

While you are attached, the session takes the size of the phone's terminal. The pane in the app shows that size too. On detach, the pane gets its old size back, unless the app sized it in the meantime. If the SSH connection drops, `attach` ends and also sets the old size back.

A daemon or watcher that `skiff skipper` starts from SSH does not belong to the SSH login. A logout does not stop it. See [Skiff agent](Skiff-agent#runs-apart-from-the-login).

To get the session id and not attach:

```sh
skiff skipper --no-attach
```

## Peek at Skipper

To read the screen without attaching, use the id from `skiff skipper --no-attach`, or Skipper's name:

```sh
skiff peek Skipper
skiff peek Skipper -n 40
```

`-n N` prints the last N lines of history and screen. Without it, `peek` prints the screen. `peek` does not type anything into the session.

## Send Skipper a message

Peek first. Make sure Skipper is idle and its input box is empty. Then send:

```sh
skiff send Skipper "List the open tasks and their state." --enter
```

`--enter` presses Enter after the text. For a long message, put it in a file on the computer and send the file:

```sh
skiff send Skipper - --enter < prompt.md
```

Put text that starts with `-` after `--`.

Skiff has no message queue. A refused send types nothing. Read the exit code (below), then peek again later.

## Follow ledger tasks

The ledger is Skipper's list of tasks. Read it from the phone:

```sh
skiff ledger ls
skiff ledger ls --state pending
skiff ledger show UID
```

`--state` takes `sent`, `pending`, `blocked`, `done`, `interrupted` or `gone`. `ls` lists tasks oldest first, with each plan's tasks under it. The LIVE column says if the task's pane still exists. `show` takes the row number or the 8-character uid.

| State | Meaning |
|---|---|
| `sent` | The task went to its pane. |
| `pending` | Not delivered. The pane was working. |
| `blocked` | The pane needs a person. |
| `done` | The task is closed. |
| `interrupted` | The pane restarted after the send. The task's process is gone. |
| `gone` | The pane no longer exists. |

To see the pane of a task, peek at it with the pane id from `ledger show`. A task's result file is in `~/skiff-agent/results/`. Read it with `cat` or `less` in the SSH shell.

To follow state changes as they happen, run:

```sh
skiff events
skiff events --json
```

It prints one line for each state change, exit or removal, and no screen text. It runs until `Ctrl+C` or `--timeout N`. `idle` in an event means quiet, not done. Peek before you act on it.

You do not start `skiff watch` yourself. `skiff skipper` starts it with the agent, and one runs per daemon.

## Exit codes

`skiff send` checks the session before it types any bytes. These are the codes a remote user meets:

| Exit | Meaning | What to do |
|---|---|---|
| 0 | Sent. | Peek later for the reply. |
| 1 | Error, for example no such session. | Check the name or id with `skiff ls`. |
| 3 | The session is `waiting`: an approval prompt or a bell. | Attach with `skiff skipper` or `skiff attach S` and answer it. No flag overrides this. |
| 4 | The session is `working`. | Peek again later. Skiff does not type into a busy session. |
| 5 | A shell, or a program Skiff cannot identify, is in front. | If Skipper shows a bare shell, run `skiff skipper` to start the agent again. Add `--shell` only if you mean to type a shell command. |
| 6 | The session is `done`. Its program exited. | Start a new session. |
| 8 | `--enter` went to a known agent, but no turn started in 5 seconds. | Run `skiff peek S`. The text can be in the input box. |
| 9 | A known agent shows text in its input box or its busy line, or the session took input after the check. Nothing was typed. | Peek. Clear the draft in the pane, or wait for the busy line to go. |

`--shell` relaxes only the exit 5 check. A program started with `skiff new -- CMD`, or a custom agent, shows its launch shell in front, so a send to it needs `--shell`. `send` never presses Enter a second time. A second send after exit 8 gets exit 9 while the text is still in the box.

Exit 7 (the session is your own) does not occur from an SSH shell, because `$SKIFF_SESSION` is not set.

## Limits

- Skiff does not send notifications to the phone. When a task's pane waits for approval, the watcher sends a desktop notification on the computer only. From the phone, check `skiff ls` or `skiff ledger ls --state blocked`.
- The phone needs a working SSH connection to the computer. Skiff does not help you reach the computer from outside your network.
- The computer must be on and awake. Sessions run on it, not on the phone.
- An approval prompt needs a person in the pane. From the phone, that means `skiff skipper` or `skiff attach S`. `send` refuses a `waiting` session.
- While you are attached from the phone, the pane in the app has the phone's size.
- Never signal `skiffd` with `kill`, `pkill` or `killall`. `skiff daemon stop` ends every session.

See [CLI](CLI) for every command and [Skiff agent](Skiff-agent) for the ledger and the watcher.
