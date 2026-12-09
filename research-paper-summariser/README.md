# Research Paper Summariser Agent

## Project Overview

A student team project led by Paras to help students understand a small collection of research papers and verify the evidence behind a literature review. The project concept is documented in [`research_paper_summariser.pdf`](research_paper_summariser.pdf).

Repository: <https://github.com/AIAC-Research-Lab/pod-3/tree/main/research-paper-summariser>  
(Migrated from <https://github.com/parasmani-dev/Agent>)

The model does **not** autonomously choose tools. This application orchestrates a fixed, sequential pipeline. Quote validation does **not** prove that a claim is true or that its metric, dataset, and split belong to the same experiment. Human review is a required part of the workflow, not an optional claim of automatic factuality.

## Features

- **Offline demo:** Three explicitly fictional papers; runs without an API key or network access.
- **Live research:** Queries the official arXiv API, lets you select 1–5 real papers (3–5 recommended), downloads their PDFs or accepts matching local PDF uploads (up to 50 MiB, 200 pages), and extracts six structured fields with checkable physical-page evidence using Groq. Multiple sections are consolidated using references to original source blocks, with one extra bounded stage.
- **Evidence review:** Inspect quotes, PDF-reading warnings, coverage, rejected claims, and experiment-alignment flags. Edit notes and comma-separated supporting page numbers directly in the UI.
- **Comparison:** Inspect datasets, splits, metrics, conditions, and missing facts without treating incompatible scores as a leaderboard.
- **Review and export:** Check references and approve the live evidence before downloading Markdown, a JSON evidence audit, or a bounded PDF (two-page default). Oversized or unrenderable PDFs fail clearly; no text is silently cut or lost.
- **Error disclosure:** Per-paper errors are displayed and excluded papers are disclosed in the review. Changing mode, topic, selection, uploads, or analysis budget clears stale output.

## Technology Stack

- **Language:** Python 3.11+ (validated on Python 3.14)
- **Web UI:** Streamlit (`>=1.68,<2`)
- **PDF Parsing & Export:** `pypdf` (`>=5,<7`), `reportlab` (`>=4,<5`)
- **LLM Provider (Live mode):** Groq API (`GROQ_API_KEY`, `GROQ_MODEL`, optional `GROQ_REASONING_EFFORT`)
- **Paper Discovery:** Official arXiv API
- **Testing:** `pytest` (`>=8,<10`)

## Installation and Setup Instructions

Use **Python 3.11 or newer**.

1. **Clone the `pod-3` repository and navigate into this project directory:**

   ```powershell
   git clone https://github.com/AIAC-Research-Lab/pod-3.git
   cd pod-3/research-paper-summariser
   ```

2. **Create a virtual environment and install dependencies:**

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
   ```

   *(On macOS/Linux, use `./.venv/bin/python` instead of `.\.venv\Scripts\python.exe`.)*

   PDF export dependencies (`requirements-export.txt`) are included automatically by `requirements.txt` and `requirements-dev.txt`.

3. **Optional — Configure environment variables for Live Research mode:**

   Create `.env` next to `app.py` if it does not already exist:

   ```powershell
   if (-not (Test-Path .env)) { Copy-Item .env.example .env }
   ```

   Edit `.env` with your own `GROQ_API_KEY` and a currently available `GROQ_MODEL`. Set optional `GROQ_REASONING_EFFORT` only when the model supports it. Never commit `.env` or paste credentials into a chat. Search and PDF reading do not require an API key; live extraction does.

   Configuration precedence is: process environment -> `.streamlit/secrets.toml` -> `.env`. The app reads configuration server-side and never exposes keys in a browser form or downloaded results.

## Usage Instructions

### Running the Application

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py --server.address 127.0.0.1
```

Open the localhost URL printed by Streamlit:

- **Offline demo (default):** Select papers and choose **Run demonstration** to test all stages without an API key or network access.
- **Live research:**
  1. Enter a topic, search arXiv, and select 1–5 records (3–5 recommended).
  2. Optionally upload a matching PDF for any selected record (50 MiB / 200-page limit); otherwise, the app downloads the open arXiv PDF.
  3. Choose **Analyze selected papers** and review partial failures and text coverage.
  4. Inspect each field and its supporting passages. Under **Correct these notes**, edit values and comma-separated physical PDF page numbers, then apply changes.
  5. Compare carefully, check references, acknowledge the evidence checks, and export (Markdown, JSON audit, or PDF). Corrections reset approval and invalidate any previously prepared PDF.

Local PDFs are temporary and cleaned up after a run; extracted pages and reports remain in that browser session. Download your review/audit before closing the browser tab.

### Running Tests

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

Normal tests use authored fixtures and mocked HTTP/providers, with no live API key or network access required. See [final integration record](docs/FINAL_REPORT.md) for actual counts, source URLs, coverage, failure checks, and the browser/PDF inspection record.

## Project Structure

```text
research-paper-summariser/
├── README.md                       # Project documentation
├── CONTRIBUTING.md                 # Contribution guidelines
├── app.py                          # Streamlit application entry point
├── requirements.txt                # Core runtime dependencies
├── requirements-dev.txt            # Development and test dependencies
├── requirements-export.txt         # PDF export dependency (reportlab)
├── .env.example                    # Example environment variable template
├── .gitignore                      # Project-local git ignore rules
├── research_paper_summariser.pdf   # Original project concept document
├── .streamlit/
│   └── config.toml                 # Streamlit configuration
├── data/
│   └── demo_papers.json            # Offline demo paper fixtures
├── research_agent/                 # Core modular Python package
│   ├── __init__.py
│   ├── config.py                   # Configuration & environment loading
│   ├── discovery.py                # arXiv search & paper discovery
│   ├── extraction.py               # Structured evidence extraction & validation
│   ├── llm.py                      # Groq LLM client wrapper
│   ├── models.py                   # Shared data models
│   ├── pipeline.py                 # Sequential orchestration (run_demo, run_live, apply_corrections)
│   ├── reader.py                   # Bounded PDF reader & physical-page passages
│   └── synthesis.py                # Comparison & cited review synthesis
├── scripts/
│   └── extract_pdf.py              # Standalone PDF extraction utility
├── tests/                          # Unit and integration tests
│   ├── fixtures/
│   ├── test_app.py
│   ├── test_config.py
│   ├── test_discovery.py
│   ├── test_extraction.py
│   ├── test_extraction_audit.py
│   ├── test_live_pipeline.py
│   ├── test_pipeline.py
│   ├── test_reader.py
│   └── test_synthesis.py
└── docs/                           # Architecture, contracts, and team documentation
    ├── CONTRACTS.md
    ├── DELIVERABLES.md
    ├── FINAL_REPORT.md
    ├── TEAM_PLAN.md
    ├── extraction.md
    ├── reader-notes.md
    ├── synthesis-notes.md
    └── tasks/
```

## Architecture

```mermaid
flowchart TD
    A[Topic and source mode] --> B[arXiv discovery or offline fixtures]
    B --> C[Student selects papers]
    C --> D[Controlled download or matching PDF upload]
    D --> E[Bounded reader and physical-page passages]
    E --> F[Groq structured extraction and validation report]
    F --> G[Evidence inspection and human corrections]
    G --> H[Responsible comparison and cited review]
    H --> I[Human acknowledgement]
    I --> J[Markdown, evidence audit, bounded PDF]
    D -. failed paper .-> K[Disclose exclusion; never substitute demo data]
    F -. failed paper .-> K
```

Module entry points remain in [the shared contracts](docs/CONTRACTS.md). `run_demo` preserves the deterministic path; `run_live` retains extraction and reader reports, handles each selected paper independently, and synthesizes only successful summaries. `apply_corrections` regenerates the review while retaining original AI audit information. The UI never marks semantic support as verified.

## Team Ownership

| Member | Branch | Primary files | Assignment |
|---|---|---|---|
| Paras (lead) | `feat/foundation`, then `feat/integration` | `app.py`, `models.py`, `pipeline.py`, shared configuration | Foundation, integration, approvals and release |
| Tarun | `feat/paper-discovery` | `research_agent/discovery.py`, `tests/test_discovery.py` | [Discovery](docs/tasks/tarun.md) |
| Tanmay | `feat/pdf-reader` | `research_agent/reader.py`, `tests/test_reader.py` | [Reader](docs/tasks/tanmay.md) |
| Nishanth | `feat/evidence-extraction` | `research_agent/extraction.py`, `tests/test_extraction.py` | [Extraction](docs/tasks/nishanth.md) |
| Harsha Vardhan | `feat/review-synthesis` | `research_agent/synthesis.py`, `tests/test_synthesis.py` | [Synthesis](docs/tasks/harsha-vardhan.md) |

See [team plan](docs/TEAM_PLAN.md), [contracts](docs/CONTRACTS.md), [contribution rules](CONTRIBUTING.md), and [demo/report checklist](docs/DELIVERABLES.md).

## Limits and Remaining Submission Work

- arXiv is the only discovery source and does not cover every discipline.
- OCR, chart understanding, and reliable table/column reconstruction are not provided.
- Long papers may be partially sent to the model. Missing fields mean not found in retained evidence, not proof of absence. Model quotes can fail conservative matching.
- Numeric matching does not establish semantic support. Facts from different experiments can be combined incorrectly; inspect and correct them.
- Abstract-only evidence is refused until the shared schema supports non-PDF locators.
- Provider limits, availability, and costs depend on the configured account. Retries are bounded and quota exhaustion is shown rather than hidden.
- PDF export targets 1–2 pages at readable size. Shorten field notes if the limit is exceeded. Embedded fonts preserve supported text; unsupported glyphs cause a clear error, with Markdown available to preserve the original characters.
- Candidate questions apply only to the selected corpus. No claim of research novelty, exhaustive coverage, or automatic factual accuracy is made.

The integrated code, design/test record, and demo script are provided here. Before academic submission, the team must approve its **actual final corpus**, check the downloaded review, and record the 3–5 minute demo. See [submission checklist](docs/DELIVERABLES.md) and [final report](docs/FINAL_REPORT.md).
