# Threat model

Template. Keep it next to the code: update it with every lab module that changes a data flow, a
trust boundary or a control. Base: `docs/architecture.md`.

| | |
|-|-|
| Version / date | |
| Author | |
| Source commit | |
| Reviewed modules | |

## 1. Scope

- **In scope:** _(components, flows, roles, data - for example checkout, payments, sessions)_
- **Out of scope:** _(and why)_
- **Assets:** _(what must be protected: accounts and sessions, orders and prices, payment results,
  personal data, the audit trail, secrets)_
- **Actors:** visitor, `user`, `demo-admin`, `true-admin`, an external attacker, a compromised
  internal service
- **Assumptions:** _(for example: TLS terminated at the ingress, internal ingress unreachable from
  outside, secrets only from the environment)_

## 2. Data flow diagram

Starting sketch from the architecture document; refine it per module.

```mermaid
flowchart LR
  user([Browser]) -->|HTTPS| ui[UI - nginx, same-origin /api]
  ui -->|/api| gw[Gateway - YARP]
  subgraph internal[Trust boundary: internal network]
    gw --> svc[Services: Identity, Catalogue, Cart, Orders,<br/>Payments, Reviews, Content, Audit]
    svc --> db[(PostgreSQL - one database per service)]
    svc <--> mq[(RabbitMQ - outbox / inbox)]
    pay[Payments] -.->|HMAC-signed webhooks| ord[Orders]
  end
  svc -.->|OTLP| otel[(Telemetry)]
```

## 3. Trust boundaries

| ID | Boundary | Crossing | What is trusted on the other side | Control |
|----|----------|----------|-----------------------------------|---------|
| TB1 | Internet → UI / gateway | HTTPS requests | nothing | |
| TB2 | Gateway → services | forwarded requests with the user's token | | |
| TB3 | Service → service | typed HTTP clients with the internal API key | | |
| TB4 | Service ↔ broker | events through the outbox / inbox | | |
| TB5 | Payment service → order service | signed webhooks | | |
| TB6 | Service → database | | | |

## 4. STRIDE

| ID | Element / flow | STRIDE | Threat | Existing control | Risk (L/M/H) | OWASP Top 10:2025 | CWE | ASVS 5.0 | Module / status |
|----|----------------|--------|--------|------------------|--------------|-------------------|-----|----------|-----------------|
| T1 | | Spoofing | | | | | | | |
| T2 | | Tampering | | | | | | | |
| T3 | | Repudiation | | | | | | | |
| T4 | | Information disclosure | | | | | | | |
| T5 | | Denial of service | | | | | | | |
| T6 | | Elevation of privilege | | | | | | | |
