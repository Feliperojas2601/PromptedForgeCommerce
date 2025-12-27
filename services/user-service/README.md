# User Service

## 1. Service Name

**User Service**

Technical Identifier: `user-service`

## 2. General Description

The User Service manages all aspects of user identity and authentication for the PromptedForgeCommerce platform. It handles user registration, login, profile management, address book, and JWT token issuance.

### Primary Responsibility

Provide secure user authentication and manage user profile data including personal information, addresses, and preferences.

### Out of Scope

- **Order History**: Managed by Order Service
- **Payment Methods**: Managed by Payment Service
- **Shopping Cart**: Managed by Cart Service
- **Product Preferences/Wishlist**: Future feature, not in current scope

## 3. Domain Context

### Bounded Context

**User Management & Identity**

This service operates within the Identity & Access Management bounded context, focusing on user identity, authentication, and profile data.

### Responsibility Boundaries

**In Scope**:
- User registration and account creation
- Authentication (login/logout)
- JWT token generation and management
- Password hashing and validation
- Email verification
- Password reset workflows
- User profile CRUD
- Address book management
- User preferences

**Out of Scope**:
- Authorization policies (services check their own policies)
- Session management (JWT is stateless)
- Social login (OAuth) - future feature

### Relationship with Other Services

- **Upstream**: API Gateway (routes all requests)
- **Downstream**: None (leaf service, no direct dependencies)
- **Event Consumers**: None
- **Event Publishers**: Publishes `user.registered`, `user.updated`, `user.deleted`

## 4. Role within the Architecture

### Service Type

**Domain Service** - Core business capability

### Upstream Dependencies

None

### Downstream Dependencies

- PostgreSQL database (user data persistence)
- SMTP server (email verification, password reset)
- RabbitMQ (event publishing)

## 5. Architecture and Design Principles

### Architectural Style

**Clean Architecture** with layers:
- **Domain Layer**: User entity, value objects (Email, Password)
- **Application Layer**: Use cases (RegisterUser, AuthenticateUser)
- **Infrastructure Layer**: PostgreSQL repository, JWT service, email service
- **Presentation Layer**: REST controllers, DTOs

### Relevant Patterns

- **Repository Pattern**: Abstract data access
- **Value Objects**: Email, HashedPassword immutable types
- **Domain Events**: User lifecycle events
- **Strategy Pattern**: Multiple authentication strategies (password, future OAuth)

### Applied Principles

- **Single Responsibility**: Each use case does one thing
- **Dependency Inversion**: Use cases depend on abstractions, not concrete implementations
- **Open/Closed**: Extensible for new authentication methods
- **Security by Design**: Passwords never stored in plaintext, always bcrypt hashed

## 6. Use Cases / Capabilities

### UC-01: Register New User

**Description**: Create a new user account with email and password.

**Steps**:
1. Validate email format and uniqueness
2. Hash password with bcrypt (10 rounds)
3. Create user entity
4. Generate email verification token
5. Send verification email
6. Publish `user.registered` event

**Expected Outcome**: User account created, verification email sent.

---

### UC-02: Authenticate User (Login)

**Description**: Validate credentials and issue JWT token.

**Steps**:
1. Find user by email
2. Verify password against hashed password
3. Check if email is verified
4. Generate JWT token with claims (user ID, email, role)
5. Return token and user profile

**Expected Outcome**: Valid JWT token returned for authenticated user.

---

### UC-03: Refresh JWT Token

**Description**: Issue a new JWT token using a valid refresh token.

**Steps**:
1. Validate refresh token signature
2. Extract user ID from token
3. Verify user still exists and is active
4. Generate new JWT access token
5. Return new token

**Expected Outcome**: New JWT token with extended expiry.

---

### UC-04: Verify Email

**Description**: Confirm user email address using verification token.

**Steps**:
1. Validate token format and expiry
2. Find user by token
3. Mark email as verified
4. Delete verification token

**Expected Outcome**: User email marked as verified, can now login.

---

### UC-05: Request Password Reset

**Description**: Initiate password reset flow via email.

**Steps**:
1. Find user by email
2. Generate password reset token (expires in 1 hour)
3. Send reset email with token link
4. Store token hash in database

