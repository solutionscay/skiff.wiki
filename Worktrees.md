> **Draft for v2.** This page describes features that are not released yet.

A worktree is a Git checkout of one branch in its own folder next to the project. Skiff shows each worktree as a row under its project. See the [Glossary](Glossary).

## New worktree

1. In the project menu, select **New worktree…** (Ctrl+Shift+N).
2. Type a new branch name, or pick a branch under **Branches without a worktree**. A branch that is only on a remote shows by its short name.
3. For a new branch, select its start in **From**. The list shows the local and remote branches, newest first. It starts on the branch of the project folder, or on HEAD when HEAD is detached.
4. Select **Create**.

When the name is a listed branch, **From** hides. Git checks out that branch in place of a new one.

The same dialog works on a Host. A Host with an older Skiff shows only the name field. See [Hosts](Hosts).
