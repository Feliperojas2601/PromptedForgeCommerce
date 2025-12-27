# Inventory Service

## 1. Service Name

**Inventory Service**

Technical Identifier: `inventory-service`

## 2. General Description

The Inventory Service manages stock levels and inventory reservations for all products in the PromptedForgeCommerce platform. It ensures accurate stock tracking, prevents overselling through pessimistic locking, and manages stock reservations for pending orders.

### Primary Responsibility

Track available stock quantities per SKU, handle stock reservations for orders, and prevent overselling through database-level constraints and transactions.

### Out of Scope

- **Product Information**: Managed by Product Catalog Service
- **Warehouse Management**: Physical warehouse operations
- **Supplier Management**: Purchase orders and supplier relationships

## 3. Domain Context

### Bounded Context

**Inventory Management**

Focuses on stock quantities, availability, and reservations.

### Responsibility Boundaries

**In Scope**:
- Track stock levels per SKU
- Reserve stock for pending orders
- Release reservations on cancellation/timeout
- Stock adjustments (receiving, corrections)
- Low stock alerting
- Prevent overselling via database constraints

**Out of Scope**:
- Product details (Product Catalog Service)
- Order details (Order Service)
- Warehouse locations (future feature)

### Relationship with Other Services

- **Upstream**: API Gateway, Cart Service, Order Service
- **Event Publishers**: `inventory.reserved`, `inventory.released`, `inventory.low`, `inventory.out_of_stock`
- **Event Consumers**: `order.cancelled` (release stock), `order.expired`

## 4. Role within the Architecture

### Service Type

**Domain Service** - Critical business capability

### Dependencies

- PostgreSQL (transactional stock data)
- RabbitMQ (events)
- Order Service (REST - verify order exists)

## 5. Architecture and Design Principles

### Architectural Style

**Clean Architecture** with strong transactional guarantees

### Relevant Patterns

- **Pessimistic Locking**: `SELECT FOR UPDATE` to prevent race conditions
- **Repository Pattern**: Abstract database access
- **Domain Events**: Stock changes publish events
- **Saga Pattern**: Participate in order creation saga

### Applied Principles

- **ACID Transactions**: Critical for stock operations
- **Idempotency**: Reservation requests are idempotent
- **Fail-Safe**: Prefer stock release over holding indefinitely

## 6. Use Cases / Capabilities

### UC-01: Check Stock Availability

**Description**: Query available stock for a SKU.

**Steps**:
1. Receive SKU from request
2. Query stock table
3. Calculate available = total - reserved
4. Return availability

**Expected Outcome**: Current stock level returned.

---

### UC-02: Reserve Stock for Order

**Description**: Reserve stock quantity for a pending order.

**Steps**:
1. Start database transaction
2. Lock stock row (`SELECT FOR UPDATE`)
3. Check sufficient available stock
4. Create reservation record
5. Decrement available quantity
6. Commit transaction
7. Publish `inventory.reserved` event

**Expected Outcome**: Stock reserved, order can proceed.

---

### UC-03: Release Stock Reservation

**Description**: Free reserved stock (order cancelled/expired).

**Steps**:
1. Find reservation by ID
2. Delete reservation record
3. Increment available quantity
4. Publish `inventory.released` event

**Expected Outcome**: Stock available again.

---

### UC-04: Adjust Stock (Admin)

**Description**: Manual stock adjustment (receiving, corrections).

**Steps**:
1. Validate admin permission
2. Create adjustment record (audit trail)
3. Update stock quantity
4. Publish `inventory.adjusted` event

**Expected Outcome**: Stock quantity updated with audit trail.

---

### UC-05: Low Stock Alert

**Description**: Alert when stock falls below threshold.

**Steps**:
1. After any stock change, check threshold
2. If below threshold, publish `inventory.low` event
3. Notification Service sends alert to admins

**Expected Outcome**: Admin notified of low stock.

## 7. API / Endpoints

### Stock Query Endpoints

**GET /api/v1/inventory/:sku**

Get stock level for a SKU.

**Response** (200 OK):
```json
{
  "sku": "TSHIRT-BLU-M",
  "totalQuantity": 100,
  "reservedQuantity": 15,
  "availableQuantity": 85,
  "lowStockThreshold": 10,
  "isLowStock": false,
  "lastUpdated": "2025-12-27T10:00:00Z"
}
```

---

**POST /api/v1/inventory/check-availability**

Bulk availability check (for cart validation).

**Request**:
```json
{
  "items": [
    {"sku": "TSHIRT-BLU-M", "quantity": 2},
    {"sku": "JEANS-BLK-32", "quantity": 1}
  ]
}
```

**Response** (200 OK):
```json
{
  "available": true,
  "items": [
    {"sku": "TSHIRT-BLU-M", "requested": 2, "available": 85, "canFulfill": true},
    {"sku": "JEANS-BLK-32", "requested": 1, "available": 0, "canFulfill": false}
  ]
}
```

---

### Reservation Endpoints

**POST /api/v1/inventory/reserve**

Reserve stock for an order.

**Request**:
```json
{
  "orderId": "order-uuid-123",
  "items": [
    {"sku": "TSHIRT-BLU-M", "quantity": 2}
  ],
  "ttlMinutes": 30
}
```

