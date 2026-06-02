# Skill: Google Drive Upload

## Overview
Upload files from Kimi Agent Swarm sandbox to Google Drive with folder organization and sharing permissions.

**Category:** API Integration
**Complexity:** Intermediate
**Estimated execution time:** 1-3 minutes

---

## Prerequisites
- Google Cloud project with Drive API enabled
- Service account JSON key (stored in `config.local.json`)
- Target Drive folder ID (found in URL: `drive/folders/FOLDER_ID`)

---

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file_path` | `string` | Yes | Absolute path in sandbox (e.g., `/mnt/agents/output/data.csv`) |
| `folder_id` | `string` | Yes | Google Drive folder ID |
| `file_name` | `string` | No | Custom name on Drive (defaults to original filename) |
| `share_with` | `array` | No | Email addresses to share with (e.g., `["admin@ascendedlab.com"]`) |
| `permission` | `string` | No | `reader`, `commenter`, or `writer` (default: `reader`) |

### Example Input
```json
{
  "file_path": "/mnt/agents/output/scraped_data.csv",
  "folder_id": "1ABC123xyz",
  "file_name": "HA_Procedures_2026.csv",
  "share_with": ["admin@ascendedlab.com"],
  "permission": "writer"
}
```

---

## Outputs

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | `success` or `error` |
| `file_id` | `string` | Google Drive file ID |
| `web_view_link` | `string` | Shareable URL |

### Example Output
```json
{
  "status": "success",
  "file_id": "1DEF456uvw",
  "web_view_link": "https://drive.google.com/file/d/1DEF456uvw/view"
}
```

---

## Execution Steps

1. **Authenticate**
   - Load service account credentials from config
   - Build Drive API client

2. **Upload File**
   - Read file from sandbox path
   - Create file metadata with specified name
   - Upload to target folder ID
   - Set MIME type automatically from extension

3. **Set Permissions** (if `share_with` provided)
   - Create permission for each email
   - Set role based on `permission` parameter

4. **Return Result**
   - Output file ID and view link
   - Log success to project log file

---

## Error Handling

| Error | Cause | Resolution |
|-------|-------|------------|
| `FileNotFound` | Path doesn't exist in sandbox | Verify `/mnt/agents/output/` path |
| `PermissionDenied` | Service account lacks Drive access | Check API scopes and folder sharing |
| `FolderNotFound` | Invalid `folder_id` | Verify folder ID from Drive URL |
| `UploadTimeout` | File > 100MB or slow connection | Retry with exponential backoff (max 3) |

---

## Dependencies
- `google-api-python-client`
- `google-auth-httplib2`
- `google-auth-oauthlib`

---

## File Paths
- **Skill location:** `/app/.agents/skills/core/google-drive-upload/SKILL.md`
- **Working directory:** `/mnt/agents/output/`
- **Log file:** `/mnt/agents/output/logs/gdrive-upload-[timestamp].log`
- **Config template:** `projects/[name]/config.template.json`

---

## Example Usage

### Scenario: Upload scraping results to project folder
```markdown
> Agent: WebBridge
> Skills: `/app/.agents/skills/core/google-drive-upload/SKILL.md`
- Input: `/mnt/agents/output/ha_procedures.csv`
- Folder: `1ABC123xyz` (Medical Costs folder)
- Share with: `admin@ascendedlab.com`
- Permission: `writer`
```

---

## Version History
| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-06-02 | Initial release with service account auth |

---

## Notes
- Service account files appear in Drive as owned by the service account, not your personal account
- To see files in your personal Drive, share the folder with the service account email first
- Maximum file size: 5TB (Drive API limit)
- For team drives, use `teamDriveId` parameter in metadata
