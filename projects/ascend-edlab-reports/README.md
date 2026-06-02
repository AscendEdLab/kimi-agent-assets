# Project: AscendEdLab Monthly Reports

## Overview
Generate monthly analytics reports for AscendEdLab including student enrollment, course completion rates, and revenue summaries.

**Objective:** Automated report generation and distribution
**Priority:** Medium

---

## Agent Roles

| Agent | Responsibility | Skills |
|-------|---------------|--------|
| ok-computer | Report generation, presentations | `/app/.agents/skills/core/ppt-builder/SKILL.md` |
| WebBridge | Data sync, distribution | `/app/.agents/skills/core/google-drive-upload/SKILL.md` |

---

## Tasks

### Task 1: Generate Monthly Report
> **Agent:** ok-computer
> **Input:** `/mnt/agents/upload/monthly_data_2026_05.csv`
> **Output:** `/mnt/agents/output/ascend_report_2026_05.pptx`

1. Load enrollment and revenue data
2. Create charts: enrollment trend, completion rate, revenue by course
3. Build executive summary slide
4. Export as PowerPoint

### Task 2: Upload to Drive
> **Agent:** WebBridge
> **Depends on:** Task 1
> **Output:** Shareable link

1. Upload to `AscendEdLab/Reports/2026/`
2. Share with team

---

## Output Organization

| File | Description | Format |
|------|-------------|--------|
| `ascend_report_2026_05.pptx` | Monthly analytics presentation | `.pptx` |

---

## Notes
- Use brand colors: #2E5BFF (primary), #00D4AA (secondary)
- Include comparison vs. previous month
