# PromptedForgeCommerce - Architecture Documentation

## Table of Contents

- [Overview](#overview)
- [Architectural Style](#architectural-style)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Communication Patterns](#communication-patterns)
- [Data Architecture](#data-architecture)
- [Service Responsibilities](#service-responsibilities)
- [Event-Driven Workflows](#event-driven-workflows)
- [Security Architecture](#security-architecture)
- [Deployment Architecture](#deployment-architecture)
- [Design Decisions](#design-decisions)

## Overview

PromptedForgeCommerce implements a microservices architecture for an e-commerce platform. The system is designed for scalability, maintainability, and resilience, using a polyglot approach with multiple programming languages and databases optimized for specific use cases.

### Architectural Goals

- **Scalability**: Independent scaling of services based on load
- **Resilience**: Fault isolation and graceful degradation
- **Maintainability**: Clear service boundaries and responsibilities
- **Performance**: Optimized technology choices per service
- **Flexibility**: Easy to modify or replace individual services

## Architectural Style

### Microservices Architecture

The system follows microservices architectural principles:

- **Service Autonomy**: Each service is independently deployable
- **Bounded Contexts**: Clear domain boundaries (DDD principles)
- **Decentralized Data**: Each service owns its data
- **Smart Endpoints, Dumb Pipes**: Business logic in services, simple messaging
- **Failure Isolation**: Service failures don't cascade

### Clean Architecture

Each service internally follows Clean Architecture:

- **Domain Layer**: Business entities and rules
- **Application Layer**: Use cases and orchestration
- **Infrastructure Layer**: External concerns (DB, messaging)
- **Presentation Layer**: API controllers and DTOs

## Technology Stack

### Services by Language

```mermaid
pie title Service Distribution by Language
    "NestJS (TypeScript)" : 7
    "Go" : 1
    "Python" : 1
```

### Technology Rationale

| Technology | Services | Reason |
|-----------|----------|---------|
| **Go** | API Gateway | Maximum throughput, minimal latency for all incoming traffic |
| **NestJS** | 7 core services | TypeScript safety, decorator-based DI, excellent ecosystem |
| **Python** | Notification Service | Rich library ecosystem for email/SMS, not in critical path |
| **PostgreSQL** | User, Order, Payment, Inventory | ACID compliance for transactional data |
| **MongoDB** | Product Catalog, Reviews | Flexible schema for varying attributes |
| **Redis** | Cart, Gateway Cache | High-speed in-memory storage for sessions and rate limiting |
| **SQLite** | Shipping, Notifications | Lightweight persistence for configuration data |
| **RabbitMQ** | All services | Reliable message delivery, excellent NestJS integration |

## System Architecture

### High-Level Component Diagram

```mermaid
flowchart TB
    subgraph clients [Client Layer]
        WebApp[Web Application]
        MobileApp[Mobile App]
        AdminPortal[Admin Portal]
    end

    subgraph gateway [API Layer - Go]
        APIGateway[API Gateway<br/>Go + Redis]
    end

    subgraph nestjs [NestJS Services]
        UserService[User Service<br/>PostgreSQL]
        ProductService[Product Catalog<br/>MongoDB]
        CartService[Cart Service<br/>Redis]
        OrderService[Order Service<br/>PostgreSQL]
        InventoryService[Inventory Service<br/>PostgreSQL]
        PaymentService[Payment Service<br/>PostgreSQL]
        ShippingService[Shipping Service<br/>SQLite]
        ReviewService[Review Service<br/>MongoDB]
    end

    subgraph python [Python Services]
        NotificationService[Notification Service<br/>SQLite + SMTP]
    end

    subgraph messaging [Message Broker]
        RabbitMQ[RabbitMQ]
    end

    subgraph postgres [PostgreSQL Cluster]
        UserDB[(Users DB)]
        OrderDB[(Orders DB)]
        InventoryDB[(Inventory DB)]
        PaymentDB[(Payments DB)]
    end

    subgraph mongo [MongoDB Cluster]
        ProductDB[(Products DB)]
        ReviewDB[(Reviews DB)]
    end

    subgraph redis [Redis Cluster]
        GatewayCache[(Rate Limiting)]
        CartDB[(Session Carts)]
    end

    subgraph sqlite [SQLite Files]
        ShippingDB[(Shipping Config)]
        NotificationDB[(Notification Logs)]
    end

    WebApp --> APIGateway
    MobileApp --> APIGateway
    AdminPortal --> APIGateway

    APIGateway --> GatewayCache
    APIGateway --> UserService
    APIGateway --> ProductService
    APIGateway --> CartService
    APIGateway --> OrderService
    APIGateway --> InventoryService
    APIGateway --> PaymentService
    APIGateway --> ShippingService
    APIGateway --> ReviewService

    UserService --> UserDB
    ProductService --> ProductDB
    CartService --> CartDB
    OrderService --> OrderDB
    InventoryService --> InventoryDB
    PaymentService --> PaymentDB
    ShippingService --> ShippingDB
    ReviewService --> ReviewDB
    NotificationService --> NotificationDB

    OrderService --> RabbitMQ
    PaymentService --> RabbitMQ
    InventoryService --> RabbitMQ
    ShippingService --> RabbitMQ

    RabbitMQ --> NotificationService
    RabbitMQ --> InventoryService
    RabbitMQ --> ShippingService
```

### Service Dependency Graph

```mermaid
graph LR
    Client[Clients] --> Gateway[API Gateway]
    
    Gateway --> User[User Service]
    Gateway --> Product[Product Service]
    Gateway --> Cart[Cart Service]
    Gateway --> Order[Order Service]
    Gateway --> Review[Review Service]
    
    Cart -.REST.-> Product
    Cart -.REST.-> Inventory[Inventory Service]
    
    Order -.REST.-> Inventory
    Order -.REST.-> Payment[Payment Service]
    Order -.Event.-> Notification[Notification Service]
    Order -.Event.-> Shipping[Shipping Service]
    
    Payment -.Event.-> Notification
    Shipping -.Event.-> Notification
    
    Review -.REST.-> Order
    Review -.REST.-> Product
```

## Communication Patterns

### Synchronous Communication (REST)

Used when immediate response is required:

- **Client → API Gateway**: All client requests
- **Gateway → Services**: Request routing
- **Order → Inventory**: Stock reservation (must succeed immediately)
- **Order → Payment**: Payment authorization (must confirm immediately)
- **Cart → Product**: Price lookup
- **Cart → Inventory**: Availability check

#### REST API Standards

- **HTTP Methods**: GET, POST, PUT, PATCH, DELETE
- **Status Codes**: Standard HTTP codes (200, 201, 400, 401, 404, 500)
- **Content Type**: `application/json`
- **Authentication**: JWT Bearer tokens
- **Versioning**: URL-based (`/api/v1/...`)

### Asynchronous Communication (RabbitMQ)

Used for eventual consistency and background processing:

- **Order Events**: `order.created`, `order.shipped`, `order.delivered`
- **Payment Events**: `payment.completed`, `payment.failed`, `payment.refunded`
- **Inventory Events**: `inventory.reserved`, `inventory.released`
- **Notification Events**: `notification.email.send`, `notification.sms.send`

#### Event Structure

```json
{
  "eventId": "uuid",
  "eventType": "order.created",
  "timestamp": "2025-12-27T10:00:00Z",
  "version": "1.0",
  "data": {
    "orderId": "order-123",
    "userId": "user-456",
    "items": [...],
    "totalAmount": 99.99
  },
  "metadata": {
    "correlationId": "corr-789",
    "source": "order-service"
  }
}
```

### Order Creation Flow

```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    participant MQ as RabbitMQ
    participant Notification as Notification Service
    participant Shipping as Shipping Service

    Client->>Gateway: POST /api/v1/orders
    Gateway->>Gateway: Validate JWT
    Gateway->>Order: Forward Request
    
    Order->>Inventory: POST /reserve (REST)
    Inventory->>Inventory: Lock Stock
    Inventory-->>Order: 200 OK - Reserved
    
    Order->>Payment: POST /authorize (REST)
    Payment->>Payment: Process Payment
    Payment-->>Order: 200 OK - Authorized
    
    Order->>Order: Create Order Entity
    Order->>MQ: Publish order.created
    
    Order-->>Gateway: 201 Created
    Gateway-->>Client: 201 Created + Order ID
    
    Note over MQ,Notification: Asynchronous Processing
    
    MQ-->>Notification: Consume order.created
    Notification->>Notification: Send Confirmation Email
    
    MQ-->>Shipping: Consume order.created
    Shipping->>Shipping: Prepare Shipment
    Shipping->>MQ: Publish shipment.prepared
```

## Data Architecture

### Database Distribution

```mermaid
graph TB
    subgraph PostgreSQL[PostgreSQL - ACID Transactions]
        Users[Users<br/>- Credentials<br/>- Profiles<br/>- Addresses]
        Orders[Orders<br/>- Order Lines<br/>- Status History]
        Inventory[Inventory<br/>- Stock Levels<br/>- Reservations]
        Payments[Payments<br/>- Transactions<br/>- Refunds]
    end
    
    subgraph MongoDB[MongoDB - Flexible Schema]
        Products[Products<br/>- Attributes<br/>- Variants<br/>- Categories]
        Reviews[Reviews<br/>- Ratings<br/>- Comments<br/>- Media]
    end
    
    subgraph Redis[Redis - In-Memory]
        Carts[Carts<br/>- Session Data<br/>- TTL: 24h]
        RateLimit[Rate Limiting<br/>- Request Counters<br/>- TTL: 1m]
    end
    
    subgraph SQLite[SQLite - Embedded]
        Shipping[Shipping Config<br/>- Carriers<br/>- Rates]
        NotifLog[Notification Logs<br/>- Sent Messages]
    end
```

### Data Ownership

Each service owns its data exclusively:

| Service | Database | Tables/Collections | Access Pattern |
|---------|----------|-------------------|----------------|
| User Service | PostgreSQL | users, addresses, sessions | Write-heavy registration, read-heavy auth |
| Product Catalog | MongoDB | products, categories, attributes | Read-heavy catalog, write-moderate admin |
| Inventory | PostgreSQL | stock, reservations | Write-heavy transactions, read-heavy availability |
| Cart | Redis | cart:{userId} | Read/Write balanced, TTL-based |
| Order | PostgreSQL | orders, order_items, order_history | Write-heavy creation, read-heavy queries |
| Payment | PostgreSQL | payments, refunds, payment_methods | Write-heavy transactions, read-moderate |
| Shipping | SQLite | carriers, rates, tracking | Read-heavy, write-rare config |
| Notification | SQLite | notification_logs | Write-heavy, read-rare audit |
| Review | MongoDB | reviews, ratings | Write-moderate, read-heavy |

## Service Responsibilities

### 1. API Gateway (Go)

**Primary Responsibility**: Entry point and traffic management

- Request routing to downstream services
- Rate limiting (sliding window per user/IP)
- JWT validation (does not issue tokens)
- Request/response transformation
- CORS handling
- API composition for complex queries

**Does NOT**:
- Contain business logic
- Access service databases directly
- Store state (except Redis for rate limiting)

### 2. User Service (NestJS + PostgreSQL)

**Primary Responsibility**: User identity and access management

- User registration and profile management
- Authentication (JWT issuance)
- Password management (bcrypt hashing)
- Address book management
- User preferences

**Events Published**:
- `user.registered`
- `user.updated`
- `user.deleted`

### 3. Product Catalog Service (NestJS + MongoDB)

**Primary Responsibility**: Product information management

- Product CRUD operations
- Category and attribute management
- Product search and filtering
- Product variants and SKUs
- Image and media URLs

**Does NOT**:
- Manage inventory levels (that's Inventory Service)
- Handle pricing calculations with discounts (that's Cart/Order)

### 4. Inventory Service (NestJS + PostgreSQL)

**Primary Responsibility**: Stock level management

- Track available quantity per SKU
- Reserve stock for pending orders
- Release reservations on order cancellation
- Prevent overselling via database constraints
- Stock adjustments and auditing

**Events Published**:
- `inventory.low` (when stock < threshold)
- `inventory.reserved`
- `inventory.released`

**Events Consumed**:
- `order.cancelled` → release stock

### 5. Cart Service (NestJS + Redis)

**Primary Responsibility**: Shopping cart session management

- Add/remove items from cart
- Calculate subtotals
- Apply promotional codes
- Cart persistence (24-hour TTL)
- Cart abandonment tracking

**Dependencies**:
- Product Service (fetch current prices)
- Inventory Service (check availability)

### 6. Order Service (NestJS + PostgreSQL)

**Primary Responsibility**: Order lifecycle management

- Order creation from cart
- Order status tracking (pending → confirmed → shipped → delivered)
- Order cancellation
- Order history queries
- Coordinate inventory reservation and payment

**Events Published**:
- `order.created`
- `order.confirmed`
- `order.shipped`
- `order.delivered`
- `order.cancelled`

### 7. Payment Service (NestJS + PostgreSQL)

**Primary Responsibility**: Payment processing

- Payment authorization
- Payment capture
- Refund processing
- Payment method management (credit cards, etc.)
- Integration with payment gateways (Stripe, PayPal)
- PCI compliance considerations

**Events Published**:
- `payment.authorized`
- `payment.captured`
- `payment.failed`
- `payment.refunded`

### 8. Shipping Service (NestJS + SQLite)

**Primary Responsibility**: Shipping and delivery management

- Calculate shipping costs
- Carrier selection
- Generate shipping labels
- Track shipments
- Delivery confirmation

**Events Consumed**:
- `order.created` → prepare shipment

**Events Published**:
- `shipment.prepared`
- `shipment.shipped`
- `shipment.delivered`

### 9. Notification Service (Python + SQLite)

**Primary Responsibility**: Multi-channel notifications

- Email notifications (order confirmation, shipping updates)
- SMS notifications (delivery alerts)
- Push notifications (mobile app)
- Notification templates
- Delivery status tracking

**Events Consumed**:
- `order.created` → send order confirmation
- `order.shipped` → send shipping notification
- `payment.failed` → send payment failure alert
- `shipment.delivered` → send delivery confirmation

**Technology Choice**: Python for rich ecosystem (SendGrid, Twilio, FCM libraries)

### 10. Review Service (NestJS + MongoDB)

**Primary Responsibility**: Product reviews and ratings

- Submit product reviews
- Rate products (1-5 stars)
- Review moderation
- Aggregate ratings calculation
- Review helpfulness voting

**Dependencies**:
- Order Service (verify purchase before review)
- Product Service (associate review with product)

## Event-Driven Workflows

### RabbitMQ Exchange Topology

```mermaid
graph LR
    subgraph Producers
        OrderSvc[Order Service]
        PaymentSvc[Payment Service]
        ShippingSvc[Shipping Service]
    end
    
    subgraph RabbitMQ
        OrderExchange[order.events<br/>Topic Exchange]
        PaymentExchange[payment.events<br/>Topic Exchange]
        ShipmentExchange[shipment.events<br/>Topic Exchange]
        
        NotifQueue[notification.queue]
        ShipQueue[shipping.queue]
        InvQueue[inventory.queue]
    end
    
    subgraph Consumers
        NotifSvc[Notification Service]
        ShipSvc2[Shipping Service]
        InvSvc[Inventory Service]
    end
    
    OrderSvc -->|order.*| OrderExchange
    PaymentSvc -->|payment.*| PaymentExchange
    ShippingSvc -->|shipment.*| ShipmentExchange
    
    OrderExchange -->|order.created| NotifQueue
    OrderExchange -->|order.created| ShipQueue
    OrderExchange -->|order.cancelled| InvQueue
    
    PaymentExchange -->|payment.failed| NotifQueue
    ShipmentExchange -->|shipment.delivered| NotifQueue
    
    NotifQueue --> NotifSvc
    ShipQueue --> ShipSvc2
    InvQueue --> InvSvc
```

### Event Patterns

- **Topic Exchange**: Route events based on patterns (`order.created`, `order.*.critical`)
- **Durable Queues**: Survive broker restarts
- **Message Acknowledgment**: Ensure at-least-once delivery
- **Dead Letter Queue**: Handle poison messages
- **Retry Policy**: Exponential backoff for failures

## Security Architecture

### Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant UserSvc as User Service
    participant OtherSvc as Other Services

    Client->>Gateway: POST /api/v1/auth/login
    Gateway->>UserSvc: Forward credentials
    UserSvc->>UserSvc: Validate credentials
    UserSvc->>UserSvc: Generate JWT
    UserSvc-->>Gateway: JWT token
    Gateway-->>Client: JWT token

    Note over Client: Store JWT

    Client->>Gateway: GET /api/v1/orders<br/>Authorization: Bearer {JWT}
    Gateway->>Gateway: Validate JWT signature
    Gateway->>Gateway: Extract user claims
    Gateway->>OtherSvc: Forward with user context
    OtherSvc-->>Gateway: Response
    Gateway-->>Client: Response
```

### Security Measures

- **JWT Authentication**: Stateless token-based auth
- **HTTPS Only**: TLS 1.3 for all communications
- **Rate Limiting**: Prevent DDoS and abuse
- **Input Validation**: DTOs with class-validator
- **SQL Injection Prevention**: Parameterized queries (ORMs)
- **CORS**: Configured whitelist of allowed origins
- **Secret Management**: Environment variables, never in code
- **Database Encryption**: Encryption at rest for sensitive data

## Deployment Architecture

### Container Deployment

```mermaid
graph TB
    subgraph K8s[Kubernetes Cluster]
        subgraph Ingress
            Nginx[Nginx Ingress]
        end
        
        subgraph Services
            Gateway[API Gateway Pods]
            UserPods[User Service Pods]
            OrderPods[Order Service Pods]
            OtherPods[Other Service Pods]
        end
        
        subgraph Data
            PostgresPods[PostgreSQL StatefulSet]
            MongoPods[MongoDB StatefulSet]
            RedisPods[Redis StatefulSet]
            RabbitPods[RabbitMQ StatefulSet]
        end
    end
    
    Internet[Internet] --> Nginx
    Nginx --> Gateway
    Gateway --> UserPods
    Gateway --> OrderPods
    Gateway --> OtherPods
    
    UserPods --> PostgresPods
    OrderPods --> PostgresPods
    OrderPods --> RabbitPods
    OtherPods --> MongoPods
    OtherPods --> RedisPods
```

### Infrastructure Requirements

- **Kubernetes**: Orchestration and auto-scaling
- **Docker**: Containerization
- **Service Mesh (optional)**: Istio for advanced traffic management
- **CI/CD**: GitHub Actions or GitLab CI
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)
- **Tracing**: Jaeger or Zipkin

## Design Decisions

### Decision 1: Why Go for API Gateway?

**Context**: API Gateway handles all incoming traffic and must route to multiple services.

**Decision**: Use Go instead of NestJS.

**Rationale**:
- Superior throughput (handles 2-3x more requests/second)
- Lower latency (1-2ms vs 5-10ms for Node.js)
- Lower memory footprint
- Excellent concurrency model

**Trade-offs**: Different language increases complexity, but performance gains justify it.

### Decision 2: Why Python for Notifications?

**Context**: Notification service sends emails and SMS.

**Decision**: Use Python with FastAPI instead of NestJS.

**Rationale**:
- Rich ecosystem for integrations (SendGrid, Twilio, boto3)
- Not in critical path (asynchronous)
- Simpler template rendering (Jinja2)
- Team expertise in Python

**Trade-offs**: Additional language, but asynchronous nature makes performance irrelevant.

### Decision 3: Polyglot Persistence

**Context**: Different data access patterns across services.

**Decision**: Use multiple database types.

**Rationale**:
- PostgreSQL for transactional consistency (orders, payments)
- MongoDB for flexible schemas (products with varying attributes)
- Redis for high-speed caching (carts, rate limiting)
- SQLite for embedded read-heavy config (shipping rates)

**Trade-offs**: Operational complexity, but each DB optimized for its use case.

### Decision 4: Hybrid Communication Pattern

**Context**: Some operations need immediate response, others don't.

**Decision**: Use REST for synchronous, RabbitMQ for asynchronous.

**Rationale**:
- REST: Simple, well-understood, immediate response
- RabbitMQ: Decoupling, reliability, guaranteed delivery
- Avoid gRPC complexity for internal communication

**Trade-offs**: Two paradigms to maintain, but appropriate for different scenarios.

### Decision 5: JWT for Authentication

**Context**: Need stateless authentication across services.

**Decision**: Use JWT tokens validated at API Gateway.

**Rationale**:
- Stateless (no session store needed)
- Self-contained (includes user claims)
- Validated once at gateway (performance)
- Standard across industry

**Trade-offs**: Cannot invalidate tokens (use short expiry + refresh tokens).

## Scalability Considerations

### Horizontal Scaling Strategy

| Service | Scaling Trigger | Target Replicas |
|---------|----------------|-----------------|
| API Gateway | CPU > 70% or RPS > 10k | 3-10 |
| User Service | CPU > 60% | 2-5 |
| Product Catalog | Cache miss rate > 30% | 2-4 |
| Order Service | Queue depth > 100 | 3-8 |
| Notification Service | Queue depth > 500 | 2-6 |

### Caching Strategy

- **API Gateway**: Rate limit counters (Redis)
- **Product Catalog**: Product details (Redis, TTL: 1 hour)
- **Cart Service**: Entire cart stored in Redis
- **User Service**: User profiles (Redis, TTL: 30 minutes)

### Database Scaling

- **PostgreSQL**: Read replicas for read-heavy services
- **MongoDB**: Sharding by product category
- **Redis**: Redis Cluster for distributed caching

## Conclusion

This architecture balances performance, scalability, and maintainability. Each technology choice is deliberate, optimized for specific use cases. The system can scale independently per service and maintains clear boundaries for long-term maintainability.

