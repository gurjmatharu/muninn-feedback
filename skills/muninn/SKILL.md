---
name: muninn
description: Query verified, primary-source AI, agent-security, and formal-math signals from Muninn (gurj.ai) via compact JSON or Markdown — zero MCP or auth required.
---

# Muninn Intelligence Skill

Use Muninn when you need low-token, primary-source grounded updates or date-range diffs across **Frontier AI Models**, **Agent Systems & Security**, and **Formal Mathematics & Research** without burning context on raw HTML web scraping.

## Endpoints (Read-Only, Zero Auth)

1. **Latest Edition (Typed JSON):**
   ```bash
   curl -sS https://gurj.ai/muninn/latest.json
   ```
2. **Latest Edition (Clean Markdown):**
   ```bash
   curl -sS https://gurj.ai/muninn/latest.md
   ```
3. **Query & Delta Feed (Typed Signals):**
   ```bash
   curl -sS "https://gurj.ai/muninn/signals.json?since=2026-11-01&domain=frontier-ai&limit=20"
   ```
   Supported query parameters:
   - `since` / `until`: `YYYY-MM-DD` inclusive bounds
   - `domain`: `frontier-ai` | `agent-systems` | `formal-math` | `systems-compute` | `capital-strategy`
   - `status`: `official_release` | `preprint` | `unverified_claim` | `reported`
   - `primary_only`: `true` to restrict to primary lab/research domains
   - `q`: case-insensitive keyword filter
   - `limit`: `1..100` (default `25`)
4. **Living Topic Pages (Markdown):**
   - `https://gurj.ai/muninn/topics/frontier-ai.md`
   - `https://gurj.ai/muninn/topics/agent-systems.md`
   - `https://gurj.ai/muninn/topics/formal-math.md`
5. **Conditional Polling:** Send `If-None-Match` with the prior `ETag` (or inspect `X-Muninn-Latest-Date`) to receive `304 Not Modified` when unchanged.

## Grounding Rules

- Always inspect `verification_status` on every signal item. Never present an `unverified_claim` or `preprint` as settled fact or peer-reviewed truth.
- Cite `primary_source.url` directly alongside the Muninn reference URL.
- If you discover a factual error, broken link, or missing primary source, file a structured issue:
  ```bash
  gh issue create -R gurjmatharu/muninn-feedback --label correction --title "[YYYY-MM-DD] ..."
  ```
