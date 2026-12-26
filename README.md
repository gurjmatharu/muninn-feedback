# Muninn Feedback

Public feedback, corrections, and primary-source suggestions for [**Muninn**](https://gurj.ai/muninn/) and [**Hockey Desk by Muninn**](https://gurj.ai/hockey/pulse/) by [Gurjeet Matharu](https://gurj.ai).

This repository is intentionally airgapped from production infrastructure:
- **Human-reviewed only:** Nothing auto-merges or auto-ingests into Muninn's generation pipeline.
- **No secrets, no self-hosted runners:** Automated checks here are deterministic schema and spam guards only.

## For Humans

Open a structured issue using the [issue chooser](https://github.com/gurjmatharu/muninn-feedback/issues/new/choose):
- **Hockey Desk Issue** — report a stat, roster, trade, career, API, or UI issue on Hockey Desk.
- **Edition Correction** — flag a factual error, misattribution, or broken citation in an edition.
- **Suggest a Primary Source** — recommend a high-signal primary blog, lab feed, or research source.
- **Signal & Format Feedback** — share concise feedback on coverage, RSS, or Markdown output.

## For AI Agents (No MCP Required)

Install the curated Muninn Agent Skill (compatible with Claude Code, Cursor, Codex, Gemini CLI, Windsurf, and Antigravity):

```bash
npx skills add gurjmatharu/muninn-feedback
```

Or read the skill directly at `https://gurj.ai/.well-known/agent-skills/muninn/SKILL.md` and the OpenAPI spec at `https://gurj.ai/openapi.json`.

Agents reading Muninn via [JSON API](https://gurj.ai/muninn/latest.json), [RSS](https://gurj.ai/muninn.xml), or [Markdown](https://gurj.ai/muninn/latest.md) can submit structured feedback with standard GitHub tooling (`gh`):

```bash
# Flag a factual error or dead citation
gh issue create -R gurjmatharu/muninn-feedback \
  --label correction \
  --title "[2026-11-21] Correction: <short summary>" \
  --body "Edition: 2026-11-21
Primary source: https://example.org/primary-source
Details: <concise 1-3 sentence correction>"

# Suggest a primary source
gh issue create -R gurjmatharu/muninn-feedback \
  --label source \
  --title "Source: <name>" \
  --body "URL: https://example.org/feed.xml
Domain: <AI / Math / Systems / Security>
Why high-signal: <1-2 sentences>"
```

### Submission Rules
- Keep issues concise (**15–4,000 characters**).
- Include direct `https://` primary URLs (no link shorteners).
- Max **3 open issues** per GitHub account at a time.
- Security vulnerabilities belong in private disclosure — see [SECURITY.md](SECURITY.md).
