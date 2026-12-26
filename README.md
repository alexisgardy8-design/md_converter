# md-converter — structured Markdown and flashcards from PDF files

![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![Tests](https://img.shields.io/badge/tests-113-lightgrey)
![OCR](https://img.shields.io/badge/OCR-Tesseract-orange)

md-converter turns PDF files into **clean Markdown that keeps the reading order and the structure** of
the document. It handles native and scanned PDFs, counts tokens before and after, and can generate Anki
flashcards from the result.

| Input | How it is processed |
|---|---|
| **Native PDF** | Text blocks with font size, weight and position |
| **Scanned PDF** | Optical character recognition with Tesseract |
| **Mixed PDF** | Detected automatically and handled with both methods |

> Raw PDF extraction often mixes columns and repeats headers on every page. A language model then pays
> for noise and loses the structure.

---

## Contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Command line options](#command-line-options)
- [Architecture](#architecture)
- [Output files](#output-files)
- [Anki flashcards](#anki-flashcards)
- [Project structure](#project-structure)
- [Design choices and limitations](#design-choices-and-limitations)

## What it does

- **Reading order**: two-column pages are ordered by column, then from top to bottom.
- **Noise removal**: repeated headers, footers and page numbers are removed.
- **Structure**: headings, lists, tables and paragraphs are detected.
- **Two modes**: `fidelity` keeps the full layout, `compact` reduces whitespace to save tokens.
- **Quality report**: a JSON file with token counts, detected elements and warnings.
- **Three interfaces**: command line, batch script and Streamlit app.

## Quick start

Requires Python 3.11+.

```bash
git clone https://github.com/alexisgardy8-design/md_converter.git
cd md_converter
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"

md-converter document.pdf                           # one file
md-converter ./pdfs/ -o ./output/ --mode compact    # a whole folder
streamlit run app.py                                # browser interface
pytest                                              # tests
```

Scanned PDFs also need Tesseract:

```bash
sudo apt-get install tesseract-ocr tesseract-ocr-eng tesseract-ocr-fra   # Debian / Ubuntu
brew install tesseract                                                   # macOS
```

## Command line options

| Option | Default | Purpose |
|---|---|---|
| `-o, --output PATH` | Same folder as the input | Output folder |
| `--mode [fidelity\|compact]` | `fidelity` | Conversion mode |
| `--ocr` | Off | Forces OCR on every page |
| `--lang TEXT` | `eng` | OCR language, for example `fra` |
| `--page-breaks` | Off | Inserts `---` between pages |
| `-v, --verbose` | Off | Detailed output |

## Architecture

```mermaid
flowchart LR
    PDF[PDF] --> D{Detector}
    D -->|text| E[Extractor]
    D -->|scan| O[OCR]
    E --> C[Cleaner]
    O --> C
    C --> S[Structure:<br/>headings, lists, tables]
    S --> R[Renderer]
    R --> P[Optimizer]
    P --> MD[Markdown]
    P --> J[JSON report]
    MD --> A[Anki deck]
```

## Output files

Each `document.pdf` produces `document.md` and `document.report.json`:

| Field | Meaning |
|---|---|
| `pipeline` | `text`, `scan` or `mixed` |
| `sections_detected` · `tables_detected` | Number of headings and tables found |
| `tokens_before` · `tokens_after` | Raw text tokens, then final Markdown tokens |
| `compression_ratio` | `tokens_after / tokens_before` |
| `warnings` | Low-confidence OCR pages and ambiguous content |
| `ocr_avg_confidence` | Average OCR confidence |

## Anki flashcards

The batch script converts the PDFs of `input/` and can create a deck for each one:

```bash
python convert.py --anki                       # CSV deck
python convert.py --anki --anki-format both    # CSV and TXT
python convert.py --anki --anki-regenerate     # also for files already converted
```

See the [Anki import guide](docs/ANKI_IMPORT_GUIDE.md).

## Project structure

```text
md_converter/
├── detector.py        text, scan or mixed
├── extractor.py       text blocks with size and position
├── ocr.py             Tesseract
├── cleaner.py         headers, footers, page numbers
├── structure.py       headings, lists, tables, paragraphs
├── renderer.py        Markdown, with HTML for complex tables
├── optimizer.py       modes and token count
├── reporter.py        JSON report
├── anki_generator.py · anki_exporter.py
├── pipeline.py        runs the steps in order
└── cli.py             command line
app.py                 Streamlit interface
convert.py             batch conversion of input/
tests/                 unit and integration tests
```

## Design choices and limitations

Choices a reviewer is likely to ask about:

- **Rules, not a language model.** Structure and flashcards come from explicit rules, so the same file
  gives the same result.
- **Headings from font size.** It works on most documents, less well when the layout is unusual.
- **Two columns at most**, with a fixed split near the middle of the page.
- **Equations are not parsed.** They appear as plain text.
- **Merged table cells** may be wrong; complex tables fall back to HTML.
- **OCR quality** depends on the scan. Low-confidence pages are listed in the report.
- **Sequential processing**, so very large files are slow.

---

*Personal project by Alexis Gardy.*
