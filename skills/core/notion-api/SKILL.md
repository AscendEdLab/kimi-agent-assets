# Skill: Notion API Integration

## Overview
Read from and write to Notion databases and pages. Supports creating structured pages, updating database entries, and embedding files.

**Category:** API Integration
**Complexity:** Intermediate
**Estimated execution time:** 1-3 minutes

---

## Prerequisites
- Notion integration token (from notion.so/my-integrations)
- Database ID or Page ID (from Notion URL)
- Database must be shared with the integration

---

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | `string` | Yes | `create_page`, `update_page`, `query_database`, `append_blocks` |
| `target_id` | `string` | Yes | Database ID or Page ID |
| `properties` | `object` | Yes* | Page properties (required for create/update) |
| `blocks` | `array` | No | Content blocks to append (paragraphs, headings, lists) |
| `filter` | `object` | No | Query filter for database searches |

### Properties Schema (for create/update)
```json
{
  "Name": {
    "title": [{"text": {"content": "Page Title"}}]
  },
  "Status": {
    "select": {"name": "In Progress"}
  },
  "Tags": {
    "multi_select": [{"name": "Scraping"}, {"name": "Healthcare"}]
  }
}
```

### Blocks Schema (for append_blocks)
```json
[
  {
    "type": "heading_2",
    "heading_2": {
      "rich_text": [{"text": {"content": "Results Summary"}}]
    }
  },
  {
    "type": "paragraph",
    "paragraph": {
      "rich_text": [{"text": {"content": "Data extracted from HA website."}}]
    }
  }
]
```

### Example Input
```json
{
  "action": "create_page",
  "target_id": "abc123def456",
  "properties": {
    "Name": {
      "title": [{"text": {"content": "HA Procedures - June 2026"}}]
    },
    "Project": {
      "relation": [{"id": "rel789"}]
    }
  },
  "blocks": [
    {
      "type": "paragraph",
      "paragraph": {
        "rich_text": [{"text": {"content": "Scraped 47 procedures from Hospital Authority."}}]
      }
    }
  ]
}
```

---

## Outputs

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `success` or `error` |
| `page_id` | `string` | Created/updated page ID |
| `url` | `string` | Notion page URL |

---

## Execution Steps

1. **Authenticate**
   - Load integration token from config
   - Set Notion-Version header to latest API version

2. **Execute Action**
   - **create_page**: POST to `/pages` with parent database/page
   - **update_page**: PATCH to `/pages/{id}` with properties
   - **query_database**: POST to `/databases/{id}/query`
   - **append_blocks**: PATCH to `/blocks/{id}/children`

3. **Handle Response**
   - Parse JSON response
   - Extract page ID and URL
   - Return result

---

## Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| `Unauthorized` | Token invalid or integration not shared | Verify integration is added to database/page |
| `ValidationError` | Property schema mismatch | Check database schema matches properties structure |
| `RateLimited` | >3 requests per second | Add 334ms delay between requests |

---

## Dependencies
- `requests` (HTTP library)

---

## File Paths
- **Skill location:** `/app/.agents/skills/core/notion-api/SKILL.md`
- **Config:** `projects/[name]/config.template.json` under `notion.integration_token`

---

## Example Usage

### Scenario: Log scraping results to Notion
```markdown
> Agent: WebBridge
> Skills: `/app/.agents/skills/core/notion-api/SKILL.md`
- Action: create_page
- Database: Project Log database
- Title: "HA Scraping - 2026-06-02"
- Content: Summary of extracted procedures
- Link to output file in Google Drive
```

---

## Version History
| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-06-02 | Initial release with CRUD operations |

---

## Notes
- Notion API has 3 requests/second rate limit
- File attachments require uploading to Notion's file storage first
- Rich text supports mentions, links, and annotations (bold, italic, color)
- Database query returns max 100 results per call; use pagination for more
