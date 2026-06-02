# Troubleshooting Guide

## Common Issues

### Agent Swarm doesn't recognize skill path
**Symptom:** Agent reports "skill not found" or ignores skill reference
**Cause:** Skill not uploaded to chat context, or path is wrong
**Fix:**
1. Verify skill exists at `/app/.agents/skills/[path]/SKILL.md`
2. Upload skill file to chat as attachment
3. Reference by full absolute path in README

### Kimi Claw can't access website
**Symptom:** Timeout, 403 error, or blank page
**Cause:** Anti-bot measures, geo-blocking, or JavaScript rendering issues
**Fix:**
1. Increase delay between requests (min 1000ms)
2. Try screenshot mode instead of DOM extraction
3. Check if site requires cookies/terms acceptance
4. Use backup URL if available

### WebBridge authentication fails
**Symptom:** 401 Unauthorized or "invalid credentials"
**Cause:** Expired token, wrong service account, or missing scopes
**Fix:**
1. Check `config.local.json` for correct token
2. Verify service account has access to target folder/database
3. Re-share Google Drive folder with service account email
4. Regenerate token if expired

### Output files not in expected location
**Symptom:** Files missing from `/mnt/agents/output/`
**Cause:** Agent saved to different path, or sandbox was cleared
**Fix:**
1. Search entire sandbox: `find /mnt/agents -name "*.csv" -type f`
2. Check agent logs for actual save path
3. Ensure output directory exists before writing

### Cross-platform inconsistency
**Symptom:** Skills work on Desktop but not Web/Mobile
**Cause:** Different sandbox environments, no file sync between platforms
**Fix:**
1. Use Desktop as primary execution environment
2. Re-upload skills for each new session on other platforms
3. Don't rely on persistent file storage across platforms

## Debug Checklist

Before asking for help, verify:
- [ ] Skill file uploaded to chat context
- [ ] Config file has real values (not placeholders)
- [ ] Target URL/API is accessible from your network
- [ ] Agent has required permissions (Drive sharing, Notion integration)
- [ ] Output directory exists: `/mnt/agents/output/`
- [ ] No syntax errors in JSON configs (validate with JSON linter)

## Getting Help

1. Check agent logs: `/mnt/agents/output/logs/`
2. Review skill documentation for known limitations
3. Test skill in isolation before full pipeline
4. Simplify: run one task at a time to isolate issues
