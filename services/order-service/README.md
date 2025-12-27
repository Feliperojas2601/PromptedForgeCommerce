# Order Service

## 1. Service Name

**Order Service**

Technical Identifier: `order-service`

## 2. General Description

The Order Service orchestrates the order creation process, manages the order lifecycle from creation to delivery, and coordinates with Inventory, Payment, and Shipping services. It acts as a saga orchestrator ensuring distributed transaction consistency.

### Primary Responsibility

Create and manage orders through their entire lifecycle, coordinating stock reservation, payment processing, and shipping fulfillment.

### Out of Scope

- **Payment Processing**: Delegated to Payment Service
- **Shipping Label Generation**: Delegated to Shipping Service
- **Inventory Management**: Delegated to Inventory Service
- **Product Catalog**: Fetched from Product Catalog Service

## 3. Domain Context

### Bounded Context

**Order Management**

### Responsibility Boundaries

**In Scope**:
- Order creation from shopping cart
- Order state machine (pending → confirmed → shipped → delivered)
- Order cancellation and refunds
- Order history queries
- Saga orchestration for distributed transactions
- Compensation logic for failures

**Out of Scope**:
- Payment gateway integration (Payment Service)
- Carrier integration (Shipping Service)
- Inventory stock levels (Inventory Service)

## 4. Role within the Architecture

### Service Type

**Domain Service (Orchestrator)**

### Dependencies

- PostgreSQL (order data)
- RabbitMQ (event-driven orchestration)
- Cart Service (REST - get cart contents)
- Inventory Service (REST - reserve stock)
- Payment Service (REST - authorize payment)
- User Service (REST - get shipping address)

## 5. Architecture and Design Principles

### Architectural Style

**Clean Architecture** + **Saga Pattern** for distributed transactions

### Relevant Patterns

- **Saga Orchestrator**: Coordinates order creation workflow
- **State Machine**: Order status transitions
- **Compensation**: Rollback on failures (release stock, refund payment)
- **Outbox Pattern**: Reliable event publishing
- **Idempotency**: Duplicate order prevention

### Applied Principles

- **Single Responsibility**: Each use case handles one state transition
- **Eventual Consistency**: Events for async operations
- **Fail-Safe**: Compensation on any step failure

## 6. Use Cases / Capabilities

### UC-01: Create Order from Cart

**Description**: Convert shopping cart to order with stock reservation and payment.

**Saga Steps**:
1. Validate cart contents
2. **Reserve Stock** (Inventory Service REST)
   - On failure: Cancel order
3. **Authorize Payment** (Payment Service REST)
   - On failure: Release stock, cancel order
4. Create order entity
5. Clear cart
6. **Publish order.created event** (async)
   - Notification Service sends confirmation email
   - Shipping Service prepares shipment

**Expected Outcome**: Order created successfully.

**Compensation**: If any step fails, rollback all previous steps.

---

### UC-02: Confirm Order

**Description**: Mark order as confirmed after payment capture.

**Steps**:
1. Receive `payment.captured` event
2. Update order status to "confirmed"
3. Publish `order.confirmed` event

**Expected Outcome**: Order confirmed, ready for shipping.

---

### UC-03: Cancel Order

**Description**: Cancel order and refund.

**Steps**:
1. Validate order can be cancelled (not yet shipped)
2. **Release Stock** (Inventory Service REST)
3. **Refund Payment** (Payment Service REST)
4. Update order status to "cancelled"
5. Publish `order.cancelled` event

**Expected Outcome**: Order cancelled, stock released, payment refunded.

---

### UC-04: Mark Order as Shipped

**Description**: Update order when shipment is sent.

**Steps**:
1. Receive `shipment.shipped` event
2. Update order status to "shipped"
3. Store tracking number
4. Publish `order.shipped` event

**Expected Outcome**: User notified of shipment.

---

### UC-05: Mark Order as Delivered

**Description**: Complete order lifecycle.

**Steps**:
1. Receive `shipment.delivered` event
2. Update order status to "delivered"
3. Publish `order.delivered` event

**Expected Outcome**: Order complete.

---

### UC-06: Get Order History

**Description**: Retrieve user's past orders.

**Steps**:
1. Query orders by user ID
2. Apply filters (status, date range)
3. Return paginated results

**Expected Outcome**: List of orders.

---

### UC-07: Get Order Details

**Description**: Retrieve full order information.

**Steps**:
1. Verify user owns order or is admin
2. Fetch order with all items
3. Include tracking information

**Expected Outcome**: Complete order details.

## 7. API / Endpoints

**POST /api/v1/orders**

Create order from cart.

**Request**:
```json
{
  "shippingAddressId": "addr-uuid-123",
  "paymentMethodId": "pm-uuid-456"
}
```

**Response** (201 Created):
```json
{
  "orderId": "order-uuid-789",
  "orderNumber": "ORD-2025-001234",
  "status": "pending",
  "items": [
    {
      "productId": "prod-uuid-1",
      "sku": "TSHIRT-BLU-M",
      "name": "Classic Blue T-Shirt",
      "price": 29.99,
      "quantity": 2,
      "subtotal": 59.98
    }
  ],
  "subtotal": 59.98,
  "shipping": 9.99,
  "tax": 6.29,
  "total": 76.26,
  "shippingAddress": {...},
  "createdAt": "2025-12-27T10:00:00Z"
}
```

---

**GET /api/v1/orders**

List user's orders.

