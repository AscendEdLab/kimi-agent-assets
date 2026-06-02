# Skill: Medical Cost Parser

## Overview
Specialized parser for Hospital Authority (HA) and similar healthcare provider websites. Extracts procedure names, price ranges, and categories from HTML tables and structured lists.

**Category:** Domain - Healthcare
**Complexity:** Intermediate
**Estimated execution time:** 2-5 minutes
**Extends:** `/app/.agents/skills/core/web-scraper-base/SKILL.md`

---

## Prerequisites
- Understanding of HA website structure (or target healthcare provider)
- Base web scraper skill loaded
- Price format awareness (HKD, ranges, "up to" notation)

---

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | `string` | Yes | Target HA or provider page |
| `table_selector` | `string` | Yes | CSS selector for the main data table |
| `price_format` | `string` | No | `range`, `fixed`, `variable` (default: `range`) |
| `currency` | `string` | No | `HKD`, `USD`, etc. (default: `HKD`) |
| `include_subsidised` | `boolean` | No | Extract public vs private pricing (default: `true`) |

### Example Input
```json
{
  "url": "https://www.ha.org.hk/visitor/ha_visitor_index.asp?Content_ID=100148",
  "table_selector": "table.price-table",
  "price_format": "range",
  "currency": "HKD",
  "include_subsidised": true
}
```

---

## Outputs

| Field | Type | Description |
|-------|------|-------------|
| `procedures` | `array` | Normalized procedure records |
| `price_stats` | `object` | Min, max, median, count |
| `output_file` | `string` | CSV path |

### Normalized Record Schema
```json
{
  "procedure_name": "Magnetic Resonance Imaging (MRI)",
  "category": "Radiology",
  "price_min_hkd": 2000,
  "price_max_hkd": 3500,
  "price_note": "With contrast",
  "subsidised_price_hkd": null,
  "source_url": "https://www.ha.org.hk/...",
  "extracted_date": "2026-06-02"
}
```

---

## Execution Steps

1. **Load Page**
   - Use base scraper to navigate to URL
   - Handle any popup disclaimers or cookie banners

2. **Detect Table Structure**
   - Identify header row mapping
   - Detect column types: procedure, price, category, notes

3. **Extract & Normalize**
   - Parse price strings: "$2,000 - $3,500" → `{min: 2000, max: 3500}`
   - Handle "up to $X", "from $X", "approx. $X" formats
   - Clean procedure names (remove extra whitespace, standardize abbreviations)

4. **Categorize**
   - Map to standard categories: Radiology, Surgery, Laboratory, etc.
   - Flag uncategorized items for manual review

5. **Save & Report**
   - Export to CSV with standardized columns
   - Generate price statistics summary

---

## Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| `TableNotFound` | Selector doesn't match | Try alternative selectors, report structure change |
| `PriceParseError` | Unrecognized price format | Log raw string, skip or flag for manual review |
| `EmptyResults` | Table exists but no data rows | Check if content loads dynamically (add wait) |

---

## Dependencies
- Base web scraper skill
- `re` (regex for price parsing)

---

## File Paths
- **Skill location:** `/app/.agents/skills/domain/healthcare/medical-cost-parser/SKILL.md`
- **Output:** `/mnt/agents/output/ha_procedures_[timestamp].csv`

---

## Example Usage

```markdown
> Agent: Kimi Claw
> Skills: 
>   - `/app/.agents/skills/core/web-scraper-base/SKILL.md`
>   - `/app/.agents/skills/domain/healthcare/medical-cost-parser/SKILL.md`
- URL: HA subsidised services page
- Extract all procedures with price ranges
- Save to CSV with standard columns
```

---

## Version History
| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-06-02 | Initial release for HA website structure |

---

## Notes
- HA website structure changes periodically; verify selectors before each run
- Some procedures have complex pricing (e.g., "deposit required, balance depends on procedure")
- Always include source URL and extraction date for audit trail
- Consider adding bilingual support (English/Chinese procedure names) for HK context
