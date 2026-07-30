# Low-Level Design (LLD) — Movie Ticket Booking System

## 1. Entity-relationship diagram

```mermaid
erDiagram
    THEATER ||--o{ SCREEN : has
    SCREEN ||--o{ SEAT : has
    SCREEN ||--o{ SHOW : hosts
    MOVIE ||--o{ SHOW : "scheduled as"
    SHOW ||--o{ SHOW_SEAT : "sells"
    SEAT ||--o{ SHOW_SEAT : "instance-per-show"
    USER_ ||--o{ BOOKING : makes
    SHOW ||--o{ BOOKING : "is for"
    BOOKING ||--|{ BOOKING_SEAT : contains
    SHOW_SEAT ||--o| BOOKING_SEAT : "reserved by"
    BOOKING ||--o| PAYMENT : "paid via"

    MOVIE {
        bigint id PK
        string title
        string language
        string genre
        int duration_minutes
    }
    THEATER {
        bigint id PK
        string name
        string city
    }
    SCREEN {
        bigint id PK
        bigint theater_id FK
        string name
    }
    SEAT {
        bigint id PK
        bigint screen_id FK
        string seat_number
        string seat_type
    }
    SHOW {
        bigint id PK
        bigint movie_id FK
        bigint screen_id FK
        timestamp start_time
        decimal base_price
    }
    SHOW_SEAT {
        bigint id PK
        bigint show_id FK
        bigint seat_id FK
        string status
        timestamp locked_until
        bigint locked_by_booking_id FK
        bigint version "optimistic-lock guard, belt & suspenders"
    }
    USER_ {
        bigint id PK
        string email
        string name
    }
    BOOKING {
        bigint id PK
        bigint user_id FK
        bigint show_id FK
        string status
        string idempotency_key
        timestamp created_at
    }
    BOOKING_SEAT {
        bigint booking_id FK
        bigint show_seat_id FK
    }
    PAYMENT {
        bigint id PK
        bigint booking_id FK
        decimal amount
        string status
        timestamp processed_at
    }
```

Note: `SHOW_SEAT` (a per-show instance of a physical `SEAT`) is the row we actually lock — this is what lets the same physical seat be `AVAILABLE` for tomorrow's 6pm show while `BOOKED` for tonight's 9pm show.

## 2. Seat state machine

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> LOCKED: hold() [seat free]
    LOCKED --> AVAILABLE: TTL expires / hold released / payment failed
    LOCKED --> BOOKED: confirm() [payment success]
    BOOKED --> AVAILABLE: cancel() [within policy, out of scope for code]
```

## 3. Class diagram (domain + service layer)

```mermaid
classDiagram
    class Movie {
        Long id
        String title
        String language
        String genre
        int durationMinutes
    }
    class Theater {
        Long id
        String name
        String city
    }
    class Screen {
        Long id
        String name
    }
    class Seat {
        Long id
        String seatNumber
        SeatType seatType
    }
    class Show {
        Long id
        LocalDateTime startTime
        BigDecimal basePrice
    }
    class ShowSeat {
        Long id
        SeatStatus status
        LocalDateTime lockedUntil
        Long lockedByBookingId
        Long version
    }
    class Booking {
        Long id
        BookingStatus status
        String idempotencyKey
        LocalDateTime createdAt
    }
    class Payment {
        Long id
        BigDecimal amount
        PaymentStatus status
    }

    Theater "1" --> "*" Screen
    Screen "1" --> "*" Seat
    Screen "1" --> "*" Show
    Movie "1" --> "*" Show
    Show "1" --> "*" ShowSeat
    Seat "1" --> "*" ShowSeat
    Booking "1" --> "*" ShowSeat : reserves
    Booking "1" --> "0..1" Payment

    class BookingService {
        +SeatMapResponse getSeatMap(showId)
        +HoldResponse holdSeats(showId, seatIds, userId)
        +BookingResponse confirmBooking(holdId, idempotencyKey, paymentDetails)
        +void releaseHold(holdId)
        -void expireStaleLocks(showId)
    }
    class ShowSeatRepository {
        +List~ShowSeat~ findAllByShowIdForUpdate(showId, seatIds)
    }
    class PaymentService {
        <<interface>>
        +PaymentResult charge(amount, paymentDetails)
    }
    class StubPaymentService {
        +PaymentResult charge(amount, paymentDetails)
    }

    BookingService --> ShowSeatRepository
    BookingService --> PaymentService
    PaymentService <|.. StubPaymentService
