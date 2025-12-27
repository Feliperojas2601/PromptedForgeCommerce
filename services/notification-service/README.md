# Notification Service

## 1. Service Name

**Notification Service**

Technical Identifier: `notification-service`

## 2. General Description

The Notification Service handles all outbound notifications across multiple channels: email, SMS, and push notifications. It consumes events from other services and sends notifications to users based on templates. Written in Python (FastAPI) for its rich ecosystem of communication libraries.

### Primary Responsibility

Send multi-channel notifications (email, SMS, push) triggered by business events, manage notification templates, and track delivery status.

### Out of Scope

- **User Preferences**: Fetched from User Service
- **In-App Notifications**: Future feature
- **Advanced Analytics**: Basic delivery tracking only
- **A/B Testing**: Future feature

## 3. Domain Context

### Bounded Context

**Notification & Communication**

### Responsibility Boundaries

**In Scope**:
- Email notifications (transactional and promotional)
- SMS notifications (order updates, delivery alerts)
- Push notifications (mobile app)
- Template management and rendering
- Notification delivery tracking
- Retry logic for failed deliveries
- Unsubscribe management

**Out of Scope**:
- Marketing campaigns (separate marketing platform)
- User segmentation (future)
- Advanced personalization (basic template variables only)

## 4. Role within the Architecture

### Service Type

**Support Service** (Async processing)

### Dependencies

- SQLite (notification logs, templates)
- RabbitMQ (event consumption)
- SMTP Server (email delivery)
- Twilio API (SMS delivery)
- Firebase Cloud Messaging (push notifications)

## 5. Architecture and Design Principles

### Architectural Style

**Clean Architecture** with async event processing

### Relevant Patterns

- **Observer Pattern**: React to domain events
- **Template Method**: Notification rendering
- **Strategy Pattern**: Multiple delivery channels
- **Retry Pattern**: Exponential backoff for failures

### Applied Principles

- **Asynchronous**: All notifications sent async (not in critical path)
- **Idempotent**: Same event doesn't send duplicate notifications
- **Resilient**: Retries with exponential backoff
- **Templated**: Consistent notification formatting

## 6. Use Cases / Capabilities

### UC-01: Send Order Confirmation Email

**Description**: Send email when order is created.

**Trigger**: Consumes `order.created` event

**Steps**:
1. Receive event from RabbitMQ
2. Fetch user details and order details
3. Load email template
4. Render template with order data
5. Send via SMTP
6. Log delivery status

**Expected Outcome**: User receives order confirmation email.

---

### UC-02: Send Shipping Notification

**Description**: Notify user when order ships.

**Trigger**: Consumes `shipment.shipped` event

**Channels**: Email + SMS (if phone provided)

**Steps**:
1. Receive event
2. Render email template with tracking info
3. Send email
4. Send SMS with tracking link (if opted in)

**Expected Outcome**: User notified via email and SMS.

---

### UC-03: Send Delivery Confirmation

**Description**: Notify user of successful delivery.

**Trigger**: Consumes `shipment.delivered` event

**Channels**: Email + Push notification

---

### UC-04: Send Payment Failure Alert

**Description**: Notify user of payment issues.

**Trigger**: Consumes `payment.failed` event

**Channels**: Email

---

### UC-05: Send Welcome Email

**Description**: Send welcome email to new users.

**Trigger**: Consumes `user.registered` event

**Channels**: Email

---

### UC-06: Send Low Stock Alert (Admin)

**Description**: Alert admins of low stock items.

**Trigger**: Consumes `inventory.low` event

**Channels**: Email to admin distribution list

---

### UC-07: Manage Notification Templates

**Description**: CRUD operations for notification templates.

**API**: Admin endpoints to create/update templates

## 7. API / Endpoints

**POST /api/v1/notifications/send** (Admin/System only)

Manually trigger notification (for testing/admin).

**Request**:
```json
{
  "userId": "user-uuid-123",
  "channel": "email",
  "templateId": "order-confirmation",
  "data": {
    "orderNumber": "ORD-2025-001234",
    "total": 76.26,
    "items": [...]
  }
}
```

**Response** (202 Accepted):
```json
{
  "notificationId": "notif-uuid-456",
  "status": "queued",
  "estimatedDelivery": "2025-12-27T10:01:00Z"
}
```

---

**GET /api/v1/notifications/templates**

List notification templates.

**Response** (200 OK):
```json
{
  "templates": [
    {
      "id": "order-confirmation",
      "name": "Order Confirmation Email",
      "channel": "email",
      "subject": "Your order {{orderNumber}} is confirmed",
      "active": true
    },
    {
      "id": "shipping-notification",
      "name": "Shipping Notification",
      "channel": "email",
      "subject": "Your order {{orderNumber}} has shipped",
      "active": true
    }
  ]
}
```