**Expected Outcome**: Password reset email sent to user.

---

### UC-06: Reset Password

**Description**: Set new password using reset token.

**Steps**:
1. Validate reset token and expiry
2. Hash new password (bcrypt)
3. Update user password
4. Invalidate reset token
5. Send confirmation email

**Expected Outcome**: Password updated, user can login with new password.

---

### UC-07: Update User Profile

**Description**: Modify user profile information (name, phone, etc.).

**Steps**:
1. Validate authentication
2. Validate input data
3. Update user entity
4. Publish `user.updated` event

**Expected Outcome**: User profile updated successfully.

---

### UC-08: Manage Address Book

**Description**: Add, update, or delete user addresses.

**Steps**:
1. Validate authentication
2. Perform CRUD operation on address
3. Validate address format
4. Set default address if specified

**Expected Outcome**: Address book updated.

## 7. API / Endpoints

### Authentication Endpoints

**POST /api/v1/auth/register**

Register a new user account.

**Request**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Response** (201 Created):
```json
{
  "userId": "user-uuid-123",
  "email": "user@example.com",
  "message": "Registration successful. Please check your email to verify your account."
}
```

---

**POST /api/v1/auth/login**

Authenticate user and receive JWT token.

**Request**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Response** (200 OK):
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600,
  "user": {
    "id": "user-uuid-123",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "role": "customer"
  }
}
```

---

**POST /api/v1/auth/refresh**

Refresh JWT token.

**Request**:
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Response** (200 OK):
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 3600
}
```

---

**POST /api/v1/auth/verify-email**

Verify user email address.

**Request**:
```json
{
  "token": "verification-token-abc123"
}
```

**Response** (200 OK):
```json
{
  "message": "Email verified successfully"
}
```

---

**POST /api/v1/auth/forgot-password**

Request password reset email.

**Request**:
```json
{
  "email": "user@example.com"
}
```

**Response** (200 OK):
```json
{
  "message": "Password reset email sent"
}
```

---

**POST /api/v1/auth/reset-password**

Reset password using token.

**Request**:
```json
{
  "token": "reset-token-xyz789",
  "newPassword": "NewSecurePass456!"
}
```

**Response** (200 OK):
```json
{
  "message": "Password reset successful"
}
```

---

### User Profile Endpoints

**GET /api/v1/users/me**

Get current user profile (requires authentication).

**Response** (200 OK):
```json
{
  "id": "user-uuid-123",
  "email": "user@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1234567890",
  "role": "customer",
  "emailVerified": true,
  "createdAt": "2025-01-01T00:00:00Z",
  "updatedAt": "2025-12-27T10:00:00Z"
}
```

---

**PUT /api/v1/users/me**

Update user profile.

**Request**:
```json
{
  "firstName": "Jane",
  "lastName": "Smith",
  "phone": "+1987654321"
}
```

**Response** (200 OK):
```json
{
  "id": "user-uuid-123",
  "email": "user@example.com",
  "firstName": "Jane",
  "lastName": "Smith",
  "phone": "+1987654321",
  "updatedAt": "2025-12-27T10:05:00Z"
}
```

---

### Address Book Endpoints

**GET /api/v1/users/me/addresses**

List user addresses.

**Response** (200 OK):
```json
{
  "addresses": [
    {
      "id": "addr-uuid-1",
      "label": "Home",
      "fullName": "John Doe",
      "street": "123 Main St",
      "city": "San Francisco",
      "state": "CA",
      "postalCode": "94102",
      "country": "USA",
      "phone": "+1234567890",
      "isDefault": true
    }
  ]
}
```

---

**POST /api/v1/users/me/addresses**

Add new address.

**Request**:
```json
{
  "label": "Work",
  "fullName": "John Doe",
  "street": "456 Office Blvd",
  "city": "San Francisco",
  "state": "CA",
  "postalCode": "94103",
  "country": "USA",
  "phone": "+1234567890",
  "isDefault": false
}
```

