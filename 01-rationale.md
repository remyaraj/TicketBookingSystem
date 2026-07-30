# Rationale — Movie Ticket Booking System

This document explains *why* the system is shaped the way it is, before you read the HLD/LLD. Treat it as the answer key to "why didn't you just...".

## 1. Problem statement

Design a system where a user can browse movies playing in a city, pick a theater/showtime, choose seats on a seat map, and pay to confirm a booking — without two people ever being sold the same seat.

## 2. Requirements

### 2.1 Functional requirements

1. Search movies by city/date/language/genre.
2. View theaters and showtimes for a movie.
3. View a live seat map for a specific show (available / locked / booked).
4. Hold (lock) one or more seats for a short window while the user pays.
5. Confirm a booking once payment succeeds; release the hold if payment fails or times out.
6. Cancel a booking within policy (optional, stretch).
7. Prevent double-booking of the same seat for the same show under concurrent requests. This is the core hard requirement — everything else is CRUD.

### 2.2 Non-functional requirements

1. **Consistency over availability for the write path.** Selling one seat twice is a business/legal problem (refunds, angry customers, chargebacks), so the seat-hold and booking-confirmation path must be strongly consistent (ACID), even at the cost of latency or rejecting some requests at extreme peaks.
2. **High read throughput, spiky.** Seat-map and search reads vastly outnumber writes, and traffic spikes hard when a blockbuster's booking window opens. Reads can tolerate slightly stale data (cache with short TTL); writes cannot.
3. **Low latency for the seat-lock step** (sub-second) — users are actively watching a countdown timer.
4. **Auditability** — every booking/payment state transition must be traceable (who, when, what).
5. **Horizontal scalability** of the read path and the stateless services; the write path scales vertically first, then via partitioning by show/theater if needed.

### 2.3 Explicit non-goals (scoped out to keep this a learning-sized project)

- Multi-currency/tax engine, dynamic pricing, refund workflows, loyalty points, seat recommendation, real payment gateway integration (we stub it), notifications/email/SMS, admin back-office UI.

## 3. Key design decisions and why

### 3.1 Relational database (not NoSQL) for the core booking data

Seats, shows and bookings have strict relational integrity constraints (a seat belongs to exactly one screen; a booking references exactly one show and N seats; a seat can't be booked twice for the same show) and the write path needs transactions with row-level locking. A relational DB (PostgreSQL/MySQL) gives us `SELECT ... FOR UPDATE`, unique constraints, and multi-row ACID transactions for free. A document or wide-column store would force us to reinvent locking and integrity checks in application code — solving a problem the RDBMS already solved well. NoSQL is a better fit for the read-heavy, loosely-structured catalog data (movie metadata, reviews), which is why the HLD shows an optional cache/read-replica in front of the catalog, but the seat/booking write path stays relational.

### 3.2 Concurrency control: pessimistic row locking (`SELECT ... FOR UPDATE`) chosen over optimistic locking and over a distributed lock (Redis/Zookeeper)

Three options were considered for "how do we stop two users from locking the same seat at the same instant":

| Approach | How it works | Trade-off |
|---|---|---|
| **Optimistic locking** (version column, retry on conflict) | Read seat, attempt update `WHERE version = X`, retry on failure | Great when conflicts are rare. For a single popular seat during a flash sale, dozens of users can collide on the *same* seat repeatedly, causing retry storms and wasted work. |
| **Distributed lock** (Redis/Zookeeper) | Acquire a lock key `show:seat` before touching the DB | Adds an extra moving part (a distributed lock service) and a whole new failure mode (lock expiry vs. transaction duration mismatch, split-brain). Overkill until the system is sharded across multiple DBs. |
| **Pessimistic DB row lock** (`SELECT ... FOR UPDATE`) — **chosen** | Transaction takes a row lock on the specific seat row(s) being reserved; competing transactions block, then see the already-locked/booked status and fail fast | Simple, uses infrastructure we already have (the RDBMS), correct by construction, and contention is naturally scoped to *only the specific seats* a user selected — not the whole show. Slightly higher latency under contention, which is acceptable because seat selection is inherently a low-volume-per-seat, short-lived action. |

Given the scale target (a single popular show has hundreds of seats, not millions, and a single DB instance handles this comfortably with connection pooling), pessimistic locking is the simplest thing that is provably correct, so it's the right starting point. The doc calls out where you'd introduce a distributed lock or DB sharding if a single Postgres instance became the bottleneck (see HLD §6, Scaling).

### 3.3 Seat "hold" as a first-class, time-boxed state (not just "booked" vs "available")

A seat needs three states, not two: `AVAILABLE`, `LOCKED` (held by a user mid-checkout), `BOOKED`. Without the `LOCKED` state, either two users could enter the same seat into a payment flow simultaneously, or the first user to click a seat would immediately and irreversibly own it before paying. The lock carries a TTL (default 5 minutes) so an abandoned checkout doesn't permanently strand a seat — a background sweep (or a `WHERE locked_until < now()` check on next read) releases expired locks. This is the same pattern airlines/train systems use.

### 3.4 Spring Boot + layered architecture (Controller → Service → Repository)

Chosen because: (a) it's the most common enterprise Java stack, so the code doubles as a learning reference, (b) Spring Data JPA gives us `@Lock(PESSIMISTIC_WRITE)` and declarative transactions (`@Transactional`) directly, which is exactly the primitive rationale 3.2 needs, (c) clean separation of HTTP concerns (controller/DTO), business rules (service), and persistence (repository/entity) keeps each layer testable in isolation.

### 3.5 Idempotency on booking confirmation

The "confirm booking" endpoint accepts an idempotency key (or reuses the lock/booking id) so that a retried request (client timeout + retry, double-click) doesn't create two bookings or double-charge. This is cheap to add and prevents an entire class of production incidents.

## 4. Trade-offs and what we'd revisit at larger scale

- At extreme scale (think: a global release with millions of concurrent seat-selectors on one show), a single Postgres primary becomes the bottleneck for `FOR UPDATE` locks. At that point you'd shard by show/theater, or move the "seat hold" step to an in-memory store (Redis with `SETNX` + TTL) that acts as a fast first line of defense, with Postgres remaining the source of truth for confirmed bookings only.
- We chose synchronous payment confirmation for simplicity. A production system would likely make payment asynchronous (event-driven, via a message queue) and move the booking to `PENDING_PAYMENT` while waiting for a webhook, so the booking service isn't blocked on an external payment provider's latency.
- We are not implementing caching (Redis) for the read path in code, only describing it in the HLD, to keep the codebase focused on the concurrency-correctness problem, which is the point of this exercise.
