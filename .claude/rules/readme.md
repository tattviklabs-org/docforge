# README and public wording

- The repo is public. README.md, docs, code comments, commit messages and release notes describe only DocForge. They never mention Claude, `.claude/`, CLAUDE.md, assistants or internal process history.
- README order: summary, details table, contents, pipeline, install, use, test, data kept out of git, licence. Keep CLI flags and test counts in sync with `src/docforge/cli/main.py` and `tests/`.
- Plain engineering English, no em or en dashes, no filler words, no section-mark symbol.
- Grep README.md and the commit message for "claude" (case-insensitive) before every commit.
