---
title: "Bringing Engineering Rigour to Low-Code: Building Atlas for Google AppSheet"
description: "Low-code platforms ship fast, then fight you on version control, QA, and safe AI automation. How we built Atlas — a blueprint, static analysis, and governance toolkit for Google AppSheet."
client: "Holo Foundry — Internal Product"
stack:
  - Python 3.11+
  - Pydantic
  - Google AppSheet
  - Google Apps Script
  - Playwright (opt-in)
  - Antigravity
pubDate: 2026-12-08
featured: true
---

Google AppSheet is brilliant at getting working operational software into the hands of a team without a six-figure platform build. We use it in the public sector for exactly that reason.

The problem shows up six months later.

## The gap in low-code delivery

Once an AppSheet application grows past a prototype — dozens of tables, scores of views, nested automation bots, and linked Google Apps Script projects — the whole system still lives behind a browser-based editor. There is no Git diff. No pull request. No static analysis before you hit Save. No clean way to generate accurate documentation that doesn't rot by Friday.

And if you want to use an AI coding agent to inspect or maintain that app, you hit two immediate walls: agents cannot reason reliably over screenshots of a click-heavy UI, and in public sector environments, you cannot let an automated browser anywhere near live resident data sitting in Google Sheets.

## What we built

We built **Atlas** — a local blueprint, QA, and change-governance toolkit for Google AppSheet, designed from the ground up to work with AI agents like Antigravity while keeping humans in control of authentication, sensitive data, and high-risk changes.

Atlas is built around three deliberately separated layers:

> The manifest is the map. The knowledgebase is the weather. The executor is the ship's wheel.

### 1. Canonical manifests instead of screenshots

Rather than asking an agent to squint at the AppSheet editor, Atlas ingests the application's raw `/api/loadApp/` definition (a deeply nested, double-encoded JSON payload) alongside any linked Google Apps Script source files extracted from the Monaco editor.

It normalises everything into a typed Pydantic schema (`AppManifest`): tables, columns, slices, views, format rules, actions, bots, events, processes, tasks, security filters, expressions, and AppSheet's own compile errors. From that single canonical file, Atlas generates:

- **Developer reference docs** covering the full data model, automation wiring, expressions, and Apps Script deep dives.
- **Plain-English user guides** explaining navigation, buttons, workflows, and roles.
- **Workflow breakdowns** tracing Bot → Event → Process → Task chains with generated Mermaid diagrams.
- **Before/after manifest diffs** so every change to a low-code app is reviewable like code.

### 2. Deterministic QA and a self-learning knowledgebase

AppSheet lets you wire up subtle bugs that only surface in production. Atlas includes a deterministic, read-only QA engine that checks manifests against real failure modes before changes are saved:

- Broken automation chains and `UPDATES_ONLY` bots missing `BEFORE`/`AFTER` guards that refire in loops.
- Apps Script task arguments mismatched against the actual on-disk function signatures.
- Likely PII columns missing AppSheet's `IsSensitive` flag.
- `AppFormula` paired with `Editable_If` on physical columns, blank email recipients, circular view references, and blocking AppSheet compile errors.

Alongside the QA engine sits a searchable Markdown knowledgebase and a self-learning loop. When the builder encounters unmapped API fields, or when a manifest diff or debugging session reveals a platform quirk, Atlas captures it as a candidate, deduplicates repeated sightings, and promotes vetted findings into reusable rules and edit playbooks.

### 3. Five-control governance baked into the tool

In local government and regulated SMEs, "please don't touch production" in a system prompt is not a security control. Atlas enforces five hard guardrails in Python:

1. **Default-deny environment allowlist** — Only explicitly registered `greenfield`, `dev`, or `sandbox` apps marked free of resident data can be ingested or edited. Production is hard-blocked, and internal app IDs are cross-checked on ingest.
2. **Automatic PII and metadata redaction** — Before any manifest or script hits disk, emails are pseudonymised, Google Sheet IDs and URLs are redacted, and UK PII patterns (National Insurance numbers, phone numbers, postcodes) or API keys are flagged and blocked via a CI and pre-commit `scan-pii` gate.
3. **Metadata-only browser boundary** — Browser playbooks are restricted strictly to the app definition and Apps Script source. Google Sheets, `View Data Source`, `/start/*`, and the editor's live preview pane are explicitly off-limits.
4. **Risk-tiered human hand-off** — Structural and logic edits (Tier 1 and 2) can be executed through approved browser playbooks. High-risk changes — security filters, user roles, PII flags, data sources, or table deletions (Tier 3) — are blocked from automation and emitted as a structured human hand-off checklist.
5. **Signed approvals and immutable audit bundles** — Edit plans are hashed with SHA-256 across the app name, environment, and operations; any post-approval tamper forces dry-run mode. Every edit verification checks the before/after diff, blocks on compile errors, and writes a timestamped audit bundle.

## Why it matters

Low-code should not mean low rigour.

Atlas gives our team — and the organisations we build for — versionable blueprints, automated quality gates, living documentation, and auditable AI-assisted delivery on a platform that ships with none of those out of the box. The speed of AppSheet stays intact; the guesswork doesn't.
