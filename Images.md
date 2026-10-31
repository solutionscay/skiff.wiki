Skiff keeps the images that you drop or paste on a pane in one library on this computer. The pane gets the path of the copy, so an agent can read the image.

## Drop and paste

- Drop files from another app on a pane. Skiff types their paths into the pane as a paste, with one space after each path.
- An image is copied first, and the pane gets the path of the copy. Skiff knows an image by its first bytes, not by its extension. Other files keep their own path.
- Paste with Ctrl+Shift+V (⌘V on macOS). Text pastes as before. When the clipboard has no text, a file list does what a drop does, and an image is saved as PNG. Bare Ctrl+V stays with the terminal.
- An image larger than 50 MB is not copied. Skiff types its own path.

The copies go to `cache/` in the Skiff agent's folder. Skiff makes that folder when it starts, so the cache does not need the Skiff agent to be on. If Skiff cannot make the folder, for example when it is on a disk that is not connected, a drop, a paste and the library show one line: "Skiff cannot make the folder PATH." Skiff does not use a different folder. The same image is one file: a second drop of it writes nothing.

When Skiff starts Claude Code, it gives it read access to the image folder.

## The library

The pane header shows the newest image on the focused pane and on a hovered header. Click it to open the library under it. **Images…** in the palette and in the pane menu also opens it.

The library lists every image in the cache. Pinned images come first, under **PINNED**. The other images follow, under **RECENT**. Each section shows the newest image first. With no pinned image, the list has no headings. Each row shows the image, its name and the session that last got it. A pasted image has the name "Pasted image".

Type to search the list. The count shows how many images match, such as "2 of 8". With no match, the list reads "No images match". Down goes from the search into the list. Up on the first row goes back to the search.

Settings › Images shows the same library as a gallery. Open it with Edit › Settings › Images….

| Action | Key | Result |
|---|---|---|
| Click the row | Enter | Open the image with Settings › Open with › Images. With an empty row, the system's default app opens it. |
| **Insert** | I | Type the image's path into the focused pane. |
| **Pin** / **Unpin** | P | Keep the image when Skiff flushes the cache. |
| **Copy path** | C | Copy the image's path. |
| × | Delete | Delete the image file. |
| | Up, Down | Light the next or previous row. |
| | Type | Search the images. |
| | Esc | Close the library. |

Drag a thumbnail onto any pane to insert its path there.

## Disk use

Settings › Disk use counts the Skiff agent's folder. See [Skiff agent › Disk use](Skiff-agent#disk-use).
