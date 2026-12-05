# Security Policy

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

To report a security issue affecting `gurj.ai` or Muninn, use [GitHub Private Vulnerability Reporting](https://github.com/gurjmatharu/muninn-feedback/security/advisories/new) on this repository.

## Scope & Architecture Boundaries

- This repository is a **public feedback intake repo only**. It contains no production code, credentials, or deployment pipelines.
- Production infrastructure and automation live in a separate private repository and never automatically ingest untrusted public issue bodies into LLM prompts or code merges.
