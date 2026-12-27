# Assi Brothers B2B: Wholesale Ordering Platform

**Engineering case study.** The source code is private (client system). This repository describes the architecture, the engineering decisions and my role. It contains no proprietary code, credentials, customer data or business configuration.

| | |
| --- | --- |
| **What** | B2B ordering platform for a wholesale marketing and distribution company: a customer mobile app, a staff admin system, and a two-way integration with the company's ERP (Hashavshevet) |
| **Status** | In production. Customer app published on the [App Store](https://apps.apple.com/il/app/assi-brothers/id6826845356) and [Google Play](https://play.google.com/store/apps/details?id=com.assibrothers.b2b). Business website: [assibrothers.com](https://assibrothers.com) |
| **My role** | Independent software developer: sole developer of the platform, responsible for design, implementation, testing, deployment, app-store releases and production operation |
| **Timeline** | September 2026 – present (actively developed) |
| **Stack** | TypeScript · React Native (Expo, EAS) · Next.js (App Router) · PostgreSQL (Supabase) · Drizzle ORM · Zod · Vitest · GitHub Actions · Vercel · WhatsApp Cloud API |

---

## The problem

The company serves business customers through a team of sales agents, and its products, customer-specific prices, accounts and balances all live in the ERP, which is the system of record. The goal: let customers order themselves from their phones at their own prices, and give staff and agents better visibility. All of this without creating a second source of truth and without risking the ERP's data.

## What I built

**Customer mobile app** (iOS and Android, Hebrew, right-to-left)
- Sign-in with phone number or customer number and SMS verification; one active session per customer
- Catalog with categories, search, new products, "my products" and promotions, all at the customer's own prices
- In-app **barcode scanner** to find products and add them to the cart
- Cart, order submission, order history and **reorder**
- Account screens: outstanding balance and debt aging, contact, account-deletion request
- Over-the-air updates for JavaScript-only changes; native builds through EAS

**Staff admin system** (web)
- Orders dashboard with ERP import status and manual resolution
- Customer management, team management, promotions, banners and product images
- Synchronization dashboard: status and history of every ERP sync, with manual triggers
- WhatsApp operations: reminder settings, recipient management, delivery status, emergency stop

**ERP integration** (server-side only)
- Scheduled imports of the catalog and prices, customer accounts, balances, debt aging and agent visit schedules
- Submission of new customer orders to the ERP, with an independent confirmation step
- A public business website served from the same Next.js application

**WhatsApp integrations** (Meta WhatsApp Cloud API)

| Integration | Purpose | Status |
| --- | --- | --- |
| Customer debt reminders | Weekly automated payment reminders to eligible customers, based on ERP debt-aging data, with consent/opt-out handling and exclusion rules | In production since December 2026 |
| Collection reports | Weekly WhatsApp summaries to sales agents and managers, linking to a secured web report page (token exchange, revocable links) | In production since December 2026 |
| Delivery tracking | Signed Meta webhook that records sent / delivered / read / failed statuses | In production |
| Admin test send | Controlled single-recipient test messages for verifying templates | In production |
| Account-deletion request | The mobile app opens a pre-filled WhatsApp message to the company (deep link; no API) | In production |

## Architecture

```mermaid
flowchart TB
    subgraph Clients
        APP["Customer app<br/>Expo / React Native"]
        ADMIN["Staff admin<br/>Next.js web UI"]
    end
    subgraph Server["Next.js backend (Vercel)"]
        API["Customer & admin APIs<br/>Zod validation · auth checks first"]
        CRON["Scheduled job endpoints<br/>bearer-secret protected"]
        ERPMOD["ERP integration module<br/>server-only · read-only guard"]
        WA["WhatsApp module<br/>send client · webhook"]
    end
    DB[("PostgreSQL (Supabase)<br/>RLS on every table · no client access")]
    SCHED["Supabase Cron<br/>pg_cron + pg_net"]
    ERP["Hashavshevet ERP<br/>via H-Connect"]
    META["Meta WhatsApp Cloud API"]

    APP -->|HTTPS + customer JWT| API
    ADMIN --> API
    API --> DB
    SCHED -->|authenticated POST| CRON
    CRON --> ERPMOD
    CRON --> WA
    API --> ERPMOD
    ERPMOD <-->|reports in · new orders out| ERP
    ERPMOD --> DB
    WA <--> META
    WA --> DB
```

More detail: [docs/architecture.md](docs/architecture.md).

## Engineering highlights

Full write-ups: [docs/engineering-decisions.md](docs/engineering-decisions.md).

1. **Safe writes to a system of record.** The only write the platform may make to the ERP is creating a new sales order. It goes through a dedicated client with a three-state switch (disabled → prepare → live), one atomic claim per order, at most one request and no automatic retries. An order counts as imported only after an independent ERP confirmation.
2. **A guard that caught a real bug before it reached the ERP.** The first live order was refused *before sending*: PostgreSQL `jsonb` doesn't preserve object key order, and the guard compared field order strictly. Nothing left the server. I fixed it, added a regression test that reads payloads back from the database, and activated again with approval.
3. **Scheduled synchronization without a queue.** Supabase Cron calls authenticated endpoints. Each run claims an idempotent time slot, so duplicate or overlapping calls do nothing. Lock contention gets bounded retries, then a recorded failure, never a silent drop.
4. **Locked-down data access.** Row Level Security is enabled on every table, with all client roles revoked. Clients reach data only through the API, and automated tests assert this directly from the migration files.
5. **Production messaging at the platform's limits.** The first automated reminder run hit Meta's API rate limit because each message re-verified the templates. The fix: verify once per run, classify rate-limit errors separately from template errors, and back off within a time budget.

## Quality and delivery

- **Testing:** 400+ Vitest test files across the apps and packages: business calculations (integer money arithmetic, VAT, cartons), schema and migration invariants, the ERP clients against deterministic mocks, API routes, and UI components
- **CI (GitHub Actions):** format check → lint → typecheck → tests → build on every push, plus a **gitleaks** secret scan of pull requests and the full history
- **Deployment:** Vercel for the backend and admin; EAS builds and store submissions for the mobile app; database changes as reviewed, versioned SQL migrations
- **Operations:** production activations are documented in release and activation records: what changed, what was verified, and how to turn it off

## Screenshots

From the public App Store listing.

| Sign-in | Home |
| --- | --- |
| <img src="screenshots/app-login.jpg" alt="Sign-in screen" width="260"> | <img src="screenshots/app-home.jpg" alt="Home screen with search, cart and barcode scanner tab" width="260"> |

---

Source code, configuration and data are private and remain the property of the client. Text and diagrams © Adam Assi. Shared for portfolio purposes with the company's permission.
