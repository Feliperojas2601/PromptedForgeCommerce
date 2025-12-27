# Shipping Service

## 1. Service Name

**Shipping Service**

Technical Identifier: `shipping-service`

## 2. General Description

The Shipping Service manages shipping operations including cost calculation, carrier selection, label generation, and shipment tracking. It integrates with carrier APIs (FedEx, UPS, USPS) to provide real-time shipping rates and tracking information.

### Primary Responsibility

Calculate shipping costs, generate shipping labels, track shipments, and coordinate delivery updates with carriers.

### Out of Scope

- **Order Management**: Handled by Order Service
- **Warehouse Management**: Physical inventory locations
- **Returns Processing**: Future feature
- **International Customs**: MVP focuses on domestic shipping (US only)

## 3. Domain Context

### Bounded Context

**Shipping & Delivery Management**

### Responsibility Boundaries

**In Scope**:
- Shipping cost calculation
- Carrier selection and comparison
- Shipping label generation (PDF)
- Tracking number management
- Shipment status tracking
- Delivery confirmation
- Carrier webhook handling

**Out of Scope**:
- Order fulfillment workflow (Order Service)
- Inventory allocation to warehouses
- Return label generation (future)

## 4. Role within the Architecture

### Service Type

**Support Service**

### Dependencies

- SQLite (shipping configuration, rates, logs)
- RabbitMQ (event consumption/publishing)
- Carrier APIs (FedEx, UPS, USPS)
- Order Service (REST - get order details)

## 5. Architecture and Design Principles

### Architectural Style

**Clean Architecture** with lightweight persistence

### Relevant Patterns

- **Strategy Pattern**: Multiple carrier integrations
- **Adapter Pattern**: Normalize different carrier APIs
- **Anti-Corruption Layer**: Isolate carrier API specifics

### Applied Principles

- **Lightweight**: SQLite for config and logs (read-heavy, small data)
- **Extensible**: Easy to add new carriers
- **Resilient**: Fallback carriers if primary unavailable

## 6. Use Cases / Capabilities

### UC-01: Calculate Shipping Cost

**Description**: Get shipping rates from multiple carriers.

**Steps**:
1. Receive shipping details (weight, dimensions, addresses)
2. Query carrier APIs in parallel
3. Apply business rules (free shipping thresholds)
4. Return sorted rates (cheapest first)

**Expected Outcome**: List of shipping options with costs.

---

### UC-02: Generate Shipping Label

**Description**: Create shipping label and tracking number.

**Steps**:
1. Receive order and selected carrier
2. Call carrier API to create shipment
3. Receive tracking number and label URL
4. Store in database
5. Publish `shipment.prepared` event

**Expected Outcome**: Label PDF generated, tracking number assigned.

---

### UC-03: Track Shipment

**Description**: Get current shipment status.

**Steps**:
1. Query carrier API with tracking number
2. Parse tracking events
3. Return normalized status

**Expected Outcome**: Current shipment location and status.

---

### UC-04: Handle Delivery Confirmation

**Description**: Process carrier webhook for delivery.

**Steps**:
1. Verify webhook signature
2. Parse delivery event
3. Publish `shipment.delivered` event

**Expected Outcome**: Order Service notified of delivery.

---

### UC-05: List Carrier Options

**Description**: Get available shipping carriers and service levels.

**Steps**:
1. Return configured carriers (standard, express, overnight)

**Expected Outcome**: Carrier options for UI display.

## 7. API / Endpoints

**POST /api/v1/shipping/calculate**

Calculate shipping costs for order.

**Request**:
```json
{
  "fromAddress": {
    "postalCode": "94102",
    "country": "US"
  },
  "toAddress": {
    "street": "123 Main St",
    "city": "New York",
    "state": "NY",
    "postalCode": "10001",
    "country": "US"
  },
  "package": {
    "weight": 2.5,
    "weightUnit": "lb",
    "length": 12,
    "width": 10,
    "height": 6,
    "dimensionUnit": "in"
  }
}
```

