# Roof Leak Repairs Burnaby

Public engineering portfolio and proof of work by Dennis Eng, KlickSmartAI.

**Live project:** https://roofleakrepairs-burnaby.ca/

## Business problem

Urgent roofing inquiries can arrive outside business hours. This project explores a local service discovery and intake system that captures qualified requests and supports contractor referral and human follow-up.

## Engineering scope

- Astro-based local service microsite: SEO, answer-engine and generative-engine optimization, structured content and sitemaps.
- Voice AI emergency intake using Vapi, with structured caller information and escalation.
- Lead ingestion and validation, Supabase persistence, notification and reconciliation workflows.
- Cloudflare deployment and intake connectivity.
- Operational monitoring and an initial Mission Control implementation.

## Architecture

```mermaid
flowchart TD
  A[Homeowner or property manager] --> B[Astro website]
  A --> C[Voice AI intake]
  B --> D[Lead intake service]
  C --> D
  D --> E[(Lead database)]
  E --> F[Operations dashboard]
  D --> G[Human follow-up]
  H[Future agent-native MCP] -.-> D
```

## Delivery status

| Capability | Status |
| --- | --- |
| Microsite and structured content | Implemented in upstream project |
| Lead intake server and validation tests | Present in upstream source |
| Voice intake and database ingestion | Previously reported tested |
| Monitoring and initial Mission Control | Present in upstream source |
| Atomic CRM dashboard, contractor dispatch and MCP | Planned / further development |

The public repository is a curated portfolio, not yet a standalone deployable copy. Production availability and the latest deployment revision have not been independently verified for this publication.

## Engineering practices

Modular services, structured intake, explicit referral consent, human escalation, environment-based configuration, operational reconciliation and separation of public documentation from production secrets.

## Source provenance

The initial implementation was developed in the private KlickSmartAI Website Factory repository. The inspected source snapshot is commit `f898a6ec929776667ddc1f5ed9298a0e74d9e2d1` on the microsite-factory-v4 development branch (December 4, 2026 Pacific time). Selected source examples will be published only after review.

## Privacy and security

No production credentials, caller transcripts, customer records or private operational configuration belong in this repository. Public examples use synthetic data. This project is a referral/intake demonstration, not a guarantee of contractor availability.

## Author

Dennis Eng — KlickSmartAI | Applied AI, business systems integration and GTM engineering.
