# LedgerX

**A double-entry payments ledger API: idempotent transfers, no lost updates under heavy concurrency, invariants checked by property-based tests, and reliable events through a transactional outbox.**

![Status](https://img.shields.io/badge/status-in%20design-orange)
![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Streams-DC382D?logo=redis&logoColor=white)

> **Status: design phase.** This README is the design I am building against. The build starts in January 2027;
> the roadmap below is ticked off as each part actually works. No numbers appear here until I have measured them.

---

## Why build this

Moving money is the core problem of every payments company, and it turns the database questions every
interviewer asks (ACID, isolation levels, locking, deadlocks) into things I can measure myself.
The goal is correctness I can prove: a test that runs many concurrent transfers and shows a naive version
losing money while this one does not.

## How a transfer works

```mermaid
sequenceDiagram
    participant C as Client
    participant API as LedgerX API
    participant DB as PostgreSQL
    participant R as Outbox relay
    participant S as Redis Stream
    C->>API: POST /api/transfers (Idempotency-Key)
    API->>DB: BEGIN
    API->>DB: SELECT ... FOR UPDATE both accounts (in id order)
    API->>DB: insert 2 entries (sum = 0), update balances
    API->>DB: insert outbox event
    API->>DB: COMMIT
    API-->>C: 201 Created (stored for retries)
    R->>DB: read unpublished outbox rows
    R->>S: publish event, mark published
```

| Part | What it does |
|---|---|
| **Accounts** | Owner, currency and type. Money is stored as integer minor units (paise), never a float. |
| **Double-entry journal** | A transfer is one journal transaction with two entries: −amount on the source, +amount on the destination. Entries always sum to zero. |
| **Idempotency** | Every transfer carries an `Idempotency-Key`, unique in the database. A retry returns the stored response; the same key with a different body returns `422`. |
| **Concurrency control** | Lock both accounts with `SELECT … FOR UPDATE` in ascending id order, so opposite transfers cannot deadlock. A second version uses `SERIALIZABLE` with retries, and I will benchmark both. |
| **Transactional outbox** | The event is written in the same transaction as the transfer; a relay publishes it afterwards, so an event is never lost and never sent for a rolled-back transfer. |
| **Webhooks** | Events are delivered with an HMAC-SHA256 signature and exponential-backoff retries; receivers de-duplicate by event id. |
| **Reconciliation** | A nightly job recomputes every balance from its entries and alerts on any difference. |

## Data model (planned)

| Table | Columns |
|---|---|
| `accounts` | id, owner_id, currency, type, overdraft_limit_minor, created_at |
| `balances` | account_id, balance_minor (bigint), version |
| `journal_transactions` | id, idempotency_key (unique), request_hash, status, created_at |
| `entries` | id, transaction_id, account_id, amount_minor (signed bigint) |
| `outbox` | id, aggregate_id, type, payload_json, created_at, published_at |
| `audit_log` | id, actor, action, target, at (insert only) |

## API (planned)

```text
POST /api/accounts · GET /api/accounts/{id}
POST /api/transfers            (Idempotency-Key header)
GET  /api/accounts/{id}/entries?cursor=
POST /api/webhooks · GET /api/reconciliation/latest
```

## Tech stack

| Choice | Why |
|---|---|
| Java 21 + Spring Boot 3 | Transactions, validation and REST in one framework |
| PostgreSQL 16 | Row locks, `SERIALIZABLE` isolation, unique constraints for idempotency |
| Redis Streams | Event stream fed from the outbox |
| jqwik | Property-based tests: random transfer sequences that must never create or destroy money |
| Testcontainers + k6 | Real Postgres in tests; throughput and latency numbers |

## Roadmap

- [ ] Accounts, balances and the double-entry journal
- [ ] Transfers with idempotency keys
- [ ] Concurrency test that shows a naive version losing money
- [ ] Ordered row locks, then a `SERIALIZABLE` version, benchmarked against each other
- [ ] Property-based tests for conservation of money
- [ ] Transactional outbox, relay and Redis Streams
- [ ] Signed webhooks with retries
- [ ] Nightly reconciliation and audit log
- [ ] Deployed, with measured results in this README

## What I will measure

- Transfers per second with row locks vs `SERIALIZABLE`
- Lost updates in the naive version vs this one across many concurrent transfers
- Property-based test cases run with zero invariant violations
- p95 transfer latency

## Author

**Amith Bhambhu** · [LinkedIn](https://www.linkedin.com/in/amith-bhambhu/) · [LeetCode](https://leetcode.com/u/amith502/)

Released under the [MIT License](LICENSE).
