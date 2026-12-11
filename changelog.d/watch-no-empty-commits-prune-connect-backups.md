bump: patch
- watch no longer commits "watch: auto-connect" when nothing real was connected: the standing size WARNING and the Hermes skills note, printed on every run, are no news (the base was growing by a run-log commit every few minutes).
- The daily backup prune now also cleans old `.brain/backups/connect-*` folders (older than your backups_days setting; the newest 3 always stay).
- wiki/secrets.md has a fourth column "expires" (the date you record with `brain.py vault expires PATH YYYY-MM-DD`, `--clear` removes it; "not recorded" otherwise). Only the date is stored, never the secret.
