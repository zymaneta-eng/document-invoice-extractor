# 🧾 Document, Invoice & Waybill Structured Extractor (`document-invoice-extractor`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and UI/CLI previews of the commercial `document-invoice-extractor` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

A deterministic **invoice, receipt, and waybill metadata extraction and financial math reconciliation engine** written in Python. It combines a `Decimal`-precise text and PDF parser (`pypdf` / optional `PyMuPDF`), an arithmetic and tax-ID audit validator (`validator.py`), an exact SHA-256 Redis/in-memory deduplication cache (`ExactHashCache`), a relational SQLite ledger with a 3-sheet Excel (`.xlsx`) exporter, a batch/file CLI runner, and an interactive **Streamlit review workbench**.

---

## 🎯 Who It Is For

Designed for **accounts payable teams, bookkeeping practices, logistics/freight coordinators, and FinOps engineers** who need auditable invoice ingestion and billing-error detection without floating-point rounding drift:
- Parse structured header fields, line-item rows, subtotals, VAT/tax amounts, and grand totals from `.txt`, `.md`, and `.pdf` documents into validated Pydantic v2 models (`ExtractedInvoice`).
- Automatically cross-check line-item multiplication, subtotal summation, and tax addition with strict `decimal.Decimal` precision before posting to an accounting ledger.
- Flag missing supplier tax/VAT identifiers (`MISSING_TAX_ID`) and billing math discrepancies (`LINE_MATH_MISMATCH`, `SUBTOTAL_MISMATCH`, `TOTAL_MISMATCH`) into a dedicated SQLite audit table and multi-sheet Excel audit workbook.
- Categorize expenses (`Cloud & IT Infrastructure`, `Logistics & Packaging`, `Marketing & Creative Media`, `Hardware & Office Equipment`, `General Operations`) and generate searchable archive tags automatically.

---

## ✨ Key Features

- **Deterministic Text & PDF Invoice Parser (`extractor.py`)**:
  - Extracts `document_id`, `vendor_name`, `vendor_tax_id` (Tax ID / VAT ID / EDRPOU / TIN), `customer_name`, `issue_date`, `due_date`, `currency`, `line_items` (`description`, `quantity`, `unit_price`, `line_total`), `subtotal`, `tax_amount`, and `grand_total`.
  - Uses negative-lookahead tax regex guards so numeric `Tax ID` / `VAT No` header lines are never misread as monetary tax amounts.
  - Reads local `.pdf` files via `PyMuPDF` (`fitz`) when installed with automatic fallback to `pypdf` (`PdfReader`), plus plain-text and Markdown invoices.
- **Strict `Decimal` Math & Metadata Audit Reconciler (`validator.py` — `validate_invoice_math`)**:
  - Performs exact two-decimal `Decimal("0.01")` quantization across every financial field and checks four audit rules against configurable tolerance (`MATH_TOLERANCE`):
    - `LINE_MATH_MISMATCH`: verifies `quantity * unit_price == line_total` for every row.
    - `SUBTOTAL_MISMATCH`: verifies `sum(line_total) == subtotal`.
    - `TOTAL_MISMATCH`: verifies `subtotal + tax_amount == grand_total`.
    - `MISSING_TAX_ID`: flags vendors without a Tax/VAT identifier (recorded as an audit issue without failing `math_verified` when arithmetic is clean).
- **Exact SHA-256 Deduplication Cache & Bounded Self-Healing Loop (`cache.py`, `extractor.py`)**:
  - `ExactHashCache` computes deterministic SHA-256 digests (`exact_hash_cache:<sha256>`) backed by Redis with configurable TTL (default `86400` seconds) and transparent in-memory TTL fallback when Redis is offline.
  - `extract_with_self_healing` wraps extraction with cache lookup and bounded validation retries (`max_retries=2`), raising a structured `InvoiceValidationError(needs_human_review=True)` if math discrepancies remain unresolved.
- **High-DPI PDF Page Rasterizer (`pdf_converter.py` — `render_pdf_pages_to_images`)**:
  - Converts PDF pages to PNG byte streams via `PyMuPDF` (`fitz`) while enforcing strict `200 <= dpi <= 300` bounds (default `250` DPI) for downstream OCR or Vision-LLM pipelines.
