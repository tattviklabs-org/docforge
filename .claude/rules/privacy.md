# Privacy and runtime data

- `My Documents/` (and `My_Documents/`) holds the owner's personal files (identity documents, banking details, certificates). Never read, print, list in detail, copy, commit or upload anything from it. Run DocForge on it only when the user asks.
- Runtime state (`*.db`, `*.log`, `.docforge/`, `~/.docforge/`) is git-ignored; never commit it.
- Generated test PDFs go to a scratch folder, not into the repo.
- Never read or print `.claude/settings.local.json`.
