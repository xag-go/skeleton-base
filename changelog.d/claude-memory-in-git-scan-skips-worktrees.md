bump: patch
- Claude Code's auto-memory notes (`engines/claude*/projects/*/memory/*.md`) are now kept in the base's git (git only, never Syncthing; the pre-commit guard reads them first). The rest of `projects/` (session logs) stays out, and a secret-looking file name (`*credentials*`, `*.token`, ...) still wins. `check` and `doctor` accept these notes.
- `projects scan` no longer registers a linked worktree placed in `projects/` (for example a team's `<repo>-rv-7`) as a project of its own: its main repo lists it under `worktrees`.
- `projects.json` can list folders kept on purpose without git under `"local_only": {"name": "why"}`. `projects scan` shows them, and names any other `projects/` folder that has no git and is not listed.