- **Relational SQLite Ledger & 3-Sheet Excel Exporter (`storage.py`)**:
  - `InvoiceLedgerStorage` persists `Decimal` values losslessly across three SQLite tables: `invoices`, `invoice_line_items`, and `invoice_audit_issues`.
  - `build_ledger_excel_bytes` exports styled `openpyxl` `.xlsx` workbooks with three sheets: `Invoices_Summary`, `Line_Items_Detail`, and `Math_And_Tax_Audit`.
- **Interactive 3-Tab Streamlit Review Workbench (`dashboard.py`)**:
  - **Tab 1 (`Live Document Extractor & Math Validator`)**: Load built-in sample templates or paste raw invoice text, inspect real-time verification status and audit warnings, view extracted line items, and save directly to SQLite.
  - **Tab 2 (`SQLite Invoice Ledger & Audit Flags`)**: Browse the persisted invoice summary table alongside the filtered math and metadata discrepancy log.
  - **Tab 3 (`Spend by Category & Archive Tags`)**: Compare total billed amounts by expense category and by vendor, with one-click `.xlsx` ledger download in the sidebar.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Inputs["Document Inputs & Preparation"]
        DOCS["Invoice Files\n(.txt / .md / .pdf)"]
        SAMPLES["SAMPLE_INVOICE_DOCUMENTS\n(3 Synthetic Invoices)"]
        RASTER["pdf_converter.py\n(render_pdf_pages_to_images 200-300 DPI)"]
    end

    subgraph Core["Extraction & Audit Engine (src/document_invoice_extractor)"]
        CACHE["ExactHashCache\n(Redis SHA-256 + In-Memory TTL Fallback)"]
        EXT["extractor.py\n(extract_invoice_from_file / text)"]
        TAG["classify_category_and_tags()\n(Expense Category & Archive Tags)"]
        VAL["validator.py\n(validate_invoice_math — Decimal)"]
    end

    subgraph StorageAndUI["Persistence & Outputs"]
        DB[("InvoiceLedgerStorage (SQLite)\ninvoices / line_items / audit_issues")]
        XLSX["build_ledger_excel_bytes()\n(3-Sheet .xlsx Workbook)"]
        CLI["cli.py\n(Demo Batch / File Parse / Export)"]
        ST["dashboard.py\n(3-Tab Streamlit Workbench)"]
    end

    DOCS --> EXT
    DOCS -.-> RASTER
    SAMPLES --> EXT
    CACHE <--> EXT
    EXT --> TAG
    TAG --> VAL
    VAL --> DB
    DB --> XLSX
    DB --> CLI
    DB --> ST
```

---

## 🔄 Extraction, Math Audit & Ledger Data Flow

```mermaid
sequenceDiagram
    participant U as Runner (CLI / Streamlit Workbench)
    participant C as ExactHashCache (Redis / Memory)
    participant E as extractor.py (Regex + PDF Reader)
    participant V as validator.py (validate_invoice_math)
    participant S as InvoiceLedgerStorage (SQLite)

    U->>C: get(raw_document_bytes)
    C-->>U: Cache miss (SHA-256 not cached)
    U->>E: extract_invoice_from_file / extract_invoice_from_text
    E->>E: Parse headers, line items, totals & expense category (Decimal)
    E->>V: validate_invoice_math(invoice, tolerance)
    alt All Line, Subtotal & Grand Total Checks Pass
        V-->>U: ExtractedInvoice (math_verified=True)
        U->>C: set(raw_document_bytes, invoice_json, ttl=86400)
    else Math or Tax-ID Discrepancy Detected
        V-->>U: ExtractedInvoice (math_verified=False, audit_issues=[...])
    end
    U->>S: upsert_invoice(invoice)
    S-->>U: Persist invoices, invoice_line_items & invoice_audit_issues
```

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # installs the `src/` package so `python -m document_invoice_extractor.cli` is importable
cp .env.example .env
```

### 2. Run Demo Batch Extraction & Export 3-Sheet Excel Audit Workbook

```bash
# Parse the 3 built-in synthetic invoices, verify math into SQLite, and export an .xlsx audit workbook:
python -m document_invoice_extractor.cli --run-demo --export-xlsx data/invoice_ledger_audit.xlsx
```

