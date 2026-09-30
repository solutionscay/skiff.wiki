Skiff does not show files or diffs itself. It hands them to the tools you choose in **Settings › Open with**. This page lists commands that work in each row.

## How it works

- Each row holds one command. An empty row uses the default.
- In the file rows, `{path}` becomes the file. Without `{path}`, the file goes at the end of the command.
- In the Diffs row, `{target}` becomes what to compare. Without `{target}`, it goes at the end.
- The settings go in `~/.config/skiff/projects.toml`, under `[open]`:

```toml
[open]
diff = "git diff --color=always"
text = "code -g {path}"
markdown = "typora"
html = "firefox-esr"
```

## Which row a file uses

1. `.md` and `.markdown` files use **Markdown**.
2. `.html` and `.htm` files use **HTML**.
3. Other text files use **Text files**. A file is text when its first 8 KB have no NUL byte. Git uses the same test.
4. All other files, and files whose row is empty, open in the operating system's default app.

This applies to a double-click in **Files**, and to **Open file** in **Changes**.

## Diffs

A double-click on a file in **Changes** shows its diff in the peek, over the terminals. **Esc** closes the peek. The command must print the diff. Tools that open their own window do not work in this row.

| Tool | Command | Notes |
|---|---|---|
| Git (default) | `git diff --color=always` | Nothing to install. |
| difftastic | `git -c diff.external=difft diff --ext-diff` | Compares code structure, not lines. The install is large (about 115 MB). |
| delta | `git diff --color=always {target} \| delta --width=$COLUMNS` | Line diff with syntax colors. |
| delta, side by side | `git diff --color=always {target} \| delta --side-by-side --width=$COLUMNS` | Two columns. Needs a wide peek. |

With delta, `{target}` must come before the pipe. `$COLUMNS` is the width of the peek.

## Text files

| Editor | Command | Notes |
|---|---|---|
| VS Code | `code -g {path}` | `-g` accepts `file:line`. |
| Cursor | `cursor -g {path}` | Same flags as VS Code. |
| Zed | `zed {path}` | Not tested. |
| Sublime Text | `subl {path}` | Not tested. |
| GNOME Text Editor | `gnome-text-editor {path}` | |

## Markdown

| App | Command | Notes |
|---|---|---|
| Typora | `typora {path}` | Edits in place, with the formatting shown. |
| Apostrophe | `apostrophe {path}` | GNOME Markdown editor. |
| Your text editor | same as the Text files row | Plain text. |

## HTML

| Browser | Command |
|---|---|
| Firefox | `firefox-esr {path}` (Debian) or `firefox {path}` |
| Chrome | `google-chrome {path}` |
| Vivaldi | `vivaldi {path}` |
| System default | leave the row empty |

## When a command fails

If the program does not start, Skiff shows the error when you open the file. A misspelled program name is the usual cause. For Diffs, the peek closes and Skiff shows the error.
