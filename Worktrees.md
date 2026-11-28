A worktree is a Git checkout of one branch in its own folder, `<project>-worktrees/<branch>` next to the project. A `/` in the branch name becomes `-`. Skiff shows a row for each worktree when a project has more than a bare worktree. See the [Glossary](Glossary).

A plain folder project has no Git, so it has no worktrees. New worktree… does not show, and Ctrl+Shift+N does nothing.

## New worktree

1. In the project menu or the **File** menu, select **New worktree…** (Ctrl+Shift+N). The palette also has it.
2. Type a new branch name, or pick a branch under **Branches without a worktree**. A branch that is only on a remote shows by its short name.
3. For a new branch, select its start in **From**. The list shows the local and remote branches, newest first. It starts on the branch of the project folder, or on HEAD when HEAD is detached.
4. Select **Create**.

When the name is a listed branch, **From** hides. Git checks out that branch in place of a new one. The new worktree becomes the selected worktree of the project.

The same dialog works on a Host. A Host with an older Skiff shows only the name field. See [Hosts](Hosts).

## The worktree menu

A right-click on a worktree row, or Ctrl+Shift+M on it, opens its menu:

| Item | Result |
|---|---|
| **New session…** (Ctrl+Shift+T) | Opens the start choices, as the row's + does. |
| **New group** | Opens the group layouts for the worktree. |
| **Review all changes** | Shows when the project shows **Changes** and the worktree has changes. |
| **Show in file manager** | Opens the folder. Not on a remote Host. |
| **Copy path** | Copies the folder path. |
| **Remove worktree…** | Removes the worktree. The main worktree has no such item. |

## Remove a worktree

In the worktree row's menu, select **Remove worktree…**. The dialog names the folder that Skiff deletes. Git also deletes the ignored files in it, such as `.env` and build output. The branch stays. Select **Remove worktree** to confirm. Skiff refuses while a session runs in the worktree. If the worktree has uncommitted changes, a second dialog asks, and **Remove anyway** deletes them. Commits on the branch stay.
