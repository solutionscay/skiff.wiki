Skiff keeps the files that you drop or paste on a pane in one library, the Files library, on the Host of the pane. The pane gets the path of the copy, so an agent can read the file.

## Drop and paste

- Drop files from another app on a pane. Skiff types their paths into the pane as a paste, with one space after each path.
- A file is copied first, and the pane gets the path of the copy. A folder keeps its own path.
- Paste with Ctrl+Shift+V (⌘+V on macOS). Text pastes as before. When the clipboard has no text, a file list does what a drop does, and an image is saved as PNG. Bare Ctrl+V stays with the terminal.
- A file larger than the size limit is not copied. Skiff types its own path and shows "The file is larger than N MB. Skiff typed its path and did not copy it." The limit is 100 MB by default. Change it in Settings › Files › **Size limit**, or with `[skiff_agent] cache_max_mb` in `projects.toml`.

The copies go to `cache/` in the Skiff agent's folder. Skiff knows an image by its first bytes, not by its extension. An image is `cache/<hash>.<ext>`. Any other file is `cache/files/<hash>/<name>`, so it keeps its name. The same file is one copy: a second drop of it writes nothing.

Skiff makes the folder when it starts, so the cache does not need the Skiff agent to be on. If Skiff cannot make the folder, for example when it is on a disk that is not connected, a drop, a paste and the library show one line: "Skiff cannot make the folder PATH." Skiff does not use a different folder.

When Skiff starts Claude Code, it gives it read access to the cache folder.

### On a remote Host

A drop or a paste on a pane of a remote [Host](Hosts) sends the files to that Host. The Host keeps them in its own library, and the pane gets the Host's path. While the files go, the pane shows a line such as "Uploading 3 of 6 files (4.2 MB of 11.0 MB)…", then "Uploaded 6 files (11.0 MB)." The limit is the Host's own `[skiff_agent] cache_max_mb`. A Host with an older Skiff takes files up to 50 MB.

## The library

**File › Files…** opens the library in a dialog. Ctrl+Alt+Shift+F (⌘+Alt+Shift+F on macOS), **Files…** in the palette and **Files…** in the pane menu also open it. The dialog shows the library of the focused Host.

The dialog shows every file in the cache as a grid of tiles. Pinned files come first, under **Pinned**. The other files follow, under **Recent**. Each section shows the newest file first. Each tile shows a thumbnail, or for a file that is not an image, a type icon with its extension. It also shows the name, the time, the session that last got the file and the size. A dropped file keeps its own name. A pasted image has the name "Pasted image". With no files, the dialog reads "No files".

Type to search the files. The count shows how many files match, such as "2 of 8". With no match, the dialog reads "No files match". Down goes from the search into the grid. Up on the top row goes back to the search.

A click selects a tile. Ctrl+click (⌘+click on macOS) adds a tile to the selection or removes it. Shift+click selects a range. The count shows the number of selected files.

**Insert** types the path of each selected file into the pane that had focus when the dialog opened, in grid order, with a space between the paths. Then the dialog closes. The button names that pane. With no pane, **Insert** is off.

**Pin**, **Copy path** and **Delete** act on the selection. The dialog stays open. **Copy path** copies the paths, one on each line. On a remote Host, they are the Host's paths. **Delete** asks first when two or more files are selected.

| Action | Key | Result |
|---|---|---|
| Click the tile | | Select the file. |
| Ctrl+click, Shift+click | Space, Shift+Arrows, Ctrl+A (⌘+A on macOS) | Change the selection. |
| **Insert**, double-click the tile | Enter, I | Type the selected paths into the pane, and close the dialog. |
| **Pin** / **Unpin** | P | Keep the selected files when Skiff flushes the cache. |
| **Copy path** | C | Copy the selected paths. |
| **Delete** | Delete | Delete the selected files. |
| | Arrows | Go to the next file in the grid. |
| | Type | Search the files. |
| | Esc | Close the dialog. |

## Settings › Files

Settings › Files shows the same library as a gallery. Open it with **Settings › Files…** in the Edit menu. It has the **Size limit** row of this computer. A remote Host's page has no such row.

The page also has **Open**. Enter and a double-click open the selected files: an image opens as Settings › Open with › Images says, and another file opens as a file row opens. A file of a remote Host opens from a read-only copy on this computer, in an app. **Insert** types into the focused pane and closes Settings. Esc clears the selection. With no selection, Esc closes Settings.

## Disk use

Settings › Disk use counts the Skiff agent's folder. See [Skiff agent › Disk use](Skiff-agent#disk-use).