**Response** (201 Created):
```json
{
  "id": "addr-uuid-2",
  "label": "Work",
  "fullName": "John Doe",
  "street": "456 Office Blvd",
  "city": "San Francisco",
  "state": "CA",
  "postalCode": "94103",
  "country": "USA",
  "phone": "+1234567890",
  "isDefault": false
}
```

---

**PUT /api/v1/users/me/addresses/:id**

Update address.

**DELETE /api/v1/users/me/addresses/:id**

Delete address.

## 8. Contracts and Events

### Events Published

**user.registered**
```json
{
  "eventId": "evt-uuid-123",
  "eventType": "user.registered",
  "timestamp": "2025-12-27T10:00:00Z",
  "version": "1.0",
  "data": {
    "userId": "user-uuid-123",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

**user.updated**
```json
{
  "eventId": "evt-uuid-456",
  "eventType": "user.updated",
  "timestamp": "2025-12-27T10:05:00Z",
  "version": "1.0",
  "data": {
    "userId": "user-uuid-123",
    "changedFields": ["firstName", "phone"]
  }
}
```

**user.deleted**
```json
{
  "eventId": "evt-uuid-789",
  "eventType": "user.deleted",
  "timestamp": "2025-12-27T10:10:00Z",
  "version": "1.0",
  "data": {
    "userId": "user-uuid-123",
    "deletedAt": "2025-12-27T10:10:00Z"
  }
}
```

### Events Consumed

**Not applicable** - User Service does not consume events.

## 9. Data Model

### Core Entities

**User**
```typescript
interface User {
  id: string;              // UUID
  email: string;           // Unique, indexed
  passwordHash: string;    // bcrypt hash
  firstName: string;
  lastName: string;
  phone?: string;
  role: 'customer' | 'admin';
  emailVerified: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

**Address**
```typescript
interface Address {
  id: string;              // UUID
  userId: string;          // Foreign key to User
  label: string;           // "Home", "Work", etc.
  fullName: string;
  street: string;
  city: string;
  state: string;
  postalCode: string;
  country: string;
  phone: string;
  isDefault: boolean;
  createdAt: Date;
  updatedAt: Date;
}
```

**EmailVerificationToken**
```typescript
interface EmailVerificationToken {
  id: string;
  userId: string;
  token: string;           // Hashed token
  expiresAt: Date;
  createdAt: Date;
}
```

**PasswordResetToken**
```typescript
interface PasswordResetToken {
  id: string;
  userId: string;
  token: string;           // Hashed token
  expiresAt: Date;
  createdAt: Date;
}
```

### Database Schema (PostgreSQL)

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  phone VARCHAR(20),
  role VARCHAR(20) NOT NULL DEFAULT 'customer',
  email_verified BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);

CREATE TABLE addresses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  label VARCHAR(50),
  full_name VARCHAR(200) NOT NULL,
  street VARCHAR(255) NOT NULL,
  city VARCHAR(100) NOT NULL,
  state VARCHAR(100),
  postal_code VARCHAR(20) NOT NULL,
  country VARCHAR(2) NOT NULL,
  phone VARCHAR(20),
  is_default BOOLEAN NOT NULL DEFAULT false,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_addresses_user_id ON addresses(user_id);
```

## 10. Configuration

### Required Environment Variables

```env
# Server
PORT=3001
NODE_ENV=production

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/users

# JWT
JWT_SECRET=<secure-random-secret>
JWT_EXPIRY=3600
JWT_REFRESH_EXPIRY=604800
JWT_ISSUER=promptedforge-user-service

# Password Hashing
BCRYPT_ROUNDS=10

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=noreply@promptedforge.com
SMTP_PASS=<smtp-password>
FROM_EMAIL=noreply@promptedforge.com

# Email Verification
EMAIL_VERIFICATION_URL=https://promptedforge.com/verify-email
EMAIL_VERIFICATION_EXPIRY_HOURS=24

# Password Reset
PASSWORD_RESET_URL=https://promptedforge.com/reset-password
PASSWORD_RESET_EXPIRY_HOURS=1

# RabbitMQ
RABBITMQ_URL=amqp://localhost:5672
RABBITMQ_EXCHANGE=user.events
```

## 11. Local Execution

### Prerequisites

- Node.js 18+
- PostgreSQL 14+
- RabbitMQ 3.12+

### Installation

```bash
cd services/user-service

