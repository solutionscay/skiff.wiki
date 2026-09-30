Skiff does not show files or diffs itself. It hands them to apps you choose in **Settings › Open with**. This page lists standalone apps that work in each row, on Linux and macOS.

## How it works

- Each row holds one command. Leave a row empty to use the default.
- In the file rows, `{path}` becomes the file. If the command has no `{path}`, Skiff adds the file at the end.
- In the Diffs row, `{target}` becomes what to compare. If the command has no `{target}`, Skiff adds it at the end.
- Skiff saves the rows in `~/.config/skiff/projects.toml`, under `[open]`:

```toml
[open]
diff = "git diff --color=always"
text = "gnome-text-editor {path}"
markdown = "typora {path}"
html = "firefox {path}"
```

On macOS, use `open -a "App Name" {path}` for apps. It finds the app by name, so it works without a command-line helper.

## Which row a file uses

1. `.md` and `.markdown` files use **Markdown**.
2. `.html` and `.htm` files use **HTML**.
3. Other text files use **Text files**. A file is text if its first 8 KB contain no NUL byte. Git uses the same test.
4. Other files, and files whose row is empty, open in the system's default app.

This applies when you double-click a file in **Files**, and to **Open file** in **Changes**.

## Diffs

Double-click a file in **Changes** to see its diff in the peek, over the terminals. Press **Esc** to close it. The command must print the diff to the terminal. Apps that open their own window do not work in this row.

difftastic compares the structure of the code instead of single lines. The download is large, about 115 MB. To show delta in two columns, add `--side-by-side`. Put `{target}` before the pipe. `$COLUMNS` is the width of the peek.

**Linux**

| Tool | Command | Install |
|---|---|---|
| [Git](https://git-scm.com/) (default) | `git diff --color=always` | Comes with git |
| [difftastic](https://difftastic.wilfred.me.uk/) | `git -c diff.external=difft diff --ext-diff` | `apt install difftastic` |
| [delta](https://github.com/dandavison/delta) | `git diff --color=always {target} \| delta --width=$COLUMNS` | `apt install git-delta` |

**macOS**

| Tool | Command | Install |
|---|---|---|
| [Git](https://git-scm.com/) (default) | `git diff --color=always` | Comes with git |
| [difftastic](https://difftastic.wilfred.me.uk/) | `git -c diff.external=/opt/homebrew/bin/difft diff --ext-diff` | `brew install difftastic` |
| [delta](https://github.com/dandavison/delta) | `git diff --color=always {target} \| /opt/homebrew/bin/delta --width=$COLUMNS` | `brew install git-delta` |

Skiff started from Finder does not see Homebrew's folder, so give Homebrew tools their full path, as shown above.

## Text files

**Linux**

| App | Command |
|---|---|
| [GNOME Text Editor](https://apps.gnome.org/TextEditor/) | `gnome-text-editor {path}` |
| [Kate](https://kate-editor.org/) | `kate {path}` |
| [gedit](https://gedit-text-editor.org/) | `gedit {path}` |
| [Sublime Text](https://www.sublimetext.com/) | `subl {path}` |

**macOS**

| App | Command |
|---|---|
| [BBEdit](https://www.barebones.com/products/bbedit/) | `open -a BBEdit {path}` |
| [CotEditor](https://coteditor.com/) | `open -a CotEditor {path}` |
| [Sublime Text](https://www.sublimetext.com/) | `open -a "Sublime Text" {path}` |
| TextEdit (built in) | `open -a TextEdit {path}` |

## Markdown

Typora, iA Writer and Marked 2 are paid. The others are free.

**Linux**

| App | Command |
|---|---|
| [Typora](https://typora.io/) | `typora {path}` |
| [MarkText](https://github.com/marktext/marktext) | `marktext {path}` |
| [Apostrophe](https://apps.gnome.org/Apostrophe/) | `apostrophe {path}` |
| [Ghostwriter](https://ghostwriter.kde.org/) | `ghostwriter {path}` |

**macOS**

| App | Command |
|---|---|
| [Typora](https://typora.io/) | `open -a Typora {path}` |
| [MarkText](https://github.com/marktext/marktext) | `open -a MarkText {path}` |
| [iA Writer](https://ia.net/writer) | `open -a "iA Writer" {path}` |
| [Marked 2](https://marked2app.com/) (viewer) | `open -a "Marked 2" {path}` |

## HTML

Leave the row empty to use the system's default browser.

**Linux**

| Browser | Command |
|---|---|
| [Firefox](https://www.mozilla.org/firefox/) | `firefox {path}` (on Debian: `firefox-esr {path}`) |
| [Chrome](https://www.google.com/chrome/) | `google-chrome {path}` |
| [Vivaldi](https://vivaldi.com/) | `vivaldi {path}` |

**macOS**

| Browser | Command |
|---|---|
| [Firefox](https://www.mozilla.org/firefox/) | `open -a Firefox {path}` |
| [Chrome](https://www.google.com/chrome/) | `open -a "Google Chrome" {path}` |
| [Vivaldi](https://vivaldi.com/) | `open -a Vivaldi {path}` |
| Safari (built in) | `open -a Safari {path}` |

## When a command fails

If the app does not start, Skiff shows the error when you open the file. The usual cause is a misspelled command. For Diffs, the peek closes and Skiff shows the error.
