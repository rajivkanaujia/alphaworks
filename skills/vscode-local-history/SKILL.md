---
name: vscode-local-history
description: Create and verify pre-edit file snapshots in the correct repository's VS Code Local History folder. Use whenever Codex edits, overwrites, or deletes files in a VS Code workspace.
---

# VS Code Local History

Before every file edit or deletion:

1. Determine the owning root separately for each file. If the file is in a Git repository, use the repository root containing that file. Otherwise, use the VS Code workspace folder containing it.
2. Use the `.history` folder inside that root. Preserve the file’s path relative to the root. Never use a sibling repository’s `.history` folder.
3. Inspect the matching `.history` subdirectory and follow its existing snapshot filename convention. For example, if it uses `SKILL_YYYYMMDDHHMMSS.md`, use that format for `SKILL.md`. Do not assume one naming pattern applies to every directory.
4. Copy the file’s exact current contents into the matching history directory. Never overwrite or alter an existing snapshot. If a filename collides, choose another unused timestamp in the same format.
5. Verify the snapshot matches the original file byte for byte before editing. If copying or verification fails, stop without editing or deleting the source.
6. Before each later edit to the same file, create and verify a new snapshot of its then-current contents. A new file with no prior contents needs no pre-edit snapshot.
7. Keep snapshots local and unstaged. Do not change ignore rules or commit snapshots unless the user explicitly asks.

If the correct root, history folder, or filename convention is missing or unclear, ask before editing.

After editing, verify the requested change and report the files changed, snapshots created, and checks performed.