> **Draft for v2.** This page describes features that are not released yet.

A Host is a computer that runs Skiff sessions. **This computer** is always the first Host. You can add servers that you reach over SSH. A window shows one Host at a time. The top bar shows the Host, and the window title reads "Skiff — <Host>".

## Settings › Hosts

Open Settings and select **Hosts**. The list has four columns:

| Column | Content |
|---|---|
| NAME | The Host's name. A check mark shows the Host in this window. |
| SERVER | The SSH server. |
| SKIFF | The Skiff version on the server. |
| STATE | Connected, Needs attention, or Not checked. |

- Click a row, or press Enter, to open its check list.
- The row's ⋯, a right-click, the menu key or Shift+F10 opens the row menu: **Check**, **Update Skiff…** (when an update is available), **Edit…**, **Rename…** and **Remove…**.
- **Rename…** changes the name only. The server stays the same.
- **Remove…** removes the Host from this computer. Its sessions keep running on the server. If Skiff installed Skiff there, a switch can also uninstall it, and the dialog names the sessions that end. An install that Skiff did not make stays.

The **Host** menu in the top bar selects the Host for the window. The window then reloads. The menu also has **Add SSH Host…**, **Check <Host>…**, **Manage Hosts…**, and an item that allows or blocks clipboard writes from the Host. Skiff blocks clipboard writes from a Host until you allow them.

## Add a server

1. In Settings › Hosts, select **Add SSH Host…**.
2. In **Server**, pick an alias from your SSH config, or type a name or address. A line under the field shows the user, the port and any jump host that your SSH config gives.
3. To set a name, a user or a port, select **More**.
4. Select **Connect**. Skiff saves the Host and runs the check list.

## The check list

The check list shows one row for each check, in order. A row after a failed row shows "Waits for the row above." A row that Skiff can fix has a button.

| Check | Fix buttons |
|---|---|
| Reach the server | None. Check the name, or that the server is on. |
| Host key | **Trust this key…** for a new key. **Review…** for a changed key. |
| Log in without a prompt | **Make key…**, **Unlock key…**, **Install key…**, **Copy public key**, **Fix permissions…** |
| Server supported | None. Skiff runs on Linux and macOS, on x86_64 and ARM64. |
| Skiff on the server | **Install Skiff…**, **Update Skiff…** |
| Sessions service (skiffd) | **Start**, for an install that Skiff made |
| Socket forwarding | None. The server's admin must allow `AllowStreamLocalForwarding` in sshd. |
| Skiff identity and version | None. The row tells which side to update. |
| Projects service (skiff-host) | **Start**. Without it, sessions work, and projects do not show. |
| Keeps running after logout | **Turn on…**, **Start** |

At the bottom are **Check again**, **Switch to <Host>** when the checks pass, and **Done**.

A changed host key shows the key that Skiff knows and the key that answers now. Skiff does not connect until you replace the key. **Replace the key…** asks again before it changes it.

## Key setup

| Button | Result |
|---|---|
| **Make key…** | Makes `~/.ssh/id_ed25519` with no passphrase on this computer, then opens **Install key…**. Skiff does not change a key that exists. |
| **Install key…** | Asks once for your password on the server and adds your key to `authorized_keys`. Skiff does not store the password. |
| **Unlock key…** | Asks for the passphrase and adds the key to the SSH agent. On macOS, the Keychain also keeps it. |
| **Copy public key** | Copies your public key. Send it to the server's admin, then check again. Use it when the server takes known keys only. |
| **Fix permissions…** | Replaces the key file on the server with one that holds only this computer's key. Other keys then do not work, so Skiff asks first. |

## Install and update

**Install Skiff…** installs Skiff in your home folder on the server. It needs no admin rights.

1. Skiff gets the server bundle of its own version and checks its signature.
2. Skiff uploads it to `~/.local/share/skiff/server` and links `~/.local/bin/skiff`. If that name is taken, Skiff leaves it.
3. Skiff starts `skiffd` and `skiff-host`.

The dialog shows each step. If a step fails, select **Try again** or **Copy output**.

**Update Skiff…** updates Skiff on the server to the version of this computer. The sessions keep running. If the running `skiffd` cannot hand its sessions over, a red dialog names the sessions that end and asks first. Skiff never moves a server to an older version. When the server runs a newer Skiff, update Skiff on this computer.

**Update Skiff here automatically**, on the check page, is on by default. On connect, Skiff then updates an older install that it made. An automatic update never ends sessions.

When the versions differ, the top bar shows a line with **Update Skiff…**. A server with an older Skiff shows its sessions, and you can type in them. To start and end sessions there, update it.

## Keeps running after logout

On Linux, Skiff runs `skiffd` and `skiff-host` as systemd user services. To keep them running after you log out, select **Turn on…** in the check list. This turns on lingering for your account. If the server does not allow lingering, its admin must turn it on for you.

## macOS servers

A Mac server runs Skiff as two LaunchAgents. Skiff keeps running after you log out. After a restart, it starts when you log in on the Mac.

A Mac that has the Skiff app uses that app's Skiff. Skiff does not install a second one there. Open the app on the Mac, then check again.

## Projects on a Host

To add a project, select **Add project** while the window shows the Host. A folder picker opens on the Host's Git repositories.

- The left side has **Home**, **Recent** and **Git repos**.
- The right side lists the folders, with **Filter**, **Hidden** and **New folder…**. The footer shows the full path.
- The arrows move, Right opens a folder, and Left or Backspace goes up. Ctrl+Enter (⌘+Enter on macOS) selects the main button.

Select a Git folder, then **Add project**. For a folder that is not a Git repository, the button is **Initialize repository…**. For a folder that is a project already, the button is **Show it**.

On a Host, the project menu has no Show in file manager, and no project icon or background.

## New sessions on a Host

New session on a Host opens a menu of folders on that Host: the focused session's folder, the worktrees, recent folders, **Home folder** and **Choose a folder…**. Each folder opens Shell and the Host's agents. **Choose a folder…** opens the folder picker with **Start here**.

## Skipper and agents on a Host

Settings › Agents, Settings › Skippers and Settings › Task types show the settings of the Host in the window. Changes go to that Host. A Host with an older Skiff shows them read-only.

- The Skipper runs on the Host, in a folder on the Host. **Change…** opens the folder picker with **Use this folder**.
- **Edit** on an instruction file copies the Host's file to `hosts/<host>/skiff-agent/<same path>` beside `projects.toml` on this computer, and opens the copy in an app as Settings › Open with › Text files says. When Text files opens in the peek, the copy opens in the default app: the peek runs on the Host. Each save of the copy goes back to the Host. When the file changed on the Host after Edit copied it, the Host refuses the save. The copy stays, and the row shows one line: "Changed on <host> after you opened it. Your copy was not sent. Edit opens the file on <host> again."
- **Reset…** runs on the Host. A Host whose Skiff cannot send its files shows the Instructions rows with their status and no buttons.
- When the Skipper does not run, its row shows **Start Skipper**.
- **Start project Skipper** shows when the Host's Skiff can start one.
- **Start fleet Skipper** shows when the Host's Skiff can start one. The fleet Skipper, its takeover of project Skippers, and Rename fleet… run on that Host: its `projects.toml`, its ledger and its `skiffd`. A Host with an older Skiff has no fleet Skippers. Its fleet menu has no fleet Skipper items.

See [Skiff agent](Skiff-agent) and [Worktrees](Worktrees).
