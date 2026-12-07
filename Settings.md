Settings holds the app's pages. It covers the side panel and the terminal area. Open it with Ctrl+Shift+, or File › Settings. On macOS, use the app menu.

The page list has two groups. The first group has the name of the focused Host, and its pages read and change that Host. With more than one Host connected, the focused Host is the Host of the last tree that you clicked or moved the keys into. The **App** group stays on this computer.

| Group | Page | Content | See |
|---|---|---|---|
| Host name | Agents | The agents, their programs and flags, and the words for session names. | [Skiff agent › Settings › Agents](Skiff-agent#settings--agents) |
| Host name | Usage | Each agent's plan limits: percent used and reset times. | [Usage](#usage) |
| Host name | Skippers | One table with one row for each Skipper. | [Skiff agent › Settings › Skippers](Skiff-agent#settings--skippers) |
| Host name | Task types | The agent, the model and the instruction file for each kind of task. | [Skiff agent › Task types](Skiff-agent#task-types) |
| Host name | Schedules | The schedules: when each one runs, the Skipper that takes the run, and the prompt file. | [Schedules › Settings › Schedules](Schedules#settings--schedules) |
| Host name | Sessions | Every session in `skiffd`. | [skiffd › Settings › Sessions](skiffd#settings--sessions) |
| Host name | Disk use | The Skiff agent's folder, **Auto flush**, **Session log** and the folder as a tree. | [Skiff agent › Disk use](Skiff-agent#disk-use) |
| Host name | Files | The Files library as a gallery, and the **Size limit** of one cached file. | [Images](Images) |
| App | Appearance | Language, Time zone, Clock, Menu, Avatar finish and App theme. | [Appearance](#appearance) |
| App | Open with | The apps and tools that open files and diffs. | [Open with](Open-with) |
| App | Hosts | The servers that you reach over SSH. | [Hosts](Hosts) |

Ctrl+Shift+Up and Ctrl+Shift+Down go to the previous or next page. Ctrl+Shift+Right goes into the page. Ctrl+Shift+Left goes back to the page list. Esc closes Settings. On macOS, Ctrl+Shift is ⌘+Shift.

## Usage

Settings › Usage shows the plan limits of each agent that the Host has. Open it with Ctrl+Shift+. (⌘+Shift+. on macOS), View › Usage or the palette. Press the key again on the page to close Settings.

Each installed agent has a band with its name, program, plan and the time of the last read. Each row under it is one limit window, with **Limit**, **Used** and **Resets**. Every number is percent used. A tick on the bar shows how much of the window has gone. An agent with credits also has a **Credits** row.

The Host reads usage with each agent's own command. It opens no credential file and calls no vendor endpoint.

| Agent | Command |
|---|---|
| Claude Code | `claude -p /usage --output-format json --no-session-persistence` |
| Codex | `codex app-server`, then `account/rateLimits/read` |
| Grok | `grok agent stdio`, then `_x.ai/billing` |
| Antigravity | `agy -p /usage --output-format json --print-timeout 20s` |

An agent with no usage command shows "No usage read. NAME has no usage command." A failed read shows its error under the band.

The Host reads an agent at these times:

- When the page opens, if the last read is older than 60 seconds.
- When you select **Read now**.
- When a pane of the agent ends a turn, at most once in 60 seconds.
- Every 15 minutes while the agent has a running pane. After a failed read, the wait doubles, up to 30 minutes.

A window is near its limit at 90% used (5 hours or less) or 80% (longer). The top bar then shows a usage cell with the agent and the highest percent. At 100%, the cell also shows the reset time. "+N" counts the other agents near a limit. Click the cell to open Settings › Usage.

## Keys

F1 shows every key, from the live keymap. To change an action key, write it under `[keys]` in `client.toml`:

```toml
[keys]
palette = "ctrl+shift+k"
```

`ctrl` is ⌘ on macOS. The action names are the ids in `apps/desktop/src/app/keys.ts`. Before the first setting that Skiff writes to `client.toml`, Skiff reads `[keys]` from `projects.toml`. See [Design › Interaction rules](Design#interaction-rules).

## Appearance

The page has these rows, top to bottom:

| Row | Content |
|---|---|
| Language | The language of the app. |
| Time zone | **Auto**, with the system time zone in its name, or a time zone. Times in the app use it. |
| Clock | **Auto**, **24-hour** or **12-hour**. Auto follows the language. |
| Menu | On Linux only: **Auto**, **Header bar** or **Menu bar**. Auto selects the header bar on GNOME, and the menu bar on other desktops. The change applies when the window opens again. |
| Avatar finish | **Plush**, **Gummy** or **Flat**, for every Skipper face. The row shows sample faces. |
| App theme | **Apply app theme to workspace**, then the themes. |

### Language

The list has **Auto**, **English**, **Español** and **简体中文**. Auto uses the system language. A change applies when the window opens again. Until then, the row shows "On restart".

Skiff saves the choice as `language` under `[appearance]` in `client.toml`. You can write a code by hand: `es-MX` selects Español. A language with no catalog shows English. Traditional Chinese also shows English.

### App theme

Click a theme to use it for the app. A project and a session can use a different theme. See [Design › Theme scope](Design#theme-scope).

**Apply app theme to workspace** clears the project and session themes of the focused Host.

Skiff has 50 built-in themes. Above the themes, you can search, filter by **Light**, **Dark** or color, select **Import themes…** and select **Open theme folder**. `skiff theme ls` lists the same themes. See [CLI › Theme commands](CLI#theme-commands).

### The `[ui]` table of a theme file

A TOML theme file with a `[terminal]` table can also have a `[ui]` table. The table sets the colors of the app. If a key is missing, Skiff makes the color from the theme's other colors.

| Key | Sets |
|---|---|
| `background`, `foreground` | The main ground and text. |
| `sidebar`, `card` | The panel ground. `sidebar` comes first. |
| `tertiary` | The deepest ground. |
| `secondary`, `muted` | The raised ground. `secondary` comes first. |
| `border` | The rules. |
| `mutedForeground`, `sidebarForeground` | The dim text and the panel text. |
| `primary` | The accent. It also sets the working state, if `working` is missing. |
| `working` | The working state. Use it to keep that state off the accent. |
| `warning` | The waiting state. |
| `destructive` | Errors. |
