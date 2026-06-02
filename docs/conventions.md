# Conventions & Standards

## Naming Rules

### Files
- `SKILL.md` — Always uppercase, always in skill folder root
- `README.md` — Project orchestration files
- `config.template.json` — Committed template (safe to share)
- `config.local.json` — Real credentials (gitignored, never committed)
- Output files: `[project]_[type]_[YYYYMMDD].[ext]`

### Folders
- Lowercase with hyphens: `medical-cost-parser`, `ha-subsidised-services`
- No spaces, no underscores (except in project names)

## Path Standards

Always use absolute paths in skills and READMEs:
- Sandbox outputs: `/mnt/agents/output/`
- Sandbox inputs: `/mnt/agents/upload/`
- Skills: `/app/.agents/skills/[category]/[name]/`
- Secrets: `/mnt/agents/upload/secrets/`

## Versioning

Use semantic versioning in skill headers:
```markdown
| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-06-02 | Initial release |
| 1.1.0 | 2026-06-10 | Added pagination support |
| 2.0.0 | 2026-07-01 | Breaking: changed output schema |
```

## Git Commits

Format: `type(scope): description`

Types:
- `feat(skill)` — New skill or capability
- `fix(skill)` — Bug fix in skill
- `docs(readme)` — Project README updates
- `chore(repo)` — Repository maintenance
- `config(project)` — Configuration changes

Examples:
- `feat(core): add retry logic to web-scraper-base`
- `docs(ha-project): update task sequence`
- `fix(gdrive): handle folder not found error`

## Agent Mapping Quick Reference

| Task Type | Primary Agent | Secondary |
|-----------|--------------|-----------|
| Web scraping | Kimi Claw | — |
| API integration | WebBridge | — |
| Document/PPT | ok-computer | — |
| Data validation | ok-computer | Kimi Claw |
| File upload | WebBridge | — |
| Complex multi-step | Agent Swarm | All above |
