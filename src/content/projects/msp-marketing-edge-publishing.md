---
title: "How We Turned a Spreadsheet Nightmare Into a Publishing Engine"
description: "A multi-tenant social content operations platform for MSP Marketing Edge — centralised editorial workflows, per-client customisation, timezone-aware RSS publishing, and automated exports."
client: "MSP Marketing Edge"
stack:
  - .NET 6 (ASP.NET Core)
  - Entity Framework Core
  - SQL Server
  - Vue 3
  - Hangfire
  - Azure Service Bus
  - OpenXML / ClosedXML
pubDate: 2025-11-12
featured: true
---

Marketing operations for multi-client agencies often starts as a spreadsheet and ends as a liability. Version confusion, copy-paste errors, regional spelling drift between UK and US clients, and a publishing calendar that only one person understands.

MSP Marketing Edge supplies ready-to-use marketing content to hundreds of managed service providers across the UK, US, and beyond. Delivering weekly social posts and blog promotions across that many independent businesses by hand doesn't scale — and if every client posts the exact same text at 9am on Monday, everyone looks like a bot.

## What we built

We built a **role-based social content operations platform** in **.NET 6**, **Entity Framework Core**, **SQL Server**, and **Vue 3**, embedded into the existing `.mspmarketingedge.com` member portal.

It splits the job in two: a central editorial team authors and signs off master content once, and each subscribed MSP customises, schedules, and publishes it through their own workspace without ever touching the master copy.

## Roles and editorial workflow

The platform runs on three explicit roles — **Administrator**, **Editor**, and **Client** — backed by live subscription checks against MSP Marketing Edge's Keap licence endpoint.

- **Editors** author the weekly master calendar (`SocialPost`) and blog excerpts (`BlogExcerpt`) in separate `en-GB` and `en-US` language variants. Each week and language variant carries a four-step editorial sign-off checklist (`WorkflowStep` and `WorkflowLog`) so nothing reaches clients half-finished.
- **Clients** get a Vue 3 dashboard showing their regional content for the week. They can rewrite copy into their own voice, drag and drop posts onto different days (`vuedraggable`), and lock the posts they want scheduled.
- **Administrators** manage accounts and roles, and have role-gated access to the Hangfire `/jobs` dashboard for monitoring background queues.

## Per-client customisation without forking the process

Master posts stay immutable to clients. The moment an MSP edits, reorders, or locks a post, the platform writes a client-specific copy (`CustomSocialPost`) tied to their account.

Each client also controls how their schedule behaves:

- **Publishing windows and anti-clumping:** Clients set their own timezone and a daily publishing window (for example, 08:00 to 17:00). Rather than firing every client's post on the hour, the platform generates a staggered publish time inside their window so subscribers aren't flooding LinkedIn with identical posts at the same minute.
- **Blog substitution:** Clients who enable blog content (`EnableBlogContent`) automatically have their scheduled blog promotion swap in for that day's standard social post, avoiding double-posting on the same day.

## Two publishing paths: live RSS and bulk exports

Different MSPs run different social schedulers, so we supported both hands-off automation and manual bulk upload from the same calendar.

### Timezone-aware RSS syndication

When a client locks their week and clicks **Publish to RSS**, `RssService` converts each post's local scheduled time into UTC using the client's configured `TimeZoneInfo` and queues `RssItem` records (removing any items for posts that were unlocked).

A **Hangfire** recurring job (`PublishRssItemJob`) runs every five minutes — with concurrency locking and automatic retries — to mark due items as published, while a 30-minute cleanup job keeps old queue rows tidy. External schedulers such as **Publer** and **Hootsuite** pull per-client, per-channel RSS feeds (`LinkedIn`, `Facebook`, `Twitter`) over a rolling 21-day window.

### Multi-platform CSV and Word exports

For teams who prefer direct upload or offline client approval, `ExportService` and `DocumentService` generate channel-specific CSV files formatted for **Hootsuite**, **Publer**, and **Buffer** alongside formatted **Word (`.docx`)** packs built with OpenXML — named with UK or US week-commencing dates and zipped for a single download.

## Decoupled blog ingestion with Azure Service Bus

Client blog articles originate outside the social tool. Rather than coupling the two systems with brittle synchronous webhooks, external blog publications land as JSON messages on an **Azure Service Bus** queue.

Every 20 minutes, a Hangfire job (`ProcessBlogMessagesJob`) pulls a batch via `ServiceBusManager`, stores each `BlogPost` against the matching client account, completes valid messages, and routes malformed or unprocessable payloads to the **dead-letter queue** so one bad message never stalls the rest of the batch.

## Built to operate, not just demo

A publishing engine has to stay boring in production. We backed the core logic with a unit and component test suite (`MSP.Social.Test`) covering date and week-number calculations, social post mapping, Word document generation, RSS syndication, Service Bus blog ingestion, and user onboarding — plus dedicated staging jobs to pull production content into staging without manual database restores, and an Azure Pipelines CI build that compiles both the Webpack/Vue 3 frontend and the .NET 6 backend in one pass.

## Outcome

A publishing engine the team can own, and a self-serve tool their MSP subscribers can run in minutes a week.

The spreadsheet didn't need more columns. It needed a product.
