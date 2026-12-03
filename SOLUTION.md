# Solution: Salary & Bill Reminder Platform at 1 Million Users

> **Problem:** Remind users about monthly salaries for household staff (cook, cleaner, driver, dog-walker) and monthly bills (rent, electricity), designed for **1,000,000 users**.
>
> The document follows the five objectives in the problem statement:
> 1. [CRUD operations](#4-objective-1--crud-operations--data-model)
> 2. [APIs and the logic behind them](#5-objective-2--apis)
> 3. [Services used and why](#6-objective-3--services--reasoning)
> 4. [Scheduling design](#7-objective-4--scheduling-design)
> 5. [Validations and error handling](#8-objective-5--validations--error-handling)
>
> **Design principle:** use the simplest thing that works at 1M users. Postgres does most of the work. Every extra component has to justify itself, and [§12](#12-trade-offs--what-we-deliberately-left-out) lists what was deliberately left out.

---

## 0. Decision Summary

| Area | Decision | One-line reason |
|---|---|---|
| Database | **PostgreSQL (Aurora, ap-south-1)** | The data is relational (user → obligation → monthly occurrence → reminder). Needs strong constraints and indexed time-range queries. |
| Data model | **Unified `Obligation` + monthly `Occurrence`** | Salaries and bills share one scheduling engine, and new categories need no schema change. |
| Delete | **Soft delete + cancel future reminders** | Keeps payment history and an audit trail. |
| Amounts | **Default amount + per-month override** | Electricity varies each month and salaries get revised. History stays accurate. |
| Backend | **Next.js (web) + separate REST API service + 3 background processes** | Reminder spikes never slow down the UI, and each part scales on its own. |
| API style | **REST + OpenAPI, versioned `/v1`** | Works for web, mobile, and webhooks. |
| Auth | **Phone OTP + JWT (access + refresh)** | The phone number is the identity and also the WhatsApp/SMS channel. |
| API robustness | **Idempotency keys, cursor pagination, rate limiting** | Safe retries on flaky mobile networks, stable lists, abuse protection. |
| Scheduling | **Reminder rows in Postgres + a poller using `SKIP LOCKED`** | Durable, easy to edit or cancel, no extra scheduling infrastructure. |
| Recurrence | **Rolling window, each month created ~35 days ahead** | Bounded table size. Edits only touch future rows. Safe to re-run. |
| Default timing | **3 days before, due day, 2 days after (only if unpaid)** | Warning, a nudge on the day, and one follow-up if missed. |
| Queue | **AWS SQS + DLQ** | Managed, built-in retries, absorbs the 1st-of-month spike. |
| Cloud | **AWS (Mumbai region)** | Mature managed services. Keeps data in India (DPDP Act). |
| Channels | **Push (FCM) first → WhatsApp → SMS fallback** | Push costs nothing. WhatsApp has the highest reach. SMS is a last resort. |
| Peak handling | **Per-user jitter (0–30 min) + one digest message per user** | Turns ~3M reminders at 9:00 AM on the 1st into ~330 messages/s. |
| Payments | **"Mark paid" + UPI deep link** (no money movement) | Users pay from any UPI app. No RBI/PCI licensing burden. |
| Due day 29–31 | **Clamp to the last day of the month** | Matches how rent and salary are paid in practice. |
| Error format | **RFC 7807 `application/problem+json`** with stable error codes | Standard and machine-readable. |
| Send failures | **Retry with backoff → next channel → DLQ + alert** | Users never miss a reminder silently. |

---

## 1. Requirements & Assumptions

### 1.1 Functional
- A user signs up with their phone number (OTP).
- A user creates, reads, updates, and deletes **obligations**:
  - **Salary:** Cook, Cleaner, Driver, Dog-walker (and Other)
  - **Bill:** Rent, Electricity (and Other)
- Each obligation repeats **monthly** on a due day (1–31; 31 means "last day of the month").
- The system reminds the user **before**, **on**, and **after** the due date (after only if unpaid).
- The user marks a month as **paid** (amount, date, method), can **undo** it, and can **skip** a month (e.g. the cook is on leave).
- A dashboard shows **overdue / due soon / upcoming** and the month's total paid and outstanding.
- Reminders carry a **UPI deep link** to pay the payee.

### 1.2 Non-functional
| Property | Target |
|---|---|
| Availability (API) | 99.9% monthly |
| Reminder timeliness (SLO) | 99.9% of reminders sent within **5 min** of their scheduled time |
| Reminder correctness | Never miss a reminder. Never remind about something already paid. A rare duplicate is acceptable. |
| API latency | p95 < 300 ms |
| Durability | Aurora point-in-time recovery (RPO ≈ 5 min) |
| Data residency | India (ap-south-1). DPDP Act 2023 compliant. |

### 1.3 Out of scope (v1)
Moving money (payouts), fetching bills automatically, multiple users per household, non-monthly cycles. See [Future scope](#13-future-scope).

---

## 2. Capacity Estimates (1M users)

| Metric | Assumption → Result |
|---|---|
| Registered users | 1,000,000 |
| Obligations per user | ~6 (4 staff + 2 bills) → **~6M obligations** |
| Occurrences per month | 1 per obligation → **~6M/month** (~72M/year, kept as payment history) |
| Reminders per occurrence | 2 always (−3d, due day) + overdue (~40% unpaid at +2d) → **~2.4 avg** |
| Reminders per month | 6M × 2.4 → **~15M/month** (≈ 6/s average) |
| Due-date skew | ~50% of obligations are due on the **1st** (rent and salary convention) |
| Peak without smoothing | ~3M due-day reminders for ~600k users, all at 9:00 IST on the 1st |
| With **one digest per user** | ~600k messages (one message lists all of the user's dues for that slot) |
| With **0–30 min jitter** | 600k / 1,800 s ≈ **~330 messages/s** |
| Other spikes | The 3-day warning for the same dues makes the **28th** an equally big day (~3.1M reminders), and the overdue nudge makes a smaller one on the **3rd** (~1.4M). The same digest + jitter handling applies. |
| Workers at peak | ~40 sends/s per worker → **~9 workers** for 330/s (autoscale range 2–15). WhatsApp's top tier is ~1,000 msg/s per number, so 330/s fits. |
| API traffic | Around the 1st: ~200k users × ~5 calls in 2 h → **~150 rps avg, ~500 rps peak** |
| Storage (year 1) | **< 50 GB** total (occurrences ~25 GB; reminders and notification log trimmed to 90 days) |

**Conclusion:** at 1M users this is a **small database with one big spike**. The design spends its effort on the scheduler and on sending through third-party providers. A single Postgres cluster handles everything else comfortably.

---

## 3. High-Level Architecture

```mermaid
flowchart LR
  subgraph Clients
    WEB["Next.js Web App"]
    MOB["Mobile App"]
  end

  ALB["CloudFront + WAF + Load Balancer"]

  subgraph Compute["ECS Fargate (ap-south-1, Multi-AZ)"]
    NEXT["Next.js server"]
    API["API Service<br/>REST /v1"]
    MAT["Materializer<br/>(daily job)"]
    SCH["Scheduler Poller<br/>(every 30 s, 2 replicas)"]
    NW["Notification Workers<br/>(autoscaled on queue depth)"]
  end

  PG[("Aurora PostgreSQL<br/>writer + standby/reader")]
  REDIS[("Redis<br/>OTP + rate limits")]
  Q["SQS: notifications"]
  DLQ["SQS: DLQ"]

  subgraph Providers["External Providers"]
    FCM["FCM (push)"]
    WA["WhatsApp Cloud API"]
    SMS["MSG91 (SMS + OTP)"]
  end

  EB["EventBridge Scheduler"]

  WEB --> ALB
  MOB --> ALB
  ALB --> NEXT
  ALB --> API
  NEXT --> API
  API --> PG
  API --> REDIS
  API --> SMS
  EB --> MAT --> PG
  SCH --> PG
  SCH --> Q
  Q --> NW
  Q -. "all channels failed / crash loop" .-> DLQ
  NW --> PG
  NW --> FCM
  NW --> WA
  NW --> SMS
  WA -- "'Mark paid' button reply (webhook)" --> ALB
```

**Why this shape**
- **The API service is stateless** and scales horizontally. All state lives in Postgres (plus OTPs and rate-limit counters in Redis).
- **Background work runs as three small processes** (materializer, scheduler, notification workers), separate from the API. A WhatsApp outage or the 1st-of-month spike never slows down the app.
- **Only 6 moving parts:** Next.js, API, Postgres, Redis, SQS, workers. No Kafka, no service mesh, no microservices.

---

## 4. Objective 1 — CRUD Operations & Data Model

### 4.1 Core entities

| Entity | Meaning |
|---|---|
| **User** | Account holder (phone, timezone, preferred reminder time, WhatsApp opt-in). |
| **Device** | Push token per installed app. |
| **Obligation** | The recurring rule: "Pay **Ramesh (Driver)** ₹15,000 on the **5th** of every month." Covers both salaries and bills. |
| **Occurrence** | One month of an obligation: "Driver, **Dec 2026**, due 5 Dec, ₹15,000, PENDING/PAID". Holds the payment record. |
| **Reminder** | One scheduled send for an occurrence: "send at 2026-12-02 09:07 IST, type PRE_DUE". |
| **Notification** | Log of what was actually sent (one digest message can cover several reminders). |

### 4.2 ER diagram

```mermaid
erDiagram
  USERS ||--o{ DEVICES : "has"
  USERS ||--o{ OBLIGATIONS : "owns"
  OBLIGATIONS ||--o{ OCCURRENCES : "one per month"
  OCCURRENCES ||--o{ REMINDERS : "schedules"
  USERS ||--o{ NOTIFICATIONS : "receives"

  USERS {
    uuid id PK
    string phone_e164 UK
    string name
    string timezone "default Asia/Kolkata"
    time reminder_time "default 09:00"
    bool whatsapp_opt_in
    timestamptz deleted_at
  }
  DEVICES {
    uuid id PK
    uuid user_id FK
    string push_token UK
  }
  OBLIGATIONS {
    uuid id PK
    uuid user_id FK
    enum kind "SALARY or BILL"
    enum category "COOK CLEANER DRIVER DOG_WALKER RENT ELECTRICITY OTHER"
    string title
    string payee_upi_vpa
    bigint amount_paise "null if variable"
    smallint due_day "1-31"
    int_array reminder_offsets "default -3, 0, +2"
    date next_materialize_on
    timestamptz deleted_at
  }
  OCCURRENCES {
    uuid id PK
    uuid obligation_id FK
    date period "first day of month"
    date due_date
    bigint expected_amount_paise
    enum status "PENDING PAID SKIPPED CANCELLED"
    bigint paid_amount_paise
    date paid_on
  }
  REMINDERS {
    uuid id PK
    uuid occurrence_id FK
    enum type "PRE_DUE DUE OVERDUE"
    timestamptz send_at
    enum status "PENDING ENQUEUED SENT SKIPPED FAILED CANCELLED"
  }
  NOTIFICATIONS {
    uuid id PK
    uuid user_id FK
    enum channel "PUSH WHATSAPP SMS"
    string status
    string error_code
  }
```

### 4.3 Schema (DDL) and indexes

```sql
-- Money is stored as integer paise (no floating point). Times are timestamptz (UTC).
CREATE TYPE obligation_kind     AS ENUM ('SALARY','BILL');
CREATE TYPE obligation_category AS ENUM ('COOK','CLEANER','DRIVER','DOG_WALKER','RENT','ELECTRICITY','OTHER');
CREATE TYPE occurrence_status   AS ENUM ('PENDING','PAID','SKIPPED','CANCELLED');
CREATE TYPE reminder_type       AS ENUM ('PRE_DUE','DUE','OVERDUE');
CREATE TYPE reminder_status     AS ENUM ('PENDING','ENQUEUED','SENT','SKIPPED','FAILED','CANCELLED');

CREATE TABLE users (
  id               uuid PRIMARY KEY,
  phone_e164       varchar(16) NOT NULL UNIQUE CHECK (phone_e164 ~ '^\+[1-9][0-9]{7,14}$'),
  name             varchar(80),
  timezone         text NOT NULL DEFAULT 'Asia/Kolkata',
  reminder_time    time NOT NULL DEFAULT '09:00' CHECK (reminder_time BETWEEN '06:00' AND '22:00'),
  whatsapp_opt_in  boolean NOT NULL DEFAULT false,
  created_at       timestamptz NOT NULL DEFAULT now(),
  deleted_at       timestamptz
);

CREATE TABLE devices (
  id          uuid PRIMARY KEY,
  user_id     uuid NOT NULL REFERENCES users(id),
  push_token  text NOT NULL UNIQUE,
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX devices_user ON devices(user_id);

CREATE TABLE obligations (
  id                   uuid PRIMARY KEY,
  user_id              uuid NOT NULL REFERENCES users(id),
  kind                 obligation_kind NOT NULL,
  category             obligation_category NOT NULL,
  title                varchar(80) NOT NULL CHECK (length(btrim(title)) > 0),
  payee_upi_vpa        varchar(100),
  amount_paise         bigint CHECK (amount_paise BETWEEN 100 AND 100000000),   -- ₹1 .. ₹10,00,000; NULL = variable
  due_day              smallint NOT NULL CHECK (due_day BETWEEN 1 AND 31),
  reminder_offsets     smallint[] NOT NULL DEFAULT '{-3,0,2}',
  next_materialize_on  date NOT NULL,
  idempotency_key      uuid,
  created_at           timestamptz NOT NULL DEFAULT now(),
  updated_at           timestamptz NOT NULL DEFAULT now(),
  deleted_at           timestamptz,
  CHECK ( (category IN ('COOK','CLEANER','DRIVER','DOG_WALKER') AND kind = 'SALARY')
       OR (category IN ('RENT','ELECTRICITY') AND kind = 'BILL')
       OR  category = 'OTHER'),
  UNIQUE (user_id, idempotency_key)                           -- safe client retries on create
);
CREATE INDEX obligations_user        ON obligations(user_id) WHERE deleted_at IS NULL;
CREATE INDEX obligations_materialize ON obligations(next_materialize_on) WHERE deleted_at IS NULL;

CREATE TABLE occurrences (
  id                     uuid PRIMARY KEY,
  obligation_id          uuid NOT NULL REFERENCES obligations(id),
  user_id                uuid NOT NULL REFERENCES users(id),   -- copied here so the dashboard needs no join
  period                 date NOT NULL,                        -- first day of the month
  due_date               date NOT NULL,
  expected_amount_paise  bigint,
  amount_overridden      boolean NOT NULL DEFAULT false,       -- user edited this month's amount
  status                 occurrence_status NOT NULL DEFAULT 'PENDING',
  paid_amount_paise      bigint CHECK (paid_amount_paise > 0),
  paid_on                date,
  paid_method            varchar(16) CHECK (paid_method IN ('UPI','CASH','BANK_TRANSFER','OTHER')),
  note                   varchar(280),
  UNIQUE (obligation_id, period),                              -- one row per month, generation is re-runnable
  CHECK ((status = 'PAID') = (paid_on IS NOT NULL))
);
CREATE INDEX occurrences_user_due ON occurrences(user_id, due_date);

CREATE TABLE reminders (
  id             uuid PRIMARY KEY,
  occurrence_id  uuid NOT NULL REFERENCES occurrences(id),
  user_id        uuid NOT NULL,
  type           reminder_type NOT NULL,
  send_at        timestamptz NOT NULL,
  status         reminder_status NOT NULL DEFAULT 'PENDING',
  sent_at        timestamptz
);
CREATE INDEX reminders_due        ON reminders(send_at) WHERE status = 'PENDING';  -- scheduler's only query
CREATE INDEX reminders_occurrence ON reminders(occurrence_id);                      -- cancel on pay / edit / delete

CREATE TABLE notifications (
  id                   uuid PRIMARY KEY,
  user_id              uuid NOT NULL,
  channel              varchar(10) NOT NULL,     -- PUSH | WHATSAPP | SMS
  provider_message_id  varchar(128),
  status               varchar(12) NOT NULL,     -- SENT | FAILED
  error_code           varchar(64),
  created_at           timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX notifications_user ON notifications(user_id, created_at DESC);
-- Housekeeping: a nightly job deletes reminders and notifications older than 90 days, in batches.
```

> **Why there is no unique key on `reminders`:** reminders are inserted **in the same transaction** as their occurrence, and only when `INSERT … ON CONFLICT (obligation_id, period) DO NOTHING` actually inserted a row. A re-run never creates duplicate reminders.

### 4.4 CRUD semantics

| Operation | What happens |
|---|---|
| **Create** obligation | Insert the obligation **and**, in the same transaction, its first occurrence (first due date ≥ today) and that occurrence's reminders. The daily materializer adds later months. |
| **Read** | The dashboard reads `occurrences` by `(user_id, due_date)`. The detail view reads the obligation and its last 12 occurrences. |
| **Update** amount | Update the obligation, plus future `PENDING` occurrences where `amount_overridden = false`. Paid history is untouched. |
| **Update** due day / reminder offsets | For future `PENDING` occurrences: recompute `due_date`, **cancel their PENDING reminders and insert new ones**. One transaction; at most ~2 occurrences are affected. |
| **Delete** | `deleted_at = now()`. Future `PENDING` occurrences → `CANCELLED`, their reminders → `CANCELLED`. Paid history is kept. |
| **Mark paid** | Occurrence → `PAID` with amount, date, and method. Its `PENDING` reminders → `CANCELLED`. |
| **Undo paid** | Occurrence → `PENDING`. Reminders still in the future are re-created. |
| **Skip month** | Occurrence → `SKIPPED`, its reminders → `CANCELLED` (e.g. cook on leave, no bill this month). |
| **Delete account** | Cancel reminders immediately. Hard-delete all user data within 30 days (DPDP right to erasure). |

### 4.5 Lifecycle

The stored status is kept small. Labels such as "due soon" and "overdue" are **worked out from dates when the dashboard is read**, so no job has to update millions of rows every day.

```mermaid
stateDiagram-v2
  [*] --> PENDING : created ~35 days before due date
  PENDING --> PAID : mark paid
  PAID --> PENDING : undo
  PENDING --> SKIPPED : skip month
  PENDING --> CANCELLED : obligation deleted

  note right of PENDING
    Shown to the user as:
    UPCOMING  before due_date - 3
    DUE_SOON  from due_date - 3 to due_date
    OVERDUE   after due_date
  end note
```

Reminder: `PENDING → ENQUEUED (picked by scheduler) → SENT`. Other endings: `CANCELLED` (paid, edited, or deleted before sending), `SKIPPED` (found already paid at send time), `FAILED` (every channel failed).

---

## 5. Objective 2 — APIs

### 5.1 Conventions
- **Base URL:** `https://api.<domain>/v1`. JSON. Documented with **OpenAPI 3.1**.
- **Auth:**
  - Every request sends `Authorization: Bearer <access JWT>` (15 min lifetime).
  - The refresh token lasts 30 days and is replaced on each use.
  - The Next.js web app keeps tokens in httpOnly cookies.
- **Authorization:** every query filters by `user_id` from the token. Another user's resource returns **404**, so IDs can't be probed.
- **Money:** integer `amount_paise`. **Dates:** `YYYY-MM-DD`. **Timestamps:** ISO-8601 UTC.
- **Idempotency:**
  - `POST /obligations` requires an `Idempotency-Key`. It is stored in a unique column, so a retry returns the already-created obligation instead of creating a second one.
  - Payment endpoints are idempotent by state: marking an already-paid month again with the same details returns the same result.
- **Pagination:** `?limit=20&cursor=<opaque>` → `{ "data": [...], "next_cursor": "..." | null }`, with `limit ≤ 100`.
- **Errors:** RFC 7807 (see §8.3). Every response carries `X-Request-Id`.

### 5.2 Endpoints (19, plus one webhook)

**Auth & profile**
| Method & Path | Purpose | Logic |
|---|---|---|
| `POST /v1/auth/otp/request` | Send OTP | Validate phone → rate-limit → store OTP **hash** in Redis (5 min, 5 attempts) → send via MSG91 → `202`. Always 202, so it doesn't reveal whether the phone is registered. |
| `POST /v1/auth/otp/verify` | Log in / sign up | Check OTP → create user if new → return access + refresh tokens |
| `POST /v1/auth/refresh` | New access token | Validate and replace the refresh token |
| `POST /v1/auth/logout` | Log out | Revoke refresh token, remove this device's push token |
| `GET /v1/me` · `PATCH /v1/me` | Profile | Name, timezone, reminder time, WhatsApp opt-in. Changing timezone or time recomputes that user's pending reminders (≤ ~20 rows). |
| `DELETE /v1/me` | Delete account | See §4.4 |
| `POST /v1/me/devices` | Register push token | Upsert by token |

**Obligations (core CRUD)**
| Method & Path | Purpose | Logic |
|---|---|---|
| `POST /v1/obligations` | Create a salary or bill | Validate → max 50 per user → insert obligation + first occurrence + reminders in **one transaction** → `201` |
| `GET /v1/obligations` | List (`?kind=&category=&cursor=`) | Excludes deleted. Each item includes `next_due`. |
| `GET /v1/obligations/{id}` | Detail + last 12 months | |
| `PATCH /v1/obligations/{id}` | Edit | Apply the §4.4 rules to future months, in one transaction |
| `DELETE /v1/obligations/{id}` | Soft delete | Cancel future months and reminders → `204` |

**Occurrences & payments**
| Method & Path | Purpose | Logic |
|---|---|---|
| `GET /v1/dashboard` | Home screen | `{overdue[], due_soon[], upcoming[], month_summary{total_paise, paid_paise, outstanding_paise}}`. One indexed query on `(user_id, due_date)`. |
| `GET /v1/occurrences` | History (`?from=&to=&obligation_id=&cursor=`) | |
| `PATCH /v1/occurrences/{id}` | Change **this month's** amount or note | Sets `amount_overridden`. Only while PENDING. |
| `POST /v1/occurrences/{id}/payment` | **Mark paid** `{paid_amount_paise, paid_on, method}` | Lock row → PENDING→PAID → cancel pending reminders. See §5.4. |
| `DELETE /v1/occurrences/{id}/payment` | Undo payment | PAID→PENDING, re-create future reminders |
| `POST /v1/occurrences/{id}/skip` | Skip this month | PENDING→SKIPPED, cancel reminders |

**Webhook**
| Method & Path | Purpose | Logic |
|---|---|---|
| `POST /v1/webhooks/whatsapp` | User tapped **"✅ Mark paid"** on a WhatsApp reminder | Verify Meta's signature → the button carries the occurrence id → check that the sender's phone owns it → same mark-paid logic |

The push notification's "Mark paid" button opens the app, which calls the normal payment endpoint. No extra endpoint is needed.

### 5.3 Example: create an obligation

```http
POST /v1/obligations
Authorization: Bearer eyJ...
Idempotency-Key: 6f1c2f0e-1b7a-4c8e-9a52-0b3c1c9d8e11

{
  "kind": "SALARY",
  "category": "DRIVER",
  "title": "Ramesh (Driver)",
  "payee_upi_vpa": "ramesh@okhdfc",
  "amount_paise": 1500000,
  "due_day": 5,
  "reminder_offsets": [-3, 0, 2]
}
```
```http
HTTP/1.1 201 Created
Location: /v1/obligations/0193a6f2-...

{
  "id": "0193a6f2-...",
  "kind": "SALARY",
  "category": "DRIVER",
  "title": "Ramesh (Driver)",
  "amount_paise": 1500000,
  "due_day": 5,
  "reminder_offsets": [-3, 0, 2],
  "next_due": { "occurrence_id": "0193a6f3-...", "due_date": "2026-12-05", "status": "PENDING" },
  "created_at": "2026-12-03T10:21:44Z"
}
```

### 5.4 Mark paid (safe against double taps and retries)

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant API as API Service
  participant DB as Postgres

  C->>API: POST /v1/occurrences/{id}/payment
  API->>DB: BEGIN<br/>SELECT ... WHERE id=$1 AND user_id=$2 FOR UPDATE
  alt status = PENDING
    API->>DB: UPDATE occurrence → PAID<br/>UPDATE its PENDING reminders → CANCELLED<br/>COMMIT
    API-->>C: 200 (PAID)
  else already PAID with same details (retry / double tap)
    API->>DB: ROLLBACK
    API-->>C: 200 (same result, nothing changed)
  else already PAID with different details, or SKIPPED/CANCELLED
    API->>DB: ROLLBACK
    API-->>C: 409 OCCURRENCE_NOT_PAYABLE (with current state)
  end
```

The row lock (`FOR UPDATE`) puts concurrent requests in line. Two devices tapping "Mark paid" at once produce **one** payment, with no Redis or extra idempotency store needed.

### 5.5 Rate limits (Redis counters in API middleware; the WAF also blocks abusive IPs)

| Scope | Limit |
|---|---|
| OTP request | 3 per 15 min per phone, 20 per hour per IP |
| OTP verify | 5 attempts, then the OTP is invalidated |
| Logged-in API calls | 120/min per user |
| Exceeded | `429` + `Retry-After` header |

---

## 6. Objective 3 — Services & Reasoning

| Layer | Service | Why this one |
|---|---|---|
| Web frontend | **Next.js** | Server rendering for a fast first load. Holds the login session in cookies. |
| Mobile | React Native app | Reliable push notifications with action buttons need a native app |
| Edge | **CloudFront + WAF + Application Load Balancer** | Caching, TLS, basic bot and IP blocking, routes `/` to Next.js and `/v1` to the API |
| Compute | **ECS Fargate** | Runs containers without managing servers. API scales on CPU; workers scale on SQS queue length. |
| Database | **Aurora PostgreSQL** (writer + 1 standby that also serves reads) | Relational data, CHECK constraints, row locking (`SKIP LOCKED`) for the scheduler. Automatic failover and backups. |
| Cache | **ElastiCache Redis** (small) | OTP codes (with expiry) and rate-limit counters. Nothing important is lost if it restarts. |
| Queue | **SQS + DLQ** | Buffers the 1st-of-month spike between scheduler and senders. Retries are built in, and failed messages land in the DLQ. Costs a few dollars a month. |
| Cron | **EventBridge Scheduler** | Triggers the daily materializer and the nightly cleanup |
| Push | **Firebase Cloud Messaging** | Free. One API for Android and iOS. |
| WhatsApp | **WhatsApp Business Cloud API** | Highest open rate in India. Pre-approved utility templates with a "Mark paid" button. |
| SMS + OTP | **MSG91** | Handles India's DLT registration rules. Cheap, reliable OTP delivery. |
| Secrets | **AWS Secrets Manager** | Provider keys, JWT signing key, DB password |
| Monitoring | **CloudWatch** (logs, metrics, alarms) + **Sentry** (errors) | Enough at this scale. Nothing extra to run. |
| CI/CD | **GitHub Actions + Terraform** | Test, build, deploy (ECS rolling deploy with automatic rollback) |

---

## 7. Objective 4 — Scheduling Design

Three small processes, each safe to re-run and to run as several copies:

1. **Materializer** (daily): turns each obligation's rule into the next month's occurrence and its reminder rows.
2. **Scheduler poller** (every 30 s): picks up reminders whose time has come and puts **one message per user** on SQS.
3. **Notification workers**: check the reminder is still relevant, send it, and record the result.

### 7.1 End-to-end flow

```mermaid
sequenceDiagram
  autonumber
  participant EB as EventBridge (daily)
  participant M as Materializer
  participant DB as Postgres
  participant S as Scheduler Poller
  participant Q as SQS
  participant W as Notification Worker
  participant P as FCM / WhatsApp / SMS

  EB->>M: trigger
  M->>DB: obligations WHERE next_materialize_on <= today (in batches)
  M->>DB: INSERT next occurrence (ON CONFLICT DO NOTHING)<br/>+ its reminders, advance next_materialize_on

  loop every 30 s
    S->>DB: claim PENDING reminders with send_at <= now()<br/>(FOR UPDATE SKIP LOCKED) → ENQUEUED
    S->>Q: one message per user (digest)
    S->>DB: COMMIT
  end

  Q->>W: receive message
  W->>DB: still unpaid? obligation not deleted? reminder not already sent?
  W->>P: send digest
  P-->>W: ok / error
  W->>DB: reminders → SENT, write notification log
  W->>Q: delete message
```

### 7.2 Creating occurrences ahead of time (materializer)

- Each obligation stores `next_materialize_on`. Once a day, the job finds obligations where it is `≤ today`, creates the **next month's** occurrence and reminders, then moves `next_materialize_on` to **35 days before the following due date**.
  - 35 days is more than the earliest reminder (offsets go down to −15 days), so no reminder is ever created too late.
  - Due days are spread across the month, so the daily work is spread out too.
- **Due date with clamping:** `due_date = make_date(year, month, LEAST(due_day, days_in_month))`. Due day 31 becomes Feb 28/29 or Apr 30.
- **Safe to re-run:** `UNIQUE(obligation_id, period)` means a crash or a second run can't create duplicates.

### 7.3 Computing `send_at`

```sql
send_at =
  ((due_date + offset_days) + u.reminder_time)          -- local date + local time
    AT TIME ZONE u.timezone                              -- converted to UTC
  + make_interval(secs => (hashtext(u.id::text)::bigint & 2147483647) % 1800)   -- 0–30 min, fixed per user
```

- Reminders go out at the user's chosen local time (default 9:00 AM), in **their** timezone.
- **Jitter is fixed per user**, not random per reminder, so all of a user's reminders for the same day land at the same moment. The scheduler can then combine them into **one message**, e.g. *"3 payments due today: Rent ₹25,000 · Driver ₹15,000 · Cook ₹8,000"*. That is cheaper and less spammy.
- **Type by offset:** below 0 → `PRE_DUE`, 0 → `DUE`, above 0 → `OVERDUE` (only sent if still unpaid).
- If a reminder's time has already passed when the occurrence is created, it is skipped, except the `DUE` one.

### 7.4 Scheduler poller

```sql
WITH due AS (
  SELECT id FROM reminders
  WHERE status = 'PENDING' AND send_at <= now()
  ORDER BY send_at
  LIMIT 5000
  FOR UPDATE SKIP LOCKED          -- two pollers never grab the same rows
)
UPDATE reminders r SET status = 'ENQUEUED'
FROM due WHERE r.id = due.id
RETURNING r.id, r.user_id;
-- group by user_id → send to SQS → COMMIT
```

- **Order:** send to SQS first, then COMMIT.
  - If SQS fails, the transaction rolls back and the rows are picked up on the next tick.
  - If COMMIT fails after SQS accepted the message, the worst case is a duplicate, which the worker's "already sent?" check catches.
- **Two replicas** for availability, with no leader election, because `SKIP LOCKED` already shares the work. If a batch comes back full, the poller loops again immediately instead of waiting 30 s.
- **Peak:** ~330 messages/s on the 1st sits in SQS as a buffer while workers scale up on queue length.

### 7.5 Notification worker

1. **Re-check at send time.** Skip (mark `SKIPPED`) any reminder whose month was already paid, skipped, or deleted, or that was already `SENT`. Also skip a `PRE_DUE` reminder whose due date has already passed (relevant after an outage). Someone who paid five minutes ago never gets "rent is due".
2. **Build the message:** one digest per user, with a UPI link per payee (`upi://pay?pa=<vpa>&pn=<name>&am=<amount>&cu=INR`).
3. **Pick a channel:** push if the user has a device, otherwise WhatsApp if they opted in, otherwise SMS.
4. **Send** → mark reminders `SENT` → write a notification log row → delete the SQS message. Failures follow §8.5.

### 7.6 Edge cases

| Case | Handling |
|---|---|
| Due day 29/30/31 in a short month | Clamp to the last day of the month |
| User edits due day after a reminder was sent | Only future PENDING reminders are recomputed |
| User pays before the reminder fires | Reminders cancelled in the payment transaction, plus the worker re-checks |
| Scheduler down for an hour | Reminders stay PENDING and go out on recovery. Outdated PRE_DUE ones are dropped. |
| Materializer down for a few days | The 35-day lead time covers it, and the next run catches up |
| Same SQS message delivered twice | Worker sees the reminders are already SENT and skips them |
| 9:00 AM peak on the 1st | One message per user + 0–30 min jitter + SQS buffering |
| Variable-amount bill (electricity) | The reminder says "enter the amount when you pay", and the user records it on mark-paid |

---

## 8. Objective 5 — Validations & Error Handling

### 8.1 Where validation happens

```mermaid
flowchart LR
  A["Client<br/>instant form feedback"] --> B["API input checks<br/>types, formats, ranges → 422"]
  B --> C["Business rules<br/>ownership, allowed state changes → 404 / 409"]
  C --> D["Database constraints<br/>NOT NULL · CHECK · UNIQUE · FK<br/>last line of defense"]
```

The API checks inputs with one shared schema library (Zod), so client and server use the same rules. The database constraints in §4.3 catch anything that slips past application code.

### 8.2 Validation rules

| Field / action | Rule | Error |
|---|---|---|
| `phone` | India for v1: `^\+91[6-9]\d{9}$` | 422 `INVALID_PHONE` |
| OTP | 6 digits, max 5 attempts, expires in 5 min | 401 `OTP_INVALID`, 429 `OTP_ATTEMPTS_EXCEEDED` |
| `kind` / `category` | Must match (COOK…DOG_WALKER → SALARY; RENT, ELECTRICITY → BILL; OTHER → either) | 422 `VALIDATION_FAILED` |
| `title` | 1–80 characters after trimming | 422 |
| `amount_paise` | Whole number, ₹1 – ₹10,00,000. May be empty only for variable bills. | 422 |
| `due_day` | 1–31 | 422 |
| `reminder_offsets` | 1–5 unique numbers between −15 and +15 | 422 |
| `payee_upi_vpa` | Optional, must look like `name@bank` | 422 |
| `timezone` | A valid timezone name (e.g. `Asia/Kolkata`) | 422 |
| `reminder_time` | Between 06:00 and 22:00 (no reminders at night) | 422 |
| Obligations per user | At most 50 | 422 `OBLIGATION_LIMIT_REACHED` |
| Mark paid | Month must be PENDING. Amount > 0. `paid_on` not in the future. | 409 `OCCURRENCE_NOT_PAYABLE`, 422 |
| Edit a deleted obligation / change amount on a paid month | Not allowed | 409 `NOT_EDITABLE` |
| Missing `Idempotency-Key` on create | Required | 400 `IDEMPOTENCY_KEY_REQUIRED` |
| Another user's resource | Treated as not found | 404 `NOT_FOUND` |

### 8.3 Error response format (RFC 7807)

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/problem+json

{
  "type": "https://api.<domain>/errors/validation-failed",
  "title": "Validation failed",
  "status": 422,
  "code": "VALIDATION_FAILED",
  "request_id": "req_01HF8Z3K2Q",
  "errors": [
    { "field": "due_day", "message": "Must be between 1 and 31." },
    { "field": "amount_paise", "message": "Required for fixed-amount obligations." }
  ]
}
```

### 8.4 Error codes

| HTTP | Meaning | Examples |
|---|---|---|
| 400 | Request is malformed | Bad JSON, missing Idempotency-Key |
| 401 | Not logged in / token expired / wrong OTP | Client refreshes the token or asks the user to log in again |
| 404 | Not found (or not yours) | |
| 409 | Not allowed in the current state | Paying a cancelled month, editing a deleted obligation |
| 422 | Input failed validation | Field-level `errors[]` |
| 429 | Too many requests | Has a `Retry-After` header |
| 500 | Unexpected error | Generic message only. Full details go to Sentry under the `request_id`. |
| 503 | Database or provider briefly unavailable | Client retries with backoff |

The API **never** returns stack traces or SQL errors. Postgres errors are translated in one place: unique violation → 409, check violation → 422.

### 8.5 When a send fails

```mermaid
flowchart TD
  A["Send on channel"] --> B{"Result"}
  B -->|"OK"| S["Mark SENT"]
  B -->|"Permanent error<br/>(bad push token, number not on WhatsApp)"| P["Remove that channel for the user"] --> F
  B -->|"Temporary error<br/>(timeout, 5xx, rate limited)"| T{"Tried 3 times?"}
  T -->|"No"| R["Retry later via SQS<br/>(after 30 s, then 2 min)"] --> A
  T -->|"Yes"| F{"Another channel left?<br/>Push → WhatsApp → SMS"}
  F -->|"Yes"| A
  F -->|"No"| D["Mark FAILED → DLQ → alert"]
```

- **Retries** use SQS's own redelivery: the worker just delays the message's visibility.
- **DLQ:** when every channel has failed, the worker marks the reminders FAILED and moves the message to the DLQ itself. As a safety net, SQS also moves any message received 10 times (e.g. one that keeps crashing workers), which is more than the 9 tries a full channel chain can use. An alarm fires when the DLQ is not empty. After a fix, the messages are moved back into the main queue, and the send-time re-check makes that safe.

### 8.6 What happens when a component fails

| Failure | Impact | Mitigation |
|---|---|---|
| Database failover | ~30 s of errors | API returns 503 and clients retry. Workers and the scheduler simply retry on the next tick. |
| Redis down | OTP login and rate limiting unavailable | Everything else keeps working. Reminders don't depend on Redis. |
| SQS unavailable | Scheduler can't hand off | Reminders stay PENDING and go out once SQS recovers |
| WhatsApp / FCM outage | One channel down | Retries, then the next channel in the chain |
| Bad deploy | Error spike | ECS rolls back automatically on failed health checks |
| One bad message | Worker keeps failing on it | Moves to the DLQ after 10 receives. Other messages keep flowing. |

---

## 9. Security & Privacy

- **Data stays in India** (Mumbai region). Encrypted in transit (TLS) and at rest (AWS-managed keys for the database, Redis, and SQS).
- **Login security:**
  - OTPs are stored hashed and expire in 5 minutes.
  - Strict OTP rate limits, plus an alarm on unusual SMS spend (to catch "OTP pumping" fraud).
  - Short-lived access tokens; refresh tokens are replaced on every use.
- **Access control:** every query is scoped to the logged-in user.
- **Webhooks:** WhatsApp requests are verified with Meta's signature header.
- **Logs:** phone numbers and UPI IDs are masked (`+91******3210`).
- **DPDP Act 2023:**
  - Explicit, timestamped consent for WhatsApp and SMS reminders.
  - Data used only for reminders.
  - Account deletion erases all data within 30 days.
  - Data export and grievances handled through support.
- **Messaging rules:** WhatsApp sends only approved "utility" templates to opted-in users. SMS uses DLT-registered templates. No messages between 22:00 and 06:00.

---

## 10. Monitoring & Alerts

| What | Alert when |
|---|---|
| **Reminder delay** (`sent_at − send_at`), the key SLO | p99 > 5 min |
| Reminders waiting (PENDING with `send_at` > 2 min ago) | Count keeps growing |
| DLQ size | > 0 |
| Send success rate per channel | < 98% over 15 min |
| Materializer fell behind (`next_materialize_on < today − 1`) | Any rows |
| API 5xx rate / p95 latency | > 1% / > 300 ms |
| Database CPU | > 70% |
| Daily SMS/WhatsApp spend | Unusual jump |

Logs are structured JSON carrying `request_id`, `user_id`, and `reminder_id`, so one reminder can be followed from creation to delivery in CloudWatch Logs Insights.

---

## 11. Monthly Cost Estimate (1M users, rough)

> List prices as of late 2026 still need checking. Rupee prices are converted at ~₹88 to the dollar. **Messaging costs more than servers**, so getting users to accept push notifications is the biggest saving.

**Infrastructure (AWS Mumbai)**
| Item | Sizing | ~USD / month |
|---|---|---|
| Aurora PostgreSQL | r7g.large writer + 1 standby/reader, ~100 GB | 600 |
| ECS Fargate | API 3–8 tasks, Next.js 2–4, scheduler 2, workers 2–15 (autoscaled) | 600 |
| ElastiCache Redis | small node + replica | 100 |
| SQS + EventBridge | | 30 |
| CloudFront + WAF + Load Balancer + NAT | | 300 |
| CloudWatch + Sentry | | 250 |
| Secrets, backups, misc | | 50 |
| **Infra subtotal** | | **≈ 2,000** |

**Messaging** (~6M digest messages/month: 60% push, 35% WhatsApp, 5% SMS)
| Item | Volume | Unit (approx.) | ~USD / month |
|---|---|---|---|
| Push (FCM) | ~3.6M | free | 0 |
| WhatsApp utility messages | ~2.1M | ~₹0.12–0.20 | 3,000–5,000 |
| SMS fallback | ~0.3M | ~₹0.15–0.25 | 550–900 |
| OTP SMS | ~0.3M | ~₹0.20 | 700 |
| **Messaging subtotal** | | | **≈ 4,500–6,500** |

**Total ≈ $6.5k–8.5k per month ≈ under 1 cent per user per month.**

---

## 12. Trade-offs & What We Deliberately Left Out

### 12.1 Key choices

| Decision | Chosen | Rejected | Why |
|---|---|---|---|
| Scheduling | Reminder rows in Postgres + poller | One delayed job per reminder (EventBridge / BullMQ) | ~15M scheduled jobs a month, hard to edit or cancel. Rows are easy to query and change in the same transaction as a payment. |
| Scheduling | Same | One big daily cron | One huge spike, ignores each user's time and timezone |
| Generating months | Rolling ~35-day window | Create next month when this one is paid | If the user never marks paid, reminders stop forever |
| Queue | SQS | Kafka | ~330 msg/s peak doesn't justify running Kafka |
| Database | Postgres | DynamoDB | Relational data and ad-hoc support queries matter more than unlimited scale we don't need |
| Status | Store PENDING/PAID/SKIPPED/CANCELLED; compute "overdue" | Store "overdue" | Avoids a daily job rewriting millions of rows |
| Duplicates | At-least-once + "already sent?" check | Exactly-once machinery | A rare duplicate reminder is harmless. Exactly-once adds a lot of complexity. |
| Money | Mark paid + UPI link | In-app payouts | Avoids KYC, RBI rules, and reconciliation in v1 |

### 12.2 Left out on purpose, and when to add each

| Not included | Why not now | Add it when |
|---|---|---|
| Table partitioning | ~45M reminder rows (90 days) is comfortable for one Postgres table, and a nightly batch delete keeps it trimmed | Tables pass a few hundred million rows |
| Connection pooler (RDS Proxy / PgBouncer) | ~200 total connections from the services is well within Aurora's limit | Task count grows enough to exhaust connections |
| Redis-based idempotency store | A unique column (create) and row locks (payments) already prevent duplicates | Many more non-idempotent write endpoints appear |
| Dashboard cache | The dashboard is one indexed query (~10 rows) | Read-replica CPU becomes a problem |
| Provider circuit breakers | Retry + channel fallback already handles outages | Provider outages cause retry storms |
| Distributed tracing (OpenTelemetry) | `request_id` / `reminder_id` in logs is enough to follow a reminder | More services are added |
| Pause / resume an obligation | "Skip month" covers leave and missing bills | Users ask for multi-month pauses |
| Column-level encryption | At-rest encryption + log masking + access control cover the risk for this data | Storing more sensitive data (bank accounts, IDs) |
| Multi-region | Single region with Multi-AZ and backups meets 99.9% | Uptime target rises above 99.9% |
| Microservices | One API service is easy to run and change | Separate teams own separate areas |

**Beyond 1M users (10M+):**
- Partition `occurrences` and `reminders` by month.
- Shard the scheduler by `user_id`.
- Add a connection pooler and more read replicas.

---

## 13. Future Scope

1. **Fetch electricity bills automatically** via BBPS (Bharat BillPay): get the real amount and due date.
2. **Pay staff in the app** (Razorpay/Cashfree payouts), auto-marked paid.
3. **Household sharing:** several family members manage the same list.
4. **Attendance-based salary:** log leave days, get a suggested pro-rated salary.
5. **Other cycles:** weekly (dog-walker), quarterly, yearly (insurance, school fees).
6. **Hindi and regional languages.**

---

## Appendix A — Decision Log

| # | Question | Options considered | Chosen |
|---|---|---|---|
| 1 | Primary database | PostgreSQL · DynamoDB · MongoDB | **PostgreSQL** |
| 2 | Data model | Unified Obligation + Occurrence · Separate tables · Single table | **Unified Obligation + Occurrence** |
| 3 | Delete behaviour | Soft delete + cancel future · + pause · Hard delete | **Soft delete + cancel future** |
| 4 | Amounts | Default + per-month override · Fixed · None | **Default + per-month override** |
| 5 | Backend architecture | Next.js + separate API & workers · Next.js only · Microservices | **Next.js + separate API & workers** |
| 6 | API style | REST + OpenAPI · GraphQL · tRPC | **REST + OpenAPI** |
| 7 | Authentication | Phone OTP + JWT · Email/Google · Both | **Phone OTP + JWT** |
| 8 | API robustness | Idempotency · Cursor pagination · Rate limiting · ETag | **Idempotency, cursor pagination, rate limiting** |
| 9 | Scheduling approach | Reminder rows + poller · Delayed job per reminder · Daily cron | **Reminder rows + poller** |
| 10 | Generating months | Rolling window · On payment · Computed on the fly | **Rolling window** |
| 11 | Default reminder timing | −3d / due / +2d · −1d / due · Daily until paid | **−3d, due day, +2d if unpaid** |
| 12 | Queue | SQS + DLQ · Kafka · Redis/BullMQ | **SQS + DLQ** |
| 13 | Cloud | AWS · GCP · Vercel + SaaS | **AWS** |
| 14 | Channels | Push · WhatsApp · SMS · Email | **Push first, WhatsApp, SMS fallback** |
| 15 | Peak handling | Jitter + queue buffering · Send early · Overprovision | **Jitter + queue buffering** (+ one message per user) |
| 16 | Payments | Mark paid + UPI link · In-app payouts · Manual only | **Mark paid + UPI deep link** |
| 17 | Due day 29–31 | Clamp · Allow 1–28 only · Roll over | **Clamp to last day of month** |
| 18 | Error format | RFC 7807 · Custom envelope | **RFC 7807** |
| 19 | Send failures | Retry → fallback → DLQ · Retry only · Fire & forget | **Retry → fallback → DLQ** |
| 20 | Simplicity review | — | Removed the extras listed in §12.2 |
