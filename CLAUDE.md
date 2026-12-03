# CLAUDE.md

Guidance for Claude Code (and anyone else) working in this repository.

## What this is

An **educational AppSec lab**: a copy of the store-app `main` branch at
`e96f4a950e4250c99abeb208d03a4c633e5486da`, published with a fresh history. The application is a
small furniture shop: .NET 10 services behind a YARP API gateway, a React 19 + TypeScript SPA,
PostgreSQL per service, RabbitMQ with MassTransit and a transactional outbox/inbox, OpenTelemetry
everywhere. It is never deployed; branches `vuln/*` hold intentional vulnerabilities.

| Part | Where |
|------|-------|
| Gateway (the only public entry point: routing, JWT validation, policies, rate limits, security headers) | `Gateway/APIGateway` |
| Identity (accounts, 15-minute access tokens, rotating refresh tokens in an httpOnly cookie, demo accounts) | `Services/IdentityService` |
| Catalogue, stock, search | `Services/ProductService` |
| Cart | `Services/CartService` |
| Orders (checkout with idempotency keys, order saga, signed payment webhooks, admin live feed over SignalR) | `Services/OrderService` |
| Payments (simulated card provider, HMAC-signed webhooks) | `Services/PaymentService` |
| Reviews (moderation, demo-session sandbox) | `Services/ReviewService` |
| Content (makers, collections, journal) | `Services/ContentService` |
| Audit trail and purchase funnel | `Services/AuditLogService` |
| Notifications (e-mails, no database) | `Services/NotificationService` |
| UI (SPA, admin panel) | `UI/store-app.UI` |
| Shared contracts and building blocks (auth, problem details, messaging, health, telemetry) | `Shared/` |
| Tests | `Tests/Unit`, `Tests/Integration` (Testcontainers), `UI/store-app.UI/e2e` (Playwright) |
| Infrastructure as code (reference only, never applied from this copy) | `infra/bicep` |

The picture and the reasoning are in `docs/architecture.md`, the decisions in `docs/adr`. Key trust
rules from there: only the gateway and the UI are reachable from outside; service-to-service calls
carry an internal API key, not the user's token; the order service believes only signed payment
webhooks; roles are token claims (`user`, `demo-admin`, `true-admin`), enforced by the gateway
policies (`User`, `Admin`) and by finer policies in the services (`AdminWrite`).

## Commands

```bash
# backend: build (warnings are errors), format, tests
dotnet build Store.Microservices.slnx
dotnet format --verify-no-changes
dotnet test Tests/Unit
dotnet test Tests/Integration            # needs Docker (Testcontainers)

# OpenAPI documents match the code
pwsh Scripts/Export-OpenApi.ps1 -Check

# UI (in UI/store-app.UI)
npm ci
npm run dev                              # Vite dev server
npm run lint && npx tsc -b && npm test   # lint, types, Vitest
npm run build                            # tsc -b && vite build
npm run api:check                        # generated API types match the documents
npm run e2e                              # Playwright, against a running stack

# whole stack locally (fresh random secrets in .env first)
Scripts/new-env.sh
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build

# secrets scan
gitleaks git . --config .gitleaks.toml
gitleaks dir . --config .gitleaks.toml
```

With the dev override the shop is on <http://localhost:8081>, the gateway on 5000, the Aspire
dashboard on <http://localhost:18888> and Mailpit on <http://localhost:8025>. Details:
`docs/DOCKER_COMPOSE.md`. Conventions (API shape, configuration, migrations, code style, commit
messages) are at the end of `README.md`.

## Zasady labu

1. **Plan before a change.** Describe what will change, where and why, and wait for approval
   before editing anything.
2. **Vulnerabilities only on `vuln/NN` branches**, one branch per module from
   `docs/modules/README.md` (`NN` = the module number), and only in the module that was named.
   `main` stays the secure baseline; nothing vulnerable is merged into it.
3. **Every fix comes with a regression test** that fails on the vulnerable code and passes on the
   fix, and with a check that runs in CI (a test, a lint or scanner rule, a gate), so the hole
   cannot come back unnoticed.
4. **Classify every change**: the OWASP Top 10:2025 category, the CWE and the ASVS 5.0 chapter
   (with the requirement where it applies). Put them in the commit body, the module notes and the
   threat model (`security/threat-model.md`).
5. **Everything stays local.** The stack runs only on this machine; nothing is deployed, exposed to
   the internet or pointed at real accounts or services, and no real secret ever enters the repo.
