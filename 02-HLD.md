# High-Level Design (HLD) — Movie Ticket Booking System

Read `01-rationale.md` first — this doc describes *what* is built and how the pieces fit; the rationale explains *why*.

## 1. System context

```mermaid
flowchart LR
    User[User - web/mobile app]
    API[Booking API - Spring Boot]
    DB[(Relational DB\nPostgreSQL/MySQL)]
    Cache[(Cache - Redis)\noptional, read path]
    Payment[Payment Provider\n(stubbed)]

    User -->|HTTPS/JSON| API
    API -->|reads: catalog, seat map| Cache
    API -->|writes + strongly-consistent reads| DB
    Cache -.->|cache-aside, short TTL| DB
    API -->|charge| Payment
    Payment -->|webhook/callback| API
```

## 2. Components

| Component | Responsibility |
|---|---|
| **Catalog service** (Movie/Theater/Screen/Show) | Search movies, list theaters & showtimes. Read-heavy, cacheable, eventually-consistent is fine. |
| **Seat/Booking service** | The core of this project. Owns seat state machine, seat locking, booking creation/confirmation/cancellation. Strongly consistent, transactional. |
| **Payment service** (stub) | Given a booking + amount, returns success/failure. In this codebase it's a stub interface so the concurrency logic isn't entangled with a real payment SDK. |
| **Notification service** (out of scope, mentioned only) | Would send confirmation email/SMS asynchronously after booking confirmation, via a queue, so it never blocks the booking transaction. |

Single deployable in this project: one Spring Boot service containing Catalog + Seat/Booking + Payment-stub modules, backed by one relational database. This mirrors how most teams actually start (monolith-first); the doc notes where you'd split services if a module's scaling needs diverged from the rest (see §6).

## 3. Tech stack

- **Language/framework**: Java 17, Spring Boot 3 (Web, Data JPA, Validation)
- **Database**: PostgreSQL in production; H2 in-memory for local dev/tests (configured in `application.yml`)
- **Build**: Maven
- **API style**: REST + JSON

## 4. High-level booking flow

```mermaid
sequenceDiagram
    actor U as User
    participant API as Booking API
    participant DB as Database

    U->>API: GET /shows/{id}/seats
    API->>DB: fetch seats + status
    DB-->>API: seat map
    API-->>U: seat map (AVAILABLE/LOCKED/BOOKED)

    U->>API: POST /bookings/hold {showId, seatIds}
    API->>DB: BEGIN TX; SELECT seats FOR UPDATE; check AVAILABLE; mark LOCKED + locked_until
    DB-->>API: OK / conflict
    API-->>U: holdId + expiresAt  (or 409 Conflict)

    U->>API: POST /bookings/{holdId}/confirm {paymentDetails}
    API->>API: charge via Payment stub
    alt payment success
        API->>DB: BEGIN TX; SELECT seats FOR UPDATE; mark BOOKED; create Booking(CONFIRMED)
        DB-->>API: OK
        API-->>U: booking CONFIRMED
    else payment failure
        API->>DB: release lock -> AVAILABLE; Booking(FAILED)
        API-->>U: booking FAILED
    end
```

Background/lazy cleanup: any read of a seat whose `locked_until` has passed is treated as `AVAILABLE` again (checked in the same query predicate — no separate cron job required for correctness, though a periodic sweep can be added for cleanliness).

## 5. Capacity estimation (illustrative, not a hard requirement)

- Assume 500 theaters, 5 screens each, 8 shows/day, ~150 seats/show → ~3M seat-rows/day of state to manage, but at any instant only the seats for *currently sellable* shows matter (a few hundred thousand rows hot in cache/buffer pool).
- Peak write QPS on seat-hold: for one very popular show going on sale, expect bursts of tens to low-hundreds of hold-attempts/second on that show's ~150 seats — well within a single Postgres instance's row-lock throughput, especially since contention is per-seat, not per-show.
- Read QPS (seat map polling, search) will be 10-100x write QPS — this is what the optional cache in front of the catalog is for.

## 6. Scaling & evolution path (not implemented in code, described for completeness)

1. **Cache-aside for catalog reads** (movie list, theater list, showtimes) with a short TTL (10-30s) — cuts DB read load without affecting booking correctness, since this data changes rarely.
2. **Read replicas** for the catalog service; the booking-write path stays on the primary.
3. **Partition/shard by show or theater** if a single Postgres primary becomes the bottleneck for row locks — bookings for show A never contend with bookings for show B, so this shards cleanly.
4. **Move payment to async** (booking → `PENDING_PAYMENT`, payment provider webhook flips it to `CONFIRMED`/`FAILED`) so the booking API isn't blocked on third-party latency, and so payment retries don't hold a DB transaction open.
5. **Split into microservices** (Catalog, Booking, Payment, Notification) only once their scaling/deploy cadence genuinely diverge — premature splitting here would just add network hops for no benefit at this scale.

## 7. Failure handling

- Seat hold expires automatically (TTL) — no manual intervention needed if a user abandons checkout.
- Payment failure releases the hold immediately so the seat becomes sellable again.
- Idempotency key on `confirm` prevents duplicate bookings from client retries.
- All state transitions are recorded with timestamps for audit (`booking_status_history` — see LLD).
