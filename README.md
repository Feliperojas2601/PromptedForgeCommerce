# PromptedForgeCommerce

PromptedForgeCommerce is a sandbox e-commerce project designed to forge and validate advanced software engineering, architecture, and AI-driven development practices.

## Overview

This project implements a modern, scalable e-commerce platform using a microservices architecture. It serves as a comprehensive example of distributed system design, demonstrating best practices in service decomposition, inter-service communication, and polyglot persistence.

## Architecture

PromptedForgeCommerce is built on a **microservices architecture** with 10 specialized services, each handling a distinct business capability. The system employs a **hybrid communication pattern**:

- **Synchronous**: REST APIs for request-response operations
- **Asynchronous**: RabbitMQ message broker for event-driven workflows

### Technology Stack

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

## Microservices

| # | Service | Language | Database | Port | Description |
|---|---------|----------|----------|------|-------------|
| 1 | **API Gateway** | Go | Redis | 3000 | Entry point for all client requests; routing, rate limiting, authentication verification |
| 2 | **User Service** | NestJS | PostgreSQL | 3001 | User registration, authentication, profile management, address book |
| 3 | **Product Catalog Service** | NestJS | MongoDB | 3002 | Product CRUD, categories, attributes, product search |
| 4 | **Inventory Service** | NestJS | PostgreSQL | 3003 | Stock levels, reservations, availability checks |
| 5 | **Cart Service** | NestJS | Redis | 3004 | Shopping cart management, cart persistence, price calculations |
| 6 | **Order Service** | NestJS | PostgreSQL | 3005 | Order creation, order lifecycle management, order history |
| 7 | **Payment Service** | NestJS | PostgreSQL | 3006 | Payment processing, refunds, payment method management |
| 8 | **Shipping Service** | NestJS | SQLite | 3007 | Shipping options, carrier integration, delivery tracking |
| 9 | **Notification Service** | Python | SQLite | 3008 | Email, SMS, push notifications for order updates and promotions |
| 10 | **Review Service** | NestJS | MongoDB | 3009 | Product reviews, ratings, moderation |

## Project Structure

```
PromptedForgeCommerce/
├── services/                      # Microservices
│   ├── api-gateway/              # Go - API Gateway
│   ├── user-service/             # NestJS - User Management
│   ├── product-catalog-service/  # NestJS - Product Catalog
│   ├── inventory-service/        # NestJS - Inventory Management
│   ├── cart-service/             # NestJS - Shopping Cart
│   ├── order-service/            # NestJS - Order Management
│   ├── payment-service/          # NestJS - Payment Processing
│   ├── shipping-service/         # NestJS - Shipping Management
│   ├── notification-service/     # Python - Notifications
│   └── review-service/           # NestJS - Product Reviews
├── docs/                         # Documentation
│   ├── ARCHITECTURE.md           # Architecture details and diagrams
│   └── SERVICES.md               # Complete service specifications
├── .cursor/                      # Cursor IDE configuration
│   └── rules/                    # Project governance rules
│       ├── create-agents-rule.md # AI agent guidelines
│       └── create-readme-rule.md # README template standards
└── README.md                     # This file
```

## Quick Start

### Prerequisites

- Docker & Docker Compose
- Node.js 18+ (for NestJS services)
- Go 1.21+ (for API Gateway)
- Python 3.11+ (for Notification Service)

### Running Locally

```bash
# Clone the repository
git clone https://github.com/yourusername/PromptedForgeCommerce.git
cd PromptedForgeCommerce

# Start infrastructure (databases, message broker)
docker-compose up -d postgres mongodb redis rabbitmq

# Start all services (each in its own terminal or use a process manager)
cd services/api-gateway && go run main.go
cd services/user-service && npm run start:dev
cd services/product-catalog-service && npm run start:dev
# ... repeat for other services
```

### Using Docker Compose (Recommended)

```bash
# Start all services and infrastructure
docker-compose up

# Access the API Gateway
curl http://localhost:3000/health
```

## Documentation

- **[Architecture Documentation](docs/ARCHITECTURE.md)** - Detailed architecture diagrams, communication patterns, and design decisions
- **[Services Documentation](docs/SERVICES.md)** - Complete microservices listing with capabilities and contracts
- **[Individual Service READMEs](services/)** - Each service has its own README with specific implementation details

## Key Features

### Scalability
- Independent service scaling based on load
- Stateless service design for horizontal scaling
- Redis caching for high-traffic endpoints

### Resilience
- Circuit breaker patterns for external dependencies
- Retry mechanisms with exponential backoff
- Event-driven architecture for eventual consistency

### Security
- JWT-based authentication
- API Gateway for centralized security enforcement
- Secret management via environment variables
- Rate limiting to prevent abuse

### Observability
- Structured logging across all services
- Distributed tracing (planned)
- Health check endpoints
- Metrics collection (planned)

## Development

### Design Principles

- **Domain-Driven Design (DDD)**: Clear bounded contexts and domain models
- **Clean Architecture**: Separation of concerns, dependency inversion
- **CQRS**: Command-Query Responsibility Segregation where appropriate
- **Event Sourcing**: For critical business events

### Communication Patterns

#### Synchronous (REST)
Used for immediate responses required by the client:
- User authentication
- Cart operations
- Product catalog queries
- Order creation

#### Asynchronous (RabbitMQ)
Used for background processing and decoupled workflows:
- Order confirmation emails
- Inventory updates
- Shipping preparation
- Payment notifications

## Contributing

This is a sandbox project for learning and experimentation. Contributions are welcome! Please ensure:

1. All services follow their respective README templates
2. Architecture decisions are documented
3. Tests are included for new features
4. Code follows the established patterns

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

Built as a demonstration of modern microservices architecture patterns and best practices in distributed system design.
