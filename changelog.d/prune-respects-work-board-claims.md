bump: patch
- `projects prune --merged` (and doctor's merged-worktree hint) also keeps a worktree named in a claims file listed in `.brain/layout.json` `claims_files` (a JSON list of `{"worktree": PATH}`, e.g. a work board's notes). A missing, empty or unreadable claims file or layout keeps every worktree.
