Skiff opens files in the apps you choose and shows diff command output in a read-only peek. Pick them in **Settings › Open with**. This page lists standalone apps that work in each row, on Linux and macOS.

## How it works

- Type a command in the **Opens with** field, or open its list with **▾**, **Alt+Down** (**Option+Down** on macOS) or **F4**.
- The list has the default, the terminal tools and apps found on this computer, and **Choose app…**.
- A pick from the list saves at once. A typed command saves on **Enter**, or when you leave the field. **Esc** puts back the saved command. An empty field saves the default.
- **Opens in** follows the pick: a terminal tool opens in the peek, and an app opens its own window. A typed command keeps the row's **Opens in**.
- In the file rows, `{path}` becomes the file. Without `{path}`, Skiff adds the file at the end.
- In the Diffs row, see [What a diff command gets](#what-a-diff-command-gets).

Skiff saves the rows in `client.toml`, beside `projects.toml`. The default folder is `~/.config/skiff` on Linux and `~/Library/Application Support/skiff` on macOS.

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

Select a file in **Files** to preview it. The **Opens in** column tells what a selection does:

- **Peek**: the command runs in the peek at once. Use it for a terminal tool.
- **External app**: Skiff waits. Press **Enter** or the **Open in** button.

Double-click a file, or press **Shift+Enter** on a change in **Changes**, to open it.

From a shell, `skiff open-with ls`, `set` and `clear` read and change the same rows. See [CLI › Open with commands](CLI#open-with-commands).

## Commands

A typed command is a program and its arguments, on one line. Single or double quotes group words. Skiff runs the program with no shell.

The field shows an error and saves nothing when:

- a quote is not closed;
- a word is a shell sign, such as `|`, `&&`, `;` or `>`;
- the program is not found. Install it, or type its full path.

The Diffs row also accepts `git diff OPTIONS {target} | PROGRAM ARGS`.

For a command that needs the shell, use `client.toml` or `skiff open-with set`. A program with arguments looks like this in `client.toml`:

```toml
[open.commands.diff]
program = "delta"
args = ["--side-by-side"]
```

## What a diff command gets

- **With `{target}`**: Skiff puts what Git compares at `{target}`, and runs the command in the shell.
- **Without `{target}`**: the command reads the patch on its standard input.
- A command that runs `git` without `{target}` gets the target at the end.
- **Choose app…** in the Diffs row saves the app with `{target}`.

## Diffs

Select a file in **Changes** to see its diff in the peek, over the terminals. Press **Enter** to give the keys to the diff. For all changes, select the **Changes** row and press **Enter**. To close the peek, quit the diff command, or press any key after it ends.

A terminal tool must print the diff to standard output. The row's list also has delta, Meld and KDiff3 when they are on `PATH`. Meld and KDiff3 open their own window.

On a branch, a tracked file compares against the commit where the branch left the default branch. The diff includes commits, staged changes and unstaged changes. On the default branch, with a detached HEAD, or with no commit in common, tracked files compare against HEAD. An untracked file compares against an empty file. The whole-worktree diff leaves untracked files out. A plain folder project has no diffs.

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

Terminal editors open in the peek, over the terminals. The peek closes when you quit the editor. **Ctrl+Shift+W** (**⌘+Shift+W** on macOS) also closes the peek. Esc stays with the editor.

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

If an app does not start, Skiff shows the error. The usual cause is a misspelled command.

If the shell cannot find the program, Skiff shows "<program> not found" with **Find a tool**, which opens this page.

A diff renderer that fails keeps the peek open with its error. Press any key to close the peek.

Skiff runs nothing in place of a command that fails. If the row is empty and the system has no app for the file, Skiff shows "No app opens FILE." with **Find a tool**.

## A slow terminal tool

Skiff treats a command that stays quiet for 3 seconds as an app with its own window. If the command then takes the terminal, it shows in the peek. Keep its row selected until then.
