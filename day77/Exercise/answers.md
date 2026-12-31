# Day 77 — Exercise Answers

## Exercise 1 — Name the keys

The reading sheet's six Addis Eats relations are represented here as `customers`, `restaurants`, `menu_items`, `orders`, `order_items`, and `payments`. The sheet's worked 3NF example explicitly lists the first five; `payments` is included as the sixth relation because the sheet describes an order as having at most one payment record.

| Relation | Candidate key(s) | Chosen primary key | Reason |
|---|---|---|---|
| `customers` | `id`; `phone` (assuming each customer phone is unique and required) | `id` | A generated identifier remains stable if a customer's phone number changes. Keep `phone` as `UNIQUE` only if the business rule requires one account per phone. |
| `restaurants` | `id`; `licence_no` | `id` | A licence number is a natural candidate key, but licences can be reissued and businesses can rename; foreign keys should reference the stable surrogate `id`. Keep the current licence number `UNIQUE`. |
| `menu_items` | `sku` | `sku` | The reading sheet uses `sku` as the menu item's identifier; it identifies the item and is referenced by order lines. |
| `orders` | `id` | `id` | A generated order identifier is stable and has no business meaning that could change. |
| `order_items` | (`order_id`, `sku`) | (`order_id`, `sku`) | The pair identifies one menu item within one order. An order can contain many items, and the same SKU should appear only once per order; quantity records how many were ordered. |
| `payments` | `id`; `order_id` (if there is at most one payment record per order) | `id` | A surrogate key is stable; put a `UNIQUE` constraint on `order_id` to enforce the one-payment-record-per-order rule. |

**Candidate-key assumptions:** A candidate key must be minimal and unique. If the business permits shared customer phone numbers, `phone` is not a candidate key and must not be declared `UNIQUE`. If the system later supports split payments or retries as separate payment rows, `order_id` is no longer unique and the payment model must be revised.

## Exercise 2 — Diagnose the delivery-tracking table

Given:

`tracking(order_id, courier_name, courier_phone, event_at, status, area_name, area_code)`

### Violations

1. **1NF — repeating events must be represented as separate rows.** A tracking event is one fact at one time. The table should have one row per event, with atomic values in each cell. If multiple events are packed into one cell or a single order row stores a list of events, that violates 1NF. The intended design below makes each event a separate row.
2. **2NF — partial dependency if the key is (`order_id`, `event_at`).** `courier_name` and `courier_phone` depend on the courier, not on the whole event key. They belong in `couriers`. `area_name` depends on `area_code`, not on the whole event key, so area data belongs in its own relation. The event itself should reference courier and area identifiers.
3. **3NF — transitive dependencies.** `courier_phone` depends on the courier identifier/name, and `area_name` depends on `area_code`. Storing those descriptive facts in every tracking event duplicates facts and creates update, insert, and delete anomalies. Store courier and area details once.

The supplied attributes do not include a `courier_id` or `area_id`, so the normalized design introduces them as foreign keys. `event_id` is a surrogate primary key so two events can share the same timestamp without colliding.

### Relations after normalization to 3NF

- `orders(id PK, ...)`
- `couriers(id PK, name, phone)`
- `areas(id PK, name, code UNIQUE)`
- `tracking_events(id PK, order_id FK, courier_id FK, area_id FK, event_at, status)`

`tracking_events.order_id` references `orders.id`; `courier_id` references `couriers.id`; and `area_id` references `areas.id`. If an event can be recorded before a courier or area is known, the corresponding foreign key may be nullable; otherwise it should be `NOT NULL`.

## Exercise 3 — Resolve two many-to-many relationships

### A. Couriers and orders

A courier can work on many orders, and an order can be reassigned to different couriers over time. Use a junction/history relation:

`order_courier_assignments(id PK, order_id FK, courier_id FK, assigned_at, unassigned_at NULL, assignment_status, assigned_by_user_id NULL)`

- `order_id` references `orders.id`.
- `courier_id` references `couriers.id`.
- `assigned_at` records when the pairing began.
- `unassigned_at` records when the pairing ended; `NULL` means the assignment is still active.
- `assignment_status` can record values such as `Assigned`, `Completed`, or `Cancelled`.
- `assigned_by_user_id` is optional audit information if the application has staff users.

