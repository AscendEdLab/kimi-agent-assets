# Skill: Web Scraper Base

## Overview
Foundation skill for browser-based data extraction. Handles navigation, element selection, pagination, and structured output. Designed to be extended by domain-specific scrapers.

**Category:** Web Scraping
**Complexity:** Intermediate
**Estimated execution time:** 2-10 minutes (depends on page count)

---

## Prerequisites
- Target URL accessible from Kimi Claw's browser environment
- Understanding of CSS selectors or XPath for target elements
- (Optional) Rate limiting knowledge for the target site

---

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | `string` | Yes | Starting URL to scrape |
| `selectors` | `object` | Yes | CSS selectors for data extraction (see schema below) |
| `pagination` | `object` | No | Pagination rules (default: single page) |
| `output_format` | `string` | No | `csv`, `json`, or `markdown` (default: `json`) |
| `max_pages` | `number` | No | Maximum pages to scrape (default: 1, 0 = unlimited) |
| `delay_ms` | `number` | No | Delay between requests in ms (default: 1000) |

### Selectors Schema
```json
{
  "container": "div.item",           // Parent element for each row
  "fields": {
    "name": "h2.title",              // Field name: CSS selector
    "price": "span.price",
    "link": "a.details@href"         // @attr to extract attribute
  }
}
```

### Pagination Schema
```json
{
  "type": "url_param",               // url_param, click_next, or infinite_scroll
  "param": "page",                   // For url_param: query parameter name
  "next_selector": "a.next",         // For click_next: selector for next button
  "url_pattern": "?page={page}"     // URL pattern for pagination
}
```

### Example Input
```json
{
  "url": "https://example.com/listings",
  "selectors": {
    "container": "div.procedure-item",
    "fields": {
      "procedure_name": "h3.procedure-title",
      "price_range": "span.price",
      "category": "div.category-badge"
    }
  },
  "pagination": {
    "type": "click_next",
    "next_selector": "a.pagination-next"
  },
  "output_format": "csv",
  "max_pages": 5,
  "delay_ms": 1500
}
```

---

## Outputs

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `success`, `partial`, or `error` |
| `data` | `array` | Extracted records |
| `pages_scraped` | `number` | Count of pages processed |
| `errors` | `array` | Any errors encountered per page |
| `output_file` | `string` | Path to saved file |

### Example Output
```json
{
  "status": "success",
  "data": [
    {
      "procedure_name": "MRI Scan",
      "price_range": "$2,000 - $3,500",
      "category": "Radiology"
    }
  ],
  "pages_scraped": 5,
  "errors": [],
  "output_file": "/mnt/agents/output/scraped_data_20260602.json"
}
```

---

## Execution Steps

1. **Navigate**
   - Load target URL in browser
   - Wait for page to fully render (handle JS frameworks)

2. **Extract**
   - Find all `container` elements
   - For each container, extract fields using selectors
   - Handle missing fields gracefully (null/empty string)

3. **Paginate** (if configured)
   - Detect pagination type
   - Load next page or click next button
   - Repeat extraction until `max_pages` reached or no more pages

4. **Save**
   - Format data according to `output_format`
   - Save to `/mnt/agents/output/` with timestamp
   - Generate preview (first 5 rows)

5. **Return**
   - Output summary and file path

---

## Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| `NavigationTimeout` | Page load exceeded 30s | Retry once, then skip |
| `SelectorNotFound` | CSS selector matches nothing | Log warning, continue with null values |
| `PaginationStuck` | Next button not clickable or missing | Stop pagination, return partial data |
| `RateLimited` | HTTP 429 or captcha detected | Stop immediately, report to user |
| `DataEmpty` | No records extracted | Verify selectors, check if site blocks bots |

---

## Dependencies
- Built-in browser automation (Kimi Claw native)
- `csv` module (Python standard library)
- `json` module (Python standard library)

---

## File Paths
- **Skill location:** `/app/.agents/skills/core/web-scraper-base/SKILL.md`
- **Working directory:** `/mnt/agents/output/`
- **Output pattern:** `/mnt/agents/output/scraped_data_[timestamp].[format]`
- **Log file:** `/mnt/agents/output/logs/scraper-[timestamp].log`

---

## Example Usage

### Scenario: Extract product listings
```markdown
> Agent: Kimi Claw
> Skills: `/app/.agents/skills/core/web-scraper-base/SKILL.md`
- URL: https://example.com/products
- Extract: name, price, availability
- Max pages: 10
- Output: CSV to `/mnt/agents/output/products.csv`
```

---

## Version History
| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-06-02 | Initial release with pagination support |

---

## Notes
- Always respect robots.txt and terms of service
- Use `delay_ms` to avoid overwhelming target servers (minimum 500ms recommended)
- For JavaScript-heavy sites, ensure browser waits for dynamic content
- Extend this skill for domain-specific needs (see `skills/domain/` examples)
- If site uses anti-bot measures, consider adding user-agent rotation or proxy support
