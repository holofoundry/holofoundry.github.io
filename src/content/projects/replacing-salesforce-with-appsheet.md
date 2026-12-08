---
title: "Replacing Salesforce with AppSheet: What Hackney Council's Trading Standards Team Actually Needed"
description: "Salesforce wasn't the problem. It was just the wrong tool. How we replaced a legacy Salesforce estate with an 18-table AppSheet case management platform for Hackney Council's Trading Standards team."
client: "London Borough of Hackney — Trading Standards"
stack:
  - AppSheet
  - Google Sheets
  - Google Apps Script
  - Google Drive
  - Google Workspace
pubDate: 2026-04-07
featured: true
---

Salesforce is a brilliant product. Genuinely. For the right organisation, at the right scale, with the right budget and the right development team behind it, it's transformative.

The Trading Standards team at the London Borough of Hackney wasn't afforded those ideal conditions.

They were running on Arcus — a Salesforce-based regulatory services platform — with all the licensing cost and specialist administration that comes with it. What they actually needed was reliable case management officers could use in the field, without paying a six-figure platform tax or keeping a Salesforce estate alive for one service.

## What the team actually needed

Trading Standards is not a generic helpdesk. On any given week, officers are juggling consumer complaints referred by Citizens Advice, routine and intelligence-led premises inspections, weights and measures checks, seized or test-purchased samples, and statutory enforcement follow-ups.

The replacement had to cover the full operational job:

- **Case management and allocation** — logging complaints and enquiries, tracking target response and completion dates, and letting supervisors assign and rebalance work across active officers.
- **Premises and risk management** — holding business details (UPRNs, trading names, registration numbers, business categories), calculating statutory risk scores, and scheduling the next inspection automatically.
- **Field inspections** — pulling up a premises on a tablet, recording visit findings, legislative references, equipment checks, and a trader's digital signature on site, with a clean fallback for scanned paper inspections.
- **Evidence and sampling** — tracking sample bags, seal numbers, reseal reasons, lab testing dates, and itemised contents for chain of custody.
- **Citizens Advice referrals** — bringing structured complaint intelligence straight into cases instead of wrestling with awkward XML and FTP handoffs.

## Why Google Sheets and AppSheet

The replacement was built on **AppSheet**, backed by Google Sheets and Google Drive inside the council's existing Google Workspace tenancy.

Before anyone raises an eyebrow at Google Sheets: it was the right call at this scale. The data volumes here don't need a relational database server, a DBA, or a separate hosting estate. They need auditability, straightforward backups, native Google sign-in, and zero infrastructure overhead for council IT.

"Backed by Google Sheets" doesn't mean a couple of loose spreadsheets with a UI bolted on top, though. By the time the platform covered the full Trading Standards workflow, it comprised **18 domain tables**, **61 views**, **11 filtered slices**, **95 actions**, **8 active automation bots**, and **250 expressions**.

## Designing the data model for statutory work

AppSheet lives or dies on the data structure underneath it. Get the schema right and the views, permissions, and automations stay predictable. Get it wrong and every change turns into a workaround.

We structured the 18 domain tables into five clear groups:

### 1. Cases, advice, files, and audit

`Cases` sits at the centre with explicit parent-child `Ref` relationships to seven child record types: `Case Details` (advice given, adviser IDs, contact outcomes), `Notes` (timestamped, user-attributed case notes), `Files`, `Inspections`, `Samples`, `Citizens Advice Details`, and `CitAImports`.

`Files` supports two paths through conditional visibility: officers can upload a file directly from their device or link an existing Google Drive document, depending on `FileSource`. `Audit` is append-only — both `Edit` and `Delete` actions are locked to `FALSE` so log entries can't be quietly tidied up after the fact.

### 2. Premises, people, and legacy migration keys

`Accounts` holds business premises with 36 columns covering UPRNs, trading names, VAT and company registration numbers, legal status, business categories, seasonal and home-business flags, risk scores, next inspection dates, and the linked Drive `FolderId`. Alongside it sit `Contacts` (premise contacts, including fit-and-proper-person checks), `Customers` (complainants), and `Officers` (the team directory, filtered through an `Active Officers` slice for assignment dropdowns).

Across the core tables — `Accounts`, `Cases`, `Contacts`, `Customers`, `Inspections`, `Files`, `Case Details`, and `Citizens Advice Details` — we carried explicit `ArcusId`, `ArcusCaseId`, and `ArcusAccountId` columns. Preserving legacy identifiers meant historical data could be migrated out of Salesforce without losing traceability back to old case references.

### 3. Field inspections and risk scoring

`Inspections` (38 columns) handles both routine and case-linked visits: purpose of visit, legislation, hearing dates, weights and measures equipment checks, manufacturing machines, corrective actions, receipt acknowledgement, and on-device **digital signature capture**. `InspectionComments` records individual findings against an inspection, each flagged for whether it represents a statutory requirement and which legislation applies.

Because field work doesn't always cooperate with ideal processes, we also built a dedicated **Upload Paper Inspection** form so officers can attach a scanned paper sheet directly against a premises or case without breaking the inspection record.

### 4. Chain-of-custody sampling

Enforcement work often involves seizing goods or making test purchases. `Samples` tracks each sample bag by `Seal Number`, `DateOpened`, `ResealNumber`, `ResealReason`, and `LaboratoryTestingDate`, with `SampleItems` recording the itemised descriptions and quantities inside each bag.

