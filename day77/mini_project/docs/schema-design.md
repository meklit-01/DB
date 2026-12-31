# Addis Eats — Schema Design (Day 77 Mini-Project)

## Scope and assumptions

This design is for the Addis Eats ordering API. It is a transactional relational design intended to be implemented in PostgreSQL on Day 78. It follows the reading sheet's default of surrogate primary keys, natural-key `UNIQUE` constraints where appropriate, and 3NF before deliberate denormalization.

The design covers customers, restaurants, menu items, orders, order items, payments, couriers, courier assignment history, promotions, and restaurant-promotion pairings. The first six core relations are the six used in the exercise answers; the additional relations support courier assignment and promotions.

Canonical forms used here:
- Phone numbers are stored as strings in a canonical international form such as `+251911234567`, not as numeric values.
- Area codes are stored as uppercase codes without surrounding whitespace.
- Status values use a documented, consistent title-case vocabulary.
- Currency is stored as integer santim (not floating point birr).
- SKU and licence identifiers are trimmed and stored in a consistent case.

## Relations (3NF)

Notation: `PK` = primary key, `FK` = foreign key, `UK` = unique key. `NOT NULL` is the default unless marked `NULL`.

### `customers`
`customers(id PK, name, phone UK, area_code FK)`

- `id`: generated surrogate identifier.
- `name`: required, non-empty after trimming.
- `phone`: canonical phone string; unique under the one-account-per-phone assumption.
- `area_code`: optional reference to `areas.code` if area data is normalized into a separate relation; otherwise store `area` as a constrained domain. For the diagram in this project, use the normalized `areas` relation below.

**Final form:** `customers(id PK, name, phone UK, area_id FK NULL)`

### `areas`
`areas(id PK, name UK, code UK)`

Stores the permitted service areas. This relation makes the area domain explicit and avoids repeating area names and codes in customer and delivery records.

### `restaurants`
`restaurants(id PK, name, phone, licence_no UK)`

The surrogate `id` is referenced by other tables. A licence number is a natural candidate key, but it may be reissued and is not a stable foreign-key target.

### `menu_items`
`menu_items(sku PK, restaurant_id FK, name, unit_santim, is_available)`

A menu item belongs to one restaurant. `sku` is the item identifier used by order lines. If SKU uniqueness is only restaurant-scoped in the real business, replace the primary key with a surrogate `id` and use `UNIQUE(restaurant_id, sku)`.

### `orders`
`orders(id PK, customer_id FK, restaurant_id FK, placed_at, status, total_santim)`

An order belongs to one customer and one restaurant. `total_santim` is a deliberate historical/read-path snapshot described below.

### `order_items`
`order_items(order_id PK/FK, sku PK/FK, qty, unit_santim)`

The composite primary key `(order_id, sku)` identifies one line per menu item in an order. `unit_santim` is the historical unit price actually paid, not the current menu price.

### `payments`
`payments(id PK, order_id FK UK, amount_santim, status, paid_at NULL, provider_reference UK NULL)`

The `UNIQUE(order_id)` rule reflects the reading sheet's example of at most one payment record per order. If payment attempts or split payments are required, revise this relation to allow multiple payment records per order and give each attempt its own unique provider reference.

### `couriers`
`couriers(id PK, name, phone UK, manager_courier_id FK NULL)`

`manager_courier_id` is a self-referencing foreign key. It is nullable for a courier at the top of the reporting tree.

### `order_courier_assignments`
`order_courier_assignments(id PK, order_id FK, courier_id FK, assigned_at, unassigned_at NULL, assignment_status)`

This is the assignment-history junction relation. It preserves reassignments instead of overwriting the previous courier. A partial unique index should ensure that an order has at most one active assignment (`unassigned_at IS NULL`) at a time.

### `promotions`
`promotions(id PK, name, description NULL, discount_type, discount_value, starts_at, ends_at)`

A promotion can be associated with many restaurants.

### `restaurant_promotions`
`restaurant_promotions(id PK, restaurant_id FK, promotion_id FK, starts_at, ends_at, restaurant_specific_terms NULL, is_active)`

This resolves the many-to-many relationship between restaurants and promotions. The pairing has its own schedule and optional restaurant-specific terms.

## Foreign-key delete rules

| Child relation / FK | Parent | Delete rule | Reason |
|---|---|---|---|
| `customers.area_id` | `areas.id` | `RESTRICT` | Do not remove an area while customers still reference it; update or reassign those customers first. |
| `menu_items.restaurant_id` | `restaurants.id` | `RESTRICT` | Preserve menu and sales history; deactivate a restaurant rather than deleting it. |
| `orders.customer_id` | `customers.id` | `RESTRICT` | Keep the financial/order record; anonymise the person instead of deleting the customer row. |
| `orders.restaurant_id` | `restaurants.id` | `RESTRICT` | Preserve the restaurant reference on historical orders. |
| `order_items.order_id` | `orders.id` | `CASCADE` | An order line has no meaning without its parent order. |
| `order_items.sku` | `menu_items.sku` | `RESTRICT` | Do not delete a menu item referenced by historical order lines. Mark it unavailable instead. |
| `payments.order_id` | `orders.id` | `RESTRICT` | Preserve payment and financial history with its order. |
| `order_courier_assignments.order_id` | `orders.id` | `CASCADE` | Assignment rows are dependent history for the order; in production, orders should normally be retained rather than deleted. |
| `order_courier_assignments.courier_id` | `couriers.id` | `RESTRICT` | Retain courier identity in assignment history; deactivate the courier instead. |
| `couriers.manager_courier_id` | `couriers.id` | `SET NULL` | If a manager courier is removed, keep the reporting courier and clear only the manager reference. |
| `restaurant_promotions.restaurant_id` | `restaurants.id` | `CASCADE` | The pairing row has no meaning without the restaurant. |
| `restaurant_promotions.promotion_id` | `promotions.id` | `CASCADE` | The pairing row has no meaning without the promotion. |

