Mission control shows the screen of every session at once, over the whole window. Use it to see which agents work, wait or are done, and to go to one of them.

The keys on this page are the defaults. On macOS, Ctrl+Shift is ⌘+Shift. `[keys]` in `projects.toml` can change them, and F1 shows the keys in use.

## Open and close

- Press **Ctrl+Shift+A**, or pick **View › Mission control** in the menu bar or the palette (Ctrl+Shift+P).
- Press **Ctrl+Shift+A** again or **Esc** to close it.

## What it shows

- One lane per fleet, as in the tree. Projects outside a fleet share a lane named **Projects**. That lane shows only when it has sessions.
- Projects with no sessions are left out. In a lane, each project has its badge and name, and takes its project theme.
- Sessions show in tree order. Each screen has a head with the state icon, the agent icon, the title, and the branch when the session is not on the main worktree.
- Each screen shows the last 12 lines of text above the agent's input box, in the session's terminal theme. The screens update every second.
- The top bar counts the sessions on the board and the sessions that wait.

The screens are read-only. Keys do not go to the sessions, and the panes keep their size.

## Keys

| Key | Action |
| --- | --- |
| Up / Down | Light the previous or next screen in the lane. |
| Left / Right | Light the screen at the same place in the previous or next lane. Lanes with no sessions are skipped. |
| Enter | Close mission control and go to the lit session. |
| Ctrl+Shift+Enter | Go to the lit session, maximized. Press it again to go back to mission control. |
| Ctrl+Shift+A or Esc | Close mission control. |
| Ctrl+Shift+Q | Quit. |

Other app keys do nothing while mission control is open.

## Mouse

- Move the pointer over a screen to light it. Click a screen to go to that session.
- The wheel scrolls a lane that does not fit. Over a lane head, or over a lane that fits, the wheel scrolls the lanes sideways. Shift+wheel always scrolls sideways.
- When the lanes do not fit, a scrollbar shows under them. Drag the thumb, or press the track to move the thumb there and drag on.

## "Update skiffd to see screens."

The screens come from `skiffd`. An older `skiffd` cannot send them, and each screen shows this line. Update `skiffd` to the version of the app. See [skiffd › Startup and updates](skiffd#startup-and-updates).
