# PRD — Managed Property Services Concierge v1.0
Date: 2026-12-14 | Status: Proposed, pending owner approval | Pilot: Burnaby roofing
Product owner: KlickSmartAI. Implementation agent: Claude Code; orchestration: Hermes.

## 1. Objective and product decision
Extend the existing Roof Leak Repairs Burnaby proof of concept into a shared, multi-tenant managed customer intake and referral service. Contractors retain their existing websites and numbers; website rebuilding is optional, not a dependency. The directory is a demand acquisition channel, not the product itself. Deliver value through contractor-owned inbound calls even before organic directory traffic matures.

## 2. Users and jobs to be done
- Homeowner/property manager: find relevant assistance, communicate urgency and receive a clear callback status without repeating information.
- Contractor owner: capture missed/after-hours calls, qualify work, receive structured inquiries and reduce administrative effort.
- KlickSmartAI operator: onboard contractors, monitor dispatch and exceptions, attribute revenue and maintain service quality.
- Hermes: coordinate bounded tasks and report outcomes, with human approvals for commercial commitments.

## 3. Scope and boundaries
P0: existing intake compatibility, private contractor registry, verified service coverage, dedicated inbound route per contractor, shared directory intake, consent, human escalation, tenant isolation, lead lifecycle, operator dashboard, usage metering and manual billing reconciliation.
P1: public directory profiles, secure claim workflow, contractor dashboard, appointment requests, follow-up, subscription integration, approved outreach.
P2: cross-service referrals, agent-native MCP, content distribution and additional verticals (gutters, drainage, restoration, plumbing, HVAC, strata). No separate websites per contractor required.
Out of scope: visual redesign in this PRD, autonomous repair diagnosis, guaranteed dispatch, payments on behalf of homeowners, automated financing/insurance solicitation, unapproved outbound campaigns.

## 4. Existing assets and dependencies
Public repository is a curated portfolio, not the production source. Inspect the private Website Factory upstream, current Astro routes, intake server, Vapi configuration, Supabase migrations, Cloudflare configuration and Mission Control before choosing implementation paths. Preserve live URLs and existing intake contract. Reuse Atomic CRM where feasible, not a second CRM. Integrations: GMB Master Assistant, Boring Marketer, LeadSniperAI, Salesbird, Postiz, Billr/Stripe, Hermes. Treat all integrations as unverified until tested; use adapters and mocks.

## 5. Functional requirements
| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-01 | Private contractor import | Idempotent dry-run and import by canonical source identity; report duplicates, missing fields and non-contractor classifications; no automatic publishing. |
| FR-02 | Onboarding | Operator records approved services, areas, hours, callback SLA, business number, credential evidence, subscription and availability; contractor approves configuration. |
| FR-03 | Dedicated intake | Existing business number can forward missed calls to a tenant-specific destination; verified inbound routing determines tenant server-side, never caller-supplied tenant ID. |
| FR-04 | Shared intake | Homeowner supplies minimum necessary contact, location, issue, urgency, preferred callback; disclose AI and referral operator; obtain explicit sharing consent before forwarding. |
| FR-05 | Matching | Filter by approved service, geography, availability, eligibility and capacity; deterministic ordering with auditable rationale; no matches routes to operator. |
| FR-06 | Dispatch | Create one offer at a time by default; acceptance/decline/expiry recorded; retry safely; no promise of arrival until contractor confirms. |
| FR-07 | CRM | Lead state: received, qualified, awaiting_consent, offered, accepted, callback_requested, booked, completed, closed or escalated. Record event history and source attribution; booking requires confirmation. |
| FR-08 | Escalation | Electrical/water or structural danger prompts safe emergency guidance and human escalation; AI must not instruct hazardous DIY or diagnose. Fallback on provider outage. |
| FR-09 | Directory | Publish only approved factual profiles and service coverage; claim identity verified by operator; correction/removal mechanism; disclose sponsored placement. |
| FR-10 | Sales intelligence | Private audit snapshots, evidence, rubric versions, battlecards and outreach consent/status; never publish sales scores as workmanship rankings. |
| FR-11 | Billing | Meter calls/messages and accepted referrals with idempotent event keys; reconcile against Billr/Stripe; operator approves pricing and adjustments; no double billing. |
| FR-12 | Reporting | Tenant sees only own leads, response times, outcomes and usage; operator sees authorized aggregate and exception queue. |

## 6. Data model (logical, adapt after discovery)
contractors; tenants; tenant_memberships; service_types; contractor_services; service_areas; credential_checks; listing_claims; directory_profiles; source_identities; audit_snapshots (rubric_version, observed_at, evidence); sales_battlecards; intake_channels; leads; consent_events; dispatch_offers; lead_events; appointments; usage_events; subscriptions; billing_reconciliation; integration_outbox.
Separate marketplace intake from tenant-owned inbound leads. Dedicated contractor calls must never be redistributed without explicit authorization and customer consent. Marketplace leads remain operator-controlled until a permitted assignment. Use stable internal IDs; source identifiers are not authorization credentials. Private data remains in access-controlled storage; no real data in public git.

