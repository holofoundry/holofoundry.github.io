---
title: "The AppSheet Playbook"
description: "An opinionated AppSheet playbook for UK local government teams building secure, maintainable apps."
pubDate: 2026-04-07
author: "David Johnson"
---

This guide treats AppSheet as a serious delivery platform, not a shortcut. It combines official guidance, Google Workspace security patterns, and the realities of local government delivery into one opinionated reference for teams that need to ship internal tools and resident-facing services without creating long-term risk.

## Overview

The short version: design the data first, lock down access, and govern change.

- **Design the data first:** AppSheet lives or dies on the model underneath it. One row, one record. Clear keys. Controlled relationships.
- **Lock down access:** Use authentication, domain restrictions, security filters, and PII handling as defaults, not extras.
- **Govern the lifecycle:** Separate dev, test, and production; run deterministic QA before promotion; and maintain a central app registry.

## 1. Introduction

### Who this is for

This playbook is for UK councils and local authorities using Google Workspace and AppSheet to replace spreadsheet-driven processes, digitise paper forms, build case management tools, and automate back-office workflows.

It is written for digital teams, software developers, IT governance leads, and anyone involved in delivering internal tools or resident-facing services.

### Standards to read alongside

- Technology Code of Practice and the Local Digital Declaration
- The Service Standard, where resident or staff services are involved
- UK GDPR and the Data Protection Act 2018
- The Cross-Government Low-Code Community
- The Local Government Association's cyber, digital, and technology guidance

## 2. Data structure design

Good data structure is the cheapest risk reduction you can buy. A poorly structured spreadsheet creates compounding problems with performance, security filtering, reporting, and maintainability. AppSheet is fundamentally a data-driven platform, so the app can only be as good as the data underneath it.

- **One row, one record:** Each row should represent a single entity. Each column should represent a single attribute. No multi-value cells, no time-series columns.
- **Every table needs a key:** Use a unique identifier column as the primary key. Prefer `UNIQUEID()` or a computed key, not row numbers.
- **Use Ref columns:** Connect tables through explicit relationships so AppSheet can build parent-child navigation and reverse references automatically.
- **Keep column names clear:** Use descriptive names, consistent key fields, and a bold header row. Avoid abbreviations and generic labels.

### Typical local government model

- Residents, Addresses, Cases, Case_Notes, Officers, and lookup tables form a strong starting point for most council services
- Separate PII-flagged columns from non-sensitive operational data to keep access controls and reporting clean
- Use lookup tables for statuses, priorities, service areas, and categories

### When Google Sheets is the right call

At local-service scale, Google Sheets is often a deliberate architectural choice rather than a compromise. It gives council IT teams auditability, straightforward backups, familiarity, and zero database infrastructure overhead. See our [Hackney Trading Standards case study](/projects/replacing-salesforce-with-appsheet).

### Google Sheets guidance

- Keep one sheet per table and avoid mixing unrelated data
- Treat the sheet as a database and write through AppSheet, not directly
- Avoid Sheets formulas in columns AppSheet reads on the server side
- Use AppSheet expressions and virtual columns instead

### When to move beyond Sheets

- Tables exceed roughly 10,000 rows
- You need transactional integrity or database-level audit logging
- Multiple apps need a shared canonical data source
- Sync times become unacceptable — graduate to AppSheet Databases, Cloud SQL, or BigQuery

## 3. Shared drive strategy

Store apps and data where the organisation owns them.

- **Use Shared Drives, not personal drives:** Every application and its data should live on a Google Shared Drive. That removes the single-leaver problem and keeps ownership with the organisation instead of an individual.
- **Set a clean drive structure:** One Shared Drive per application or tightly coupled service area is the recommended baseline. It gives you access control granularity, PII containment, audit clarity, and clean decommissioning.
- **Least privilege matters:** App developers and owners need appropriate drive access. End users should not be members of the Shared Drive at all. Their access should be mediated through the AppSheet app and its security filters only.

## 4. Security, roles, and data access

Security needs to be layered, explicit, and boring in the best way.

- **Authentication:** Require sign-in for any app that touches operational or personal data. Restrict access to your domain and manage membership through groups.
- **Role-based access:** `USERROLE()` only returns AppSheet's built-in `Admin` or `User`. For council roles (Officer, Supervisor, Manager), look up roles in a `Users` table keyed by `USEREMAIL()`.
- **Performance:** Security filters run on every sync. Keep them simple, avoid expensive nested lookups, and test at realistic scale.
- **PII handling:** Mark sensitive columns with AppSheet's `IsSensitive` flag to mask them in logs and diagnostics — remember it is not an access control on its own and still needs security filters.

### What should be flagged as PII

- Names, addresses, postcodes, email addresses, and phone numbers
- National Insurance numbers, dates of birth, NHS numbers
- Safeguarding notes, council tax references, tenancy references, and photographs

### Platform controls to use

- Require authentication and restrict to your domain
- Disable external sharing where personal data is involved
- Apply governance policies at the Workspace level
- Use audit trails and DPIAs for personal-data apps

