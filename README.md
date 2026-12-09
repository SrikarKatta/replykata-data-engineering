# ReplyKata | Event-Driven Engagement Data Platform

An engineering case study of a working creator engagement automation application. This public repository documents the architecture; production source code and customer data remain private.

## Business problem
Creators receive repetitive resource requests in Instagram comments. Manual handling is difficult to scale and makes delivery outcomes hard to track.

## Engineering solution
ReplyKata ingests Instagram comment events through Meta webhooks, validates and normalizes incoming data, evaluates keyword rules, protects against duplicate processing, and records delivery attempts in a relational store.

```mermaid
flowchart TD
    A[Instagram comment events] --> B[Signed webhook validation]
    B --> C[Event normalization]
    C --> D[Keyword matching and duplicate protection]
    C --> E[(PostgreSQL event records)]
    D --> F[Meta private reply API]
    F --> G[(Delivery attempts)]
    G --> H[Operational dashboard]
```

## Implemented capabilities

| Area | Implementation |
| --- | --- |
| Data ingestion | Meta APIs and signed webhook validation |
| Transformation | Comment normalization and Unicode-aware keyword matching |
| Reliability | Duplicate protection and persistent delivery records |
| Data modeling | Creator workspaces, media, automation rules, webhook events and delivery attempts |
| Observability | Typed activity feed for successful and failed delivery attempts |
| Security | Authentication, workspace isolation and encrypted token storage |

**Stack:** TypeScript, Next.js, React, Supabase/PostgreSQL, REST APIs, Webhooks, Vitest.

## Impact
- Integrated a creator content library containing 89 reels and posts at the time documented.
- Automated keyword-triggered private reply workflows with delivery tracking.
- Enabled operational visibility into engagement automation without relying on manual tracking alone.

The content-library count is an implementation milestone, not a count of automated deliveries. Time savings and conversion improvements have not yet been quantified.

## Proposed data and AI enhancements
Incremental ingestion into a lakehouse, curated engagement metrics, data quality monitoring, and AI-assisted intent classification. These are roadmap items, not existing capabilities.

## Privacy
This is a documentation-only case study. No production code, credentials, customer identifiers, or real event payloads are included.

[GitHub profile](https://github.com/SrikarKatta) · [LinkedIn](https://www.linkedin.com/in/srikarkatta/)
