# Architecture

Sanitized overview. Names of internal services, identifiers, schedules, ERP report definitions and business rules are intentionally left out.

## Monorepo

A pnpm workspace with two applications and shared packages. Packages ship TypeScript source directly and are transpiled by Next.js and resolved by Metro (no separate build step).

```mermaid
flowchart LR
    subgraph apps
        MOBILE["mobile<br/>Expo / React Native"]
        ADMINAPP["admin<br/>Next.js: admin UI + API + public site"]
    end
    subgraph packages
        TYPES["types<br/>shared domain types"]
        VALID["validation<br/>Zod schemas + business calculations"]
        DBPKG["database<br/>Drizzle schema, migrations, queries"]
        ERPPKG["erp integration<br/>server-only clients + guards"]
        UI["ui<br/>shared mobile UI states"]
        LEGAL["legal<br/>terms & privacy texts"]
    end
    MOBILE --> UI & LEGAL & VALID & TYPES
    ADMINAPP --> ERPPKG & DBPKG & LEGAL & VALID & TYPES
    ERPPKG --> DBPKG & VALID & TYPES
    DBPKG --> VALID & TYPES
    LEGAL --> VALID
    VALID --> TYPES
```

Design rule: **the mobile app depends only on browser-safe packages.** The database and ERP packages are server-only, so credentials and ERP access can't end up in a client bundle.

## Data access model

```mermaid
flowchart LR
    APP["Mobile app"] -->|"HTTPS + customer JWT"| API["Next.js API"]
    ADMIN["Admin UI"] -->|"session"| API
    API -->|"server-side connection"| PG[("PostgreSQL")]
    APP -. "no direct access (RLS + revoked grants)" .-x PG
```

- Every table has Row Level Security enabled, and every privilege of the public client roles is revoked. There are deliberately no permissive policies.
- Every API handler authorizes first (customer membership or admin role), then validates input with Zod, then touches data.
- Tests read the SQL migration files and fail if any table lacks RLS or the revoke, or if a stray grant or policy appears.
- **The server never trusts client prices:** each order is re-priced from current catalog and promotion data inside the transaction, and if the total differs from what the customer saw, the order is rejected with the new total for confirmation.
- Money is stored and calculated as integer minor units (agorot). VAT and carton math live in one shared, tested package used by both the server and the app.

## Customer authentication

- Supabase Auth with SMS verification for first-time registration and password recovery. SMS is delivered through a custom **send-SMS auth hook** (signed webhook → Israeli SMS provider).
- Sign-in by phone number or customer number. The server resolves the customer number to the account's login identity.
- **One active session per customer:** a new sign-in invalidates older sessions.
- Session tokens are kept in the device's secure storage.

## Order flow

```mermaid
sequenceDiagram
    participant C as Customer app
    participant API as Next.js API
    participant DB as PostgreSQL
    participant ERP as ERP (H-Connect)
    participant J as Confirmation job

    C->>API: Submit cart
    API->>API: Authorize · validate · re-price from current data
    alt total differs from what the customer saw
        API-->>C: Rejected with the new total (customer re-confirms)
    else total unchanged
        API->>DB: Save order (transaction)
        API-->>C: Order saved
    end
    alt saved order · submission mode = live
        API->>DB: Atomically claim the order (once)
        API->>API: Guard: allowed operation and fields only
        API->>ERP: Create new sales order (single request, no retry)
        API->>DB: Record attempt: "awaiting ERP confirmation"
    else saved order · submission mode = prepare
        API->>DB: Store the would-be payload, send nothing
    end
    J->>ERP: Read ERP order-confirmation data (scheduled)
    J->>DB: Mark matching orders as imported
```

An HTTP "ok" from the ERP only means "accepted for processing". An order is marked **imported** only after the scheduled confirmation job sees it in the ERP's own data, or after staff resolve it manually in the admin.

## Scheduled jobs

```mermaid
flowchart LR
    CRON["Supabase Cron<br/>pg_cron + pg_net"] -->|"POST + per-job bearer secret<br/>(secrets in Vault)"| EP["Scheduled-job endpoints"]
    EP --> SLOT{"Claim run slot<br/>(unique per job + time window)"}
    SLOT -- "already claimed" --> SKIP["No-op"]
    SLOT -- "claimed" --> LOCK{"Acquire job lock"}
    LOCK -- busy --> RETRY["Bounded retries,<br/>then recorded failure"]
    LOCK -- ok --> RUN["Fetch ERP data → plan changes → apply in a transaction"]
    RUN --> AUDIT["Run history + audit log"]
```

| Job | Direction |
| --- | --- |
| Catalog, categories and prices | ERP → app |
| Customer accounts | ERP → app |
| Customer balances | ERP → app |
| Debt aging | ERP → app |
| Agent visit schedules | ERP → app |
| Order import confirmation | ERP → app |
| WhatsApp reminders and collection reports | app → WhatsApp |

Safeguards on imports: dry-run/plan before apply, no deletes, and a mass-deactivation guard (an import that would deactivate an unusually large share of records is refused). Absence from a report never deactivates anything.

## WhatsApp

```mermaid
flowchart TB
    TICK["Scheduler tick"] --> VERIFY["Verify pinned templates against Meta<br/>(once per tick, before any claim)"]
    VERIFY --> ELIG["Eligibility from ERP debt-aging snapshot<br/>+ consent / opt-out / exclusions"]
    ELIG --> CLAIM["Claim each item<br/>(idempotency key)"]
    CLAIM --> SEND["Send via WhatsApp Cloud API"]
    SEND --> META["Meta"]
    META -->|"signed webhook"| HOOK["Webhook: verify HMAC → store status"]
    HOOK --> DB[("Delivery statuses")]
```

- Message templates are **pinned** in code and compared with Meta's approved definition before use. A mismatch blocks sending.
- Every send is claimed before the API call, so a crash or retry can't send twice.
- An admin **emergency stop** halts all automated sending, and operational incidents trigger alert emails.
- The webhook verifies `X-Hub-Signature-256` over the raw body before parsing anything.

## Deployment

| Component | Platform |
| --- | --- |
| Backend, admin and public website | Vercel (Git integration from `main`) |
| Database, auth, cron, secrets | Supabase (PostgreSQL, Auth, pg_cron, Vault) |
| Mobile builds and store submissions | Expo EAS; OTA updates for JS-only changes |
| CI | GitHub Actions: format, lint, typecheck, test, build; gitleaks secret scanning |
