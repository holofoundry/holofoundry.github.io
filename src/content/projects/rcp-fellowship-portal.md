---
title: "When Several People Have to Agree Before Anyone Gets In: The RCP Fellowship Portal"
description: "Building a multi-party workflow application for one of medicine's oldest institutions — and learning that process complexity doesn't care about your tech stack."
client: "Royal College of Physicians"
stack:
  - Umbraco 8
  - ASP.NET MVC 5
  - .NET Framework 4.7.2
  - Vue 2
  - Dynamics 365 (SOAP)
  - OpenID Connect
  - PayPal SDK
pubDate: 2026-03-16
featured: true
---

Becoming a Fellow of the Royal College of Physicians isn't a form you fill in. It's a process.

There's a candidate. A proposer. A sponsor. Endorsers, including a College Tutor. Graders — often several per candidate. And somewhere at the end of it all, an election, a ceremony date, and an acceptance fee. Every one of those people has something to do. Every one of those actions has to happen in the right order.

## The brief vs the reality

The brief was deceptively simple: build a Fellowship portal on Umbraco 8 so clinicians can apply, endorse, grade, and accept Fellowship online, backed by the College's Dynamics 365 estate.

What we actually built was a **multi-party state machine dressed in a CMS**, orchestrating four Dynamics 365 SOAP services, an OpenID Connect identity bridge, an internal payment transaction API, and PayPal — with a different view and permission set for every role that touched it.

## Two proposal journeys, one state machine

A Fellowship proposal can start in two ways, and the handoffs work in opposite directions:

- **Proposed by a Fellow:** An existing Fellow opens a proposal (`New`), looks up or enters the candidate, and submits (`FirstSubmission`). The record passes to the candidate to add their supporting details (`SecondSubmission`), then returns to the Proposer for final review and `FinalSubmission`.
- **Self-proposed by a candidate:** The candidate starts their own application (`New` → `FirstSubmission`), hands it to their Sponsor to add supporting commentary (`SecondSubmission`), and then takes it back for final review and `FinalSubmission`.

Underneath both journeys sit four stages (`New`, `FirstSubmission`, `SecondSubmission`, `FinalSubmission`) and four statuses (`PartCompleted`, `Submitted`, `Accepted`, `Rejected`), mapped onto Dynamics 365's raw integer option-set codes.

If you scatter field-locking logic across Razor views for a workflow like this, you end up with subtle bugs where a proposer can overwrite a candidate's section, or a page refresh after final submission posts stale data back to CRM. Instead, we centralised all read-only rules in a single method (`FormHelperService.ConfirmReadOnlyStates`) that takes the proposal's journey type, stage, status, and contact state and outputs 13 explicit UI flags (`ReadOnlyStatesVM`) covering candidate search, save buttons, endorser fields, and proposer sections. Final submission also guards against browser-refresh double posts so CRM isn't updated twice.

## Different faces for every role

Proposals are only the first half of the process. Once an application is in flight, the portal splits into role-specific worklists and forms:

- **Proposers and Sponsors** track draft and submitted proposals, pick up handoffs, and complete final review.
- **Endorsers and College Tutors** get separate worklists and dedicated endorsement forms writing directly back to the proposal in CRM.
- **Graders** review assigned candidates in paged batches (split between open assignments and gradings completed within the last 12 months), scoring Section A and Section B with written comments and explicit abstain flags where there is a conflict or gap.
- **Elected candidates** see the Fellowship Acceptance journey unlock on their home dashboard once CRM flags them as elected — letting them choose an upcoming ceremony date and pay their acceptance fee.

On the frontend, we didn't force an SPA where Umbraco already did the job. Razor views render the CMS-managed copy and multi-stage forms, while five **Vue 2** components (bundled with Webpack 5 and transpiled for IE 11, because NHS hospital desktops are what they are) power the searchable, async-loaded role tables (`proposalsList`, `sponsorList`, `endorserList`, `collegeTutorList`, and `gradingList`).

## Identity without stale CRM state

Clinicians sign in through the College's OpenID Connect provider, not a separate portal password.

The catch with bridging OpenID Connect into Umbraco Members is that membership status changes over time — a Member becomes a Fellow, or a grade updates in CRM. On every `ExternalLoginCallback`, our `OpenIdService` reads the RCP claims (`crm_user_id`, `rcp_user_id`, `rcp_code`), creates the Umbraco Member if it's their first visit, and pulls fresh `MembershipStatus` and `MemberGrade` values straight from Dynamics 365 so the portal's access checks never drift out of sync with the College's source of truth.

## Integration honesty: four SOAP services and a payment flow

Dynamics 365 sat at the centre of the RCP's data world, and it spoke SOAP. Not GraphQL. Not REST. SOAP.

Rather than letting generated WCF proxy types leak through controllers and views, we wrapped all four services behind thin session interfaces with token handling, structured logging, and `ServiceResult` wrappers, backed by a dedicated mapping layer (`ModelMappingHelperService`):

1. **CRM Portal Service** — proposals, candidates, endorsements, and fellowship grades.
2. **Integration Service** — live contact lookups, profile updates, and CRM option sets (titles, career grades, counties, countries).
3. **Event Service** — fetching upcoming Fellowship ceremony dates by event type.
4. **Transaction Service** — creating CRM debit transactions, line items, and online payment references, then confirming settlement.

Acceptance fee payment had to keep three systems agreeing with each other. When an elected candidate starts checkout, `PaymentHelperService` creates (or reuses) a CRM transaction and online payment reference, logs the pending transaction against the RCP's internal Payment Transaction Service, and hands off to PayPal. On approval, `/api/Payment/Approved` confirms the online payment in Dynamics 365, updates the payment service with the PayPal order ID and capture payload, flips the candidate's payment status to paid, and redirects to confirmation — with a matching error path if PayPal cancels or fails.

We also maintained a separate `IntegrationTests` project covering all four SOAP services (`PortalServiceTests`, `IntegrationServiceTests`, `EventServiceTests`, and `TransactionServiceTests`) so contract regressions could be caught without clicking through seven roles in a browser.

## What mattered

Seven roles. Two proposal journeys. Four SOAP services. One source of truth for workflow state.

The RCP Fellowship Portal isn't a CMS site with a couple of forms attached. It's a coordination layer for a core institutional process. If it goes wrong, it doesn't just inconvenience someone — it holds up a clinician's professional recognition.

Building it properly meant keeping the architecture boring in the right ways: feature-sliced MVC controllers, centralised state rules, clean mapping layers between CRM and the UI, uSync and config transforms for repeatable deployments, and honest boundaries around legacy integrations.