**Response** (200 OK):
```json
{
  "rates": [
    {
      "carrier": "USPS",
      "service": "Priority Mail",
      "cost": 9.99,
      "estimatedDays": 3,
      "deliveryDate": "2025-12-30T18:00:00Z"
    },
    {
      "carrier": "UPS",
      "service": "Ground",
      "cost": 12.50,
      "estimatedDays": 5,
      "deliveryDate": "2026-01-01T18:00:00Z"
    },
    {
      "carrier": "FedEx",
      "service": "Overnight",
      "cost": 45.00,
      "estimatedDays": 1,
      "deliveryDate": "2025-12-28T10:00:00Z"
    }
  ]
}
```

---

**POST /api/v1/shipping/labels**

Generate shipping label for order.

**Request**:
```json
{
  "orderId": "order-uuid-123",
  "carrier": "USPS",
  "service": "Priority Mail",
  "fromAddress": {...},
  "toAddress": {...},
  "package": {...}
}
```

**Response** (201 Created):
```json
{
  "shipmentId": "ship-uuid-456",
  "trackingNumber": "9400111899562537866852",
  "carrier": "USPS",
  "labelUrl": "https://storage.example.com/labels/ship-uuid-456.pdf",
  "estimatedDelivery": "2025-12-30T18:00:00Z",
  "cost": 9.99
}
```

---

**GET /api/v1/shipping/tracking/:trackingNumber**

Track shipment by tracking number.

**Response** (200 OK):
```json
{
  "trackingNumber": "9400111899562537866852",
  "carrier": "USPS",
  "status": "in_transit",
  "estimatedDelivery": "2025-12-30T18:00:00Z",
  "events": [
    {
      "status": "accepted",
      "location": "San Francisco, CA",
      "timestamp": "2025-12-27T10:00:00Z",
      "description": "Shipping label created"
    },
    {
      "status": "in_transit",
      "location": "Oakland, CA",
      "timestamp": "2025-12-27T15:00:00Z",
      "description": "Package picked up"
    }
  ]
}
```

---

**GET /api/v1/shipping/carriers**

List available carriers and services.

**Response** (200 OK):
```json
{
  "carriers": [
    {
      "code": "USPS",
      "name": "United States Postal Service",
      "services": [
        {"code": "Priority", "name": "Priority Mail"},
        {"code": "Express", "name": "Priority Mail Express"}
      ]
    },
    {
      "code": "UPS",
      "name": "United Parcel Service",
      "services": [
        {"code": "Ground", "name": "UPS Ground"},
        {"code": "NextDay", "name": "UPS Next Day Air"}
      ]
    },
    {
      "code": "FedEx",
      "name": "FedEx",
      "services": [
        {"code": "Ground", "name": "FedEx Ground"},
        {"code": "Overnight", "name": "FedEx Standard Overnight"}
      ]
    }
  ]
}
```

---

**POST /api/v1/shipping/webhook/:carrier** (Carrier webhook)

Handle carrier delivery events (signature verified).

## 8. Contracts and Events

### Events Published

**shipment.prepared**
```json
{
  "eventType": "shipment.prepared",
  "data": {
    "shipmentId": "ship-uuid-456",
    "orderId": "order-uuid-123",
    "trackingNumber": "9400111899562537866852",
    "carrier": "USPS"
  }
}
```

**shipment.shipped**
```json
{
  "eventType": "shipment.shipped",
  "data": {
    "shipmentId": "ship-uuid-456",
    "trackingNumber": "9400111899562537866852",
    "carrier": "USPS",
    "shippedAt": "2025-12-27T15:00:00Z"
  }
}
```

**shipment.in_transit**
**shipment.delivered**
```json
{
  "eventType": "shipment.delivered",
  "data": {
    "shipmentId": "ship-uuid-456",
    "trackingNumber": "9400111899562537866852",
    "deliveredAt": "2025-12-30T14:30:00Z",
    "signedBy": "J. Doe"
  }
}
```

### Events Consumed

**order.confirmed** → Generate shipping label

## 9. Data Model

### SQLite Schema

