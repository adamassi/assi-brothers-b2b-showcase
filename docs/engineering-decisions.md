# Engineering Challenges and Decisions

Each section: the problem, the decision, and what it taught me. Specific identifiers, volumes and business rules are omitted.

---

## 1. Writing to an ERP that is the system of record

**Problem.** The ERP holds the company's real accounting, inventory and customer data. A bug that duplicated or corrupted an order would cost money and trust, and it can't be "rolled back" from our side. The integration channel accepts batch files and gives only a weak acknowledgment: an HTTP success means the request was received, not that the order was imported.

**Decisions.**
- **One permitted write.** Creating a *new* sales order is the only ERP write the platform may perform. Every other ERP call goes through a read-only guard that rejects anything that isn't a known read operation.
- **A dedicated client with its own guard.** The order client checks the operation, the target and the exact field list of every row before sending, and refuses anything else.
- **Three-state rollout switch:** `disabled` (orders saved only in the app), `prepare` (the exact payload is built and stored but never sent, so real orders can be reviewed before activation), `live`.
- **At most once.** Each order is claimed atomically, gets one request, and is never retried automatically. An ambiguous outcome is left for a human to resolve instead of risking a duplicate.
- **Confirmation from the source of truth.** A scheduled job reads the ERP's own records and marks an order *imported* only when it appears there.

**Takeaway.** With an unreliable acknowledgment, "at most once plus independent confirmation" is safer than "at least once plus deduplication", because I don't control deduplication on the other side.

---

## 2. A guard that caught a real bug before it reached the ERP

**What happened.** The first order placed in live mode was refused by our own guard *before any request was made*. The order data was correct, but the guard reported that the row's fields didn't match the allowed fields.

**Root cause.** The payload rows were stored in a PostgreSQL `jsonb` column. `jsonb` normalizes objects and **doesn't preserve key order**: it sorts keys by length, then bytewise. The guard compared the row's keys *in order* with the allowed field list. The in-memory test store kept insertion order, and the manual end-to-end test never read rows back from the database, so no test reproduced it.

**Fix.**
- Rows read back from the database are re-emitted in the ERP's required field order before sending, instead of relying on the stored object's key order.
- The payload is hashed (SHA-256) when it's stored, so the system can prove that what was sent is byte for byte what was recorded.
- A regression test makes the test store return rows in `jsonb` key order, like PostgreSQL, and asserts the sent field order and the hash.
- Back to `prepare` mode within minutes, then re-activated after the fix was deployed and approved.

**Takeaway.** Test doubles have to reproduce the *semantics* of the real store, not just its interface. And because the guard was strict and ran before the network call, the failure was safe.

---

## 3. Scheduled synchronization without a job queue

**Problem.** Several datasets have to be imported from the ERP on schedules: catalog and prices, customers, balances, debt aging, agent visit schedules and order confirmations. Staff can also trigger them manually. The platform runs on serverless functions with time limits and no queue workers.

**Decisions.**
- **Scheduler in the database:** Supabase Cron (`pg_cron` + `pg_net`) POSTs to authenticated job endpoints. Each job has its own bearer secret, stored in Vault.
- **Idempotent run slots:** each run claims a unique (job, time window) row first. Duplicate or overlapping calls (retries, clock drift, two schedules for summer and winter time) become no-ops.
- **Time-zone-correct windows:** endpoints check the local Israel hour with `Intl`, so daylight-saving changes need no schedule edits.
- **Shared locks** between scheduled, manual and CLI runs of the same job. A scheduled run that finds the lock busy retries for a bounded time, then records a failure. It's never silently dropped.
- **Plan, then apply:** each import computes a plan of changes first. Guards refuse dangerous plans (for example, mass deactivation), and imports never delete. Absence from a report never deactivates a record.
- **Observability:** every run writes a run record and audit entries, shown on the admin's sync dashboard.

---

## 4. Locked-down database access

**Problem.** Supabase exposes tables to clients through its Data API by default. That's convenient, but every table then depends on correct RLS policies, and a single mistake leaks customer prices or balances.

**Decision.** No client talks to the database at all. Every table has RLS enabled with **no policies**, and the public client roles have all privileges revoked. All access goes through the Next.js API, which authorizes first. **Tests read the migration files** and fail the build if a new table lacks RLS or the revoke, or if someone adds a grant or a policy.

**Takeaway.** Turn a security convention into a test, and it stays true as the schema grows.

---

## 5. Automated WhatsApp messaging in production

**Context.** Weekly payment reminders go to eligible customers, and weekly collection reports go to sales agents and managers, through the WhatsApp Cloud API with Meta-approved templates.

**Design.** Eligibility is computed from a fresh ERP debt-aging snapshot, with consent and opt-out handling and administrator exclusion rules. Every message is claimed with an idempotency key before sending. Templates are pinned in code and compared with Meta's approved definition. Delivery statuses arrive through a signed webhook. There's an admin emergency stop, and operational incidents send alert emails.

**What happened on the first automated run.** Partway through, Meta started refusing requests with a **rate-limit error**. The cause was my own design: before *every* message, the sender re-read the account's phone numbers and templates (two API calls per message) to verify the template. The run stopped safely as "interrupted", with no duplicates and an alert sent, but some eligible customers weren't reached that week.

**Fix.**
- Verify templates **once per run**, before claiming any item, and share the verified result with every send in the run.
- Classify rate-limit and network errors separately from template errors, and retry them with bounded backoff inside the run's time budget. If still limited, the run sends nothing and records a warning instead of failing items.
- Interrupted runs aren't resumed automatically, which keeps the "never send twice" guarantee. Missed customers are picked up in the next cycle by design.

**Takeaway.** Safety checks have a cost too. Put them at the right granularity (per run rather than per message), and treat external rate limits as a normal operating condition.

---

## 6. Releasing a mobile app as a solo developer

- **Build profiles** (development / preview / production) with a **preflight script** that refuses a production build with incomplete configuration.
- **Over-the-air updates** for JavaScript-only fixes; native changes go through EAS builds and store review.
- **Internal testing tracks** (TestFlight internal, Play internal) and on-device acceptance checklists before each store submission.
- Store-compliance work: privacy policy and terms pages, an account-deletion request path, and permission prompts for the camera (barcode scanner) and notifications.
