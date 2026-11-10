Skiff opens files in the apps you choose and shows diff command output in a read-only peek. Pick them in **Settings › Open with**. This page lists standalone apps that work in each row, on Linux and macOS.

## How it works

- Each row is a menu. It lists the default, the terminal tools and the apps found on this computer, then **Choose app…**, which opens the file picker. On Linux, Skiff reads the `.desktop` files. On macOS, it reads each `.app`. The list holds the apps that say they open that kind of file.
- **Opens in** follows the pick: a terminal tool opens in the peek, and an app opens its own window.
- Each row holds one command. A command that you set in `client.toml` or with `skiff open-with` shows as it is.
- In the file rows, `{path}` becomes the file. If the command has no `{path}`, Skiff adds the file at the end.
- In the Diffs row, `{target}` becomes what to compare. If the command has no `{target}`, Skiff adds it at the end.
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
3. Image files (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp`, `.tif`, `.tiff`, `.heic`, `.avif`, `.svg`) use **Images**. This row always opens an external app. The [Images](Images) library uses it too.
4. Other text files use **Text files**. A file is text if its first 8 KB contain no NUL byte. Git uses the same test.
5. Other files, and files whose row is empty, open in the system's default app.

Select a file in **Files** to preview it. The **Opens in** column of each row tells what a selection does:

- **Peek**: the command runs in the peek at once. Use it for a terminal tool.
- **External app**: Skiff waits. Press **Enter** or the **Open in** button. Use it for an app with its own window.

Double-click a file, or press **Shift+Enter** on a change in **Changes**, to open it. A diff command always starts in the peek.

`skiff open-with ls` shows the same rows, and `skiff open-with set KEY --peek` or `--app` sets the column. See [CLI](CLI#open-with-commands).

## Diffs

Select a file in **Changes** to see its diff in the peek, over the terminals. Select the **Changes** row to see all changes. Press **Enter** to give the keys to the diff. Quit the diff command, or press any key after it ends, to close the peek. A terminal tool must print the diff to standard output. The row's menu also lists Meld and KDiff3 when they are on `PATH`. They open their own window, and **Opens in** shows External app.

On a branch, a tracked file compares against the branch's fork point. The fork point is the commit where the branch left the default branch: `origin/HEAD`, else `main` or `master`. The diff includes the branch's commits and its staged and unstaged changes. **Changes** lists the same files.

On the default branch, with a detached HEAD, or with no commit in common, tracked files compare against HEAD, including staged and unstaged changes.

A plain folder project has no Changes, so it has no diffs.

An untracked file compares against an empty file. The whole-worktree diff leaves untracked files out.

**Linux**

| Tool | Command | Install | Price |
|---|---|---|---|
| [Git](https://git-scm.com/) (default) | `git diff --color=always` | Comes with git | Free |
| [difftastic](https://difftastic.wilfred.me.uk/) | `git -c diff.external=difft diff --ext-diff` | `apt install difftastic` | Free |
| [delta](https://github.com/dandavison/delta) | `git diff --color=always {target} \| delta --width=$COLUMNS` | `apt install git-delta` | Free |

**macOS**

| Tool | Command | Install | Price |
|---|---|---|---|
| [Git](https://git-scm.com/) (default) | `git diff --color=always` | Comes with git | Free |
| [difftastic](https://difftastic.wilfred.me.uk/) | `git -c diff.external=/opt/homebrew/bin/difft diff --ext-diff` | `brew install difftastic` | Free |
| [delta](https://github.com/dandavison/delta) | `git diff --color=always {target} \| /opt/homebrew/bin/delta --width=$COLUMNS` | `brew install git-delta` | Free |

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

If the row is empty and the system has no app for the file, Skiff shows "No app opens FILE." with **Find a tool**.

## A slow terminal tool

Skiff starts each command in a hidden terminal. A command that stays quiet for 3 seconds is treated as an app with its own window, but Skiff keeps its hidden terminal. If the command then takes the terminal, it shows in the peek. This occurs only if its row is still selected and nothing else opened since. In other cases the command ends. A kept command that exits ends with no message.