---

**POST /api/v1/notifications/templates** (Admin only)

Create notification template.

---

**PUT /api/v1/notifications/templates/:id** (Admin only)

Update template.

---

**GET /api/v1/notifications/history** (Admin only)

View notification history.

**Query Parameters**:
- `userId` - Filter by user
- `channel` - Filter by channel (email/sms/push)
- `status` - Filter by delivery status
- `fromDate`, `toDate` - Date range

**Response** (200 OK):
```json
{
  "notifications": [
    {
      "id": "notif-uuid-456",
      "userId": "user-uuid-123",
      "channel": "email",
      "templateId": "order-confirmation",
      "status": "delivered",
      "sentAt": "2025-12-27T10:00:30Z",
      "deliveredAt": "2025-12-27T10:00:35Z"
    }
  ],
  "pagination": {...}
}
```

## 8. Contracts and Events

### Events Published

None (terminal service in notification flow)

### Events Consumed

**order.created** → Send order confirmation
**order.confirmed** → Send payment confirmation
**order.shipped** → Send shipping notification
**order.delivered** → Send delivery confirmation
**order.cancelled** → Send cancellation notice

**payment.failed** → Send payment failure alert
**payment.refunded** → Send refund confirmation

**shipment.shipped** → Send tracking info
**shipment.delivered** → Send delivery confirmation

**user.registered** → Send welcome email

**inventory.low** → Send low stock alert (admin)

## 9. Data Model

### SQLite Schema

```sql
CREATE TABLE notification_templates (
  id TEXT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  channel VARCHAR(20) NOT NULL,
  subject VARCHAR(255),
  body TEXT NOT NULL,
  variables TEXT,
  active BOOLEAN DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE notification_logs (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  channel VARCHAR(20) NOT NULL,
  template_id TEXT,
  recipient VARCHAR(255) NOT NULL,
  subject VARCHAR(255),
  status VARCHAR(20) NOT NULL,
  error_message TEXT,
  sent_at TIMESTAMP,
  delivered_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_logs_user ON notification_logs(user_id);
CREATE INDEX idx_logs_status ON notification_logs(status);
CREATE INDEX idx_logs_sent ON notification_logs(sent_at);
```

### Notification Status Values

- `queued` - Waiting to be sent
- `sending` - Currently being sent
- `sent` - Sent successfully (SMTP accepted)
- `delivered` - Confirmed delivered (webhook)
- `failed` - Delivery failed
- `bounced` - Email bounced
- `rejected` - Rejected by provider

## 10. Configuration

```env
# Server
PORT=3008
ENVIRONMENT=production

# Database
DATABASE_PATH=./data/notifications.db

# RabbitMQ
RABBITMQ_URL=amqp://localhost:5672

# Email (SMTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=noreply@promptedforge.com
SMTP_PASSWORD=<smtp-password>
FROM_EMAIL=PromptedForge <noreply@promptedforge.com>

# SMS (Twilio)
TWILIO_ACCOUNT_SID=ACxxxxx
TWILIO_AUTH_TOKEN=<auth-token>
TWILIO_PHONE_NUMBER=+15551234567

# Push Notifications (Firebase)
FCM_SERVER_KEY=<firebase-server-key>
FCM_PROJECT_ID=promptedforge

# Retry Policy
MAX_RETRIES=3
RETRY_BACKOFF_SECONDS=60
RETRY_MULTIPLIER=2

# Rate Limiting
EMAIL_RATE_LIMIT=100
SMS_RATE_LIMIT=10
RATE_LIMIT_WINDOW_SECONDS=60
```

## 11. Local Execution

### Prerequisites

- Python 3.11+
- SQLite
- RabbitMQ

### Installation

```bash
cd services/notification-service

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Initialize database
python scripts/init_db.py

# Seed templates
python scripts/seed_templates.py
```

### Running the Service

```bash
# Development mode
uvicorn app.main:app --reload --port 3008

# Production mode
uvicorn app.main:app --host 0.0.0.0 --port 3008 --workers 4

# Docker
docker build -t notification-service .
docker run -p 3008:3008 --env-file .env notification-service
```

### Verification

```bash
# Health check
curl http://localhost:3008/health

# List templates
curl http://localhost:3008/api/v1/notifications/templates
```

## 12. Testing

### Unit Tests

- Template rendering logic
- Retry backoff calculation
- Event deserialization

```bash
pytest tests/unit/
```

---

### Integration Tests

