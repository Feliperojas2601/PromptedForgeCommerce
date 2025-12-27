# Cart Service

## 1. Service Name

**Cart Service**

Technical Identifier: `cart-service`

## 2. General Description

The Cart Service manages shopping cart sessions for users, providing fast read/write access to cart contents, price calculations, and promotional code application. It uses Redis for high-speed session-based storage.

### Primary Responsibility

Manage shopping cart state including items, quantities, and pricing, with automatic expiration after 24 hours of inactivity.

### Out of Scope

- **Payment Processing**: Handled by Payment Service
- **Order Creation**: Handled by Order Service  
- **Product Details**: Fetched from Product Catalog Service
- **Stock Validation**: Verified by Inventory Service

## 3. Domain Context

### Bounded Context

**Shopping Cart Management**

### Responsibility Boundaries

**In Scope**:
- Add/remove/update cart items
- Calculate cart totals and subtotals
- Apply and validate promotional codes
- Cart persistence with 24-hour TTL
- Guest cart to authenticated user cart merging
- Cart abandonment tracking

**Out of Scope**:
- Price determination (fetched from Product Catalog)
- Stock availability (checked with Inventory Service)
- Tax calculation (Order Service responsibility)

## 4. Role within the Architecture

### Service Type

**Domain Service**

### Dependencies

- Redis (cart storage)
- Product Catalog Service (price lookup REST)
- Inventory Service (availability check REST)
- RabbitMQ (optional - cart abandonment events)

## 5. Architecture and Design Principles

### Architectural Style

**Clean Architecture** with Redis-backed session storage

### Relevant Patterns

- **Repository Pattern**: Abstract Redis operations
- **Cache-Aside Pattern**: Cart as session cache
- **TTL Pattern**: Automatic expiration

## 6. Use Cases / Capabilities

### UC-01: Add Item to Cart

**Steps**:
1. Validate user authentication or guest session
2. Fetch current product price from Product Catalog
3. Check availability with Inventory Service
4. Add/update item in Redis cart
5. Reset TTL to 24 hours
6. Recalculate totals

**Expected Outcome**: Item added to cart.

---

### UC-02: Update Item Quantity

**Steps**:
1. Validate item exists in cart
2. Update quantity in Redis
3. Check availability for new quantity
4. Recalculate totals

**Expected Outcome**: Quantity updated.

---

### UC-03: Remove Item from Cart

**Steps**:
1. Remove item from Redis cart
2. Recalculate totals

**Expected Outcome**: Item removed.

---

### UC-04: Apply Promotional Code

**Steps**:
1. Validate promo code (check expiry, usage limits)
2. Calculate discount
3. Apply to cart total
4. Store promo code in cart

**Expected Outcome**: Discount applied.

---

### UC-05: Get Cart Contents

**Steps**:
1. Fetch cart from Redis by user ID or session ID
2. Validate item prices (re-fetch from Product Catalog)
3. Return cart with current prices

**Expected Outcome**: Current cart state returned.

---

### UC-06: Merge Guest Cart on Login

**Steps**:
1. Fetch guest cart (by session ID)
2. Fetch authenticated user cart
3. Merge items (sum quantities for duplicates)
4. Save to user's cart
5. Delete guest cart

**Expected Outcome**: Guest items moved to user cart.

---

### UC-07: Clear Cart

**Steps**:
1. Delete cart from Redis

**Expected Outcome**: Cart emptied.

## 7. API / Endpoints

**GET /api/v1/cart**

Get current user's cart.

**Response** (200 OK):
```json
{
  "cartId": "cart-uuid-123",
  "userId": "user-uuid-456",
  "items": [
    {
      "productId": "prod-uuid-789",
      "sku": "TSHIRT-BLU-M",
      "name": "Classic Blue T-Shirt",
      "price": 29.99,
      "quantity": 2,
      "subtotal": 59.98,
      "imageUrl": "https://cdn.example.com/tshirt.jpg"
    }
  ],
  "subtotal": 59.98,
  "discount": 5.00,
  "promoCode": "SAVE5",
  "total": 54.98,
  "itemCount": 2,
  "expiresAt": "2025-12-28T10:00:00Z"
}
```

---

**POST /api/v1/cart/items**

Add item to cart.

**Request**:
```json
{
  "sku": "TSHIRT-BLU-M",
  "quantity": 2
}
```

**Response** (200 OK): Returns updated cart.

---

