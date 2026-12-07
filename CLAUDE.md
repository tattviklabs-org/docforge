# CLAUDE.md

DocForge: offline Python CLI that extracts metadata from PDFs (local vision-language model or pattern rules, optional Tesseract OCR), proposes descriptive filenames, renames and sorts files with rollback. Public MIT repo `tattviklabs-org/docforge`; do not change the licence.

## Folder map

- `src/docforge/` package: `cli/`, `extractors/`, `vlm/`, `ocr/`, `naming/`, `organizer/`, `pipeline/`, `renamer/`, `reporting/`, `storage/`, `infra/`, `scanner.py`
- `tests/` pytest suite (110 tests), `pythonpath = ["src"]` set in `pyproject.toml`
- `scripts/` product dev utilities: `generate_test_pdfs.py` (synthetic PDFs), `benchmark.py` (throughput)
- `docs/docforge_architecture.md` architecture description (about 2,800 lines; read in slices)
- `My Documents/` local personal input, git-ignored (see rules/privacy.md)

## Build, run, test

```bash
pip install -e ".[dev,ocr]"     # or: make dev
pytest                          # or: make test
ruff check src/ tests/          # or: make lint
mypy src/docforge/              # or: make typecheck
docforge process <folder> --no-vlm
```

Use the shared venv `~/venv`. It currently lacks `unidecode` and other core deps, so test collection fails there until `pip install --no-cache-dir -e ".[dev]"` is run.

## Rules

- `.claude/rules/privacy.md`: personal documents folder and runtime data
- `.claude/rules/readme.md`: what README.md may and may not contain
