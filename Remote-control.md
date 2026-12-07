# Remote control

You can use your sessions from a phone. Connect to the computer that owns the
sessions with an SSH app, for example Termius. Then use the `skiff` command in
that shell.

To control a server from the desktop app, see [Hosts](Hosts). From another
computer that has Skiff, you can also use `skiff attach SESSION --host HOST`.
See [CLI](CLI#attach-and-detach).

## Before you start

You need these items:

- SSH access to the computer that runs Skiff. Log in as the user that runs the app.
- An SSH app that can send `Ctrl+\`. You use this key to detach.
- The `skiff` command on `PATH` in the SSH shell. If it is not there, open Skiff on the computer and select Help › Install skiff command….

Do a check of the connection:

```sh
skiff status
```

- If `skiffd` does not run, open Skiff on the computer, or run `skiff skipper`.
- If `status` prints a warning, read it. Another `skiff` can come first on `PATH`.
- If a command says that this `skiff` was built for another `skiffd`, run the `skiff` that the message names.

`skiff` connects to the same daemon as the app. You do not set anything.

## List the sessions

```sh
skiff ls
```

For a table that fits a phone screen, run the report script. It needs Python 3 and Rich.

```sh
python3 ~/skiff-agent/.agents/skills/skiff-cli/scripts/session_report.py --mobile
```

| State | Meaning |
|---|---|
| `working` | The program works. |
| `waiting` | A person must answer in the pane. See [Waiting causes](CLI#waiting-causes). |
| `idle` | The terminal is quiet. The task is possibly not done. |
| `done` | The program exited. |

Name a session by its sidebar name, its ID or the start of its ID. `.` does not work in an SSH shell.

## Open Admiral

```sh
skiff skipper
```

This attaches to Admiral, the [Skiff agent](Skiff-agent). The command starts Admiral first if necessary. To detach, push `Ctrl+\`. Admiral continues to run, also after you log out.

While you are attached, the pane in the app has the size of the phone screen. It gets its old size again when you detach or the connection stops.

To open a project Skipper or a fleet Skipper, use `skiff skipper --project NAME` or `skiff skipper --fleet NAME`. For the other options, see [CLI](CLI#skiff-agent-commands).

## Send a message to Admiral

1. Read the screen with `skiff peek Admiral`. Add `-n 40` to see the last 40 lines.
2. Make sure that Admiral is idle and that its input box is empty.
3. Send the message:

```sh
skiff send Admiral "List the open tasks and their state." --enter
```

If Settings › Skippers gives Admiral another name, use that name.

To send a file from the computer:

```sh
skiff send Admiral - --enter < prompt.md
```

Skiff does not keep a refused message for later. These are the usual results other than success. For all exit codes, see [Send](CLI#send).

| Exit | What to do |
|---|---|
| 3 | Attach and answer the prompt. If an earlier send caused the wait, see [Unblock](CLI#unblock). |
| 4 | Admiral works. Send again later. |
| 5 | If Admiral's pane shows a shell, run `skiff skipper`. |
| 8 or 11 | Read the screen. The text can be in the input box. |

## Follow the tasks

```sh
skiff ledger ls
skiff ledger ls --state blocked
skiff ledger show UID
```

For the states and the work folders, see [The ledger](Skiff-agent#the-ledger). `skiff ledger dir UID` prints the work folder of a task. Read `result.md` in it.

To change a row from SSH, add `--person`, for example `skiff ledger close UID --person`.

To watch changes as they occur, run `skiff events`. Push `Ctrl+C` to stop. See [Events](CLI#events).

## Limits

- Skiff does not send notifications to the phone. To find a pane that needs you, run `skiff ls`.
- Skiff does not give access from outside your network. You must set up SSH access.
- The computer must be on and awake.
- `send` cannot answer an approval prompt. Attach with `skiff attach SESSION`.
- Do not stop `skiffd` with `kill`, `pkill` or `killall`. `skiff daemon stop` ends all sessions.
