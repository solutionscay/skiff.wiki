Settings holds the app's pages. It covers the side panel and the terminal area. Open it with Ctrl+Shift+, or File › Settings. On macOS, use the app menu.

The page list has two groups. The first group has the name of the Host in the window, and its pages read and change that Host. The **App** group stays on this computer.

| Group | Page | Content | See |
|---|---|---|---|
| Host name | Agents | The agents, their programs and flags, and the words for session names. | [Skiff agent › Settings › Agents](Skiff-agent#settings--agents) |
| Host name | Skippers | One table with one row for each Skipper. | [Skiff agent › Settings › Skippers](Skiff-agent#settings--skippers) |
| Host name | Task types | The agent, the model and the instruction file for each kind of task. | [Skiff agent › Task types](Skiff-agent#task-types) |
| Host name | Schedules | The schedules: when each one runs, the Skipper that takes the run, and the prompt file. | [Schedules › Settings › Schedules](Schedules#settings--schedules) |
| Host name | Sessions | Every session in `skiffd`. | [skiffd › Settings › Sessions](skiffd#settings--sessions) |
| Host name | Disk use | The Skiff agent's folder, **Auto flush** and the folder as a tree. | [Skiff agent › Disk use](Skiff-agent#disk-use) |
| Host name | Images | The image library as a gallery. | [Images](Images) |
| App | Appearance | Language, Menu, Avatar finish and App theme. | [Appearance](#appearance) |
| App | Open with | The apps and tools that open files and diffs. | [Open with](Open-with) |
| App | Hosts | The servers that you reach over SSH. | [Hosts](Hosts) |

Ctrl+Shift+Up and Ctrl+Shift+Down go to the previous or next page. Ctrl+Shift+Right goes into the page. Ctrl+Shift+Left goes back to the page list. Esc closes Settings. On macOS, Ctrl+Shift is ⌘+Shift.

## Appearance

The page has these rows, top to bottom:

| Row | Content |
|---|---|
| Language | The language of the app. |
| Menu | On Linux only: **Auto**, **Header bar** or **Menu bar**. Auto selects the header bar on GNOME, and the menu bar on other desktops. The change applies when the window opens again. |
| Avatar finish | **Plush**, **Gummy** or **Flat**, for every Skipper face. The row shows sample faces. |
| App theme | The themes, with their count. |

### Language

Select **Language** in Settings › Appearance. The list has **Auto**, **English**, **Español** and **简体中文**. Auto shows the system language in its name, and uses it.

The window reads the language when it opens. Until the window opens again, the row shows "On restart".

Skiff saves the choice as `language` under `[appearance]` in `client.toml`. Auto removes the key. You can write a code by hand. Skiff uses the language part of it: `es-MX` selects Español. A language with no catalog shows English.

### App theme

Click a theme to use it for the app. A project and a session can use a different theme. See [Design › Theme scope](Design#theme-scope).

Skiff has 40 built-in themes. Six of them are quiet themes, with neutral text, muted terminal colors and an accent of their own:

- Chart Room
- Engine Room
- Kelp
- Morning Watch
- Plumb Line
- Sailcloth

Above the themes are the search, the color filter, **Import themes…**, **Open theme folder** and the count. `skiff theme ls` lists the same themes. See [CLI › Theme commands](CLI#theme-commands).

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
