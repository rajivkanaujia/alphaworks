# Codex skills

Each folder in `skills/` contains a reusable skill. Read its `SKILL.md` for its purpose and instructions, for example [vscode-local-history](vscode-local-history/SKILL.md).

## Install

From this repository’s root, copy the entire skill folder into `~/.agents/skills/` so supporting files are included:

```bash
mkdir -p "$HOME/.agents/skills/vscode-local-history"
cp -R "skills/vscode-local-history/." "$HOME/.agents/skills/vscode-local-history/"
```

For another skill, substitute its folder name in both paths.

## Invoke

Name the installed skill in your Codex request, for example: `$vscode-local-history`.

For file edits or deletions, invoke `$vscode-local-history`. Before each change it creates and verifies a fresh pre-edit snapshot in the `.history` folder belonging to that file’s repository. The snapshot mirrors the relative path, preserves the extension, and adds `_YYYYMMDDHHMMSS` before it: `policies/terms.md` becomes `.history/policies/terms_YYYYMMDDHHMMSS.md`.

Never overwrite snapshots. Keep them local and unstaged. New files with no prior contents need no pre-edit snapshot; if the history folder or naming convention is missing or unclear, ask before inventing one.
