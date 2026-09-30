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

| Tool | OS | Command | Install |
|---|---|---|---|
| [Git](https://git-scm.com/) (default) | Linux, macOS | `git diff --color=always` | Comes with git |
| [difftastic](https://difftastic.wilfred.me.uk/) | Linux | `git -c diff.external=difft diff --ext-diff` | `apt install difftastic` |
| [difftastic](https://difftastic.wilfred.me.uk/) | macOS | `git -c diff.external=/opt/homebrew/bin/difft diff --ext-diff` | `brew install difftastic` |
| [delta](https://github.com/dandavison/delta) | Linux | `git diff --color=always {target} \| delta --width=$COLUMNS` | `apt install git-delta` |
| [delta](https://github.com/dandavison/delta) | macOS | `git diff --color=always {target} \| /opt/homebrew/bin/delta --width=$COLUMNS` | `brew install git-delta` |

difftastic compares the structure of the code instead of single lines. The download is large, about 115 MB.

To show delta in two columns, add `--side-by-side`. Put `{target}` before the pipe. `$COLUMNS` is the width of the peek.

On macOS, Skiff started from Finder does not see Homebrew's folder, so give Homebrew tools their full path, as shown above.

## Text files

| App | OS | Command |
|---|---|---|
| [GNOME Text Editor](https://apps.gnome.org/TextEditor/) | Linux | `gnome-text-editor {path}` |
| [Kate](https://kate-editor.org/) | Linux | `kate {path}` |
| [gedit](https://gedit-text-editor.org/) | Linux | `gedit {path}` |
| [Sublime Text](https://www.sublimetext.com/) | Linux | `subl {path}` |
| [Sublime Text](https://www.sublimetext.com/) | macOS | `open -a "Sublime Text" {path}` |
| [BBEdit](https://www.barebones.com/products/bbedit/) | macOS | `open -a BBEdit {path}` |
| [CotEditor](https://coteditor.com/) | macOS | `open -a CotEditor {path}` |
| TextEdit (built in) | macOS | `open -a TextEdit {path}` |

## Markdown

| App | OS | Command |
|---|---|---|
| [Typora](https://typora.io/) | Linux | `typora {path}` |
| [Typora](https://typora.io/) | macOS | `open -a Typora {path}` |
| [MarkText](https://github.com/marktext/marktext) | Linux | `marktext {path}` |
| [MarkText](https://github.com/marktext/marktext) | macOS | `open -a MarkText {path}` |
| [Apostrophe](https://apps.gnome.org/Apostrophe/) | Linux | `apostrophe {path}` |
| [Ghostwriter](https://ghostwriter.kde.org/) | Linux | `ghostwriter {path}` |
| [iA Writer](https://ia.net/writer) | macOS | `open -a "iA Writer" {path}` |
| [Marked 2](https://marked2app.com/) (viewer) | macOS | `open -a "Marked 2" {path}` |

Typora, iA Writer and Marked 2 are paid. The others are free.

## HTML

| Browser | OS | Command |
|---|---|---|
| [Firefox](https://www.mozilla.org/firefox/) | Linux | `firefox {path}` (on Debian: `firefox-esr {path}`) |
| [Firefox](https://www.mozilla.org/firefox/) | macOS | `open -a Firefox {path}` |
| [Chrome](https://www.google.com/chrome/) | Linux | `google-chrome {path}` |
| [Chrome](https://www.google.com/chrome/) | macOS | `open -a "Google Chrome" {path}` |
| [Vivaldi](https://vivaldi.com/) | Linux | `vivaldi {path}` |
| [Vivaldi](https://vivaldi.com/) | macOS | `open -a Vivaldi {path}` |
| Safari (built in) | macOS | `open -a Safari {path}` |
| System default | Linux, macOS | Leave the row empty |

## When a command fails

If the app does not start, Skiff shows the error when you open the file. The usual cause is a misspelled command. For Diffs, the peek closes and Skiff shows the error.