```sql
CREATE TABLE carriers (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  code VARCHAR(20) UNIQUE NOT NULL,
  name VARCHAR(100) NOT NULL,
  api_url VARCHAR(255),
  api_key_env VARCHAR(50),
  active BOOLEAN DEFAULT 1
);

CREATE TABLE carrier_services (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  carrier_id INTEGER NOT NULL REFERENCES carriers(id),
  code VARCHAR(50) NOT NULL,
  name VARCHAR(100) NOT NULL,
  max_weight_lb DECIMAL(10,2),
  active BOOLEAN DEFAULT 1
);

CREATE TABLE shipments (
  id TEXT PRIMARY KEY,
  order_id TEXT NOT NULL,
  tracking_number VARCHAR(100) UNIQUE NOT NULL,
  carrier_code VARCHAR(20) NOT NULL,
  service_code VARCHAR(50) NOT NULL,
  label_url TEXT,
  cost DECIMAL(10,2),
  status VARCHAR(20) NOT NULL,
  estimated_delivery TIMESTAMP,
  delivered_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE tracking_events (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  shipment_id TEXT NOT NULL REFERENCES shipments(id),
  status VARCHAR(50) NOT NULL,
  location VARCHAR(255),
  description TEXT,
  event_time TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_shipments_order ON shipments(order_id);
CREATE INDEX idx_shipments_tracking ON shipments(tracking_number);
```

## 10. Configuration

```env
PORT=3007
DATABASE_PATH=./data/shipping.db
RABBITMQ_URL=amqp://localhost:5672
ORDER_SERVICE_URL=http://localhost:3005

# Carrier API Keys
FEDEX_API_KEY=...
FEDEX_API_SECRET=...
FEDEX_ACCOUNT_NUMBER=...

UPS_API_KEY=...
UPS_API_SECRET=...
UPS_ACCOUNT_NUMBER=...

USPS_API_KEY=...

# Label Storage
LABEL_STORAGE_PATH=./storage/labels
LABEL_BASE_URL=https://storage.example.com/labels

# Business Rules
FREE_SHIPPING_THRESHOLD=50.00
DEFAULT_WAREHOUSE_ZIP=94102
```

## 11. Local Execution

```bash
cd services/shipping-service
npm install
npm run db:init  # Create SQLite database and seed carriers
npm run start:dev
```

## 12. Testing

### Unit Tests
- Shipping cost calculation logic
- Carrier adapter normalization
- Tracking event parsing

### Integration Tests
- Carrier API integration (use sandbox/test accounts)
- Label generation
- Webhook signature verification

```bash
npm run test
npm run test:e2e
```

### Test Tracking Numbers (Carrier Test Mode)
- USPS: `9400111899562537866852`
- UPS: `1Z999AA10123456784`
- FedEx: `123456789012`

## 13. Observability

### Metrics
- `shipping_labels_generated_total{carrier}`
- `shipping_cost_calculation_duration_seconds`
- `carrier_api_errors_total{carrier}`
- `shipments_delivered_total`

### Logging
- All carrier API calls
- Label generation
- Webhook events

### Alerts
- Carrier API failures
- High error rate for specific carrier

## 14. Design Decisions

### Decision 1: SQLite for Storage

**Rationale**: 
- Small dataset (shipping config, rates)
- Read-heavy workload
- No complex queries needed
- Lightweight, no external dependency

**Trade-off**: Not suitable for high-write scenarios, but acceptable here.

---

### Decision 2: Multi-Carrier Support

**Rationale**: Provide best rates and redundancy if one carrier unavailable.

**Implementation**: Strategy pattern with carrier adapters.

---

### Decision 3: Async Label Generation

**Rationale**: Label generation can take 2-5 seconds per carrier API call.

**Implementation**: Consume `order.confirmed` event, generate label async.

---

### Decision 4: Webhook for Tracking Updates

**Rationale**: More efficient than polling carrier APIs every few minutes.

**Implementation**: Each carrier has webhook endpoint with signature verification.

## 15. Versioning and Compatibility

**Current**: `/api/v1`

### Breaking Changes
- Changing carrier codes
- Removing shipping fields
- Changing rate calculation logic

## 16. Security

### Carrier API Keys
- Stored in environment variables
- Never logged or exposed
- Rotated periodically

### Webhook Security
- Verify carrier signatures on all webhooks
- Validate source IP addresses
- Check event uniqueness (prevent replay)

### Authorization
- Shipping calculations: Public (no auth needed)
- Label generation: Admin or system only
- Tracking: Public (anyone with tracking number)