The pairing's attributes are the assignment start/end times and status. A surrogate `id` allows assignment history to be retained. Add a rule/index so an order cannot have more than one active courier assignment at the same time. Historical assignments must not be overwritten when an order is reassigned.

### B. Restaurants and promotions

Use:

`restaurant_promotions(id PK, restaurant_id FK, promotion_id FK, starts_at, ends_at, restaurant_specific_terms NULL, is_active)`

- `restaurant_id` references `restaurants.id`.
- `promotion_id` references `promotions.id`.
- Add `UNIQUE(restaurant_id, promotion_id, starts_at)` to prevent duplicate identical campaign starts.
- `starts_at`, `ends_at`, and restaurant-specific terms belong to the relationship, because a promotion may run at different times or under different terms at different restaurants.
- `CHECK(ends_at > starts_at)`.

The supporting `promotions` relation is `promotions(id PK, name, description, discount_type, discount_value)`. The many-to-many relationship is resolved by `restaurant_promotions`.

## Exercise 4 — Crow's-foot ER diagram

See `diagrams/addis-eats-er.mmd`. It includes the six relations above plus `couriers`, and includes the assignment history relation to represent reassignment. The diagram uses these relationship sentences:

1. A customer places zero or more orders. Each order is placed by exactly one customer.
2. A restaurant receives zero or more orders. Each order is for exactly one restaurant.
3. A restaurant offers zero or more menu items. Each menu item belongs to exactly one restaurant.
4. An order contains one or more order items. Each order item belongs to exactly one order.
5. A menu item can appear in zero or more order items. Each order item refers to exactly one menu item.
6. An order has zero or one payment record. Each payment record belongs to exactly one order.
7. A courier has zero or more order-assignment records. Each assignment record refers to exactly one courier.
8. An order has zero or more assignment-history records. Each assignment record refers to exactly one order.

The optionality on the order-to-order-item side is deliberately `one or more` for a valid placed order. A draft order could temporarily have no items, but that is a separate application state and should be documented if drafts are stored.

## Exercise 5 — Justify one denormalization

**Chosen duplicate:** `orders.total_santim`.

**Read path served:** The customer order-history page and restaurant dashboard can display each order total without summing all its order lines on every read.

**Authoritative copy:** The line-level amounts in `order_items` are the source used to calculate the order total at checkout. Once the order is confirmed, `orders.total_santim` stores the agreed historical total for that order.

**How consistency is maintained:** Calculate the total from the order's item quantities and snapshot unit prices inside the same database transaction that confirms the order. Write the result to `orders.total_santim` before committing. Do not silently recalculate completed historical orders when menu prices change. If an order is legitimately amended, update the line items and total together in one transaction and record the amendment.

This is a deliberate snapshot for a read-heavy path, not accidental duplication. The order line's `unit_santim` is also a historical price snapshot, as the reading sheet explains: it is the price actually paid, not the current menu price.

## Exercise 6 — Pick the isolation level

| Operation | Isolation level | Reason |
|---|---|---|
| Courier marks an order delivered | `READ COMMITTED` plus a conditional status update | This is the PostgreSQL default and is suitable for most endpoints. The update should only succeed if the current status allows delivery, preventing an invalid transition. Use a stronger level only if the full workflow requires it. |
| Dashboard sums yesterday's totals | `REPEATABLE READ` | The report should use one consistent snapshot so multiple reads within the report do not observe different committed states. PostgreSQL's repeatable read also prevents phantoms. |
| Decrementing the last portion of doro wat | `SERIALIZABLE` | This is a stock-decrement operation where concurrent requests must not both sell the final portion. Serializable protects the business invariant; the application must be prepared to retry a serialization failure. |
| Customer views their own order history | `READ COMMITTED` | A normal read endpoint does not need a long-lived snapshot. Each statement sees committed data, which is appropriate for most endpoints. |

**Important:** Isolation does not make an external payment call transactional. As the reading sheet warns, external services must be handled outside the database transaction with a compensating action or an appropriate workflow.
