# NOVA Command Center

The public page. It holds no repository data and no credentials.

- `index.html` - the whole app, one file, built from the source project.
- `data/status.json` - the small status file the page reads on load and every minute.

## Keeping data/status.json current

The page shows this file as the "Review loop" card. Keep it to one screen of text:

```json
{
  "phase": "Runtime: backup and restore guards",
  "state": "waiting-on-review",
  "updated_at": "2026-12-06T00:35:00+02:00",
  "commit": "6eedd00",
  "branch": "fix/backup-restore-guards",
  "workers": [
    { "name": "Amira", "role": "builds and pushes", "now": "one line on what she is doing" },
    { "name": "Codex", "role": "reviews each commit", "now": "one line on what it is doing" }
  ],
  "blocker": null
}
```

- `state` is one of `building`, `waiting-on-review`, `changes-requested`, `approved`, `merged`.
- `updated_at` is ISO 8601 with the EET offset; the page prints it in Cairo time.
- `commit` is the short SHA under review, `branch` the branch it sits on.
- `blocker` is one line, or `null`.

No code, no file paths, no private content: this file is public.
