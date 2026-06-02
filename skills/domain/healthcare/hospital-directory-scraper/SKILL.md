# Skill: Hospital Directory Scraper

## Overview
Extract hospital/clinic listings with contact details, services, and location information from healthcare provider directories.

**Category:** Domain - Healthcare
**Complexity:** Beginner
**Extends:** `/app/.agents/skills/core/web-scraper-base/SKILL.md`

---

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory_url` | `string` | Yes | Main directory page |
| `detail_page_selector` | `string` | No | Link to individual hospital pages |
| `fields` | `array` | Yes | Fields to extract: name, address, phone, services, hours |

---

## Outputs

| Field | Type | Description |
|-------|------|-------------|
| `hospitals` | `array` | Hospital records with requested fields |
| `output_file` | `string` | CSV path |

---

## Execution Steps

1. Scrape directory listing page
2. Follow detail page links (if configured)
3. Extract specified fields
4. Geocode addresses if location data needed
5. Save to CSV

---

## Version History
| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-06-02 | Initial release |

---

## Notes
- Respect robots.txt on directory sites
- Some directories rate-limit aggressively; use longer delays
