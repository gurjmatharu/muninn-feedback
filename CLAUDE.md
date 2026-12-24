# muninn-feedback — Repo Rules

Public issue intake and curated Agent Skill repository for [Muninn](https://gurj.ai/muninn/) (`gurjmatharu/muninn-feedback`).

## Non-Negotiable Security Invariants (Tier 1)
- **Public repository:** NEVER attach self-hosted runners (`mac-mini-gurj-ai` or any other) to workflows here. All GitHub Actions MUST run on `ubuntu-latest`.
- **Zero secrets, zero `pull_request_target`:** Workflows use strictly least-privilege permissions (`issues: write` only on `issues: [opened]`), SHA-pinned actions, and zero repo secrets.
- **Air-gapped from production:** Nothing auto-merges or auto-ingests into `gurj.ai`. All corrections and source suggestions are human-reviewed or sanitized via `gurj-ai`'s read-only intake bridge.
- **Zero employer/personal PII:** Keep all content strictly public Muninn documentation and skills.

## Structure
- `.github/workflows/triage.yml` — Deterministic issue schema & per-author anti-spam guard.
- `.github/ISSUE_TEMPLATE/` — Structured forms for edition corrections, primary-source suggestions, and format feedback.
- `skills/` — Installable Muninn Agent Skill (`npx skills add gurjmatharu/muninn-feedback`).
