A Host is a computer and account that runs Skiff sessions. **This computer** is always the first Host. You can add servers that you reach over SSH. A window can connect to more than one Host at a time. The sidebar shows a tree for each connected Host. The top bar and the window title show the focused Host.

When Skiff starts, it connects again to the Hosts that were connected when it stopped.

## Settings › Hosts

Open Settings and select **Hosts**. The list has these columns:

| Column | Content |
|---|---|
| Name | The Host's name. A check mark shows the focused Host. |
| Server | The SSH server. |
| Skiff | The Skiff version on the server. **Update…** shows when an update is available. |
| Auto update | A switch. When it is on, an older install that Skiff made updates as the app connects, if every session survives. |
| State | Connected, Needs attention, or Not checked. |

- Click a row, or press Enter, to open its check list.
- The row's ⋯, a right-click, the menu key or Shift+F10 opens the row menu: **Check**, **Update Skiff…** (when an update is available), **Auto update**, **Edit…**, **Rename…** and **Remove…**.
- **Rename…** changes the name only. The server stays the same.
- **Remove…** removes the Host from this computer. Its sessions keep running on the server. If Skiff installed Skiff there, a switch can also uninstall it, and the dialog names the sessions that end. An install that Skiff did not make stays.

## The Hosts panel

Click the Host in the top bar to open the Hosts panel. It has a row for **This computer** and for each server, with its state and a button.

| State | Button |
|---|---|
| Disconnected | **Connect** connects the Host and adds its tree to the sidebar. |
| Connecting to <Host> | **Cancel** stops the connection. The panel shows the last lines of the connection output and the seconds since it started. |
| Connected | **Disconnect** closes the Host's tree. Its sessions keep running on the Host. |
| Needs attention | **Cancel** stops the tries. The panel shows the connection output, "Cannot connect to <Host>" and "Next try in N s", with **Check…** (for a server), **Try again** and **Copy output**. |

**Disconnect** is off for the last connected Host. When you disconnect the focused Host, the connected Host that you used last gets focus. At the bottom of the panel are **Add SSH Host…** and **Manage Hosts…**. Esc closes the panel.

## Host trees

Each connected Host has a section in the sidebar. When two or more Hosts are connected, each section has a head with the Host's icon, its name, its state and a fold mark. A click on the head folds or opens the tree. A folded head shows the counts of waiting, working and unread sessions. With one connected Host, the head does not show.

A click in a Host's tree makes it the focused Host. The terminal area, the top bar and the Host pages of [Settings](Settings) then show that Host. While a Host connects, its tree shows "Waiting for <Host>".

The head's ⋯ opens the Host menu:

- **Check <Host>…** opens the server's check list in Settings › Hosts.
- **Allow clipboard writes from this Host…** or **Block clipboard writes from this Host**, for a connected server. Skiff blocks these writes until you allow them, and it asks first.
- **Disconnect**, as in the Hosts panel.
- **Manage Hosts…** opens Settings › Hosts.

**Next waiting** and a click on a notification go to a session on any connected Host. When two Hosts have an item with the same name, the palette adds the Host's name to it. [Mission control](Mission-control) shows a frame for each connected Host.

When the connection to a server stops, input is off, and Skiff connects again by itself. It waits 1 second, then twice as long each time, up to 30 seconds. If the server answers as another Skiff install, Skiff stops. Check the server. Then select **Accept new identity…** in the top bar. Clipboard writes from that Host are then blocked again.

## Add a server

1. In Settings › Hosts, select **Add SSH Host…**. Or open the Hosts panel in the top bar and select **Add SSH Host…**.
2. The page lists the hosts in your SSH config, with where each one goes. Select **Connect** on a row. Skiff saves the Host and runs the check list.
3. For a server that is not in your SSH config, select **Other server…**, and type its name or address. **Name**, **User** and **Port** are optional. A line under **Server** shows the user, the port and any jump host. Then select **Connect**.

## The check list

The check list shows one row for each check, in order. A row after a failed row shows "Waits for the row above." A row that Skiff can fix has a button.

| Check | Fix buttons |
|---|---|
| Reach the server | None. Check the name, or that the server is on. |
| Host key | **Trust this key…** for a new key. **Review…** for a changed key. |
| Log in without a prompt | **Make key…**, **Unlock key…**, **Install key…**, **Show key file**, **Fix permissions…** |
| Server supported | None. Skiff runs on Linux and macOS, on x86_64 and ARM64. |
| Skiff on the server | **Install Skiff…**, **Update Skiff…**. An install that Skiff did not make passes, and Skiff uses it as it is. A newer Skiff on the server shows a warning: update Skiff on this computer. |
| Sessions service (skiffd) | **Start**, for an install that Skiff made |
| Socket forwarding | None. The server's admin must allow `AllowStreamLocalForwarding` in sshd. |
| Skiff identity and version | None. The row tells which side to update. |
| Projects service (skiff-host) | **Start**. Without it, sessions work, and projects do not show. |
| Keeps running after logout | **Turn on…**, **Start** |

At the bottom are **Check again**, **Connect to <Host>** when the checks pass and the Host has no connection, and **Done**.

A changed host key shows the key that Skiff knows and the key that answers now. Skiff does not connect until you replace the key. **Replace the key…** asks again before it changes it.