**Query Parameters**:
- `page`, `limit` (pagination)
- `status` (filter by status)
- `fromDate`, `toDate` (date range)

**Response** (200 OK):
```json
{
  "orders": [
    {
      "orderId": "order-uuid-789",
      "orderNumber": "ORD-2025-001234",
      "status": "shipped",
      "total": 76.26,
      "itemCount": 2,
      "createdAt": "2025-12-27T10:00:00Z",
      "trackingNumber": "1Z999AA10123456784"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45
  }
}
```

---

**GET /api/v1/orders/:id**

Get order details.

**Response** (200 OK): Full order object with all items, addresses, tracking.

---

**POST /api/v1/orders/:id/cancel**

Cancel order.

**Response** (200 OK):
```json
{
  "orderId": "order-uuid-789",
  "status": "cancelled",
  "refundId": "ref-uuid-123",
  "refundAmount": 76.26,
  "message": "Order cancelled successfully. Refund processed."
}
```

---

**GET /api/v1/orders/:id/tracking**

Get shipment tracking.

**Response** (200 OK):
```json
{
  "orderId": "order-uuid-789",
  "trackingNumber": "1Z999AA10123456784",
  "carrier": "UPS",
  "status": "in_transit",
  "estimatedDelivery": "2025-12-30T18:00:00Z",
  "trackingUrl": "https://ups.com/track/1Z999AA10123456784"
}
```

## 8. Contracts and Events

### Events Published

**order.created**
```json
{
  "eventType": "order.created",
  "data": {
    "orderId": "order-uuid-789",
    "userId": "user-uuid-456",
    "items": [...],
    "total": 76.26,
    "shippingAddress": {...}
  }
}
```

**order.confirmed**, **order.shipped**, **order.delivered**, **order.cancelled**

Similar structure with status-specific data.

### Events Consumed

**payment.captured** → Confirm order
**payment.failed** → Cancel order (compensation)
**shipment.shipped** → Update tracking
**shipment.delivered** → Mark delivered

## 9. Data Model

### PostgreSQL Schema

```sql
CREATE TABLE orders (
  id UUID PRIMARY KEY,
  order_number VARCHAR(50) UNIQUE NOT NULL,
  user_id UUID NOT NULL,
  status VARCHAR(20) NOT NULL,
  subtotal DECIMAL(10,2) NOT NULL,
  shipping DECIMAL(10,2) NOT NULL,
  tax DECIMAL(10,2) NOT NULL,
  total DECIMAL(10,2) NOT NULL,
  shipping_address_id UUID NOT NULL,
  payment_method_id UUID NOT NULL,
  payment_id UUID,
  reservation_id UUID,
  tracking_number VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE order_items (
  id UUID PRIMARY KEY,
  order_id UUID NOT NULL REFERENCES orders(id),
  product_id UUID NOT NULL,
  sku VARCHAR(100) NOT NULL,
  name VARCHAR(255) NOT NULL,
  price DECIMAL(10,2) NOT NULL,
  quantity INT NOT NULL,
  subtotal DECIMAL(10,2) NOT NULL
);

CREATE TABLE order_status_history (
  id UUID PRIMARY KEY,
  order_id UUID NOT NULL REFERENCES orders(id),
  from_status VARCHAR(20),
  to_status VARCHAR(20) NOT NULL,
  changed_at TIMESTAMP DEFAULT NOW(),
  changed_by UUID,
  notes TEXT
);
```

## 10. Configuration

```env
PORT=3005
DATABASE_URL=postgresql://user:pass@localhost:5432/orders
RABBITMQ_URL=amqp://localhost:5672
CART_SERVICE_URL=http://localhost:3004
INVENTORY_SERVICE_URL=http://localhost:3003
PAYMENT_SERVICE_URL=http://localhost:3006
USER_SERVICE_URL=http://localhost:3001
ORDER_NUMBER_PREFIX=ORD
SAGA_TIMEOUT_SECONDS=60
```

## 11. Local Execution

```bash
cd services/order-service
npm install
npm run migration:run
npm run start:dev
```

## 12. Testing

### Unit Tests
- Order state machine transitions
- Saga compensation logic
- Order number generation

### Integration Tests
- Full order creation flow
- Saga failure scenarios
- Event publishing/consumption

```bash
npm run test
npm run test:e2e
```

## 13. Observability

### Metrics
- `orders_created_total{status}`
- `orders_cancelled_total`
- `order_creation_duration_seconds`
- `saga_failures_total{step}`

### Logging
- Each saga step logged
- Compensation actions logged
- Order state transitions logged

## 14. Design Decisions

### Decision 1: Saga Orchestrator Pattern

**Rationale**: Order creation requires coordinating multiple services. Saga provides clear compensation logic.

**Alternative**: Choreography (event-driven) - more complex to debug.

---

### Decision 2: Outbox Pattern for Events

**Rationale**: Ensure events are published even if service crashes after database commit.

**Implementation**: Events stored in database, background job publishes them.

---

### Decision 3: Idempotent Order Creation

**Rationale**: Prevent duplicate orders from retry/double-click.

**Implementation**: Client generates `idempotencyKey`, store in database.

## 15. Versioning and Compatibility

**Current**: `/api/v1`

### Breaking Changes
- Changing order status enum values
- Removing order fields

## 16. Security

### Authorization
- Users can only access their own orders
- Admins can access all orders
- Order cancellation verified against order owner

### Data Protection
- Shipping addresses stored denormalized (not references)
- Payment details never stored (only reference IDs)

