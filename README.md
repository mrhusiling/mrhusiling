[English](README.md) | [简体中文](README.zh-CN.md) | [العربية](README.ar.md)

# Hi, I'm Raymond Hu 👋

**Python Data Automation Engineer** — I turn messy PDFs, public websites, APIs, and broken CSV/Excel files into clean, styled spreadsheets and tested Python pipelines.

[![Live Interactive Portfolio](https://img.shields.io/badge/Live_Interactive_Demos-mrhusiling.github.io-059669?style=for-the-badge)](https://mrhusiling.github.io)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/mrhusiling)
[![Free 20-Row Sample](https://img.shields.io/badge/Free_20--Row_Sample-Before_You_Pay-38BDF8?style=for-the-badge)](https://mrhusiling.github.io#estimator)

> **Working Style:** Written async communication + short screen walkthroughs (no calls needed across US / EU / APAC timezones). Send a sample file or public URL to verify a **free 20-row preview** before ordering.

---

## Live Interactive Workbenches

Try all three client-side data pipelines directly in your browser (no installation required):

- **[Interactive Portfolio & Live Demos](https://mrhusiling.github.io)**
  - **PDF Extraction Workbench** — Visual bounding-box preview, regex/anchor extraction, custom text & `.txt` test
  - **Public Web Scraping Console** — Dynamic column picker, simulated DOM inspector, Playwright code export
  - **Excel / CSV Cleaning Lab** — Upload a local `.csv`, toggle Pandas cleaning rules, view diffs & generated Python script

---

## Services & Showcase Repositories Index

> Each repository includes a visual **Before → After** screenshot, animated CLI-to-Excel **GIF demo**, Mermaid pipeline diagram, core code highlights, and automated **English / 中文 / العربية** documentation.

| Service Area | Showcase Repository | Key Capabilities | CI Status |
| :--- | :--- | :--- | :--- |
| **PDF & Document to Excel** | [`pdf-to-excel-extractor`](https://github.com/mrhusiling/pdf-to-excel-extractor) | `pdfplumber`, ISO date & currency parsing, styled `.xlsx`, missing-field flags | [![CI](https://github.com/mrhusiling/pdf-to-excel-extractor/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/pdf-to-excel-extractor/actions/workflows/ci.yml) |
| **Public Web Scraping** | [`public-web-scraper-starter`](https://github.com/mrhusiling/public-web-scraper-starter) | `BeautifulSoup` / `Playwright`, domain deduplication, styled `.xlsx` & `.json` | [![CI](https://github.com/mrhusiling/public-web-scraper-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/public-web-scraper-starter/actions/workflows/ci.yml) |
| **Excel / CSV Cleaning & Merge** | [`excel-csv-merge-cleaner`](https://github.com/mrhusiling/excel-csv-merge-cleaner) | Multi-CSV merge, `utf-8-sig` BOM, ISO dates, `Audit Summary` `.xlsx` tab | [![CI](https://github.com/mrhusiling/excel-csv-merge-cleaner/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/excel-csv-merge-cleaner/actions/workflows/ci.yml) |
| **E-Commerce Price & Stock Monitor** | [`ecommerce-price-stock-monitor`](https://github.com/mrhusiling/ecommerce-price-stock-monitor) | Snapshot diffing, price drop & stockout alerts, `.xlsx` + webhook JSON | [![CI](https://github.com/mrhusiling/ecommerce-price-stock-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/ecommerce-price-stock-monitor/actions/workflows/ci.yml) |
| **Bookkeeping & Bank Reconciler** | [`bank-invoice-reconciler`](https://github.com/mrhusiling/bank-invoice-reconciler) | 3-tab `.xlsx` (`Matched` / `Mismatch` / `Unmatched`) + ±3 day date window | [![CI](https://github.com/mrhusiling/bank-invoice-reconciler/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/bank-invoice-reconciler/actions/workflows/ci.yml) |
| **API / JSON to SQLite & Excel ETL** | [`api-to-sheets-etl-starter`](https://github.com/mrhusiling/api-to-sheets-etl-starter) | Paginated JSON ingestion, idempotent SQLite upsert, styled `.xlsx` sync | [![CI](https://github.com/mrhusiling/api-to-sheets-etl-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/api-to-sheets-etl-starter/actions/workflows/ci.yml) |
| **Interactive Portfolio Site** | [`mrhusiling.github.io`](https://github.com/mrhusiling/mrhusiling.github.io) | Pure static HTML/CSS/JS portfolio with 3 interactive studios & ROI estimator | Live at [mrhusiling.github.io](https://mrhusiling.github.io) |

---

## Core Engineering Standards

- **Audit Flags Over Silent Drops:** Missing tax IDs, unparseable dates, or subtotal mismatches are flagged explicitly rather than silently ignored.
- **NDA-First Redaction:** Sample company names, personal names, emails, and IDs across all demos are masked with `**`—real client datasets are never exposed publicly.
- **Excel-Safe Encoding & Styling:** Exports ship with `utf-8-sig` (BOM) CSVs and `openpyxl` `.xlsx` workbooks with frozen headers and typed currency columns.
- **Public & Ethical Scraping Only:** Strictly public, non-gated pages with polite rate limiting—never bypassing logins, paywalls, or CAPTCHAs.
