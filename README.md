# Hi, I'm Raymond Hu 👋

**Python Data Automation Engineer** — I turn messy PDFs, public websites, and broken CSV/Excel files into clean, validated spreadsheets and reusable Python pipelines.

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

| Service Area | Showcase Repository | Key Capabilities | Sample Deliverable |
| :--- | :--- | :--- | :--- |
| **PDF & Document to Excel** | [`pdf-to-excel-extractor`](https://github.com/mrhusiling/pdf-to-excel-extractor) | `pdfplumber`, layout anchors, ISO date & currency parsing, missing-field flagging | Reconciled `.csv` / `.xlsx` + audit status |
| **Public Web Scraping** | [`public-web-scraper-starter`](https://github.com/mrhusiling/public-web-scraper-starter) | `Playwright` / `BeautifulSoup4`, pagination, domain deduplication, retry backoff | Deduplicated directory `.csv` + reusable script |
| **Excel / CSV Cleaning & Merge** | [`excel-csv-merge-cleaner`](https://github.com/mrhusiling/excel-csv-merge-cleaner) | `pandas` / `openpyxl`, multi-file merge, UTF-8 BOM fix, ISO date & USD standardization | Unified master workbook + diff report |
| **Interactive Portfolio Site** | [`mrhusiling.github.io`](https://github.com/mrhusiling/mrhusiling.github.io) | Pure static HTML/CSS/JS portfolio with 3 interactive studios & ROI estimator | Hosted via GitHub Pages / Cloudflare Pages |

---

## Core Engineering Standards

- **Audit Flags Over Silent Drops:** Missing tax IDs, unparseable dates, or subtotal mismatches are flagged explicitly rather than silently ignored.
- **NDA-First Redaction:** Sample company names, personal names, emails, and IDs across all demos are masked with `**`—real client datasets are never exposed publicly.
- **Excel-Safe Encoding:** CSV outputs default to `utf-8-sig` (BOM) so Excel opens international text and IDs cleanly.
- **Public & Ethical Scraping Only:** Strictly public, non-gated pages with polite rate limiting—never bypassing logins, paywalls, or CAPTCHAs.

---

## How to Start a Project

1. Share 1–2 representative PDFs, spreadsheets, or a public target URL + desired columns.
2. Receive a **free 20-row sample preview** to confirm accuracy before committing.
3. Choose **Clean Data Delivery** or **Clean Data + Reusable Python Script**.
