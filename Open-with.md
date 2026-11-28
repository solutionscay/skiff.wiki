Skiff opens files in the apps you choose and shows diff command output in a read-only peek. Pick them in **Settings › Open with**. This page lists standalone apps that work in each row, on Linux and macOS.

## How it works

- Each row's **Opens with** cell is a command field with a list. The field shows the command that runs. An empty field shows the default in grey.
- Type a command in the field, or open the list with **▾**, **Alt+Down** (**Option+Down** on macOS) or **F4**. The list holds the default, the terminal tools and the apps found on this computer, then **Choose app…**, which opens the file picker. On Linux, Skiff reads the `.desktop` files. On macOS, it reads each `.app`. The list holds the apps that say they open that kind of file.
- A pick from the list saves at once. A typed command saves when you press **Enter**, or when you leave the field after you change it. **Esc** puts back the saved command. An empty field saves the default.
- A command that Skiff cannot save shows its error in the cell, and nothing is saved. See [Commands](#commands).
- **Opens in** follows the pick: a terminal tool opens in the peek, and an app opens its own window. A typed command keeps the row's **Opens in**. `skiff open-with set KEY --peek` or `--app` changes it.
- Each row has one setting. A command that you set in `client.toml` or with `skiff open-with` shows as it is. If `client.toml` has the key both under `[open]` and under `[open.commands]`, Skiff uses the program under `[open.commands]`. The next save writes one of the two and removes the other.
- In the file rows, `{path}` becomes the file. If the command has no `{path}`, Skiff adds the file at the end.
- In the Diffs row, `{target}` decides what the command gets. See [What a diff command gets](#what-a-diff-command-gets).
- Skiff saves the rows under `[open]` in `client.toml`, beside `projects.toml`. Until Skiff saves a first client setting, it reads `[open]` from `projects.toml`. The default folder is `~/.config/skiff` on Linux and `~/Library/Application Support/skiff` on macOS. On Linux, `XDG_CONFIG_HOME` changes the config folder. `SKIFF_CONFIG` sets the path of `projects.toml`, and `client.toml` follows it:

```toml
[open]
diff = "git diff --color=always"
text = "gnome-text-editor {path}"
markdown = "typora {path}"
html = "firefox {path}"
image = "eog {path}"
```

On macOS, use `open -a "App Name" {path}` for apps. It finds the app by name, so it works without a command-line helper.

## Which row a file uses

1. `.md` and `.markdown` files use **Markdown**.
2. `.html` and `.htm` files use **HTML**.
3. Image files (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp`, `.tif`, `.tiff`, `.heic`, `.avif`, `.svg`) use **Images**. This row always opens an external app. The Files library ([Images](Images)) uses it for images too.
4. Other text files use **Text files**. A file is text if its first 8 KB contain no NUL byte. Git uses the same test.
5. Other files, and files whose row is empty, open in the system's default app.

Select a file in **Files** to preview it. The **Opens in** column of each row tells what a selection does:

- **Peek**: the command runs in the peek at once. Use it for a terminal tool.
- **External app**: Skiff waits. Press **Enter** or the **Open in** button. Use it for an app with its own window.

Double-click a file, or press **Shift+Enter** on a change in **Changes**, to open it. A diff command always starts in the peek.

`skiff open-with ls` shows the same rows, and `skiff open-with set KEY --peek` or `--app` sets the column. `skiff open-with set KEY COMMAND` saves a command line and removes the row's program. `skiff open-with clear KEY` removes both: the default applies. See [CLI](CLI#open-with-commands).

## Commands

A command that you type is a program and its arguments, on one line. Spaces part the words, and single or double quotes group them. Skiff runs the program with no shell and saves it under `[open.commands.<key>]`.

The cell shows the error and saves nothing when:

- a quote is not closed;
- a word is a shell sign (`|`, `||`, `&`, `&&`, `;`, `<`, `>`, `>>`, `2>`);
- the program is not found. Install it, or type its full path.

A Diffs command of the form `git diff OPTIONS {target} | PROGRAM ARGS` is the exception: Skiff saves it as the program, with the Git options. The field shows it as that line.

A command line that needs the shell is set in `client.toml` or with `skiff open-with set`. The field shows it as it is. An edit of it that still needs the shell saves as a shell line.

```toml
[open.commands.diff]
program = "delta"
args = ["--side-by-side"]
```

## What a diff command gets

- **With `{target}`**: Skiff puts the Git target, what to compare, at `{target}`, and runs the command in the shell.
- **Without `{target}`**: the command gets the patch on its standard input. Skiff runs `git diff` and writes the patch to the program. A command line that needs the shell runs as `sh -c`.
- A command line that runs `git` without `{target}` gets the target at the end.
- **Choose app…** in the Diffs row saves the app with `{target}`.

An older `client.toml` with `input = "target"` and no `{target}` reads as the command with `{target}` at the end. The next save writes it so.

## Diffs

Select a file in **Changes** to see its diff in the peek, over the terminals. Select the **Changes** row to see all changes. Press **Enter** to give the keys to the diff. Quit the diff command, or press any key after it ends, to close the peek. A terminal tool must print the diff to standard output. The row's list also holds Meld and KDiff3 when they are on `PATH`. They open their own window, and **Opens in** shows External app.

A renderer is a diff command without `{target}`: it reads the patch on standard input. The row's list holds delta when it is on `PATH`. Skiff runs a renderer through the `skiff` CLI in the peek: Git writes the patch, and the renderer reads it and keeps the peek's terminal. Its pager reads the keys and the size of the peek. A saved `git diff OPTIONS {target} | PROGRAM ARGS` or `git -c core.pager=PROGRAM diff OPTIONS {target}` runs in the same way. A command with `{target}` runs in the shell.

On a branch, a tracked file compares against the branch's fork point. The fork point is the commit where the branch left the default branch: `origin/HEAD`, else `main` or `master`. The diff includes the branch's commits and its staged and unstaged changes. **Changes** lists the same files.

On the default branch, with a detached HEAD, or with no commit in common, tracked files compare against HEAD, including staged and unstaged changes.

A plain folder project has no Changes, so it has no diffs.

An untracked file compares against an empty file. The whole-worktree diff leaves untracked files out.

**Linux**

| Tool | Command | Install | Price |
|---|---|---|---|
| [Git](https://git-scm.com/) (default) | `git diff --color=always` | Comes with git | Free |
| [difftastic](https://difftastic.wilfred.me.uk/) | `git -c diff.external=difft diff --ext-diff` | `apt install difftastic` | Free |
| [delta](https://github.com/dandavison/delta) | `delta` | `apt install git-delta` | Free |

**macOS**

| Tool | Command | Install | Price |
|---|---|---|---|
| [Git](https://git-scm.com/) (default) | `git diff --color=always` | Comes with git | Free |
| [difftastic](https://difftastic.wilfred.me.uk/) | `git -c diff.external=/opt/homebrew/bin/difft diff --ext-diff` | `brew install difftastic` | Free |
| [delta](https://github.com/dandavison/delta) | `/opt/homebrew/bin/delta` | `brew install git-delta` | Free |

Skiff started from Finder does not see Homebrew's folder, so give Homebrew tools their full path, as shown above.

## Text files

Terminal editors open in the peek, over the terminals. The peek closes when you quit the editor. **Ctrl+Shift+W** also closes the peek, with any terminal tool, and the keycap at the right of the peek's header names it. Esc stays with the editor.

**Linux**

| App | Command | Price |
|---|---|---|
| [GNOME Text Editor](https://apps.gnome.org/TextEditor/) | `gnome-text-editor {path}` | Free |
| [Kate](https://kate-editor.org/) | `kate {path}` | Free |
| [gedit](https://gedit-text-editor.org/) | `gedit {path}` | Free |
| [Sublime Text](https://www.sublimetext.com/) | `subl {path}` | Paid (free to evaluate) |
| [micro](https://micro-editor.github.io/) (terminal) | `micro {path}` | Free |
| [Neovim](https://neovim.io/) (terminal) | `nvim {path}` | Free |

**macOS**

| App | Command | Price |
|---|---|---|
| [BBEdit](https://www.barebones.com/products/bbedit/) | `open -a BBEdit {path}` | Free, paid upgrade |
| [CotEditor](https://coteditor.com/) | `open -a CotEditor {path}` | Free |
| [Sublime Text](https://www.sublimetext.com/) | `open -a "Sublime Text" {path}` | Paid (free to evaluate) |
| TextEdit (built in) | `open -a TextEdit {path}` | Built in |
| [micro](https://micro-editor.github.io/) (terminal) | `/opt/homebrew/bin/micro {path}` | Free |
| [Neovim](https://neovim.io/) (terminal) | `/opt/homebrew/bin/nvim {path}` | Free |

Install micro and Neovim with `brew install micro neovim`. Give them their full Homebrew path, as in Diffs.

## Markdown

**Linux**

| App | Command | Price |
|---|---|---|
| [Typora](https://typora.io/) | `typora {path}` | Paid (trial) |
| [MarkText](https://github.com/marktext/marktext) | `marktext {path}` | Free |
| [Apostrophe](https://apps.gnome.org/Apostrophe/) | `apostrophe {path}` | Free |
| [Ghostwriter](https://ghostwriter.kde.org/) | `ghostwriter {path}` | Free |

**macOS**

| App | Command | Price |
|---|---|---|
| [Typora](https://typora.io/) | `open -a Typora {path}` | Paid (trial) |
| [MarkText](https://github.com/marktext/marktext) | `open -a MarkText {path}` | Free |
| [iA Writer](https://ia.net/writer) | `open -a "iA Writer" {path}` | Paid (trial) |
| [Marked 2](https://marked2app.com/) (viewer) | `open -a "Marked 2" {path}` | Paid (trial) |

## HTML

Leave the row empty to use the system's default browser.

**Linux**

| Browser | Command | Price |
|---|---|---|
| [Firefox](https://www.mozilla.org/firefox/) | `firefox {path}` (on Debian: `firefox-esr {path}`) | Free |
| [Chrome](https://www.google.com/chrome/) | `google-chrome {path}` | Free |
| [Vivaldi](https://vivaldi.com/) | `vivaldi {path}` | Free |

**macOS**

| Browser | Command | Price |
|---|---|---|
| [Firefox](https://www.mozilla.org/firefox/) | `open -a Firefox {path}` | Free |
| [Chrome](https://www.google.com/chrome/) | `open -a "Google Chrome" {path}` | Free |
| [Vivaldi](https://vivaldi.com/) | `open -a Vivaldi {path}` | Free |
| Safari (built in) | `open -a Safari {path}` | Built in |

## When a command fails

If the app does not start, Skiff shows the error when you open the file. The usual cause is a misspelled command. For Diffs, the peek closes and Skiff shows the error.

If the shell cannot find the program (exit 127), the peek closes and Skiff shows "<program> not found", with **Find a tool**, which opens this page. Skiff takes the name from the shell's message, so in a pipeline it names the program that is missing.

A renderer that ends with an error keeps the peek open with its own error and the step that failed: Git could not make the diff, the folder is gone, the program was stopped by a signal, or the program cannot start. Otherwise the line gives the renderer's exit code. Press any key to close the peek.

Nothing runs in place of a command that fails. If `client.toml` cannot be read, Skiff shows the error and does not open the file or the diff with the default.

If the row is empty and the system has no app for the file, Skiff shows "No app opens FILE." with **Find a tool**.

## A slow terminal tool

Skiff starts each command in a hidden terminal. A command that stays quiet for 3 seconds is treated as an app with its own window, but Skiff keeps its hidden terminal. If the command then takes the terminal, it shows in the peek. This occurs only if its row is still selected and nothing else opened since. In other cases the command ends. A kept command that exits ends with no message.