```

## 4. API contract

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/movies?city=&date=` | Search movies playing in a city on a date |
| GET | `/api/movies/{movieId}/shows?city=&date=` | Shows for a movie |
| GET | `/api/shows/{showId}/seats` | Seat map for a show (AVAILABLE/LOCKED/BOOKED per seat) |
| POST | `/api/bookings/hold` | Body: `{showId, seatIds[], userId}` → holds seats, returns `{holdId/bookingId, expiresAt}` or `409` if any seat unavailable |
| POST | `/api/bookings/{bookingId}/confirm` | Header: `Idempotency-Key`. Body: `{paymentDetails}` → charges, confirms or fails booking |
| POST | `/api/bookings/{bookingId}/release` | Explicitly releases a hold before it expires (user backs out) |
| GET | `/api/bookings/{bookingId}` | Booking status/details |

Error model: standard `{timestamp, status, error, message, path}` via a `@ControllerAdvice` global exception handler; seat conflicts return HTTP 409 with the list of seat ids that were unavailable.

## 5. Core algorithm — concurrency-safe seat hold (pseudocode)

This is the piece that makes the whole system correct. Everything else is standard CRUD.

```
function holdSeats(showId, seatIds, userId):
    BEGIN TRANSACTION

    # Row-lock exactly the seats being requested — nothing else.
    # Any other transaction trying to touch these same seat rows blocks here.
    showSeats = SELECT * FROM show_seat
                WHERE show_id = showId AND seat_id IN seatIds
                FOR UPDATE

    now = currentTimestamp()
    unavailable = []

    for seat in showSeats:
        isEffectivelyAvailable =
            seat.status == AVAILABLE
            OR (seat.status == LOCKED AND seat.lockedUntil < now)   # stale lock, treat as free
        if not isEffectivelyAvailable:
            unavailable.add(seat.seatId)

    if unavailable is not empty:
        ROLLBACK TRANSACTION
        return Conflict(unavailableSeatIds = unavailable)

    booking = INSERT INTO booking (userId, showId, status=PENDING, idempotencyKey, createdAt=now)

    for seat in showSeats:
        UPDATE show_seat
        SET status = LOCKED, lockedUntil = now + HOLD_TTL, lockedByBookingId = booking.id
        WHERE id = seat.id

    COMMIT TRANSACTION
    return Success(bookingId = booking.id, expiresAt = now + HOLD_TTL)


function confirmBooking(bookingId, idempotencyKey, paymentDetails):
    # Idempotency check happens outside/before the seat transaction so a
    # retried request short-circuits without re-charging or re-locking anything.
    existing = SELECT * FROM booking WHERE idempotency_key = idempotencyKey
    if existing exists:
        return existing.toResponse()   # safe to return the prior result verbatim

    booking = SELECT * FROM booking WHERE id = bookingId
    if booking.status != PENDING:
        return Error("booking not in a confirmable state")

    paymentResult = paymentService.charge(booking.amount, paymentDetails)

    BEGIN TRANSACTION
    showSeats = SELECT * FROM show_seat WHERE locked_by_booking_id = bookingId FOR UPDATE

    if paymentResult.success:
        for seat in showSeats:
            UPDATE show_seat SET status = BOOKED, lockedUntil = null WHERE id = seat.id
        UPDATE booking SET status = CONFIRMED, idempotencyKey = idempotencyKey WHERE id = bookingId
    else:
        for seat in showSeats:
            UPDATE show_seat SET status = AVAILABLE, lockedUntil = null, lockedByBookingId = null WHERE id = seat.id
        UPDATE booking SET status = FAILED WHERE id = bookingId

    COMMIT TRANSACTION
    return booking.toResponse()
```

Why `FOR UPDATE` on exactly the requested seat ids (not the whole show): row-level locks in Postgres/MySQL(InnoDB) are per-row, so two users selecting *different* seats for the same show never block each other — only genuine collisions (same seat, same show) serialize. This is what keeps a flash sale on a popular show from becoming a single global lock.

Why check `lockedUntil < now` inside the same query predicate instead of a separate cleanup job: it makes "lock expiry" correct immediately and for free — there's no race between "the cron job hasn't run yet" and "a user tries to grab a technically-expired seat." A periodic sweep job is still worth adding in production purely for housekeeping (to eventually null out `locked_by_booking_id` on bookings nobody ever came back to), but it is not required for correctness.

## 6. Where Spring Data JPA maps to the pseudocode

- `FOR UPDATE` → `@Lock(LockModeType.PESSIMISTIC_WRITE)` on a repository query method.
- The whole `holdSeats` / `confirmBooking` method bodies → `@Transactional` on the service method, so Spring wraps them in a single DB transaction and rolls back automatically on exception.
- The `version` column on `ShowSeat` (`@Version`) is kept as a belt-and-suspenders optimistic check underneath the pessimistic lock — it costs nothing and catches any code path that accidentally bypasses the locking query.

See `code/` for the actual implementation of this section.