Additional CLI option supported by `document_invoice_extractor.cli`:
- `--parse-file FILE_PATH` — extract a single `.txt`, `.md`, or `.pdf` invoice file, upsert it into the SQLite ledger, and print structured `ExtractedInvoice` JSON to stdout.

### 3. Launch the Interactive Streamlit Review Workbench

```bash
streamlit run src/document_invoice_extractor/dashboard.py
```

### 4. Containerized Deployment (`Docker Compose` with Redis Hash Cache)

```bash
docker compose up --build -d
# Exposes Streamlit workbench at http://localhost:8501 backed by redis:7-alpine on port 6379
```

---

## ⚙️ Configuration (`.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `INVOICE_DB_PATH` | `data/invoice_ledger.db` | SQLite database file path storing `invoices`, `invoice_line_items`, and `invoice_audit_issues`. |
| `MATH_TOLERANCE` | `0.05` | Maximum allowed difference when reconciling line-item products, subtotals, and `subtotal + tax == grand_total`. |
| `OPENAI_API_KEY` | `""` (empty) | Optional API key placeholder in `ExtractorConfig` for custom LLM integration; offline deterministic parser runs by default. |

---

## 🖥 Sample CLI Output

```text
$ python -m document_invoice_extractor.cli --run-demo --export-xlsx data/invoice_ledger_audit.xlsx
=== Document & Invoice Extractor — Demo Batch ===
  [MATH_VERIFIED      ] INV-2026-0841 | Nimbus Cloud Compute Ltd     | Total: 1320.00 USD | Category: Cloud & IT Infrastructure
  [MATH_VERIFIED      ] INV-2026-0842 | Apex Freight & Cargo GmbH    | Total: 1785.00 EUR | Category: Logistics & Packaging
  [DISCREPANCY_FLAGGED] INV-2026-0843 | FastTech Components LLC      | Total: 1400.00 USD | Category: Hardware & Office Equipment
      -> [!] MISSING_TAX_ID: Vendor 'FastTech Components LLC' has no Tax/VAT ID listed.
      -> [!] LINE_MATH_MISMATCH: Line 1 ('Generic 32-inch 4K Monitor'): 2.0 * 450.00 = 900.00, but document states 1100.00.
      -> [!] TOTAL_MISMATCH: Subtotal (1260.00) + Tax (100.00) = 1360.00, but Grand Total states 1400.00.

Exported 3-sheet Excel ledger to: data/invoice_ledger_audit.xlsx
```

---

## 🧪 Running Tests & Linter

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations & Roadmap

- **Structured Text & Native PDF Extraction vs. Scanned OCR / VLM**: `extractor.py` deterministically parses embedded PDF text (`pypdf` / optional `PyMuPDF`) and structured pipe-delimited line-item rows (`- Description | Qty: X | Unit: Y | Total: Z`). While `pdf_converter.py` (`render_pdf_pages_to_images`), `ExactHashCache`, and `extract_with_self_healing` provide the scaffolding for Vision-LLM / OCR pipelines, connecting an external VLM or OCR provider for scanned image-only PDFs requires wiring a model client into the self-healing loop.
- **Optional Runtime Extras (`pymupdf` & `redis`)**: Both `pymupdf` and `redis` are imported lazily with built-in fallbacks (`pypdf` for PDF text extraction and an in-memory TTL dictionary for `ExactHashCache`). Install `pymupdf` and `redis` explicitly when deploying high-DPI PDF rasterization or distributed Redis caching outside Docker.
- **Multi-Currency Spend Charts**: The Streamlit analytics tab aggregates raw `grand_total` amounts per category and vendor without live FX rate normalization across mixed currencies (`USD`, `EUR`).


---

## 🖼️ User Interface & System Preview

*Captured directly from the working Streamlit review workbench, exported 3-sheet Excel audit workbook, and automated pytest suite.*

![Streamlit workbench overview: KPI counters, live document parser, and verified line-item extraction](screenshots/02_dash1_overview.png)

![Exported 3-sheet invoice_ledger_audit.xlsx workbook showing Invoices_Summary in spreadsheet view](screenshots/02_dash1_export1.png)

![Automated test suite output: 12 pytest checks passing](screenshots/01_tests.png)

All screenshots (7): [screenshots/](screenshots/README.md)


---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your existing infrastructure, custom business rules, and SLA monitoring within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.