## Key setup

| Button | Result |
|---|---|
| **Make key…** | Makes `~/.ssh/id_ed25519` with no passphrase on this computer, then opens **Install key…**. Skiff does not change a key that exists. |
| **Install key…** | Asks once for your password on the server and adds your key to `authorized_keys`. Skiff does not store the password. |
| **Unlock key…** | Asks for the passphrase and adds the key to the SSH agent. On macOS, the Keychain also keeps it. |
| **Show key file** | Shows your public key file in the file manager, for the server's admin. Use it when the server takes known keys only. A key that only the SSH agent holds gets a file in this app's cache. |
| **Fix permissions…** | Replaces the key file on the server with one that holds only this computer's key. Other keys then do not work, so Skiff asks first. |

## Install and update

**Install Skiff…** installs Skiff in your home folder on the server. It needs no admin rights.

1. Skiff gets the server bundle of its own version and checks its signature.
2. Skiff uploads it to `~/.local/share/skiff/server` and links `~/.local/bin/skiff`. If that name is taken, Skiff leaves it.
3. Skiff starts `skiffd` and `skiff-host`.

The dialog shows each step. If a step fails, select **Try again** or **Copy output**.

**Update Skiff…** updates Skiff on the server to the version of this computer. The sessions keep running. If the running `skiffd` cannot hand its sessions over, a red dialog names the sessions that end and asks first. Skiff never moves a server to an older version. If `skiffd` does not come back after an update, Skiff starts the old version again.

**Auto update** is on by default. On connect, Skiff updates an older install that it made. An automatic update never ends sessions.

When the versions differ, the top bar shows a badge for the focused Host. For an older install that Skiff made, select **Update Skiff…** in the badge panel. For a newer Host, update Skiff on this computer. If the two sides use different protocols, you can see and type in the sessions, but you cannot start or end them. Update the older side. Skiff never changes a Skiff that it did not install.

To install from a shell on the server:

1. Run `curl -fsSL https://github.com/solutionscay/skiff/releases/latest/download/install.sh | sh`.
2. Add the server in Settings › Hosts.

Run the command again to update. If an update must end sessions, the script names them and stops. Run it with `--yes` to continue. To remove Skiff, run `~/.local/share/skiff/server/current/install.sh --uninstall`.

## Keeps running after logout

On Linux, Skiff runs `skiffd` and `skiff-host` as systemd user services. The install tries to turn on lingering, so they keep running after you log out. If lingering is still off, select **Turn on…** in the check list. If the server does not allow lingering, the row tells you to ask its admin. On a server without a systemd user manager, Skiff starts them in the background. They then run until the server restarts.

## macOS servers

A Mac server runs Skiff as two LaunchAgents. Skiff keeps running after you log out. After a restart, it starts when you log in on the Mac.

A Mac that has the Skiff app uses that app's Skiff. Skiff does not install a second one there. Open the app on the Mac, then check again.

## Projects on a Host

To add a project, select **Add project** while the Host is the focused Host. A folder picker opens on the Host's Git repositories.

- The left side has **Home**, **Recent** and **Git repos**.
- The right side lists the folders, with **Filter**, **Hidden** and **New folder…**. The footer shows the full path.
- The arrows move, Right opens a folder, and Left or Backspace goes up. Ctrl+Enter (⌘+Enter on macOS) selects the main button.

Select a folder, then **Add project**. A folder that is not in a Git repository becomes a plain folder project. It has no worktrees and no **Changes**. A Host with an older Skiff shows **Initialize repository…** for such a folder. For a folder that is a project already, the button is **Show it**.

On a Host, the project menu has no Show in file manager, no project icon or background, and no workspace items. Skipper **Avatar…** works on a Host too. This computer keeps the choice, and Skiff writes nothing on the Host. A file from a Host opens as a read-only copy on this computer, as Settings › [Open with](Open-with) says. The Files tree on a Host does not follow links.

## New sessions on a Host

New session on a Host opens a menu of folders on that Host: the focused session's folder, the worktrees, recent folders, **Home folder** and **Choose a folder…**. Each folder opens Shell and the Host's agents. **Choose a folder…** opens the folder picker with **Start here**.

## Skipper and agents on a Host

The Host pages of Settings read and change the focused Host. A Host with an older Skiff shows Agents, Skippers and Task types read-only. For Usage and Schedules, it shows one line in place of the page.

- **Program** in Settings › Agents shows where the Host found the program. **Change…** picks another program on the Host.
- Admiral runs on the Host. To move its folder, select **Move…** in Settings › Disk use, then **Choose…**.
- **Edit** on an instruction file copies the Host's file to this computer and opens it as Settings › Open with › Text files says. If Text files opens in the peek, the copy opens in the default app. Each save goes back to the Host.
- If the file changed on the Host after **Edit**, the Host refuses the save. Select **Edit** again.
- **Reset…** runs on the Host.
- When Admiral does not run on the Host, a click on its row shows **Start Admiral**. On a Host with an older Skiff, it shows **Update Skiff…**.
- **Start project Skipper** and **Start fleet Skipper** show when the Host's Skiff supports them. These Skippers run on the Host.

See [Skiff agent](Skiff-agent) and [Worktrees](Worktrees).
