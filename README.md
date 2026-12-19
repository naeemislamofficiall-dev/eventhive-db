# EventHive Event Booking System

**Batch 8 · Assignment 3 · PostgreSQL**

## Project Overview
EventHive is a PostgreSQL database project for an event booking platform.
Organizers create and run events, and users (attendees or organizers) book tickets for them. One booking can cover several tickets, and a cancellation releases the seats.

The database stores users, events and bookings, and answers practical questions such as which events have never been booked, which tech events still have seats, and how much each popular event has earned.

The project shows relational design (primary keys, foreign keys, constraints) together with the four core SQL query types: joins, existence checks, filtering and grouping.

## Links
- **ERD:** [EventHive ERD](https://drive.google.com/file/d/19eWJh8J6Mx9DrGXKEv3ojKmqw8Cv9pscK/view?usp=sharing)
- **Viva video:** [EventHive Viva](https://drive.google.com/file/d/1Po0zTL6p7Y2-QBAjoQxvQPRLzTxOGxAr/view?usp=sharing)
- **SQL queries:** [queries.sql](https://github.com/naeemislamofficiall-dev/eventhive-db)

---

## Database Tables

All three tables have a primary key named `id` and automatically populated `created_at` and `updated_at` timestamps. All fields are required (`NOT NULL`).

### Users Table
Stores the people who use the platform.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary Key, auto-generated |
| name | VARCHAR(100) | Required |
| email | VARCHAR(255) | Required, **unique** |
| password | VARCHAR(255) | Required, stored as a hash |
| role | VARCHAR(20) | `attendee` (default) or `organizer` |
| created_at, updated_at | TIMESTAMPTZ | Default `now()` |

### Events Table
Stores the events created by organizers.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary Key, auto-generated |
| title | VARCHAR(200) | Required, **not unique** (different events can share a title) |
| description | TEXT | Required |
| category | VARCHAR(50) | Required |
| date | TIMESTAMPTZ | Date and time of the event |
| location | VARCHAR(200) | Required |
| total_seats | INT | Greater than 0 |
| available_seats | INT | Between 0 and `total_seats`, inclusive |
| price | NUMERIC(10,2) | 0 or more (free events allowed), two decimal places |
| organizer_id | BIGINT | Foreign Key → `users.id` |
| created_at, updated_at | TIMESTAMPTZ | Default `now()` |

### Bookings Table
Stores every booking made by a user for an event. It links users and events.

| Column | Type | Rules |
|---|---|---|
| id | BIGINT | Primary Key, auto-generated |
| event_id | BIGINT | Foreign Key → `events.id` |
| attendee_id | BIGINT | Foreign Key → `users.id` |
| tickets_booked | INT | At least 1 |
| total_price | NUMERIC(10,2) | 0 or more, fixed at booking time |
| status | VARCHAR(20) | `confirmed` (default) or `cancelled` |
| created_at, updated_at | TIMESTAMPTZ | Default `now()` |

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User organizes Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User makes Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives Bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users attend Events | M:N | M:N | A user can attend many events and an event can have many attendees. The `bookings` table sits in the middle, using the last two relationships above, and holds the extra data such as tickets, price and status. The organizer relationship is separate. |

---

## Design Considerations and Business Rules

| Rule | How it is handled |
|---|---|
| Role is `attendee` (default) or `organizer` | `CHECK` constraint and `DEFAULT 'attendee'` |
| Email is unique | `UNIQUE` constraint |
| Passwords are never stored as plain text | Only a hash is stored in `password` |
| Different events can share a title | `title` has no unique constraint |
| Capacity must be positive | `CHECK (total_seats > 0)` |
| Available seats stay between 0 and capacity | `CHECK (available_seats >= 0 AND available_seats <= total_seats)` |
| Price can be zero but not negative, two decimal places | `CHECK (price >= 0)` with `NUMERIC(10,2)` |
| A booking reserves at least one ticket | `CHECK (tickets_booked >= 1)` |
| A user can book the same event more than once | No unique constraint on (`event_id`, `attendee_id`) |
| Status is only `confirmed` or `cancelled`, starting as `confirmed` | `CHECK` constraint and `DEFAULT 'confirmed'` |
| Booking total = tickets × ticket price **at the time of booking**, and later price changes do not affect it | `total_price` is stored in `bookings` as a snapshot |
| Cancelled bookings stay in history and are excluded from ticket sales and revenue | Status is changed to `cancelled`, the row is kept, and reports filter `status = 'confirmed'` |
| `updated_at` refreshes whenever a row changes | A `BEFORE UPDATE` trigger (`set_updated_at`) on every table |
| An event starts with all seats available | `available_seats` is set equal to `total_seats` when an event is created |
| A confirmed booking reduces availability and is rejected if there are too few seats | Application logic (in one transaction), backed by the `available_seats >= 0` `CHECK`, which makes the database reject over-booking |
| Cancelling a booking restores its seats | Application logic (in one transaction) adds `tickets_booked` back to `available_seats` |
| An organizer can only book tickets for events run by someone else | Application logic, because a `CHECK` constraint cannot compare two tables |

### Schema (PostgreSQL)

<details>
<summary>Show CREATE TABLE statements</summary>

```sql
CREATE TABLE users (
    id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name       VARCHAR(100) NOT NULL,
    email      VARCHAR(255) NOT NULL UNIQUE,
    password   VARCHAR(255) NOT NULL,
    role       VARCHAR(20)  NOT NULL DEFAULT 'attendee'
               CHECK (role IN ('attendee', 'organizer')),
    created_at TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE TABLE events (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title           VARCHAR(200)  NOT NULL,
    description     TEXT          NOT NULL,
    category        VARCHAR(50)   NOT NULL,
    date            TIMESTAMPTZ   NOT NULL,
    location        VARCHAR(200)  NOT NULL,
    total_seats     INT           NOT NULL CHECK (total_seats > 0),
    available_seats INT           NOT NULL,
    price           NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    organizer_id    BIGINT        NOT NULL REFERENCES users (id),
    created_at      TIMESTAMPTZ   NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ   NOT NULL DEFAULT now(),
    CHECK (available_seats >= 0 AND available_seats <= total_seats)
);

CREATE TABLE bookings (
    id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_id       BIGINT        NOT NULL REFERENCES events (id),
    attendee_id    BIGINT        NOT NULL REFERENCES users (id),
    tickets_booked INT           NOT NULL CHECK (tickets_booked >= 1),
    total_price    NUMERIC(10,2) NOT NULL CHECK (total_price >= 0),
    status         VARCHAR(20)   NOT NULL DEFAULT 'confirmed'
                   CHECK (status IN ('confirmed', 'cancelled')),
    created_at     TIMESTAMPTZ   NOT NULL DEFAULT now(),
    updated_at     TIMESTAMPTZ   NOT NULL DEFAULT now()
);

-- Refresh updated_at whenever a row changes
CREATE FUNCTION set_updated_at() RETURNS trigger AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated    BEFORE UPDATE ON users    FOR EACH ROW EXECUTE FUNCTION set_updated_at();
CREATE TRIGGER trg_events_updated   BEFORE UPDATE ON events   FOR EACH ROW EXECUTE FUNCTION set_updated_at();
CREATE TRIGGER trg_bookings_updated BEFORE UPDATE ON bookings FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

</details>

---

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment (`-- Query 1` to `-- Query 4`). The column names and row order match the expected results, and the queries were tested in PostgreSQL against the sample dataset (5 users, 7 events, 15 bookings).

### Query 1: Booking history (INNER JOIN)
**Requirement:** Show every booking with the attendee's name and the event's title, including cancelled bookings, ordered by booking ID.

**Columns:** `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, `status`

**Explanation:**
The bookings table is joined to users through `attendee_id` and to events through `event_id`, both with INNER JOIN.
Every booking has a valid user and a valid event because of the foreign keys, so no booking is lost.
Confirmed and cancelled bookings both appear, and the stored `total_price` is shown, so later price changes do not affect it.

### Query 2: Events with no booking history (NOT EXISTS)
**Requirement:** Find events that have never received a booking.

**Columns:** `event_id`, `title`, `category`

**Explanation:**
For each event, the inner SELECT looks for any row in bookings that points to it.
NOT EXISTS keeps the event only when that search finds nothing.
An event with only cancelled bookings still has booking history, so it is not listed.

### Query 3: Available tech events (WHERE, AND, ORDER BY)
**Requirement:** List `tech` events that have at least one available seat and start on or after 1 February 2027 at 09:00 in Dhaka.

**Columns:** `event_id`, `title`, `available_seats`, `price`

**Explanation:**
Three conditions are joined with AND: the category is `tech`, `available_seats` is above zero, and the date is on or after `2027-02-01 09:00:00+06` (the exact cutoff is included and fixed, so the result does not depend on the day the query runs).
Sold-out events and events before the cutoff are filtered out.
The result is sorted by start time, then by event ID.

### Query 4: Ticket sales and revenue (GROUP BY, HAVING, COUNT, SUM)
**Requirement:** Report events with more than two confirmed bookings, with their number of confirmed bookings, tickets sold and revenue.

**Columns:** `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, `revenue`

**Explanation:**
WHERE removes cancelled bookings before the grouping happens, because WHERE filters rows.
GROUP BY event ID makes one group per event, which keeps two events with the same title separate.
HAVING then removes groups with two or fewer confirmed bookings, because HAVING filters groups after COUNT and SUM are calculated.
The result is sorted by revenue (highest first), then by event ID (smaller first) when revenue is equal.

---

## Key Features
- Clean three-table design with proper keys, constraints and defaults
- Booking price snapshot stored at booking time
- Cancelled bookings kept in history but excluded from sales and revenue
- Automatic `created_at` and `updated_at` timestamps
- Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM

---

## Viva Video
[EventHive Viva Video](https://drive.google.com/file/d/1Po0zTL6p7Y2-QBAjoQxvQPRLzTxOGxAr/view?usp=sharing)

Answers cover: primary keys, foreign keys, `WHERE` vs `HAVING`, and `INNER JOIN` vs `LEFT JOIN`.

---

## Conclusion
EventHive shows how an event booking platform can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports.