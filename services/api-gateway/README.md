# API Gateway

## 1. Service Name

**API Gateway**

Technical Identifier: `api-gateway`

## 2. General Description

The API Gateway serves as the single entry point for all client requests to the PromptedForgeCommerce platform. It handles request routing, authentication validation, rate limiting, and provides a unified API surface for web, mobile, and admin applications.

### Primary Responsibility

Route incoming HTTP requests to appropriate downstream microservices while enforcing cross-cutting concerns such as authentication, rate limiting, and request/response transformation.

### Out of Scope

- **Business Logic**: No domain-specific business rules
- **Data Persistence**: Does not own any business data (except Redis cache for rate limiting)
- **Authentication Generation**: Does not issue JWT tokens (only validates them)
- **Service Discovery**: Uses static service URLs (not dynamic service discovery)

## 3. Domain Context

### Bounded Context

**Infrastructure/Gateway Layer**

The API Gateway operates at the infrastructure layer, providing technical capabilities rather than domain-specific business logic. It acts as a reverse proxy with intelligent routing and security enforcement.

### Responsibility Boundaries

**In Scope**:
- HTTP request routing to services
- JWT token validation
- Rate limiting enforcement
- CORS policy management
- Request/response logging
- Circuit breaker for downstream services
- Health check aggregation

**Out of Scope**:
- Token generation (User Service responsibility)
- Business rule enforcement (Domain Services responsibility)
- Data transformation beyond HTTP concerns

### Relationship with Other Services

- **Upstream**: All client applications (Web, Mobile, Admin Portal)
- **Downstream**: All microservices in the platform
- **Lateral**: None (gateway pattern, no peer-to-peer communication)

## 4. Role within the Architecture

### Service Type

**Infrastructure Service / API Gateway**

### Upstream Dependencies

None - This is the entry point for all external traffic.

### Downstream Dependencies

All services:
- User Service (port 3001)
- Product Catalog Service (port 3002)
- Inventory Service (port 3003)
- Cart Service (port 3004)
- Order Service (port 3005)
- Payment Service (port 3006)
- Shipping Service (port 3007)
- Notification Service (port 3008)
- Review Service (port 3009)

## 5. Architecture and Design Principles

### Architectural Style

**Reverse Proxy Gateway** with intelligent routing

### Relevant Patterns

- **Gateway Pattern**: Single entry point for all clients
- **Circuit Breaker**: Prevents cascading failures from downstream services
- **Rate Limiting**: Sliding window algorithm with Redis backend
- **Request Aggregation**: Combines multiple service calls when needed

### Applied Principles

- **High Performance**: Written in Go for maximum throughput
- **Stateless**: No session state; JWT tokens are self-contained
- **Fail Fast**: Circuit breaker trips quickly on downstream failures
- **Observable**: Comprehensive logging and metrics collection

## 6. Use Cases / Capabilities

### UC-01: Route Authenticated Request

**Description**: Route an authenticated client request to the appropriate service.

**Steps**:
1. Receive HTTP request with JWT token
2. Validate JWT signature and expiry
3. Extract user claims from token
4. Route to downstream service with user context
5. Return response to client

**Expected Outcome**: Request successfully routed and response returned.

---

### UC-02: Enforce Rate Limiting

**Description**: Prevent abuse by limiting requests per user/IP.

**Steps**:
1. Extract user ID or IP address from request
2. Check Redis for current request count in window
3. If limit exceeded, return 429 Too Many Requests
4. If within limit, increment counter and forward request

**Expected Outcome**: Abusive traffic is throttled; legitimate traffic proceeds.

---

### UC-03: Handle Downstream Service Failure

**Description**: Gracefully handle when a downstream service is unavailable.

**Steps**:
1. Route request to downstream service
2. Detect timeout or connection failure
3. Increment circuit breaker error count
4. If threshold exceeded, open circuit
5. Return 503 Service Unavailable with retry-after header

**Expected Outcome**: Client receives clear error; system prevents cascading failures.

---

### UC-04: Aggregate Service Health Checks

**Description**: Provide unified health status for monitoring.

**Steps**:
1. Receive GET /health request
2. Query all downstream services in parallel
3. Aggregate results (all healthy = healthy, any unhealthy = degraded)
4. Return JSON status

**Expected Outcome**: Monitoring system gets overall platform health.

---

### UC-05: Handle CORS Preflight

**Description**: Enable cross-origin requests from web applications.

**Steps**:
1. Receive OPTIONS request
2. Validate origin against whitelist
3. Return CORS headers (Access-Control-Allow-*)
4. Cache preflight response

**Expected Outcome**: Browser proceeds with actual request.

## 7. API / Endpoints

### Health Check

```
GET /health
```

**Response** (200 OK):
```json
{
  "status": "healthy",
  "timestamp": "2025-12-27T10:00:00Z",
  "services": {
    "user-service": "healthy",
    "product-service": "healthy",
    "order-service": "degraded"
  }
}
```

---

### Proxied Endpoints

All `/api/v1/*` requests are proxied to downstream services based on path:

| Path Pattern | Target Service | Port |
|--------------|----------------|------|
| `/api/v1/auth/*` | User Service | 3001 |
| `/api/v1/users/*` | User Service | 3001 |
| `/api/v1/products/*` | Product Catalog | 3002 |
| `/api/v1/categories/*` | Product Catalog | 3002 |
| `/api/v1/inventory/*` | Inventory Service | 3003 |
| `/api/v1/cart/*` | Cart Service | 3004 |
| `/api/v1/orders/*` | Order Service | 3005 |
| `/api/v1/payments/*` | Payment Service | 3006 |
| `/api/v1/payment-methods/*` | Payment Service | 3006 |
| `/api/v1/shipping/*` | Shipping Service | 3007 |
| `/api/v1/notifications/*` | Notification Service | 3008 |
| `/api/v1/reviews/*` | Review Service | 3009 |

### Authentication

Public endpoints (no JWT required):
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `GET /api/v1/products`
- `GET /api/v1/products/:id`
- `GET /health`

All other endpoints require:
```
Authorization: Bearer <JWT_TOKEN>
```

## 8. Contracts and Events

### Events Published

**Not applicable** - API Gateway is an infrastructure component and does not publish domain events.

### Events Consumed

**Not applicable** - API Gateway operates synchronously only.

## 9. Data Model

### Core Entities

**Rate Limit Counter** (Redis)
```go
type RateLimitKey struct {
    UserID string  // or IP address
    Window int64   // Unix timestamp of window start
}

type RateLimitValue struct {
    Count      int
    ExpiresAt  int64
}
```

**Circuit Breaker State** (In-Memory)
```go
type CircuitBreaker struct {
    ServiceName   string
    State         string  // "closed", "open", "half-open"
    FailureCount  int
    LastFailure   time.Time
    NextRetry     time.Time
}
```

### Persisted State

- **Redis**: Rate limit counters (TTL: 60 seconds)
- **In-Memory**: Circuit breaker states (ephemeral)

## 10. Configuration

### Required Environment Variables

```env
# Server Configuration
PORT=3000
HOST=0.0.0.0

# Redis Configuration (Rate Limiting)
REDIS_URL=redis://localhost:6379
REDIS_DB=0

# JWT Validation
JWT_SECRET=<shared-secret-with-user-service>
JWT_ISSUER=promptedforge-user-service

# Rate Limiting
RATE_LIMIT_WINDOW_SECONDS=60
RATE_LIMIT_MAX_REQUESTS=100
RATE_LIMIT_ENABLE=true

# Circuit Breaker
CIRCUIT_BREAKER_THRESHOLD=5
CIRCUIT_BREAKER_TIMEOUT_SECONDS=30
CIRCUIT_BREAKER_HALF_OPEN_REQUESTS=3

# Service URLs
USER_SERVICE_URL=http://localhost:3001
PRODUCT_SERVICE_URL=http://localhost:3002
INVENTORY_SERVICE_URL=http://localhost:3003
CART_SERVICE_URL=http://localhost:3004
ORDER_SERVICE_URL=http://localhost:3005
PAYMENT_SERVICE_URL=http://localhost:3006
SHIPPING_SERVICE_URL=http://localhost:3007
NOTIFICATION_SERVICE_URL=http://localhost:3008
REVIEW_SERVICE_URL=http://localhost:3009

# CORS
CORS_ALLOWED_ORIGINS=http://localhost:4200,http://localhost:3000
CORS_ALLOWED_METHODS=GET,POST,PUT,PATCH,DELETE,OPTIONS
CORS_ALLOWED_HEADERS=Content-Type,Authorization

# Logging
LOG_LEVEL=info
LOG_FORMAT=json
```

### Optional Environment Variables

```env
# Request Timeout
REQUEST_TIMEOUT_SECONDS=30

# Compression
GZIP_ENABLE=true
GZIP_LEVEL=6
```

## 11. Local Execution

### Prerequisites

- Go 1.21 or higher
- Redis 7.0 or higher
- All downstream services running

### Installation

```bash
cd services/api-gateway

# Install dependencies
go mod download

# Run tests
go test ./...

# Build
go build -o bin/gateway cmd/main.go
```

### Running the Service

```bash
# Option 1: Using go run
go run cmd/main.go

# Option 2: Using compiled binary
./bin/gateway

# Option 3: Using Docker
docker build -t api-gateway .
docker run -p 3000:3000 --env-file .env api-gateway
```

### Verification

```bash
# Check health
curl http://localhost:3000/health

# Test rate limiting (send 101 requests)
for i in {1..101}; do
  curl http://localhost:3000/api/v1/products
done
# Should return 429 after 100 requests
```

## 12. Testing

### Unit Tests

**What is validated**:
- JWT token parsing and validation
- Rate limit calculation logic
- Circuit breaker state transitions
- Request routing logic

**Run unit tests**:
```bash
go test ./internal/... -v
```

---

### Integration Tests

**What is validated**:
- End-to-end request routing to downstream services
- Redis integration for rate limiting
- Circuit breaker behavior with failing services
- CORS header handling

**Run integration tests**:
```bash
# Requires Redis and mock services running
go test ./tests/integration/... -v
```

---

### Load Tests

**What is validated**:
- Throughput (requests per second)
- Latency under load
- Rate limiting under concurrent requests

**Run load tests**:
```bash
# Using Apache Bench
ab -n 10000 -c 100 http://localhost:3000/api/v1/products

# Using k6
k6 run tests/load/gateway_load_test.js
```

**Expected Performance**:
- 10,000+ RPS on a single instance
- P95 latency < 10ms (without downstream services)
- P95 latency < 50ms (with downstream services)

## 13. Observability

### Health Checks

**Endpoint**: `GET /health`

**Response Codes**:
- `200 OK`: All services healthy
- `503 Service Unavailable`: One or more critical services down

**Health Check Logic**:
- Query all downstream services in parallel (with 2s timeout)
- Redis connectivity check
- Memory usage check

---

### Logging

**Log Format**: Structured JSON

**Log Levels**:
- `INFO`: Request routing, successful responses
- `WARN`: Rate limit exceeded, circuit breaker opened
- `ERROR`: Downstream service failures, JWT validation errors

**Sample Log Entry**:
```json
{
  "level": "info",
  "timestamp": "2025-12-27T10:00:00Z",
  "method": "GET",
  "path": "/api/v1/products",
  "status": 200,
  "latency_ms": 45,
  "user_id": "user-123",
  "service": "product-service"
}
```

---

### Metrics

**Key Metrics** (Prometheus format):
- `gateway_requests_total{method, path, status}` - Total request count
- `gateway_request_duration_seconds{method, path}` - Request latency histogram
- `gateway_rate_limit_exceeded_total{user_id}` - Rate limit violations
- `gateway_circuit_breaker_state{service}` - Circuit breaker state (0=closed, 1=open)
- `gateway_downstream_errors_total{service}` - Downstream service errors

---

### Tracing

**Distributed Tracing**: OpenTelemetry integration (planned)

Each request generates a trace with spans for:
- JWT validation
- Rate limit check
- Downstream service call
- Response transformation

## 14. Design Decisions

### Decision 1: Why Go instead of NestJS?

**Context**: Need maximum throughput for all incoming traffic.

**Decision**: Use Go with Fiber framework.

**Rationale**:
- 2-3x higher throughput than Node.js
- Lower memory footprint
- Excellent concurrency (goroutines)
- Fast startup time

**Alternatives Considered**:
- NestJS: Easier consistency with other services, but lower performance
- Rust: Best performance, but steeper learning curve

---

### Decision 2: Redis for Rate Limiting

**Context**: Need distributed rate limiting across multiple gateway instances.

**Decision**: Use Redis with sliding window algorithm.

**Rationale**:
- Fast in-memory lookups
- Atomic increment operations
- TTL support for automatic cleanup
- Shared state across instances

**Alternatives Considered**:
- In-memory: Simpler, but doesn't work with multiple instances
- Database: Persistent, but too slow

---

### Decision 3: Circuit Breaker Pattern

**Context**: Prevent cascading failures when downstream services fail.

**Decision**: Implement circuit breaker with 5-failure threshold.

**Rationale**:
- Fail fast instead of waiting for timeouts
- Give downstream services time to recover
- Improve overall system resilience

**Configuration**:
- Threshold: 5 consecutive failures
- Timeout: 30 seconds before retry
- Half-open: 3 test requests to verify recovery

## 15. Versioning and Compatibility

### Versioning Strategy

**API Versioning**: URL-based (`/api/v1`, `/api/v2`)

**Current Version**: v1

**Backward Compatibility**: 
- Old clients continue to use `/api/v1`
- New features added to `/api/v2`
- `/api/v1` maintained for minimum 6 months after `/api/v2` release

### Breaking Changes

**Definition**: Changes that break existing clients are breaking changes.

**Examples**:
- Removing an endpoint
- Changing authentication mechanism
- Removing required headers
- Changing error response format

**Handling**: Introduce new API version (`/api/v2`), maintain old version.

### Backward Compatibility Guarantees

- **API v1**: Supported for 6 months after v2 release
- **JWT Format**: No changes without major version bump
- **Response Format**: Additive changes only (no field removal)

## 16. Security

### Authentication

**Method**: JWT Bearer tokens

**Validation**:
1. Extract token from `Authorization: Bearer <token>` header
2. Verify JWT signature using shared secret
3. Check expiration (`exp` claim)
4. Validate issuer (`iss` claim)
5. Extract user claims (`sub`, `role`)

**Public Endpoints**: Authentication not required for:
- `/api/v1/auth/*`
- `/api/v1/products`
- `/health`

---

### Authorization

**Scope**: API Gateway validates JWT but does NOT enforce role-based access control (RBAC).

**RBAC Enforcement**: Downstream services are responsible for checking user roles.

**User Context Forwarding**: Gateway adds header:
```
X-User-ID: user-123
X-User-Role: customer
```

---

### Rate Limiting

**Algorithm**: Sliding window counter

**Limits**:
- **Authenticated Users**: 100 requests per minute per user
- **Unauthenticated (IP-based)**: 20 requests per minute per IP
- **Admin Users**: 500 requests per minute

**Response** (429 Too Many Requests):
```json
{
  "error": "Rate limit exceeded",
  "retry_after": 42
}
```

---

### CORS

**Allowed Origins**: Whitelist configured via environment variable

**Preflight Caching**: 24 hours

**Credentials**: `Access-Control-Allow-Credentials: true`

---

### Security Headers

Automatically added to all responses:
```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

---

### Secrets Management

- **JWT Secret**: Loaded from environment variable, never logged
- **Redis Password**: Loaded from environment variable
- **TLS Certificates**: Mounted as volumes in production

**Do NOT**:
- Commit secrets to version control
- Log JWT tokens or secrets
- Expose internal service URLs to clients