**Response** (201 Created):
```json
{
  "reservationId": "res-uuid-456",
  "orderId": "order-uuid-123",
  "items": [
    {"sku": "TSHIRT-BLU-M", "quantity": 2, "reserved": true}
  ],
  "expiresAt": "2025-12-27T10:30:00Z"
}
```

**Error** (409 Conflict - Insufficient Stock):
```json
{
  "error": "InsufficientStock",
  "message": "Not enough stock available",
  "details": [
    {"sku": "TSHIRT-BLU-M", "requested": 2, "available": 1}
  ]
}
```

---

**POST /api/v1/inventory/release**

Release a stock reservation.

**Request**:
```json
{
  "reservationId": "res-uuid-456"
}
```

**Response** (200 OK):
```json
{
  "message": "Reservation released successfully",
  "itemsReleased": 2
}
```

---

### Admin Endpoints

**POST /api/v1/inventory/adjust** (Admin only)

Adjust stock quantity.

**Request**:
```json
{
  "sku": "TSHIRT-BLU-M",
  "quantityChange": 50,
  "reason": "New shipment received",
  "reference": "PO-2025-001"
}
```

**Response** (200 OK):
```json
{
  "sku": "TSHIRT-BLU-M",
  "previousQuantity": 100,
  "newQuantity": 150,
  "adjustmentId": "adj-uuid-789"
}
```

---

**GET /api/v1/inventory/low-stock** (Admin only)

List items below stock threshold.

**Response** (200 OK):
```json
{
  "items": [
    {
      "sku": "TSHIRT-RED-S",
      "availableQuantity": 5,
      "threshold": 10,
      "recommendedOrder": 50
    }
  ]
}
```

## 8. Contracts and Events

### Events Published

**inventory.reserved**
```json
{
  "eventType": "inventory.reserved",
  "data": {
    "reservationId": "res-uuid-456",
    "orderId": "order-uuid-123",
    "sku": "TSHIRT-BLU-M",
    "quantity": 2,
    "expiresAt": "2025-12-27T10:30:00Z"
  }
}
```

**inventory.released**
```json
{
  "eventType": "inventory.released",
  "data": {
    "reservationId": "res-uuid-456",
    "sku": "TSHIRT-BLU-M",
    "quantity": 2
  }
}
```

**inventory.low**
```json
{
  "eventType": "inventory.low",
  "data": {
    "sku": "TSHIRT-RED-S",
    "availableQuantity": 5,
    "threshold": 10
  }
}
```

### Events Consumed

**order.cancelled** - Release stock reservation
**order.expired** - Release expired reservation

## 9. Data Model

### PostgreSQL Schema

```sql
CREATE TABLE inventory (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  sku VARCHAR(100) UNIQUE NOT NULL,
  total_quantity INT NOT NULL DEFAULT 0,
  reserved_quantity INT NOT NULL DEFAULT 0,
  low_stock_threshold INT NOT NULL DEFAULT 10,
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  CONSTRAINT chk_quantities CHECK (total_quantity >= 0 AND reserved_quantity >= 0 AND reserved_quantity <= total_quantity)
);

CREATE TABLE stock_reservations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL,
  sku VARCHAR(100) NOT NULL REFERENCES inventory(sku),
  quantity INT NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE stock_adjustments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  sku VARCHAR(100) NOT NULL REFERENCES inventory(sku),
  quantity_change INT NOT NULL,
  reason VARCHAR(255),
  reference VARCHAR(100),
  adjusted_by UUID NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_inventory_sku ON inventory(sku);
CREATE INDEX idx_reservations_order ON stock_reservations(order_id);
CREATE INDEX idx_reservations_expires ON stock_reservations(expires_at);
```

## 10. Configuration

```env
PORT=3003
DATABASE_URL=postgresql://user:pass@localhost:5432/inventory
RABBITMQ_URL=amqp://localhost:5672
LOW_STOCK_THRESHOLD=10
RESERVATION_TTL_MINUTES=30
CLEANUP_JOB_INTERVAL_MINUTES=5
```

## 11. Local Execution

```bash
cd services/inventory-service
npm install
npm run migration:run
npm run start:dev
```

## 12. Testing

- Unit tests: Stock calculation logic
- Integration tests: Concurrent reservation requests
- Load tests: High-volume stock updates

```bash
npm run test
npm run test:e2e
```

## 13. Observability

### Metrics
- `inventory_reservations_total{status}`
- `inventory_stock_level{sku}`
- `inventory_low_stock_alerts_total`

### Health Checks
- Database connectivity
- Reservation cleanup job status

## 14. Design Decisions

### Decision 1: PostgreSQL with Pessimistic Locking

**Rationale**: ACID transactions critical for inventory. `SELECT FOR UPDATE` prevents race conditions.

### Decision 2: Reservation TTL

**Rationale**: Auto-expire reservations to prevent stock being held indefinitely if order fails.

### Decision 3: Database Constraints

**Rationale**: `CHECK` constraints ensure reserved quantity never exceeds total quantity.

## 15. Versioning and Compatibility

**Current**: `/api/v1`

Breaking changes: Changing reservation structure, SKU format.

## 16. Security

- Stock adjustments: Admin only
- Reservation release: Verify order ownership or admin
- Audit trail: All adjustments logged with user ID