## CHECK constraints and column rules

| Relation | Column(s) | Intended rule |
|---|---|---|
| `customers` | `name` | `CHECK (length(trim(name)) > 0)` |
| `customers` | `phone` | Canonical phone format; for Ethiopia, a suitable form is `+251` followed by the national number. Validate format at the API boundary and with a database check if the accepted format is fixed. |
| `areas` | `name`, `code` | Both non-empty; `code` uppercase and trimmed. Seed only the service areas the business actually supports. |
| `restaurants` | `name`, `phone`, `licence_no` | Name and licence non-empty; phone stored in canonical string form. `licence_no` is `UNIQUE`. |
| `menu_items` | `name` | `CHECK (length(trim(name)) > 0)` |
| `menu_items` | `unit_santim` | `CHECK (unit_santim >= 0)` |
| `menu_items` | `is_available` | Boolean, `NOT NULL`. |
| `orders` | `status` | `CHECK (status IN ('Pending','Confirmed','Preparing','Ready','OutForDelivery','Delivered','Cancelled'))` |
| `orders` | `total_santim` | `CHECK (total_santim >= 0)` |
| `order_items` | `qty` | `CHECK (qty > 0)` |
| `order_items` | `unit_santim` | `CHECK (unit_santim >= 0)` |
| `payments` | `amount_santim` | `CHECK (amount_santim >= 0)` |
| `payments` | `status` | `CHECK (status IN ('Pending','Succeeded','Failed','Refunded'))` |
| `payments` | `paid_at` | Nullable until payment succeeds. |
| `couriers` | `name` | `CHECK (length(trim(name)) > 0)` |
| `order_courier_assignments` | `assignment_status` | `CHECK (assignment_status IN ('Assigned','Completed','Cancelled'))` |
| `order_courier_assignments` | `unassigned_at` | `CHECK (unassigned_at IS NULL OR unassigned_at >= assigned_at)` |
| `promotions` | `discount_type` | `CHECK (discount_type IN ('Percentage','FixedAmount'))` |
| `promotions` | `discount_value` | `CHECK (discount_value > 0)`; percentage discounts must also be at most 100. |
| `promotions` | `ends_at` | `CHECK (ends_at > starts_at)` |
| `restaurant_promotions` | `ends_at` | `CHECK (ends_at > starts_at)` |
| `restaurant_promotions` | `is_active` | Boolean, `NOT NULL`. |

All required identifiers, timestamps, status fields, and foreign keys should be `NOT NULL` unless explicitly marked nullable above. `NULL` is reserved for unknown/not-yet-applicable values, not empty strings.

## Relationships and cardinality

1. A customer places zero or more orders; each order belongs to exactly one customer.
2. A restaurant receives zero or more orders; each order is for exactly one restaurant.
3. A restaurant offers zero or more menu items; each menu item belongs to exactly one restaurant.
4. An order contains one or more order items; each order item belongs to exactly one order.
5. A menu item appears in zero or more order items; each order item references exactly one menu item.
6. An order has zero or one payment record; each payment record belongs to exactly one order.
7. An order has zero or more courier assignment records; each assignment record belongs to exactly one order.
8. A courier has zero or more assignment records; each assignment record belongs to exactly one courier.
9. A courier may report to zero or one manager courier; a manager courier may have zero or more reporting couriers.
10. A restaurant participates in zero or more restaurant-promotion pairings; each pairing belongs to exactly one restaurant.
11. A promotion is used in zero or more restaurant-promotion pairings; each pairing belongs to exactly one promotion.
12. An area may be associated with zero or more customers; each customer has zero or one area.

## Deliberate denormalization and authoritative copies

| Duplicated value | Read path | Authoritative copy | Keeping it correct |
|---|---|---|---|
| `orders.total_santim` | Customer order history and restaurant dashboard | Sum of `order_items.qty * order_items.unit_santim` at order confirmation | Calculate and write the total in the same transaction as confirming the order. If an order is amended, update lines and total in one transaction. |
| `order_items.unit_santim` compared with `menu_items.unit_santim` | Historical invoice and receipt | `order_items.unit_santim` is authoritative for the historical order; `menu_items.unit_santim` is the current selling price | Snapshot the current menu price when the order is placed. Never rewrite old order-line prices when the menu price changes. |

These are deliberate historical/read-path snapshots, not accidental copies. The current menu price and the price actually paid represent different facts.

## Transaction and isolation notes

- Marking an order delivered: use PostgreSQL `READ COMMITTED` with a conditional status transition so only an eligible order can move to `Delivered`.
- Dashboard totals: use `REPEATABLE READ` when multiple report queries must share one consistent snapshot.
- Decrementing the last food portion: use `SERIALIZABLE` and retry serialization failures; this protects the stock invariant under concurrent orders.
- Customer order history: `READ COMMITTED` is sufficient for a typical read endpoint.
- Keep external payment-provider calls outside the database transaction. Use a compensating action/workflow because a database rollback cannot reverse a payment provider's external action.

## Design decisions and limitations

- The one-payment-per-order rule follows the reading sheet's crow's-foot example. A real payment integration that supports multiple attempts or split payments needs a different cardinality.
- `menu_items.sku` is assumed globally unique. If it is only unique within a restaurant, use a surrogate menu-item ID and a composite `UNIQUE(restaurant_id, sku)`.
- The list of order and payment statuses is a proposed application vocabulary and should match the API's canonical values before migration.
- Phone-format validation should use one agreed canonical format consistently in API validation and database constraints.