**PUT /api/v1/cart/items/:sku**

Update item quantity.

**Request**:
```json
{
  "quantity": 3
}
```

---

**DELETE /api/v1/cart/items/:sku**

Remove item from cart.

---

**DELETE /api/v1/cart**

Clear entire cart.

---

**POST /api/v1/cart/apply-promo**

Apply promotional code.

**Request**:
```json
{
  "promoCode": "SAVE10"
}
```

**Response** (200 OK):
```json
{
  "promoCode": "SAVE10",
  "discountType": "percentage",
  "discountValue": 10,
  "appliedDiscount": 5.99,
  "newTotal": 54.99
}
```

---

**DELETE /api/v1/cart/promo**

Remove promotional code.

## 8. Contracts and Events

### Events Published

**cart.abandoned** (published by background job)
```json
{
  "eventType": "cart.abandoned",
  "data": {
    "userId": "user-uuid-456",
    "cartId": "cart-uuid-123",
    "items": [...],
    "total": 54.98,
    "abandonedAt": "2025-12-27T10:00:00Z"
  }
}
```

**cart.item_added** (analytics)
```json
{
  "eventType": "cart.item_added",
  "data": {
    "userId": "user-uuid-456",
    "productId": "prod-uuid-789",
    "sku": "TSHIRT-BLU-M",
    "quantity": 2
  }
}
```

### Events Consumed

None

## 9. Data Model

### Redis Data Structure

**Key Pattern**: `cart:{userId}` or `cart:guest:{sessionId}`

**Value** (JSON):
```typescript
interface Cart {
  cartId: string;
  userId?: string;
  sessionId?: string;
  items: CartItem[];
  promoCode?: string;
  discount: number;
  subtotal: number;
  total: number;
  createdAt: Date;
  updatedAt: Date;
}

interface CartItem {
  productId: string;
  sku: string;
  name: string;
  price: number;
  quantity: number;
  imageUrl: string;
}
```

**TTL**: 86400 seconds (24 hours)

## 10. Configuration

```env
PORT=3004
REDIS_URL=redis://localhost:6379
CART_TTL_HOURS=24
PRODUCT_SERVICE_URL=http://localhost:3002
INVENTORY_SERVICE_URL=http://localhost:3003
RABBITMQ_URL=amqp://localhost:5672
MAX_CART_ITEMS=50
MAX_ITEM_QUANTITY=99
```

## 11. Local Execution

```bash
cd services/cart-service
npm install
npm run start:dev
```

### Verification

```bash
# Add item to cart
curl -X POST http://localhost:3004/api/v1/cart/items \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"sku":"TSHIRT-BLU-M","quantity":2}'

# Get cart
curl http://localhost:3004/api/v1/cart \
  -H "Authorization: Bearer <token>"
```

## 12. Testing

### Unit Tests
- Price calculation logic
- Promo code validation
- Cart merge logic

### Integration Tests
- Redis CRUD operations
- Price fetching from Product Service
- Availability checking with Inventory Service

```bash
npm run test
npm run test:e2e
```

## 13. Observability

### Metrics
- `cart_items_added_total`
- `cart_checkouts_total`
- `cart_abandonment_rate`
- `cart_average_value`

### Health Checks
- Redis connectivity
- Product Service reachability

## 14. Design Decisions

### Decision 1: Redis for Cart Storage

**Rationale**: 
- High-speed read/write for frequent cart updates
- Built-in TTL for automatic expiration
- Session-based, no need for persistent storage

**Trade-off**: Cart data lost if Redis fails (acceptable for shopping carts).

---

### Decision 2: Real-Time Price Fetching

**Rationale**: Always fetch current prices from Product Catalog to prevent price discrepancies.

**Implementation**: Cache prices in cart but re-validate on checkout.

---

### Decision 3: 24-Hour TTL

**Rationale**: Balance between user convenience and resource usage.

**Behavior**: TTL resets on any cart modification.

## 15. Versioning and Compatibility

**Current**: `/api/v1`

### Breaking Changes
- Changing cart data structure
- Removing fields from cart response

## 16. Security

### Authorization
- Users can only access their own carts
- Guest carts tied to session ID (cookie/header)
- Cart merge requires authentication

### Input Validation
- Maximum 50 items per cart
- Maximum quantity 99 per item
- SKU format validation
- Promo code format validation

### Rate Limiting
- Handled by API Gateway (100 requests/minute)