## 5. Environment strategy & QA

Three environments are the minimum safe setup — and QA must be deterministic.

1. **Development:** A separate copy where you experiment, break things, and iterate without touching production.
2. **Testing:** A review environment for trusted testers using synthetic or anonymised data that mirrors production structure.
3. **Production:** The live app, promoted only after testing, static QA, and deployment checks have passed.

### Version control, diffs, and living documentation

AppSheet's browser editor gives you no Git diff, no pull request, and no reliable way to stop hand-maintained docs from rotting by Friday. Treat the app definition and linked Apps Script source as versionable artefacts: capture canonical before/after diffs, trace `Bot → Event → Process → Task` chains, and generate developer and user documentation directly from the app manifest. See how we automate this in [Atlas for Google AppSheet](/projects/atlas-appsheet-governance-toolkit).

### Pre-release QA: common failure modes

- `UPDATES_ONLY` bots missing `[_THISROW_BEFORE]` / `[_THISROW_AFTER]` guards that refire in loops
- Apps Script task arguments drifting out of sync with the actual function signatures
- Likely PII columns missing AppSheet's `IsSensitive` flag
- `AppFormula` combined with `Editable_If` on physical columns, blank email recipients, and circular view references

### Deployment checklist

- Run AppSheet deployment checks and resolve blocking compile errors
- Test on actual devices with different user roles
- Verify bots, file uploads, and sync times
- Capture a before/after diff, regenerate docs, and secure sign-off before promotion

## 6. Automation and Apps Script

Automation should be reusable infrastructure, not one-off glue.

- **Bot principles:** One bot per business event; guard `UPDATES_ONLY` bots with `[_THISROW_BEFORE]` / `[_THISROW_AFTER]` checks to prevent refire loops; reuse processes and tasks where it makes sense; prefer scheduled bots for maintenance and reporting, and test in development first.
- **Where Apps Script fits:** Use the Apps Script connector when you need document generation, external APIs, legacy feed ingestion (such as XML, FTP, or email referrals like Citizens Advice notifications), calendar actions, file management, or more complex validation than AppSheet expressions can provide.
- **Shared libraries:** Keep them focused, versioned, and owned by the IT or digital team for PDF generation, backups, file management, deduplication, external feed ingestion, and notifications. Release library versions deliberately and pin consuming scripts to numbered releases.

## 7. Deployment pipeline

Design, build, test, promote, and operate with intention:

1. **Design:** Define the problem, complete the DPIA if needed, sketch the data model, and agree roles and dependencies.
2. **Development:** Build data connections, views, actions, and automation in a Shared Drive-backed development app.
3. **Testing:** Use synthetic test data, recruit real users, run static QA checks, and verify the deployment check before promotion.
4. **Production:** Apply structural changes, upgrade the app, verify critical flows, and communicate the release clearly.

**Ongoing operations:** Review logs weekly, usage monthly, data quality quarterly, and the DPIA and access model annually.

## 8. Governance

Citizen development only works when the guardrails are real.

- **Centre of Excellence:** Own shared libraries, review apps before production, maintain the playbook, manage governance policies, and mentor citizen developers.
- **Governance controls:** Restrict allowed data sources, disable risky features where needed, require authentication and domain restriction, and use an approval workflow before deployment.
- **Training and onboarding:** AppSheet fundamentals training, data protection essentials, local onboarding, and paired building for the first app.
- **App registry:** Maintain a central registry with app name, owner, data sources, DPIA status, version, deployment state, and shared library dependencies — essential for audit, impact analysis when shared libraries change, and clean decommissioning.
- **Risk-tiered change control & safe AI-assisted maintenance:** Separate routine UI/logic edits (Tier 1/2) from high-risk Tier 3 changes (security filters, user roles, PII flags, data sources, table deletions) that require human execution and explicit sign-off; enforce default-deny production access for automated tools and AI coding agents; and maintain a strict metadata-only boundary so automated browsers never touch live Google Sheets, `View Data Source`, or live preview panes.

## 9. Offline and performance

Build for field work, poor connectivity, and low-friction sync.

- **Offline considerations:** Keep synced datasets small, test offline use properly, and design workflows to minimise conflicts.
- **Performance optimisation:** Use security filters to reduce data volume, avoid volatile expressions unless required, limit virtual columns on large tables, use slices for focused views, and keep image sizes under control.
- **Performance targets:** Monitor sync times in the AppSheet admin dashboard and aim for routine syncs under five seconds.

## Closing note

AppSheet can work very well in local government when it is treated with discipline: careful data design, clear ownership, deliberate environments, deterministic QA, strong governance, and automation that can be maintained after the original builder moves on.

- [Replacing Salesforce with AppSheet at Hackney Trading Standards](/projects/replacing-salesforce-with-appsheet)
- [Bringing engineering rigour to AppSheet with Atlas](/projects/atlas-appsheet-governance-toolkit)
