# Kimi Agent Assets

Central repository for all Kimi Agent Swarm skills, project configurations, and orchestration files.

## Quick Start

1. **Find your skill** in `skills/` (core, domain, or projects)
2. **Copy the SKILL.md** content into your Kimi chat
3. **Copy the project README.md** into Agent Swarm
4. **Upload config.json** (remove `.template` suffix and fill in real values)

## Repository Structure

```
kimi-agent-assets/
├── skills/          # Reusable capabilities
│   ├── core/        # Universal tools (Drive, Notion, scraping)
│   ├── domain/      # Industry-specific (healthcare, education)
│   └── projects/    # One-off bespoke logic
├── projects/        # Agent Swarm orchestration files
│   ├── _templates/  # Starter boilerplates
│   └── [name]/      # Individual project configs
├── docs/            # Conventions, troubleshooting, agent mapping
└── scripts/         # Helper utilities
```

## Conventions

- **Skills**: Always named `SKILL.md` inside a descriptive folder
- **Configs**: Use `.template.json` for committed templates, `.local.json` for real keys (gitignored)
- **Paths**: Always use absolute paths (`/mnt/agents/output/`, `/app/.agents/skills/`)
- **Versions**: Tag skills with version comments in markdown tables

## Security

- This repo is **private** — do not commit real API keys or credentials
- Use `config.template.json` for structure, `config.local.json` for secrets (gitignored)
- Rotate Personal Access Tokens regularly

## Agents & Skills Mapping

See `docs/agent-mapping.md` for which agent handles which task type.

---

Last updated: 2026-06-02
