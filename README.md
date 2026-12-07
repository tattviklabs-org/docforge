# DocForge

DocForge is a Python command-line tool that renames and sorts collections of PDF files without sending any data off the machine. For each PDF it extracts metadata, reads the page content with a local vision-language model (or with text and pattern rules when no model is available), proposes a descriptive filename, and can move the file into a folder tree by document type, year or domain. Every change is previewed first and can be rolled back by job ID.

| Item | Value |
|------|-------|
| Package | `docforge` 1.0.0 |
| Language | Python 3.10 or later |
| Interface | `docforge` command-line tool |
| Model runtime | Ollama (default), llama.cpp or Hugging Face Transformers, all local |
| State | SQLite database in `~/.docforge/` |
| Licence | MIT |

## Example result

```
BEFORE                         AFTER
IMG_20231105_scan.pdf     ->   quarterly_financial_report_q3_2023.pdf
Document (3).pdf          ->   deep_learning_specialization_certificate_2020.pdf
scan_0042.pdf             ->   independent_contractor_agreement_nda_2025.pdf
Copy of Final_v2_FINAL.pdf ->  btech_degree_certificate_university_2022.pdf
```

## Contents

| Folder or file | Content |
|----------------|---------|
| `src/docforge/cli/` | Click commands: setup, scan, process, rename, organize, export, status, rollback, model |
| `src/docforge/extractors/` | PDF metadata, embedded text, pattern-based and model-based field extraction, field merging |
| `src/docforge/vlm/` | Model runtimes (Ollama, llama.cpp, Transformers), prompts, response parsing |
| `src/docforge/ocr/` | Tesseract OCR with image pre- and post-processing |
| `src/docforge/naming/` | Filename templates, sanitising and collision handling |
| `src/docforge/organizer/` | Folder strategies: `type`, `year`, `year_type`, `domain_type`, `domain_year` |
| `src/docforge/pipeline/` | Orchestrator, router, scheduler and workers |
| `src/docforge/renamer/` | Rename preview and execution with rollback records |
| `src/docforge/reporting/` | Export to Excel, JSON, CSV and Markdown |
| `src/docforge/storage/` | SQLite schema and transactions |
| `src/docforge/infra/` | Configuration, hardware profiling, drive detection, logging |
| `tests/` | 110 pytest tests |
| `scripts/` | Synthetic test PDF generator and throughput benchmark |
| `docs/docforge_architecture.md` | System architecture description |

## Processing pipeline

Each PDF passes through five stages:

1. Metadata extraction: PDF information dictionary, page count, file hash.
2. Text probe: embedded text extraction and text quality score.
3. Content extraction: a model reads the rendered page image, or pattern rules read the embedded text.
4. Field merging: results from all sources are combined and conflicts resolved.
5. Filename generation: the model-proposed name, or a name built from a template such as `{type}_{org}_{title_short}_{year}`.

Without a model, the pattern path takes the largest-font text as the title, finds dates, authors, organisations and report numbers with regular expressions, and scores keywords to classify the document type. Scanned PDFs without embedded text go through Tesseract OCR when it is installed.

## Install

```bash
git clone https://github.com/tattviklabs-org/docforge.git
cd docforge
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -e .                  # core
pip install -e ".[ocr]"           # add Tesseract OCR support
pip install -e ".[all]"           # all optional runtimes and dev tools
```

Optional external programs:

- [Ollama](https://ollama.ai) for model-based naming, with a vision model such as `minicpm-v`, `llava` or `moondream` (`ollama pull minicpm-v`).
- [Tesseract](https://github.com/UB-Mannheim/tesseract/wiki) for OCR of scanned PDFs.

## Use

```bash
docforge setup                          # check dependencies and hardware, write the configuration
docforge process /path/to/pdfs          # extract fields and propose names (no files changed)
docforge process /path/to/pdfs --no-vlm # pattern rules only, no model required
docforge rename                         # preview proposed renames
docforge rename --execute               # apply renames
docforge organize -s domain_type        # sort into domain/type folders
docforge export -f excel                # excel, json, csv, markdown or all
docforge status                         # progress and statistics
docforge rollback                       # undo the latest job, or -j <job id>
docforge model list                     # list, pull or check models
```

The configuration file is `~/.docforge/config.toml`. `docforge setup` writes it; it can also be edited by hand:

```toml
[general]
db_path = "~/.docforge/state.db"
log_level = "INFO"

[vlm]
enabled = true
model = "minicpm-v"
runtime = "ollama"

[naming]
max_length = 80
default_template = "{type}_{org}_{title_short}_{year}"

[organizer]
enabled = true
strategy = "type"
base_dir = "./organized"

[safety]
dry_run = true
```

With `dry_run = true`, no file is renamed or moved unless `--execute` is given.

## Test and develop

```bash
pip install -e ".[dev]"
pytest                                   # run the test suite
pytest --cov=docforge                    # with coverage
ruff check src/ tests/                   # lint
mypy src/docforge/                       # type check
python scripts/generate_test_pdfs.py --output ./test_pdfs --count 50
python scripts/benchmark.py --source ./test_pdfs --no-vlm
```

The `Makefile` wraps the install, test, lint and type-check commands.

## Data kept out of git

- The state database (`*.db`), logs (`*.log`) and the `.docforge/` folder are created at run time and are git-ignored.
- Local input folders of personal documents are git-ignored and never committed.
- Generated test PDFs are written to a folder chosen at run time and are not part of the repository.

## Licence

MIT. See [LICENSE](LICENSE).
