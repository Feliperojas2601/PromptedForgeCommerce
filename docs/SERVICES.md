# PromptedForgeCommerce - Microservices Reference

## Table of Contents

- [Overview](#overview)
- [Service Catalog](#service-catalog)
- [Service Matrix](#service-matrix)
- [API Endpoints Summary](#api-endpoints-summary)
- [Event Catalog](#event-catalog)
- [Service Dependencies](#service-dependencies)
- [Port Allocation](#port-allocation)

## Overview

This document provides a comprehensive reference for all microservices in the PromptedForgeCommerce platform. Use this as a quick reference guide for understanding service capabilities, dependencies, and contracts.

## Service Catalog

### 1. API Gateway

**Language**: Go  
**Database**: Redis  
**Port**: 3000  
**Type**: Infrastructure/Gateway

#### Responsibilities
- Route all incoming client requests to appropriate services
- JWT token validation (does not issue tokens)
- Rate limiting per user/IP (sliding window algorithm)
- Request/response transformation and composition
- CORS policy enforcement
- API versioning management

#### Key Capabilities
- ✅ High-throughput request routing (10k+ RPS)
- ✅ Redis-backed rate limiting
- ✅ Circuit breaker for downstream services
- ✅ Request logging and metrics collection
- ✅ Health check aggregation

#### API Endpoints
- `GET /health` - Health check
- `GET /api/v1/*` - Route to services
- `POST /api/v1/*` - Route to services

#### Events Published
- None (infrastructure component)

#### Events Consumed
- None

#### Dependencies
- Redis (rate limiting, caching)
- All downstream services

#### Configuration
```env
PORT=3000
REDIS_URL=redis://localhost:6379
JWT_SECRET=<shared-secret>
RATE_LIMIT_WINDOW=60
RATE_LIMIT_MAX_REQUESTS=100
```

---

### 2. User Service

**Language**: NestJS (TypeScript)  
**Database**: PostgreSQL  
**Port**: 3001  
**Type**: Domain Service

#### Responsibilities
- User registration and profile management
- Authentication (JWT token issuance)
- Password hashing and validation (bcrypt)
- User address book management
- User preferences and settings

#### Key Capabilities
- ✅ Secure password hashing (bcrypt, rounds: 10)
- ✅ JWT token generation with claims
- ✅ Email verification workflow
- ✅ Password reset via email
- ✅ Multi-address support per user

#### API Endpoints
- `POST /api/v1/auth/register` - Register new user
- `POST /api/v1/auth/login` - Authenticate user
- `POST /api/v1/auth/refresh` - Refresh JWT token
- `GET /api/v1/users/me` - Get current user profile
- `PUT /api/v1/users/me` - Update profile
- `GET /api/v1/users/me/addresses` - List user addresses
- `POST /api/v1/users/me/addresses` - Add new address
- `PUT /api/v1/users/me/addresses/:id` - Update address
- `DELETE /api/v1/users/me/addresses/:id` - Delete address

#### Events Published
- `user.registered` - User successfully registered
- `user.updated` - User profile updated
- `user.deleted` - User account deleted

#### Events Consumed
- None

#### Dependencies
- PostgreSQL (user data)

#### Configuration
```env
PORT=3001
DATABASE_URL=postgresql://user:pass@localhost:5432/users
JWT_SECRET=<shared-secret>
JWT_EXPIRY=3600
BCRYPT_ROUNDS=10
SMTP_HOST=smtp.example.com
```

---

### 3. Product Catalog Service

**Language**: NestJS (TypeScript)  
**Database**: MongoDB  
**Port**: 3002  
**Type**: Domain Service

#### Responsibilities
- Product CRUD operations
- Category and taxonomy management
- Product attributes and variants
- Product search and filtering
- SKU management

#### Key Capabilities
- ✅ Flexible product schema (MongoDB)
- ✅ Full-text search on product names/descriptions
- ✅ Category hierarchies
- ✅ Product variants (size, color, etc.)
- ✅ Image URL management

#### API Endpoints
- `GET /api/v1/products` - List products (with filters)
- `GET /api/v1/products/:id` - Get product details
- `POST /api/v1/products` - Create product (admin)
- `PUT /api/v1/products/:id` - Update product (admin)
- `DELETE /api/v1/products/:id` - Delete product (admin)
- `GET /api/v1/categories` - List categories
- `GET /api/v1/products/search?q=query` - Search products

#### Events Published
- `product.created` - New product added
- `product.updated` - Product details changed
- `product.deleted` - Product removed

#### Events Consumed
- None

#### Dependencies
- MongoDB (product catalog)

#### Configuration
```env
PORT=3002
MONGODB_URL=mongodb://localhost:27017/products
SEARCH_INDEX_NAME=products_search
```

---

### 4. Inventory Service

**Language**: NestJS (TypeScript)  
**Database**: PostgreSQL  
**Port**: 3003  
**Type**: Domain Service

#### Responsibilities
- Track available stock per SKU
- Reserve stock for pending orders
- Release stock reservations on cancellation
- Prevent overselling via database constraints
- Stock audit trail

#### Key Capabilities
- ✅ Pessimistic locking for stock updates
- ✅ Stock reservation with TTL
- ✅ Low stock alerting
- ✅ Stock adjustment auditing
- ✅ Multi-warehouse support (future)

#### API Endpoints
- `GET /api/v1/inventory/:sku` - Get stock level
- `POST /api/v1/inventory/reserve` - Reserve stock
- `POST /api/v1/inventory/release` - Release reservation
- `POST /api/v1/inventory/adjust` - Adjust stock (admin)
- `GET /api/v1/inventory/low-stock` - List low stock items

#### Events Published
- `inventory.reserved` - Stock reserved for order
- `inventory.released` - Reservation released
- `inventory.low` - Stock below threshold
- `inventory.out_of_stock` - Stock depleted

#### Events Consumed
- `order.cancelled` - Release stock reservation
- `order.expired` - Release expired reservation

#### Dependencies
- PostgreSQL (inventory data)
- RabbitMQ (event consumption)

#### Configuration
```env
PORT=3003
DATABASE_URL=postgresql://user:pass@localhost:5432/inventory
RABBITMQ_URL=amqp://localhost:5672
LOW_STOCK_THRESHOLD=10
RESERVATION_TTL_MINUTES=30
```

---

### 5. Cart Service

**Language**: NestJS (TypeScript)  
**Database**: Redis  
**Port**: 3004  
**Type**: Domain Service

#### Responsibilities
- Add/remove items from shopping cart
- Calculate cart totals and subtotals
- Apply promotional codes
- Cart persistence (24-hour TTL)
- Cart abandonment tracking

#### Key Capabilities
- ✅ Session-based cart storage (Redis)
- ✅ Real-time price calculation
- ✅ Promotional code validation
- ✅ Cart merging (guest → authenticated)
- ✅ Automatic expiration (24 hours)

#### API Endpoints
- `GET /api/v1/cart` - Get current cart
- `POST /api/v1/cart/items` - Add item to cart
- `PUT /api/v1/cart/items/:itemId` - Update item quantity
- `DELETE /api/v1/cart/items/:itemId` - Remove item
- `DELETE /api/v1/cart` - Clear cart
- `POST /api/v1/cart/apply-promo` - Apply promo code

#### Events Published
- `cart.abandoned` - Cart inactive for 24 hours
- `cart.item_added` - Item added to cart

#### Events Consumed
- None

#### Dependencies
- Redis (cart storage)
- Product Catalog Service (price lookup)
- Inventory Service (availability check)

#### Configuration
```env
PORT=3004
REDIS_URL=redis://localhost:6379
CART_TTL_HOURS=24
PRODUCT_SERVICE_URL=http://localhost:3002
INVENTORY_SERVICE_URL=http://localhost:3003
```

---

### 6. Order Service

**Language**: NestJS (TypeScript)  
**Database**: PostgreSQL  
**Port**: 3005  
**Type**: Domain Service (Orchestrator)

#### Responsibilities
- Create orders from shopping carts
- Manage order lifecycle (pending → delivered)
- Coordinate inventory reservation and payment
- Order cancellation and refunds
- Order history and tracking

#### Key Capabilities
- ✅ Saga pattern for distributed transactions
- ✅ Order state machine (FSM)
- ✅ Compensation logic for failures
- ✅ Order audit trail
- ✅ Order search and filtering

#### API Endpoints
- `POST /api/v1/orders` - Create order from cart
- `GET /api/v1/orders` - List user orders
- `GET /api/v1/orders/:id` - Get order details
- `POST /api/v1/orders/:id/cancel` - Cancel order
- `GET /api/v1/orders/:id/tracking` - Get tracking info

#### Events Published
- `order.created` - Order successfully created
- `order.confirmed` - Payment confirmed
- `order.shipped` - Order shipped
- `order.delivered` - Order delivered
- `order.cancelled` - Order cancelled

#### Events Consumed
- `payment.completed` - Confirm order
- `payment.failed` - Cancel order
- `shipment.delivered` - Mark delivered

#### Dependencies
- PostgreSQL (order data)
- RabbitMQ (event pub/sub)
- Inventory Service (stock reservation)
- Payment Service (payment processing)
- Cart Service (cart data)

#### Configuration
```env
PORT=3005
DATABASE_URL=postgresql://user:pass@localhost:5432/orders
RABBITMQ_URL=amqp://localhost:5672
INVENTORY_SERVICE_URL=http://localhost:3003
PAYMENT_SERVICE_URL=http://localhost:3006
CART_SERVICE_URL=http://localhost:3004
```

---

### 7. Payment Service

**Language**: NestJS (TypeScript)  
**Database**: PostgreSQL  
**Port**: 3006  
**Type**: Domain Service

#### Responsibilities
- Process payment authorizations
- Capture payments
- Handle refunds
- Manage payment methods (credit cards, PayPal)
- Integration with payment gateways (Stripe)

#### Key Capabilities
- ✅ Stripe integration
- ✅ Payment method tokenization
- ✅ PCI compliance (no card storage)
- ✅ Idempotent payment processing
- ✅ Automatic retry on transient failures

#### API Endpoints
- `POST /api/v1/payments/authorize` - Authorize payment
- `POST /api/v1/payments/:id/capture` - Capture payment
- `POST /api/v1/payments/:id/refund` - Process refund
- `GET /api/v1/payment-methods` - List user payment methods
- `POST /api/v1/payment-methods` - Add payment method
- `DELETE /api/v1/payment-methods/:id` - Remove method

#### Events Published
- `payment.authorized` - Payment authorized
- `payment.captured` - Payment captured
- `payment.failed` - Payment failed
- `payment.refunded` - Refund processed

#### Events Consumed
- `order.created` - Authorize payment

#### Dependencies
- PostgreSQL (payment records)
- RabbitMQ (events)
- Stripe API (payment gateway)

#### Configuration
```env
PORT=3006
DATABASE_URL=postgresql://user:pass@localhost:5432/payments
RABBITMQ_URL=amqp://localhost:5672
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

---

### 8. Shipping Service

**Language**: NestJS (TypeScript)  
**Database**: SQLite  
**Port**: 3007  
**Type**: Support Service

#### Responsibilities
- Calculate shipping costs
- Carrier selection (USPS, FedEx, UPS)
- Generate shipping labels
- Track shipments
- Delivery confirmation

#### Key Capabilities
- ✅ Multiple carrier integrations
- ✅ Real-time shipping rate calculation
- ✅ Label generation (PDF)
- ✅ Tracking number management
- ✅ Delivery webhooks

#### API Endpoints
- `POST /api/v1/shipping/calculate` - Calculate shipping cost
- `POST /api/v1/shipping/labels` - Generate label
- `GET /api/v1/shipping/tracking/:number` - Track shipment
- `GET /api/v1/shipping/carriers` - List available carriers

#### Events Published
- `shipment.prepared` - Shipment ready
- `shipment.shipped` - Label generated, shipped
- `shipment.in_transit` - Package in transit
- `shipment.delivered` - Package delivered

#### Events Consumed
- `order.confirmed` - Prepare shipment

#### Dependencies
- SQLite (shipping config)
- RabbitMQ (events)
- Carrier APIs (FedEx, UPS)

#### Configuration
```env
PORT=3007
DATABASE_PATH=./data/shipping.db
RABBITMQ_URL=amqp://localhost:5672
FEDEX_API_KEY=...
UPS_API_KEY=...
```

---

### 9. Notification Service

**Language**: Python (FastAPI)  
**Database**: SQLite  
**Port**: 3008  
**Type**: Support Service

#### Responsibilities
- Send email notifications (SMTP)
- Send SMS notifications (Twilio)
- Send push notifications (FCM)
- Manage notification templates
- Log notification delivery status

#### Key Capabilities
- ✅ Multi-channel notifications (email, SMS, push)
- ✅ Template rendering (Jinja2)
- ✅ Delivery retries with exponential backoff
- ✅ Notification preferences per user
- ✅ Delivery status tracking

#### API Endpoints
- `POST /api/v1/notifications/send` - Send notification (admin)
- `GET /api/v1/notifications/templates` - List templates
- `GET /api/v1/notifications/history` - Notification history

#### Events Published
- None

#### Events Consumed
- `order.created` - Send order confirmation
- `order.shipped` - Send shipping notification
- `payment.failed` - Send payment failure alert
- `shipment.delivered` - Send delivery confirmation
- `user.registered` - Send welcome email

#### Dependencies
- SQLite (notification logs)
- RabbitMQ (event consumption)
- SMTP server (email)
- Twilio API (SMS)
- Firebase Cloud Messaging (push)

#### Configuration
```env
PORT=3008
DATABASE_PATH=./data/notifications.db
RABBITMQ_URL=amqp://localhost:5672
SMTP_HOST=smtp.gmail.com
SMTP_USER=...
SMTP_PASS=...
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
FCM_SERVER_KEY=...
```

---

### 10. Review Service

**Language**: NestJS (TypeScript)  
**Database**: MongoDB  
**Port**: 3009  
**Type**: Domain Service

#### Responsibilities
- Submit product reviews
- Rate products (1-5 stars)
- Review moderation (admin approval)
- Calculate aggregate ratings
- Review helpfulness voting

#### Key Capabilities
- ✅ Verified purchase requirement
- ✅ Review moderation workflow
- ✅ Aggregate rating calculation
- ✅ Helpful/not helpful voting
- ✅ Review images support

#### API Endpoints
- `POST /api/v1/reviews` - Submit review
- `GET /api/v1/reviews?productId=X` - Get product reviews
- `PUT /api/v1/reviews/:id` - Update review
- `DELETE /api/v1/reviews/:id` - Delete review (admin)
- `POST /api/v1/reviews/:id/vote` - Vote helpful/not helpful
- `GET /api/v1/reviews/:id/moderate` - Moderate review (admin)

#### Events Published
- `review.submitted` - Review submitted
- `review.approved` - Review approved by moderator
- `review.rejected` - Review rejected

#### Events Consumed
- None

#### Dependencies
- MongoDB (reviews)
- Order Service (verify purchase)
- Product Catalog Service (associate with product)

#### Configuration
```env
PORT=3009
MONGODB_URL=mongodb://localhost:27017/reviews
ORDER_SERVICE_URL=http://localhost:3005
PRODUCT_SERVICE_URL=http://localhost:3002
REQUIRE_VERIFIED_PURCHASE=true
```

---

## Service Matrix

| Service | Language | Database | Port | Type | Sync/Async | Dependencies |
|---------|----------|----------|------|------|------------|--------------|
| API Gateway | Go | Redis | 3000 | Infrastructure | Sync | All services |
| User Service | NestJS | PostgreSQL | 3001 | Domain | Sync | - |
| Product Catalog | NestJS | MongoDB | 3002 | Domain | Sync | - |
| Inventory Service | NestJS | PostgreSQL | 3003 | Domain | Both | RabbitMQ |
| Cart Service | NestJS | Redis | 3004 | Domain | Sync | Product, Inventory |
| Order Service | NestJS | PostgreSQL | 3005 | Domain | Both | Inventory, Payment, Cart, RabbitMQ |
| Payment Service | NestJS | PostgreSQL | 3006 | Domain | Both | Stripe API, RabbitMQ |
| Shipping Service | NestJS | SQLite | 3007 | Support | Both | Carrier APIs, RabbitMQ |
| Notification Service | Python | SQLite | 3008 | Support | Async | SMTP, Twilio, FCM, RabbitMQ |
| Review Service | NestJS | MongoDB | 3009 | Domain | Sync | Order, Product |

## API Endpoints Summary

### Public Endpoints (No Auth)

```
POST   /api/v1/auth/register          - User registration
POST   /api/v1/auth/login             - User login
GET    /api/v1/products               - List products
GET    /api/v1/products/:id           - Product details
GET    /api/v1/products/search        - Search products
GET    /api/v1/categories             - List categories
GET    /api/v1/reviews?productId=X    - Product reviews
```

### Authenticated Endpoints

```
# User Management
GET    /api/v1/users/me               - Current user profile
PUT    /api/v1/users/me               - Update profile
GET    /api/v1/users/me/addresses     - List addresses
POST   /api/v1/users/me/addresses     - Add address

# Cart
GET    /api/v1/cart                   - Get cart
POST   /api/v1/cart/items             - Add to cart
PUT    /api/v1/cart/items/:id         - Update quantity
DELETE /api/v1/cart/items/:id         - Remove from cart

# Orders
POST   /api/v1/orders                 - Create order
GET    /api/v1/orders                 - List orders
GET    /api/v1/orders/:id             - Order details
POST   /api/v1/orders/:id/cancel      - Cancel order

# Payments
POST   /api/v1/payments/authorize     - Authorize payment
GET    /api/v1/payment-methods        - List payment methods
POST   /api/v1/payment-methods        - Add payment method

# Reviews
POST   /api/v1/reviews                - Submit review
PUT    /api/v1/reviews/:id            - Update review
POST   /api/v1/reviews/:id/vote       - Vote on review

# Shipping
POST   /api/v1/shipping/calculate     - Calculate shipping
GET    /api/v1/shipping/tracking/:id  - Track shipment
```

### Admin Endpoints

```
POST   /api/v1/products               - Create product
PUT    /api/v1/products/:id           - Update product
DELETE /api/v1/products/:id           - Delete product
POST   /api/v1/inventory/adjust       - Adjust stock
GET    /api/v1/inventory/low-stock    - Low stock report
POST   /api/v1/reviews/:id/moderate   - Moderate review
```

## Event Catalog

### Order Events

| Event | Publisher | Consumers | Payload |
|-------|-----------|-----------|---------|
| `order.created` | Order Service | Notification, Shipping | orderId, userId, items, total |
| `order.confirmed` | Order Service | Shipping | orderId, paymentId |
| `order.shipped` | Order Service | Notification | orderId, trackingNumber |
| `order.delivered` | Order Service | Notification | orderId, deliveredAt |
| `order.cancelled` | Order Service | Inventory, Notification | orderId, reason |

### Payment Events

| Event | Publisher | Consumers | Payload |
|-------|-----------|-----------|---------|
| `payment.authorized` | Payment Service | Order | paymentId, orderId, amount |
| `payment.captured` | Payment Service | Order | paymentId, orderId, amount |
| `payment.failed` | Payment Service | Order, Notification | paymentId, orderId, reason |
| `payment.refunded` | Payment Service | Order, Notification | paymentId, orderId, amount |

### Inventory Events

| Event | Publisher | Consumers | Payload |
|-------|-----------|-----------|---------|
| `inventory.reserved` | Inventory Service | Order | sku, quantity, reservationId |
| `inventory.released` | Inventory Service | Order | sku, quantity, reservationId |
| `inventory.low` | Inventory Service | Notification | sku, currentStock, threshold |
| `inventory.out_of_stock` | Inventory Service | Product Catalog | sku |

### Shipment Events

| Event | Publisher | Consumers | Payload |
|-------|-----------|-----------|---------|
| `shipment.prepared` | Shipping Service | Order | shipmentId, orderId, carrier |
| `shipment.shipped` | Shipping Service | Order, Notification | shipmentId, trackingNumber |
| `shipment.in_transit` | Shipping Service | Notification | trackingNumber, location |
| `shipment.delivered` | Shipping Service | Order, Notification | trackingNumber, deliveredAt |

### User Events

| Event | Publisher | Consumers | Payload |
|-------|-----------|-----------|---------|
| `user.registered` | User Service | Notification | userId, email, name |
| `user.updated` | User Service | - | userId, changedFields |
| `user.deleted` | User Service | - | userId |

### Product Events

| Event | Publisher | Consumers | Payload |
|-------|-----------|-----------|---------|
| `product.created` | Product Catalog | - | productId, name, sku |
| `product.updated` | Product Catalog | - | productId, changedFields |
| `product.deleted` | Product Catalog | Inventory | productId, sku |

### Review Events

| Event | Publisher | Consumers | Payload |
|-------|-----------|-----------|---------|
| `review.submitted` | Review Service | Notification (admin) | reviewId, productId, userId |
| `review.approved` | Review Service | Product Catalog | reviewId, rating |
| `review.rejected` | Review Service | Notification | reviewId, reason |

### Cart Events

| Event | Publisher | Consumers | Payload |
|-------|-----------|-----------|---------|
| `cart.abandoned` | Cart Service | Notification | userId, cartId, items |
| `cart.item_added` | Cart Service | - | userId, productId, quantity |

## Service Dependencies

### Dependency Graph

```
API Gateway
  ├── User Service
  ├── Product Catalog Service
  ├── Cart Service
  │     ├── Product Catalog Service
  │     └── Inventory Service
  ├── Order Service
  │     ├── Cart Service
  │     ├── Inventory Service
  │     ├── Payment Service
  │     └── RabbitMQ
  ├── Payment Service
  │     └── RabbitMQ
  ├── Shipping Service
  │     └── RabbitMQ
  ├── Review Service
  │     ├── Order Service
  │     └── Product Catalog Service
  └── Inventory Service
        └── RabbitMQ

Notification Service (Async Only)
  └── RabbitMQ
```

## Port Allocation

| Port | Service | Protocol |
|------|---------|----------|
| 3000 | API Gateway | HTTP |
| 3001 | User Service | HTTP |
| 3002 | Product Catalog Service | HTTP |
| 3003 | Inventory Service | HTTP |
| 3004 | Cart Service | HTTP |
| 3005 | Order Service | HTTP |
| 3006 | Payment Service | HTTP |
| 3007 | Shipping Service | HTTP |
| 3008 | Notification Service | HTTP |
| 3009 | Review Service | HTTP |
| 5432 | PostgreSQL | TCP |
| 27017 | MongoDB | TCP |
| 6379 | Redis | TCP |
| 5672 | RabbitMQ (AMQP) | TCP |
| 15672 | RabbitMQ Management | HTTP |

## Quick Reference Commands

### Health Checks

```bash
# Check all services
curl http://localhost:3000/health  # API Gateway
curl http://localhost:3001/health  # User Service
curl http://localhost:3002/health  # Product Catalog
curl http://localhost:3003/health  # Inventory
curl http://localhost:3004/health  # Cart
curl http://localhost:3005/health  # Order
curl http://localhost:3006/health  # Payment
curl http://localhost:3007/health  # Shipping
curl http://localhost:3008/health  # Notification
curl http://localhost:3009/health  # Review
```

### Database Connections

```bash
# PostgreSQL
psql postgresql://user:pass@localhost:5432/users
psql postgresql://user:pass@localhost:5432/orders
psql postgresql://user:pass@localhost:5432/inventory
psql postgresql://user:pass@localhost:5432/payments

# MongoDB
mongosh mongodb://localhost:27017/products
mongosh mongodb://localhost:27017/reviews

# Redis
redis-cli -h localhost -p 6379
```

### RabbitMQ Management

```bash
# Access management UI
open http://localhost:15672
# Default credentials: guest/guest

# List queues
rabbitmqadmin list queues

# Purge queue
rabbitmqadmin purge queue name=notification.queue
```

---

## Conclusion

This document serves as the central reference for all microservices in the PromptedForgeCommerce platform. For detailed implementation specifics, refer to each service's individual README in the `services/` directory.

