# B2B Order Management

[![CI](https://github.com/antoinexu/b2b-order-management/actions/workflows/ci.yml/badge.svg)](https://github.com/antoinexu/b2b-order-management/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A full-stack, multi-tenant B2B order management app: customer management, product catalog, quotes with a full
approval lifecycle, quote-to-order conversion, order fulfillment tracking and role-based access control.

**API:** TypeScript · Node.js · Express 5 · PostgreSQL · Drizzle ORM · Zod · JWT · OpenAPI 3 · Vitest · Docker<br>
**Web:** React 19 · Vite · TanStack Query · React Router · Tailwind CSS · shadcn/ui · Playwright

![Dashboard](docs/screenshots/dashboard.png)

| Quote editor with live pricing | Order detail with status history |
| --- | --- |
| ![Quote editor](docs/screenshots/quote-editor.png) | ![Order detail](docs/screenshots/order-detail.png) |

## Try it in 30 seconds

No database or Docker needed, only Node.js 22 or later. The API runs on an in-memory Postgres with demo data:

```bash
npm install && npm --prefix web install
npm run dev:memory          # API on :3000 with demo data (in-memory, reset on restart)
npm --prefix web run dev    # web app on http://localhost:5173
```

Sign in with one click as **Admin**, **Manager**, **Sales** or **Viewer** to see how the UI adapts to each role.

## Features

- **Multi-tenancy:** each organization's data is fully isolated; cross-tenant access returns `404`.
- **Authentication:** register an organization, log in with email/password (scrypt hashes), JWT bearer tokens.
  Users can change their password; doing so revokes every previously issued token (per-user token version).
- **Team invitations & password reset by email:** admins invite teammates by email, and each invitee chooses their
  own password through a single-use link (valid for 7 days). Forgotten passwords are reset through a single-use link
  (valid for 60 minutes) that also signs out every other session. Only SHA-256 hashes of link tokens are stored.
- **RBAC:** four roles with a permission matrix. Role changes and user removal take effect immediately, without waiting
  for the token to expire.
- **Customers & products:** CRUD, search, pagination, per-tenant unique SKUs.
- **Quotes:** draft → sent → accepted / rejected / expired, line-item discounts, tax, sequential numbers (`Q-000001`).
  A sent quote expires after its `validUntil` date in the organization's time zone, and every status change is
  recorded with who made it and when.
- **Emailing quotes & online acceptance:** sales email a quote with its PDF attached and a link to review it. The
  customer accepts (signing with their name) or declines online, without an account, and the salesperson is notified
  by email. Every email is recorded with a snapshot of exactly what was sent.
- **Quote PDFs:** any quote downloads as a multi-page A4 PDF with billing details, line items, totals and payment
  terms; drafts, expired and rejected quotes carry a watermark. PDFs are generated on the server with pdfkit, with no
  headless browser.
- **Orders:** created directly or converted from an accepted quote (at most once per quote), with lifecycle
  pending → confirmed → shipped → delivered (or cancelled) and a full status history.
- **Discount limit:** sales reps can take at most a configurable share off catalog prices (20% by default), can only
  add catalog lines and can only price in the organization's base currency. Managers and admins can set any price.
- **Currencies:** any currency with two decimal places (USD, EUR, GBP, CNY, …), with exact integer totals.
- **API contract:** OpenAPI 3 with Swagger UI, generated from the same Zod schemas that validate requests.
- **Tests:** unit and integration tests run on PGlite (an in-process Postgres engine), so no Docker is needed.
  Concurrency tests run against a real Postgres server in CI.

### Web app

- **End-to-end type safety:** request and response types are generated from the API's OpenAPI document
  (`openapi-typescript` + `openapi-fetch`). CI fails if the generated types drift from the contract, so a backend change
  that breaks the frontend fails CI instead of production.
- **Role-aware UI:** navigation, buttons and routes adapt to the signed-in user's permissions from `/auth/me`.
  The API still enforces every permission; the UI only hides what the user can't do.
- **Quote editor:** catalog or custom lines, discounts and tax with a live total preview. The preview uses the same
  integer math as the server, so the totals on screen match what is saved.
- **Order fulfillment:** only valid next statuses are offered, with notes (e.g. tracking numbers) and a status timeline.
- **Production details:** loading skeletons, empty and error states, URL-synced filters, route-level code splitting,
  responsive layout, accessible labels, and automatic sign-out when a token expires or is revoked.
- **Playwright end-to-end tests:** a sales rep quotes, sends, accepts and converts; a manager confirms and ships;
  viewers are read-only; a new tenant starts empty and isolated. Tests run against the real API and database engine.

## Quick start

### With Docker (API + PostgreSQL)

Copy `.env.example` to `.env` and replace `JWT_SECRET` with a unique random secret of at least 32 characters.
Generate one with `openssl rand -hex 48`, or the Node command in `.env.example`.
Compose requires the variable; the production API also rejects the repository's example secrets.

```bash
docker compose up --build
```

- API: http://localhost:3000/api/v1
- Swagger UI: http://localhost:3000/docs
- Health: http://localhost:3000/health

Database migrations run automatically on startup.

### Local development

Requires Node.js 22 or later.

```bash
npm install
cp .env.example .env          # then point DATABASE_URL at a Postgres instance
docker compose up -d db       # or use any local PostgreSQL
npm run dev                   # http://localhost:3000, auto-reload
npm run db:seed               # optional demo data
```

Local commands load `.env` automatically; variables already set in the shell or container take priority.

In development, emails (invitations, password resets) are not sent: they are printed to the API log, links included
(`MAIL_TRANSPORT=log`). To send real email, set `RESEND_API_KEY` from [Resend](https://resend.com) and `MAIL_FROM`
to a sender on a domain verified there.

Demo users created by the seed script (password `Password123!`):
`admin@acme.example`, `manager@acme.example`, `sales@acme.example`, `viewer@acme.example`.

## Deployment

The API is ready to deploy to [Render](https://render.com) (Docker web service) with a [Neon](https://neon.tech)
serverless Postgres database, both of which have free tiers.

1. Create a Neon project and copy its connection string.
2. In Render, choose **New → Blueprint** and select this repository. [`render.yaml`](render.yaml) defines the service.
3. Paste the Neon connection string as `DATABASE_URL`. Render generates `JWT_SECRET` automatically.
4. Optional, for invitations and password resets: set `RESEND_API_KEY`, `MAIL_FROM` (a sender on a domain verified
   in Resend) and `APP_URL` (the web app's public URL, which emailed links point to). Without them, the API runs with
   email disabled: admins add teammates with an initial password instead, and password reset is unavailable.

Migrations run on startup. Once connected, Render redeploys after CI passes on `main`. On the free plan the instance
sleeps when idle, so the first request after a while can take about a minute. To host the web app as well, build `web/`
with `VITE_API_URL` set to the API's URL and add the web origin to `CORS_ORIGIN`.

## Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Start the API with auto-reload |
| `npm test` | Run the full test suite |
| `npm run typecheck` | Type-check without emitting |
| `npm run build` / `npm start` | Compile to `dist/` and run it |
| `npm run db:generate` | Generate a SQL migration after editing `src/db/schema.ts` |
| `npm run db:seed` | Insert demo data |
| `npm run openapi:export` | Write the API contract to `docs/openapi.json` |
| `npm run dev:memory` | Run the API on an in-memory database with demo data |

Frontend (`web/`):

| Script | Description |
| --- | --- |
| `npm run dev` | Start the web app on :5173 (proxies `/api` to :3000) |
| `npm run gen:api` | Regenerate typed API client types from `../docs/openapi.json` |
| `npm test` | Unit tests |
| `npm run e2e` | Playwright end-to-end tests (starts the API and web app automatically) |
| `npm run lint` / `npm run build` | Lint with oxlint / production build |

## Roles & permissions

| Permission | admin | manager | sales | viewer |
| --- | :-: | :-: | :-: | :-: |
| Read customers, products, quotes, orders | ✅ | ✅ | ✅ | ✅ |
| Create / edit customers | ✅ | ✅ | ✅ | |
| Delete customers | ✅ | ✅ | | |
| Manage product catalog & pricing | ✅ | ✅ | | |
| Price beyond the discount limit | ✅ | ✅ | | |
| Create / send / accept quotes | ✅ | ✅ | ✅ | |
| Create orders, convert quotes | ✅ | ✅ | ✅ | |
| Change order status (fulfillment) | ✅ | ✅ | | |
| View users | ✅ | ✅ | | |
| Manage users & roles | ✅ | | | |
| Organization settings (time zone, discount limit, base currency) | ✅ | | | |

The matrix lives in [`src/lib/permissions.ts`](src/lib/permissions.ts).

## API overview

All endpoints are under `/api/v1`. Full request and response schemas are in Swagger UI at `/docs`, or in
`docs/openapi.json`.

| Area | Endpoints |
| --- | --- |
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/change-password`, `GET /auth/me` |
| Email links | `POST /auth/forgot-password`, `POST /auth/reset-password`, `POST /auth/invitations/lookup`, `POST /auth/invitations/accept` |
| Organization | `PATCH /organization` (name, time zone, discount limit, base currency) |
| Users | `GET/POST /users`, `PATCH/DELETE /users/{id}`, `POST /users/{id}/resend-invitation` |
| Customers | `GET/POST /customers`, `GET/PATCH/DELETE /customers/{id}` |
| Products | `GET/POST /products`, `GET/PATCH/DELETE /products/{id}` |
| Quotes | `GET/POST /quotes`, `GET/PATCH/DELETE /quotes/{id}`, `GET /quotes/{id}/pdf`, `POST /quotes/{id}/send`, `/accept`, `/reject`, `/convert` |
| Quote emails | `GET/POST /quotes/{id}/deliveries` (POST needs an `Idempotency-Key` header), `POST /quotes/{id}/deliveries/{deliveryId}/retry` |
| Customer links (no auth) | `POST /public/quotes/view`, `POST /public/quotes/pdf`, `POST /public/quotes/respond` |
| Orders | `GET/POST /orders`, `GET /orders/{id}`, `POST /orders/{id}/status` |

Errors share one shape:

```json
{ "error": { "code": "INVALID_STATE", "message": "Cannot change order status from 'pending' to 'delivered'" } }
```

Customer, product and user PATCH requests must contain at least one recognized update field; empty or
unknown-only objects return `400 VALIDATION_ERROR`.

`POST /users` emails an invitation unless the request includes a `password`, in which case the account is active at
once. An invited user is listed with `status: "invited"` and cannot sign in until they accept. Invited admins don't
count toward the "at least one active admin" rule. If the invitation email can't be sent, nothing is saved (`502`).
Deleting an invited user cancels the invitation outright, so the same email can be invited again.

`DELETE /users/{id}` deactivates the account: old tokens and password login stop working, and the user
is hidden from user lists. Quotes, orders and status history keep their author references. Deactivated
users cannot be edited through this API, and their email remains reserved to the original account.

User creation, role changes and deactivation are serialized per organization inside transactions.
Permissions are checked again after acquiring the lock, so requests authenticated before an admin was
demoted or deactivated cannot continue managing users. An organization must keep at least one active admin;
admins also cannot demote or deactivate themselves.

Prices, line totals, subtotals, tax and document totals must each fit in `0..2147483647` cents.
Inputs or calculated amounts outside this range return `400`; failed writes leave existing documents unchanged.

### Example flow

```bash
API=http://localhost:3000/api/v1
TOKEN=$(curl -s -X POST $API/auth/register -H 'Content-Type: application/json' \
  -d '{"organizationName":"Acme","name":"Ada","email":"ada@acme.example","password":"Password123!"}' | jq -r .token)
AUTH="Authorization: Bearer $TOKEN"

CUSTOMER=$(curl -s -X POST $API/customers -H "$AUTH" -H 'Content-Type: application/json' \
  -d '{"companyName":"Summit Manufacturing"}' | jq -r .id)

QUOTE=$(curl -s -X POST $API/quotes -H "$AUTH" -H 'Content-Type: application/json' \
  -d "{\"customerId\":\"$CUSTOMER\",\"taxRateBps\":825,\"items\":[{\"description\":\"Hex bolts (box)\",\"quantity\":10,\"unitPriceCents\":2450,\"discountBps\":1000}]}" | jq -r .id)

curl -s -X POST $API/quotes/$QUOTE/send    -H "$AUTH"
curl -s -X POST $API/quotes/$QUOTE/accept  -H "$AUTH"
curl -s -X POST $API/quotes/$QUOTE/convert -H "$AUTH" -H 'Content-Type: application/json' -d '{"poNumber":"PO-1001"}'
```

## Project structure

```
src/
  app.ts               Express app factory (dependency-injected DB, used by server and tests)
  server.ts            Entry point: migrate, listen, graceful shutdown
  config.ts            Environment validation (Zod)
  db/                  Drizzle schema, client, seed script
  lib/                 Errors, pricing math, permissions, password hashing, OpenAPI registry
  middleware/          Authentication, RBAC, error handling
  modules/             auth, users, customers, products, quotes, orders, shared line-item logic
drizzle/               SQL migrations (generated, committed)
tests/                 Vitest + Supertest suites on PGlite (in-process Postgres)
web/                   React frontend (see web/README.md)
```

## Design decisions

The reasoning behind each decision, with the alternatives considered and the trade-offs accepted, is in
[docs/design-decisions.md](docs/design-decisions.md). In short:

- **Tenant isolation in the application layer.** The organization comes from the authenticated user, never the client,
  and is added to every query.
- **Integer money.** Amounts in cents and rates in basis points, with BigInt intermediates and rounding once per line
  and once for tax.
- **Prices copied onto line items.** A quote or order reads the same forever, whatever happens to the catalog.
- **Explicit state machines with row locks.** Concurrent actions on the same document are serialized; invalid moves
  return `409 INVALID_STATE`.
- **Per-tenant document numbers** (`Q-000001`, `SO-000001`), allocated inside the transaction that creates the document.
- **Expiry derived on read**, in the organization's time zone, so no background job is needed.
- **Pricing policy enforced on the server.** Users without `pricing:override` are held to the organization's discount
  limit.
- **Durable, idempotent quote emails.** Each send is recorded before the provider is called, and customer links only
  work for the quote version they described.
- **Revocable JWTs.** A per-user token version revokes old tokens on password changes; role changes and removals apply
  on the next request.
- **Contract-first types.** Zod schemas generate the OpenAPI document, which generates the web client's types; CI checks
  both are current.
- **Tests on PGlite, races on real Postgres.**

### Security and operations

- **Account removal preserves history.** A `deleted_at` timestamp disables access without deleting users that business
  records reference.
- **Credential-safe logging.** Request logs strip authorization and cookie headers, including response cookies.
- **Brute-force protection.** Login and registration are rate limited per IP (`429 RATE_LIMITED`), and unknown emails
  still go through scrypt, so response time doesn't reveal which accounts exist.
- **Email links that leak nothing.** Forgot-password answers the same way for every address. Link tokens are single-use,
  stored only as SHA-256 hashes, and travel in the URL fragment so they never reach server logs or `Referer` headers.
- **Honest health checks.** `/health` returns `503` when the database is unreachable, so load balancers take the
  instance out of rotation.

## Roadmap

- [ ] **AI RFQ parsing:** `POST /rfqs/parse` accepts a free-text or emailed Request for Quote, uses an LLM with
      structured output to extract the customer, items and quantities, matches them to catalog SKUs, and returns a
      draft quote for a person to review before sending.
- [ ] Audit log of all write operations (quote and order status changes are already recorded)
- [x] PDF export for quotes
- [ ] PDF export for orders
- [ ] Refresh tokens
- [x] Team invitations and password reset by email
- [x] Frontend (React web app)

## Contributing

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for the development setup and the checks CI runs,
and [CHANGELOG.md](CHANGELOG.md) for release notes. Please report security issues privately as described in
[SECURITY.md](SECURITY.md), and follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

[MIT](LICENSE)