### 5. Citizens Advice intelligence and lookups

`Citizens Advice Details` holds 27 structured referral fields — OFT trading practice complaint codes, goods and services codes, detriment amounts and currencies, scam flags, sensitive and split-case markers, purchase medium, payment method, and referral/survey consent. Manual `Add` and `Delete` actions are disabled on this table so the import pipeline remains the source of truth. Shared dropdown values live in a central `Enums` table rather than being duplicated across column definitions.

## Workflow, roles, and state control

Out of the box, AppSheet's `USERROLE()` only knows about `Admin` and `User`. Council teams need finer control than that, so we drove permissions from the `Officers` table via `USEREMAIL()` lookups.

That gave the team three practical controls:

- **Supervisor-only controls:** Only users with `Role = "Admin"` in `Officers` can assign or unassign officers (using parameterized `[_INPUT]` actions), delete cases, reopen `Closed` or `Completed` cases, override an account's `NextInspectionDate`, or edit an inspection once it has been finalised.
- **Automatic record locking:** Once a case is marked `Completed` or `Closed`, the app locks out standard edits, new notes, file uploads, new inspections, and new samples. Tapping **Complete Inspection** stamps `CompletedDate`, sets `Status` to `Completed`, and flips `InspectionFinalised` to `TRUE`, locking the visit record for officers immediately.
- **Working in both directions:** An officer can launch an inspection from an open case, or — if a routine visit uncovers a breach — tap **Create Case from Inspection** to open a linked case straight from the inspection record.

## Automated risk scoring and inspection scheduling

Trading Standards teams plan their inspection programme around risk. Doing that arithmetic by hand in a spreadsheet is slow and easy to get wrong, so we automated it across two event-driven bots.

First, whenever an account's `TradingStandardsBusinessType` is set or changed, the **Update Account Risk Score** bot looks up the baseline score in `ScoringMatrix` and writes it to the premises record.

Second, when an officer finalises an inspection, the **Calculate Overall Risk Score** bot fires cross-table `REF_ACTION` updates back up to the parent `Account`:

1. It combines the business baseline score with the inspection score to update `TotalRiskScore`.
2. It maps that total to the service's risk bands (`A - High`, `B1 - Upper Medium`, `C - Low`).
3. It sets `NextInspectionDate` automatically using `EOMONTH(TODAY(), ...)` — 12 months ahead for high-risk premises, 24 or 60 months for medium tiers, and blank for low-risk premises that don't require a scheduled revisit.

Officers finish the inspection on site; the premises risk profile and forward schedule update themselves.

## Bridging AppSheet with Google Drive and Apps Script

AppSheet handles forms, views, and row-level logic well. Where it hits its limits — file system structure and external XML ingestion — we wrote four focused Google Apps Script functions in a single linked project rather than fighting the low-code editor.

### Automated Drive folder hierarchies

Three `ADDS_ONLY` bots watch `Accounts`, `Cases`, and `Inspections`. When a new premises is created, `createAccountFolder` builds its folder in Google Drive and a second process step stores the returned `FolderId` on the `Account` row. When a case or inspection is raised under that premises, `createCaseFolder` and `createInspectionFolder` pass the parent `AccountId.FolderId` into Apps Script, create the subfolder in the right place, and write its ID back to the record. Evidence lands in a consistent folder tree without officers having to name or file anything manually.

### Citizens Advice XML batch ingestion

Previously, Citizens Advice notifications arrived as awkward XML files over FTP. We replaced that manual slog with a single admin view (`CitA Batch Import`, backed by a one-row slice of `AdminSettings`) and one button: **Trigger CitA Batch Upload**.

Tapping it stamps `LastRunTimestamp = NOW()`. A change bot detects the timestamp delta and invokes `batchImportCitAFiles`, passing the input folder (`CitA Batch Import`), the archive folder (`CitA Processed`), and the triggering user's email. The script parses the incoming XML files, creates the corresponding records, moves processed files out of the queue, and logs each file's link, path, and timestamp in `CitAImports`.

### Scheduled SLA reminders and assignment alerts

Two email bots keep work moving without supervisors having to chase spreadsheets. When an officer is allocated to a case, an assignment notification goes out automatically. Every morning at 08:00 GMT, a scheduled bot (`Case Reminder`) checks open cases with an allocated officer and a due `NextReminderOn` date (defaulting to 10 days from creation, with a one-tap **Set Reminder** action to push it forward) and emails the assigned officer.

## What this kind of delivery takes

Replacing an enterprise CRM with AppSheet isn't a shortcut. If you treat low-code like a quick spreadsheet hack, you get a fragile tool that nobody trusts after month three.

This worked because we treated AppSheet like software engineering: model the data properly, carry the legacy IDs so migration doesn't lose history, enforce roles and record locks in the app, and drop into Apps Script where Workspace integration actually needs code.

The stack is boring on purpose. The outcome isn't: a case management platform that fits the council's existing Workspace licences, needs no specialist CRM estate to maintain, and gets opened by officers every day.

Building production council systems at this size is also what led us to write [The AppSheet Playbook](/blog/the-appsheet-playbook) and build [Atlas](/projects/atlas-appsheet-governance-toolkit), our static analysis and governance toolkit for AppSheet.
