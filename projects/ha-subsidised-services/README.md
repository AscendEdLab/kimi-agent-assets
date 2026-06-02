# Project: HA Subsidised Services Scraping

## Overview
Extract procedure names and price ranges from Hong Kong Hospital Authority's subsidised services pages for competitive analysis and patient cost transparency.

**Objective:** Build a structured dataset of 100+ HA procedures with accurate HKD pricing
**Deadline:** 2026-06-15
**Priority:** High

---

## Agent Roles

| Agent | Responsibility | Skills Available |
|-------|---------------|------------------|
| Kimi Claw | Web scraping, data extraction | `/app/.agents/skills/core/web-scraper-base/SKILL.md`, `/app/.agents/skills/domain/healthcare/medical-cost-parser/SKILL.md` |
| WebBridge | API integrations, file upload | `/app/.agents/skills/core/google-drive-upload/SKILL.md`, `/app/.agents/skills/core/notion-api/SKILL.md` |
| ok-computer | Data validation report | `/app/.agents/skills/core/csv-processor/SKILL.md` |

---

## Input Data
- **Source URL:** https://www.ha.org.hk/visitor/ha_visitor_index.asp?Content_ID=100148
- **Backup URLs:** [List alternative pages if main changes]
- **Reference data:** `/mnt/agents/upload/ha_reference_2025.csv` (previous year's data for comparison)

---

## Tasks

### Task 1: Scrape Procedure Listings
> **Agent:** Kimi Claw
> **Skills:** `web-scraper-base`, `medical-cost-parser`
> **Input:** HA website URL
> **Output:** `/mnt/agents/output/ha_procedures_raw_2026.csv`

1. Navigate to HA subsidised services page
2. Accept any disclaimer/cookie banners
3. Extract all procedure names and price ranges from main table
4. Handle pagination if present (check for "Load More" or page numbers)
5. Save raw extraction with source URL and timestamp

**Expected output:** CSV with columns: `procedure_name`, `price_raw`, `category`, `source_url`, `extracted_date`

---

### Task 2: Normalize and Clean Data
> **Agent:** Kimi Claw
> **Skills:** `medical-cost-parser`
> **Depends on:** Task 1
> **Input:** `/mnt/agents/output/ha_procedures_raw_2026.csv`
> **Output:** `/mnt/agents/output/ha_procedures_clean_2026.csv`

1. Parse price strings: "$2,000 - $3,500" → `price_min_hkd`, `price_max_hkd`
2. Standardize procedure names (expand abbreviations, consistent casing)
3. Categorize: Radiology, Surgery, Laboratory, Consultation, etc.
4. Flag discrepancies vs. 2025 reference data (>20% price change)
5. Add `data_quality_score` column (1-5)

**Expected output:** CSV with columns: `procedure_name`, `category`, `price_min_hkd`, `price_max_hkd`, `price_note`, `data_quality_score`, `source_url`, `extracted_date`

---

### Task 3: Generate Validation Report
> **Agent:** ok-computer
> **Depends on:** Task 2
> **Input:** `/mnt/agents/output/ha_procedures_clean_2026.csv`
> **Output:** `/mnt/agents/output/ha_validation_report_2026.md`

1. Count total procedures extracted
2. Calculate price statistics (min, max, median, mean by category)
3. List flagged discrepancies vs. 2025 data
4. Identify missing categories or low-quality entries
5. Recommend manual review items

**Expected output:** Markdown report with summary tables and recommendations

---

### Task 4: Upload to Google Drive
> **Agent:** WebBridge
> **Skills:** `google-drive-upload`
> **Depends on:** Tasks 2, 3
> **Input:** Clean CSV + Validation report
> **Output:** Drive file IDs

1. Upload `ha_procedures_clean_2026.csv` to folder: `Medical Costs/2026/HA`
2. Upload `ha_validation_report_2026.md` to same folder
3. Share both files with: `admin@ascendedlab.com` (writer access)
4. Return shareable links

---

### Task 5: Log to Notion
> **Agent:** WebBridge
> **Skills:** `notion-api`
> **Depends on:** Task 4
> **Input:** Drive links, extraction summary
> **Output:** Notion page URL

1. Create page in "Project Log" database
2. Title: "HA Scraping - 2026-06-02"
3. Properties: Status=Complete, Project=HA Analysis, Date=2026-06-02
4. Content: Summary of extraction, link to Drive folder, agent notes

---

## Output Organization

All final files saved to: `/mnt/agents/output/`

| File | Description | Format |
|------|-------------|--------|
| `ha_procedures_raw_2026.csv` | Raw extraction from website | `.csv` |
| `ha_procedures_clean_2026.csv` | Normalized and validated data | `.csv` |
| `ha_validation_report_2026.md` | Quality assessment report | `.md` |
| `manifest.json` | Project completion manifest | `.json` |

### Post-Processing
After all tasks complete:
- Generate manifest: `/mnt/agents/output/manifest.json`
- Upload all outputs to Google Drive
- Log completion to Notion
- Notify: `admin@ascendedlab.com`

---

## Notes & Constraints
- HA website may have anti-bot measures; use delays between requests
- If table structure changes, fall back to screenshot + manual extraction
- Respect HA terms of service; data for internal analysis only
- Do not redistribute raw data publicly
- Error handling: retry 2 times, then skip and log

---

## Config Reference
See `config.template.json` for required API keys and folder IDs.