# Install dependencies
npm install

# Run database migrations
npm run migration:run

# Seed database (optional)
npm run seed
```

### Running the Service

```bash
# Development mode (hot reload)
npm run start:dev

# Production mode
npm run build
npm run start:prod

# Docker
docker build -t user-service .
docker run -p 3001:3001 --env-file .env user-service
```

### Verification

```bash
# Health check
curl http://localhost:3001/health

# Register user
curl -X POST http://localhost:3001/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Test123!","firstName":"Test","lastName":"User"}'

# Login
curl -X POST http://localhost:3001/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Test123!"}'
```

## 12. Testing

### Unit Tests

**What is validated**:
- Password hashing and verification logic
- JWT token generation and validation
- Email validation
- Domain logic (User entity, value objects)

**Run unit tests**:
```bash
npm run test
```

---

### Integration Tests

**What is validated**:
- Database interactions (repository tests)
- Full authentication flow (register → verify → login)
- Address CRUD operations
- Event publishing to RabbitMQ

**Run integration tests**:
```bash
# Requires PostgreSQL and RabbitMQ running
npm run test:e2e
```

---

### Test Coverage

**Target**: 80% code coverage

```bash
npm run test:cov
```

## 13. Observability

### Health Checks

**Endpoint**: `GET /health`

**Checks**:
- Database connectivity
- RabbitMQ connectivity
- SMTP server reachability (optional)

---

### Logging

**Log Levels**:
- `INFO`: Successful registrations, logins
- `WARN`: Failed login attempts, password reset requests
- `ERROR`: Database errors, email sending failures

**Sample Log**:
```json
{
  "level": "info",
  "timestamp": "2025-12-27T10:00:00Z",
  "message": "User registered successfully",
  "userId": "user-uuid-123",
  "email": "user@example.com"
}
```

---

### Metrics

- `user_registrations_total` - Total user registrations
- `user_logins_total{success}` - Login attempts (success/failure)
- `jwt_tokens_issued_total` - Total JWT tokens issued
- `password_reset_requests_total` - Password reset requests

## 14. Design Decisions

### Decision 1: bcrypt for Password Hashing

**Decision**: Use bcrypt with 10 rounds for password hashing.

**Rationale**: Industry standard, resistant to rainbow tables, configurable work factor.

**Alternatives**: Argon2 (more modern, but bcrypt sufficient for our needs).

---

### Decision 2: JWT for Authentication

**Decision**: Use stateless JWT tokens instead of session-based auth.

**Rationale**: Scalable (no session store), works across microservices.

**Trade-off**: Cannot revoke tokens (use short expiry + refresh tokens).

---

### Decision 3: Email Verification Required

**Decision**: Require email verification before full account access.

**Rationale**: Prevents fake accounts, ensures valid contact information.

**Implementation**: Verification token expires in 24 hours.

## 15. Versioning and Compatibility

### API Versioning

**Current**: `/api/v1`

### Breaking Changes

Changes requiring new version:
- Changing JWT payload structure
- Removing endpoints
- Changing authentication mechanism

### Backward Compatibility

- JWT tokens remain valid across deployments
- Database migrations are backward compatible

## 16. Security

### Password Security

- **Hashing**: bcrypt with 10 rounds (cost factor)
- **Minimum Requirements**: 8 characters, 1 uppercase, 1 lowercase, 1 number
- **Never Logged**: Passwords never appear in logs

### JWT Security

- **Signing**: HS256 algorithm with shared secret
- **Expiry**: 1 hour for access tokens, 7 days for refresh tokens
- **Claims**: `sub` (user ID), `email`, `role`, `iat`, `exp`

### Rate Limiting

Handled by API Gateway, but service also implements:
- Max 5 failed login attempts per email per 15 minutes
- Account locked for 30 minutes after 5 failures

### Data Protection

- Passwords: bcrypt hashed
- Tokens: SHA-256 hashed before storage
- Database: Encrypted at rest (infrastructure level)
- Transit: HTTPS only in production