- SMTP email sending (use test server like Mailhog)
- Twilio SMS sending (use test credentials)
- RabbitMQ event consumption

```bash
pytest tests/integration/
```

---

### Test Tools

**Email Testing**: Use [Mailhog](https://github.com/mailhog/MailHog)
```bash
docker run -p 1025:1025 -p 8025:8025 mailhog/mailhog
```

**SMS Testing**: Twilio test credentials send to verified numbers only

## 13. Observability

### Metrics

- `notifications_sent_total{channel, status}`
- `notifications_delivery_duration_seconds{channel}`
- `notification_failures_total{channel, reason}`
- `email_bounce_rate`
- `sms_delivery_rate`

### Logging

**Log Level**: INFO

**Sample Log Entry**:
```json
{
  "level": "info",
  "timestamp": "2025-12-27T10:00:00Z",
  "message": "Email sent successfully",
  "notification_id": "notif-uuid-456",
  "user_id": "user-uuid-123",
  "channel": "email",
  "template_id": "order-confirmation",
  "recipient": "user@example.com",
  "duration_ms": 245
}
```

### Alerts

- High failure rate (> 5%)
- Email bounce rate > 3%
- SMTP server unreachable
- Twilio API errors

## 14. Design Decisions

### Decision 1: Python with FastAPI

**Rationale**: 
- Rich ecosystem for integrations (SendGrid, Twilio, boto3)
- Excellent template rendering (Jinja2)
- Async/await for concurrent processing
- Not in critical path (performance less critical)

**Trade-off**: Different language from most services, but benefits outweigh.

---

### Decision 2: SQLite for Storage

**Rationale**:
- Notification logs are append-only
- Small dataset (archiving old logs periodically)
- No complex queries needed
- Lightweight dependency

---

### Decision 3: Template-Based Notifications

**Rationale**: 
- Consistent formatting
- Easy to modify without code changes
- Support for multiple languages (future)

**Implementation**: Jinja2 templates with variable substitution.

---

### Decision 4: Exponential Backoff Retry

**Rationale**: Transient failures (network issues) should retry, but not overwhelm providers.

**Configuration**: 3 retries, 60s initial delay, 2x multiplier (60s, 120s, 240s).

## 15. Versioning and Compatibility

**Current**: `/api/v1`

### Breaking Changes

- Changing template variable names
- Removing notification channels
- Changing event payload structures

### Template Versioning

- Templates versioned independently
- Old templates archived, not deleted
- New versions activate after testing

## 16. Security

### Email Security

- SPF/DKIM configured for sending domain
- DMARC policy to prevent spoofing
- Unsubscribe links in all promotional emails
- No sensitive data in email subjects

### SMS Security

- Phone number validation
- Opt-in required for SMS notifications
- Opt-out via "STOP" keyword
- Rate limiting to prevent abuse

### API Security

- Send notification endpoint: System/Admin only
- Template management: Admin only
- Notification history: Admin or own user only

### Data Privacy

- Notification logs retained for 90 days only
- No PII in notification body (only references)
- GDPR compliance: User can request deletion

### Secret Management

- SMTP password, Twilio tokens in environment variables
- Never logged
- Rotated periodically

## 17. Python-Specific Details

### Project Structure

```
services/notification-service/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app
│   ├── config.py               # Environment config
│   ├── models/                 # Data models
│   ├── services/               # Business logic
│   │   ├── email_service.py
│   │   ├── sms_service.py
│   │   └── push_service.py
│   ├── consumers/              # RabbitMQ consumers
│   │   └── order_consumer.py
│   ├── templates/              # Jinja2 templates
│   │   ├── order_confirmation.html
│   │   └── shipping_notification.html
│   └── utils/
├── tests/
├── requirements.txt
├── Dockerfile
└── README.md
```

### Key Dependencies

```txt
fastapi==0.104.1
uvicorn==0.24.0
pydantic==2.5.0
aio-pika==9.3.1          # RabbitMQ async client
aiosmtplib==3.0.0        # Async SMTP
twilio==8.10.0           # SMS
firebase-admin==6.3.0    # Push notifications
jinja2==3.1.2            # Template rendering
httpx==0.25.2            # Async HTTP client
```

### Running Background Consumer

```python
# app/consumers/event_consumer.py
import asyncio
from aio_pika import connect_robust

async def consume_events():
    connection = await connect_robust(RABBITMQ_URL)
    channel = await connection.channel()
    
    queue = await channel.declare_queue('notification.queue')
    
    async with queue.iterator() as queue_iter:
        async for message in queue_iter:
            async with message.process():
                await handle_event(message.body)

if __name__ == "__main__":
    asyncio.run(consume_events())
```

