---
name: E-Commerce Microservices Architecture
overview: Define a complete microservices architecture for an e-commerce platform with 10 core services, create comprehensive documentation including a main README, individual service READMEs, and architecture diagrams.
todos:
  - id: update-root-readme
    content: Update root README.md with project overview and microservices summary
    status: completed
  - id: create-architecture-doc
    content: Create docs/ARCHITECTURE.md with Mermaid diagrams and patterns
    status: completed
  - id: create-services-doc
    content: Create docs/SERVICES.md with complete microservices listing
    status: completed
  - id: create-api-gateway-readme
    content: Create services/api-gateway/README.md
    status: completed
  - id: create-user-service-readme
    content: Create services/user-service/README.md
    status: completed
  - id: create-product-service-readme
    content: Create services/product-catalog-service/README.md
    status: completed
  - id: create-inventory-service-readme
    content: Create services/inventory-service/README.md
    status: completed
  - id: create-cart-service-readme
    content: Create services/cart-service/README.md
    status: completed
  - id: create-order-service-readme
    content: Create services/order-service/README.md
    status: completed
  - id: create-payment-service-readme
    content: Create services/payment-service/README.md
    status: completed
  - id: create-shipping-service-readme
    content: Create services/shipping-service/README.md
    status: completed
  - id: create-notification-service-readme
    content: Create services/notification-service/README.md
    status: completed
  - id: create-review-service-readme
    content: Create services/review-service/README.md
    status: completed
---

# E-Commerce Microservices Architecture Plan

## Overview

This plan defines 10 microservices for the PromptedForgeCommerce e-commerce platform using a hybrid communication pattern (REST APIs for synchronous operations + RabbitMQ for asynchronous event-driven workflows).

## Technology Stack

| Category | Technology |

|----------|------------|

| **Primary Framework** | NestJS (Node.js/TypeScript) |

| **High-Performance Service** | Go (Gin/Fiber) |

| **Async Processing Service** | Python (FastAPI) |

| **Message Broker** | RabbitMQ |

| **Relational Database** | PostgreSQL |

| **Lightweight Relational** | SQLite |

| **Document Database** | MongoDB |

| **Cache/Session Store** | Redis |

## Proposed Microservices

| # | Service | Language | Database | Responsibility |

|---|---------|----------|----------|---------------|

| 1 | **API Gateway** | **Go** | Redis | Entry point for all requests; routing, rate limiting, auth verification (highest throughput) |

| 2 | **User Service** | NestJS | PostgreSQL | User registration, authentication, profile management, address book |

| 3 | **Product Catalog Service** | NestJS | MongoDB | Product CRUD, categories, attributes, product search (flexible schema) |

| 4 | **Inventory Service** | NestJS | PostgreSQL | Stock levels, reservations, availability checks (transactional) |

| 5 | **Cart Service** | NestJS | Redis | Shopping cart management, cart persistence, price calculations (fast reads) |

| 6 | **Order Service** | NestJS | PostgreSQL | Order creation, order lifecycle management, order history |

| 7 | **Payment Service** | NestJS | PostgreSQL | Payment processing, refunds, payment method management |

| 8 | **Shipping Service** | NestJS | SQLite | Shipping options, carrier integration, delivery tracking |

| 9 | **Notification Service** | **Python** | SQLite | Email, SMS, push notifications (async, low performance needs) |

| 10 | **Review Service** | NestJS | MongoDB | Product reviews, ratings, moderation (document-based) |

### Technology Rationale

- **Go for API Gateway**: Handles all incoming traffic; requires maximum throughput and minimal latency
- **Python for Notification Service**: Fully asynchronous, not in critical path; benefits from Python's rich ecosystem for email/SMS integrations
- **NestJS for remaining services**: Consistent DX, TypeScript safety, excellent decorator-based architecture
- **PostgreSQL**: Transactional data requiring ACID compliance (users, orders, payments, inventory)
- **MongoDB**: Flexible schema for products and reviews with varying attributes
- **Redis**: High-speed cache for cart sessions and API Gateway rate limiting
- **SQLite**: Lightweight persistence for shipping configs and notification logs

## Architecture Diagram

```mermaid
flowchart TB
    subgraph clients [Clients]
        WebApp[Web Application]
        MobileApp[Mobile App]
        AdminPortal[Admin Portal]
    end

    subgraph gateway [API Layer - Go]
        APIGateway[API Gateway]
    end

    subgraph nestjs [NestJS Services]
        UserService[User Service]
        ProductService[Product Catalog Service]
        CartService[Cart Service]
        OrderService[Order Service]
        InventoryService[Inventory Service]
        PaymentService[Payment Service]
        ShippingService[Shipping Service]
        ReviewService[Review Service]
    end

    subgraph python [Python Services]
        NotificationService[Notification Service]
    end

    subgraph messaging [Message Broker]
        RabbitMQ[RabbitMQ]
    end

    subgraph postgres [PostgreSQL]
        UserDB[(Users)]
        OrderDB[(Orders)]
        InventoryDB[(Inventory)]
        PaymentDB[(Payments)]
    end

    subgraph mongo [MongoDB]
        ProductDB[(Products)]
        ReviewDB[(Reviews)]
    end

    subgraph redis [Redis]
        GatewayCache[(Rate Limiting)]
        CartDB[(Carts)]
    end

    subgraph sqlite [SQLite]
        ShippingDB[(Shipping)]
        NotificationDB[(Notifications)]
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

## Communication Patterns

```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway - Go
    participant Order as Order Service - NestJS
    participant Inventory as Inventory Service - NestJS
    participant Payment as Payment Service - NestJS
    participant MQ as RabbitMQ
    participant Notification as Notification Service - Python
    participant Shipping as Shipping Service - NestJS

    Client->>Gateway: POST /orders
    Gateway->>Order: Create Order
    Order->>Inventory: Reserve Stock (REST)
    Inventory-->>Order: Stock Reserved
    Order->>Payment: Process Payment (REST)
    Payment-->>Order: Payment Confirmed
    Order->>MQ: Publish OrderCreated Event
    MQ-->>Notification: Consume - Send Email
    MQ-->>Shipping: Consume - Prepare Shipment
    Order-->>Gateway: Order Created
    Gateway-->>Client: 201 Created
```

## Files to Create

### Project Structure

```javascript
/services/
  /api-gateway/README.md
  /user-service/README.md
  /product-catalog-service/README.md
  /inventory-service/README.md
  /cart-service/README.md
  /order-service/README.md
  /payment-service/README.md
  /shipping-service/README.md
  /notification-service/README.md
  /review-service/README.md
/docs/
  ARCHITECTURE.md (Mermaid diagrams and architecture overview)
  SERVICES.md (Complete microservices listing)
README.md (Updated project root README)
```

### Deliverables

1. **[README.md](README.md)** - Updated root README with project overview and microservices summary
2. **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** - Complete architecture documentation with Mermaid diagrams
3. **[docs/SERVICES.md](docs/SERVICES.md)** - Comprehensive microservices listing (the "base/basis" document)
4. **10 Service READMEs** - Individual README for each microservice following the project's README rule template

Each service README will include:

- Service name and description
- Domain context and boundaries
- Use cases and capabilities
- API endpoints (placeholder structure)
- Events published/consumed
- Configuration requirements