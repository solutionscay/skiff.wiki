Skiff keeps the files that you drop or paste on a pane in one library, the Files library, on the Host of the pane. The pane gets the path of the copy, so an agent can read the file.

## Drop and paste

- Drop files from another app on a pane. Skiff types their paths into the pane as a paste, with one space after each path.
- A file is copied first, and the pane gets the path of the copy. A folder keeps its own path.
- Paste with Ctrl+Shift+V (⌘+V on macOS). Text pastes as before. When the clipboard has no text, a file list does what a drop does, and an image is saved as PNG. Bare Ctrl+V stays with the terminal.
- A file larger than the size limit is not copied. Skiff types its own path and shows "The file is larger than N MB. Skiff typed its path and did not copy it." The limit is 100 MB by default. Change it in Settings › Files › **Size limit**, or with `[skiff_agent] cache_max_mb` in `projects.toml`.

The copies go to `cache/` in the Skiff agent's folder. The same file is one copy. If Skiff cannot make the folder, a drop, a paste and the library show "Skiff cannot make the folder PATH."

When Skiff starts Claude Code, it gives it read access to the cache folder.

### On a remote Host

A drop or a paste on a pane of a remote [Host](Hosts) sends the files to that Host. The Host keeps them in its own library, and the pane gets the Host's path. The pane shows the upload progress. The limit is the Host's own `[skiff_agent] cache_max_mb`. A Host with an older Skiff takes files up to 50 MB.

## The library

**File › Files…** opens the library in a dialog. Ctrl+Alt+Shift+F (⌘+Alt+Shift+F on macOS), **Files…** in the palette and **Files…** in the pane menu also open it. The dialog shows the library of the focused Host.

The dialog shows every file in the cache as a grid of tiles. Files under **Pinned** come first, then **Recent**, newest first. Each tile shows the name, the time, the session that last got the file and the size.

Type to search. Down goes from the search into the grid. Up on the top row goes back to the search.

**Insert** types the selected paths into the pane that had focus when the dialog opened. Then the dialog closes. **Pin**, **Copy path** and **Delete** keep the dialog open. **Delete** asks first for two or more files.

| Action | Key | Result |
|---|---|---|
| Click the tile | | Select the file. |
| Ctrl+click (⌘+click on macOS), Shift+click | Space, Shift+Arrows, Ctrl+A (⌘+A on macOS) | Change the selection. |
| **Insert**, double-click the tile | Enter, I | Type the selected paths into the pane, and close the dialog. |
| **Pin** / **Unpin** | P | Keep the selected files when Skiff flushes the cache. |
| **Copy path** | C | Copy the selected paths. |
| **Delete** | Delete | Delete the selected files. |
| | Arrows | Go to the next file in the grid. |
| | Type | Search the files. |
| | Esc | Close the dialog. |

## Settings › Files

Settings › Files shows the same library. Open it with **Settings › Files…** in the Edit menu. On this computer, the page has the **Size limit** row.

- **Open**, Enter or a double-click opens the selected files. An image opens as Settings › [Open with](Open-with) › Images says. A file of a remote Host opens as a read-only copy on this computer.
- **Insert** types into the focused pane and closes Settings.
- Esc clears the selection. With no selection, Esc closes Settings.

For the space that the folder uses, see [Skiff agent › Disk use](Skiff-agent#disk-use).