## 7. API and integration contracts
Proposed logical interfaces, not verified existing endpoints:
- intake.create: source_event_id, channel, contact, issue, location, consent; returns lead_id/status.
- coverage.check: service/location; returns coverage and separately confirmed availability.
- dispatch.offer / accept / decline: authorized actors, offer_id, idempotency key.
- lead.status: authorized tenant or operator; limited fields.
- usage.record: provider event ID, units, cost reference.
Validate schemas; authenticate webhooks/signatures; replay protection; rate limits; bounded retries and dead-letter queue; no PII in routine logs. Use transactional outbox for CRM/notification sync. MCP later exposes coverage check and consent-confirmed callback request only.

## 8. Security, privacy and operations
Server-side authorization and tenant-scoped RLS on every applicable table; deny by default. Service credentials server-only; separate dev/staging/prod. Encryption, retention/deletion policy, audit logs, backups and recovery drill. Obtain applicable call recording/transcription consent; review BC privacy and Canadian anti-spam requirements before launch. Verify data sourcing/publication rights, particularly Google-derived fields; do not republish restricted data or raw dossiers. Do not assume emergency availability, insurance or workmanship from audits. Human approval for contractor eligibility, pricing, outreach and production deployment. No unsolicited cross-service sharing.

## 9. Commercial pilot (proposed, not committed)
Founding offer CAD 299 setup + 199/month; standard target 299/month. Define included minutes/messages, overages, support scope, referral acceptance/refund rules before launch. Optional website services remain separate. Ten founding partners would generate CAD 4,980 initial gross receipts if all pay setup and first month; not a forecast. Track onboarding cost, provider cost, gross margin, churn and accepted referral revenue separately.

## 10. Success criteria
Pilot targets: 30 existing candidate records staged privately, 17 existing battlecards linked where lawful, 5 verified dispatch partners, first 5 paying contractors; stretch 10 paid founding partners. Instrument intake completion, missed-call capture, qualified lead count, callback time, offer acceptance, booked jobs, subscription revenue, cost per intake and margin. Establish baseline before claiming uplift. Technical release gates: zero cross-tenant access in negative tests; zero duplicate dispatch/billing in replay tests; no dispatch without consent and eligibility; successful fallback and reconciliation tests. No guarantee of lead volume.

## 11. Delivery sequence for Claude Code
1. Read README and upstream repository instructions; inventory real files, routes, migrations, tests and deployment boundaries. Produce gap report and proposed file map, confirm source access. Stop before production changes.
2. Build staging-only data model and import validator with synthetic fixtures; migration rollback and RLS tests. Real seed CSV supplied privately by operator, never committed.
3. Implement intake adapter and tenant routing; preserve existing payloads; test forwarded and marketplace calls, consent and escalation.
4. Implement dispatch state machine, outbox, operator queue and CRM synchronization; use mocks before live credentials.
5. Implement public listing projection and claim flow; publish only approved fields. Visual design deferred to separate approved brief.
6. Add usage ledger, reporting and billing adapter; reconcile test events; operator approves live pricing.
7. Run end-to-end tests, security checks, backup/rollback and staging smoke tests; submit separate PRs with evidence, migration notes and known gaps. No auto-merge or production deploy.

## 12. Required test matrix
Existing intake regression; two-tenant isolation (read/write/export); invalid webhook; duplicate event; concurrent offer acceptance; consent denied/revoked; unknown service area; no eligible contractor; unavailable provider; callback timeout; unverified claim; private field exclusion; duplicate import; billing replay; stale credential; rollback. Test using synthetic data only.

## 13. Source provenance and unresolved decisions
Internal planning draws on two Google Score Dossiers (10 and 20 candidate records) and a 17-card before/after sales intelligence report dated Dec 13–14, 2026. Scores use different rubrics; preserve independently. Screenshots are referenced but not guaranteed available. Recheck technical and ad signals; do not infer paid traffic destinations. Public repository contains no source datasets or prospect identifiers.
Open: actual upstream branch and environment, call forwarding mechanics per carrier, tenant auth approach, exact SLA/usage costs, referral agreement, data retention, Google data rights, directory publishing policy, visual design, and production owner approval. Resolve during discovery; no assumption is a deployment authorization.

## 14. Definition of done
Approved scope, tested staging implementation, documented operations and rollback, verified contractor onboarding and consent, isolated data, measurable pilot economics, human-approved launch. Public portfolio documentation is not itself a deployable implementation.
