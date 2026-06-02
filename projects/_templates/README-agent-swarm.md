# Project: [Project Name]

## Overview
[Brief description of what this project aims to achieve. 2-3 sentences.]

**Objective:** [Clear, measurable goal]
**Deadline:** [If applicable]
**Priority:** [High / Medium / Low]

---

## Agent Roles

| Agent | Responsibility | Skills Available |
|-------|---------------|------------------|
| [Agent Name] | [What it does] | [Skill paths] |
| [Agent Name] | [What it does] | [Skill paths] |

---

## Input Data
- **Source files:** `/mnt/agents/upload/`
- **External URLs:** [List if applicable]
- **APIs required:** [e.g., Google Sheets, Notion, etc.]

---

## Tasks

### Task 1: [Task Name]
> **Agent:** [Agent Name]
> **Skills:** [skill-name]
> **Input:** [file path or URL]
> **Output:** [filename + format]

[Step-by-step instructions. Be specific.]

1. [Action]
2. [Action]
3. [Action]

**Expected output:** `/mnt/agents/output/[filename]`

---

### Task 2: [Task Name]
> **Agent:** [Agent Name]
> **Skills:** [skill-name]
> **Depends on:** [Task # if sequential]

[Instructions...]

**Expected output:** `/mnt/agents/output/[filename]`

---

## Output Organization

All final files should be saved to: `/mnt/agents/output/`

| File | Description | Format |
|------|-------------|--------|
| `[filename]` | [What it contains] | `.csv` / `.json` / `.md` / `.pptx` |

### Post-Processing (Optional)
After all tasks complete:
- Generate manifest: `/mnt/agents/output/manifest.json`
- Upload to Google Drive folder: `[folder name/ID]`
- Notify: `[email or webhook URL]`

---

## Notes & Constraints
- [Any rate limits, ethical guidelines, or special instructions]
- [Error handling preferences: retry X times, skip and log, etc.]
- [Data privacy requirements]

---

## Config Reference
See `config.template.json` for required API keys and folder IDs.
