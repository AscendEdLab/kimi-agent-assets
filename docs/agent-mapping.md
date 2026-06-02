# Agent Mapping Guide

## Kimi Claw
**Best for:** Browser automation, web scraping, data extraction, visual tasks
**Limitations:** No direct API integrations (unless configured), file system only
**Skills:** Web scraping, HTML parsing, screenshot capture, form filling

## WebBridge
**Best for:** API calls, file uploads, external service integration, webhooks
**Limitations:** No browser automation, requires API credentials
**Skills:** Google Drive, Notion, REST APIs, OAuth handling

## ok-computer
**Best for:** Document creation, presentations, data analysis, validation reports
**Limitations:** No web access, no API calls (unless configured)
**Skills:** PPT generation, markdown reports, CSV analysis, chart creation

## Agent Swarm (Coordinator)
**Best for:** Multi-step workflows, parallel execution, complex orchestration
**Limitations:** Requires explicit task definitions, no native skill awareness
**Skills:** Task decomposition, agent routing, result aggregation

## Choosing the Right Agent

| If you need... | Use... | Example |
|---------------|--------|---------|
| Extract data from a website | Kimi Claw | Scrape HA procedure prices |
| Upload files to Google Drive | WebBridge | Save CSV to shared folder |
| Create a presentation | ok-computer | Monthly analytics report |
| All of the above in sequence | Agent Swarm | Full HA scraping pipeline |

## Multi-Agent Patterns

### Pattern 1: Sequential Pipeline
```
Kimi Claw (extract) → ok-computer (validate) → WebBridge (upload)
```

### Pattern 2: Parallel Extraction
```
Agent Swarm:
  ├─ Kimi Claw (page 1-5)
  ├─ Kimi Claw (page 6-10)
  └─ Kimi Claw (page 11-15)
→ WebBridge (merge and upload)
```

### Pattern 3: Validation Loop
```
Kimi Claw (extract) → ok-computer (validate) → [if errors] → Kimi Claw (re-extract)
```
