# Payment Service

## 1. Service Name

**Payment Service**

Technical Identifier: `payment-service`

## 2. General Description

The Payment Service handles all payment processing operations including authorization, capture, refunds, and payment method management. It integrates with external payment gateways (Stripe) while maintaining PCI compliance by never storing raw card data.

### Primary Responsibility

Process payments securely through external gateways, manage payment methods, handle refunds, and ensure idempotent payment processing.

### Out of Scope

- **Order Management**: Handled by Order Service
- **Invoice Generation**: Future feature
- **Tax Calculation**: Order Service responsibility
- **Fraud Detection**: Basic validation only (advanced fraud detection is future)

## 3. Domain Context

### Bounded Context

**Payment Processing**

### Responsibility Boundaries

**In Scope**:
- Payment authorization and capture
- Payment method tokenization (via Stripe)
- Refund processing
- Payment status tracking
- Webhook handling from payment gateways
- Idempotent payment operations

**Out of Scope**:
- Storing raw card data (PCI compliance)
- Complex fraud detection (use gateway's built-in)
- Currency conversion (single currency USD for MVP)

## 4. Role within the Architecture

### Service Type

**Domain Service** (Critical financial operations)

### Dependencies

- PostgreSQL (payment records)
- Stripe API (payment gateway)
- RabbitMQ (event publishing)
- Order Service (REST - verify order exists)

## 5. Architecture and Design Principles

### Architectural Style

**Clean Architecture** with external gateway integration

### Relevant Patterns

- **Anti-Corruption Layer**: Isolate Stripe API from domain
- **Idempotency**: Use idempotency keys to prevent duplicate charges
- **Event Sourcing**: Store all payment state transitions
- **Webhook Handler**: Process async payment gateway events

### Applied Principles

- **PCI Compliance**: Never store card data, use tokens
- **Fail-Safe**: Always prefer refund over uncertain state
- **Audit Trail**: Log all payment operations

## 6. Use Cases / Capabilities

### UC-01: Authorize Payment

**Description**: Reserve funds for an order without capturing.

**Steps**:
1. Validate order exists
2. Call Stripe API to authorize payment
3. Store payment record with status "authorized"
4. Publish `payment.authorized` event

**Expected Outcome**: Funds reserved, order can proceed.

---

### UC-02: Capture Payment

**Description**: Capture previously authorized funds.

**Steps**:
1. Validate payment exists and is authorized
2. Call Stripe API to capture
3. Update payment status to "captured"
4. Publish `payment.captured` event

**Expected Outcome**: Funds transferred, order confirmed.

---

### UC-03: Process Immediate Charge

**Description**: Authorize and capture in one step (for guest checkout).

**Steps**:
1. Call Stripe API to charge
2. Store payment record with status "captured"
3. Publish `payment.captured` event

**Expected Outcome**: Payment completed immediately.

---

### UC-04: Refund Payment

**Description**: Return funds to customer.

**Steps**:
1. Validate payment exists and is captured
2. Call Stripe API to refund
3. Create refund record
4. Publish `payment.refunded` event

**Expected Outcome**: Funds returned to customer.

---

### UC-05: Save Payment Method

**Description**: Tokenize and save payment method for future use.

**Steps**:
1. Call Stripe API to create payment method
2. Store payment method token (not card data)
3. Associate with user

**Expected Outcome**: Payment method saved securely.

---

### UC-06: Handle Webhook (Async)

**Description**: Process payment gateway events.

**Steps**:
1. Verify webhook signature (Stripe)
2. Parse event payload
3. Update payment status if needed
4. Publish domain event

**Expected Outcome**: System state synchronized with gateway.

## 7. API / Endpoints

**POST /api/v1/payments/authorize**

Authorize payment for order.

**Request**:
```json
{
  "orderId": "order-uuid-123",
  "amount": 76.26,
  "paymentMethodId": "pm_stripe_token",
  "idempotencyKey": "idem-uuid-456"
}
```

**Response** (200 OK):
```json
{
  "paymentId": "pay-uuid-789",
  "status": "authorized",
  "amount": 76.26,
  "currency": "USD",
  "gatewayId": "pi_stripe_123",
  "expiresAt": "2025-12-27T17:00:00Z"
}
```

---

**POST /api/v1/payments/:id/capture**

Capture authorized payment.

**Response** (200 OK):
```json
{
  "paymentId": "pay-uuid-789",
  "status": "captured",
  "amount": 76.26,
  "capturedAt": "2025-12-27T10:05:00Z"
}
```

---

**POST /api/v1/payments/:id/refund**

Refund payment.

**Request**:
```json
{
  "amount": 76.26,
  "reason": "Customer requested cancellation"
}
```

**Response** (200 OK):
```json
{
  "refundId": "ref-uuid-123",
  "paymentId": "pay-uuid-789",
  "amount": 76.26,
  "status": "refunded",
  "refundedAt": "2025-12-27T10:10:00Z"
}
```

---

**GET /api/v1/payment-methods**

List user's saved payment methods.

**Response** (200 OK):
```json
{
  "paymentMethods": [
    {
      "id": "pm-uuid-1",
      "type": "card",
      "brand": "visa",
      "last4": "4242",
      "expiryMonth": 12,
      "expiryYear": 2027,
      "isDefault": true
    }
  ]
}
```

---

**POST /api/v1/payment-methods**

Add payment method.

**Request**:
```json
{
  "stripeToken": "tok_visa",
  "isDefault": false
}
```

**Response** (201 Created): Returns payment method object.

---

**DELETE /api/v1/payment-methods/:id**

Remove payment method.

---

**POST /api/v1/payments/webhook** (Stripe webhook)

Handle async payment gateway events (signature verified).

## 8. Contracts and Events

### Events Published

**payment.authorized**
```json
{
  "eventType": "payment.authorized",
  "data": {
    "paymentId": "pay-uuid-789",
    "orderId": "order-uuid-123",
    "amount": 76.26,
    "currency": "USD"
  }
}
```

**payment.captured**
```json
{
  "eventType": "payment.captured",
  "data": {
    "paymentId": "pay-uuid-789",
    "orderId": "order-uuid-123",
    "amount": 76.26
  }
}
```

**payment.failed**
```json
{
  "eventType": "payment.failed",
  "data": {
    "paymentId": "pay-uuid-789",
    "orderId": "order-uuid-123",
    "reason": "insufficient_funds",
    "message": "Card declined - insufficient funds"
  }
}
```

**payment.refunded**

### Events Consumed

**order.created** → Authorize payment (in saga orchestration)

## 9. Data Model

### PostgreSQL Schema

```sql
CREATE TABLE payments (
  id UUID PRIMARY KEY,
  order_id UUID NOT NULL,
  user_id UUID NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'USD',
  status VARCHAR(20) NOT NULL,
  gateway VARCHAR(20) NOT NULL DEFAULT 'stripe',
  gateway_id VARCHAR(255),
  payment_method_id UUID,
  idempotency_key VARCHAR(255) UNIQUE,
  authorized_at TIMESTAMP,
  captured_at TIMESTAMP,
  failed_at TIMESTAMP,
  failure_reason TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE refunds (
  id UUID PRIMARY KEY,
  payment_id UUID NOT NULL REFERENCES payments(id),
  amount DECIMAL(10,2) NOT NULL,
  reason TEXT,
  gateway_refund_id VARCHAR(255),
  status VARCHAR(20) NOT NULL,
  refunded_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE payment_methods (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  gateway VARCHAR(20) NOT NULL DEFAULT 'stripe',
  gateway_method_id VARCHAR(255) NOT NULL,
  type VARCHAR(20) NOT NULL,
  brand VARCHAR(50),
  last4 VARCHAR(4),
  expiry_month INT,
  expiry_year INT,
  is_default BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_payments_order ON payments(order_id);
CREATE INDEX idx_payments_idempotency ON payments(idempotency_key);
CREATE INDEX idx_payment_methods_user ON payment_methods(user_id);
```

## 10. Configuration

```env
PORT=3006
DATABASE_URL=postgresql://user:pass@localhost:5432/payments
RABBITMQ_URL=amqp://localhost:5672
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_API_VERSION=2023-10-16
ORDER_SERVICE_URL=http://localhost:3005
PAYMENT_AUTHORIZATION_TTL_HOURS=7
```

## 11. Local Execution

```bash
cd services/payment-service
npm install
npm run migration:run
npm run start:dev
```

### Stripe CLI for Webhooks (Development)

```bash
stripe listen --forward-to localhost:3006/api/v1/payments/webhook
```

## 12. Testing

### Unit Tests
- Payment state transitions
- Idempotency key validation
- Refund calculation logic

### Integration Tests
- Stripe API integration (use test mode)
- Webhook signature verification
- Idempotent payment processing

```bash
npm run test
npm run test:e2e
```

### Stripe Test Cards

```
Success: 4242424242424242
Decline: 4000000000000002
Insufficient Funds: 4000000000009995
```

## 13. Observability

### Metrics
- `payments_authorized_total{status}`
- `payments_captured_total`
- `payments_failed_total{reason}`
- `payments_refunded_total`
- `payment_gateway_latency_seconds`

### Logging
- All payment operations logged (sanitize card data)
- Gateway API calls logged
- Webhook events logged

### Alerts
- High payment failure rate
- Gateway API errors
- Webhook processing failures

## 14. Design Decisions

### Decision 1: Stripe as Payment Gateway

**Rationale**: Industry-standard, excellent API, handles PCI compliance.

**Alternative**: PayPal, Braintree (can add later via abstraction).

---

### Decision 2: Authorize-Capture Pattern

**Rationale**: Reserve funds during order creation, capture only after fulfillment checks.

**Trade-off**: More complex than immediate charge, but provides better UX for order failures.

---

### Decision 3: Payment Method Tokenization

**Rationale**: PCI compliance - never touch raw card data.

**Implementation**: Stripe handles tokenization, we only store tokens.

---

### Decision 4: Idempotency Keys

**Rationale**: Prevent duplicate charges from retries.

**Implementation**: Client generates UUID, stored in database with unique constraint.

## 15. Versioning and Compatibility

**Current**: `/api/v1`

### Breaking Changes
- Changing payment status enum
- Removing payment method fields

### Stripe API Versioning
- Pin to specific Stripe API version
- Test thoroughly before upgrading

## 16. Security

### PCI Compliance
- **Never store raw card data**
- Only store Stripe tokens
- TLS 1.2+ for all API calls
- Webhook signature verification

### Authorization
- Users can only access their own payment methods
- Payment operations verified against order owner
- Refunds: Admin or automated (order cancellation)

### Webhook Security
- Verify Stripe signature on all webhook events
- Prevent replay attacks (check event ID processed)
- Use HTTPS endpoints only

### Sensitive Data Handling
- Payment amounts logged but never card data
- Sanitize logs (no CVV, full card numbers)
- Database encryption at rest

