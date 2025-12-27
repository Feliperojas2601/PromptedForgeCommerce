# Review Service

## 1. Service Name

**Review Service**

Technical Identifier: `review-service`

## 2. General Description

The Review Service manages product reviews and ratings on the PromptedForgeCommerce platform. It allows customers to submit reviews for purchased products, rate them on a 1-5 star scale, and provides moderation capabilities for admin approval. Reviews help build trust and assist other customers in making informed purchasing decisions.

### Primary Responsibility

Enable verified customers to submit product reviews and ratings, manage review moderation, calculate aggregate ratings, and provide review helpfulness voting.

### Out of Scope

- **Product Information**: Managed by Product Catalog Service
- **Purchase Verification**: Fetched from Order Service
- **Review Analytics/Sentiment Analysis**: Future feature
- **Review Recommendations**: Future feature

## 3. Domain Context

### Bounded Context

**Product Review & Rating**

### Responsibility Boundaries

**In Scope**:
- Product review submission (text + star rating)
- Review moderation workflow (pending → approved/rejected)
- Review images/photos upload
- Aggregate rating calculation per product
- Review helpfulness voting (helpful/not helpful)
- Verified purchase badge
- Review editing and deletion
- Filter reviews by rating

**Out of Scope**:
- Product details (Product Catalog Service)
- Order details (Order Service)
- User profiles (User Service)
- Sentiment analysis (future ML feature)

## 4. Role within the Architecture

### Service Type

**Domain Service**

### Dependencies

- MongoDB (review documents with flexible structure)
- RabbitMQ (event publishing)
- Order Service (REST - verify purchase)
- Product Catalog Service (REST - verify product exists)

## 5. Architecture and Design Principles

### Architectural Style

**Clean Architecture** with document-based storage

### Relevant Patterns

- **Repository Pattern**: Abstract MongoDB access
- **Specification Pattern**: Complex review queries
- **State Machine**: Review moderation states
- **CQRS**: Separate read models for review aggregation

### Applied Principles

- **Data Integrity**: Only verified purchasers can review
- **Content Moderation**: Reviews pending approval before public
- **Flexible Schema**: MongoDB for varying review content

## 6. Use Cases / Capabilities

### UC-01: Submit Product Review

**Description**: Customer submits review for purchased product.

**Steps**:
1. Validate user authentication
2. Verify user purchased product (call Order Service)
3. Check if user already reviewed this product
4. Create review document (status: pending)
5. Upload review images if provided
6. Publish `review.submitted` event (notify admins)

**Expected Outcome**: Review submitted for moderation.

---

### UC-02: Moderate Review (Admin)

**Description**: Admin approves or rejects pending review.

**Steps**:
1. Validate admin permission
2. Update review status to approved/rejected
3. If approved, recalculate product aggregate rating
4. Publish `review.approved` or `review.rejected` event

**Expected Outcome**: Review published or rejected.

---

### UC-03: Get Product Reviews

**Description**: Retrieve reviews for a product with filters.

**Steps**:
1. Query reviews by product ID
2. Apply filters (rating, verified purchase only)
3. Sort by helpfulness, date, or rating
4. Return paginated results

**Expected Outcome**: List of reviews displayed.

---

### UC-04: Vote on Review Helpfulness

**Description**: Mark review as helpful or not helpful.

**Steps**:
1. Validate user authentication
2. Check if user already voted on this review
3. Record vote (helpful/not helpful)
4. Update review helpfulness score

**Expected Outcome**: Helpfulness count updated.

---

### UC-05: Update Review

**Description**: Author edits their review.

**Steps**:
1. Verify review ownership
2. Update review text/rating
3. Reset moderation status to pending
4. Recalculate aggregate rating when re-approved

**Expected Outcome**: Review updated.

---

### UC-06: Delete Review

**Description**: Author or admin deletes review.

**Steps**:
1. Verify ownership or admin permission
2. Soft delete review (mark as deleted)
3. Recalculate product aggregate rating

**Expected Outcome**: Review removed from public view.

---

### UC-07: Calculate Aggregate Rating

**Description**: Compute average rating for product.

**Steps**:
1. Query all approved reviews for product
2. Calculate average star rating
3. Count reviews per rating (5★: 50, 4★: 30, etc.)
4. Store aggregate in product cache

**Expected Outcome**: Product rating updated.

## 7. API / Endpoints

**POST /api/v1/reviews**

Submit product review.

**Request**:
```json
{
  "productId": "prod-uuid-123",
  "orderId": "order-uuid-456",
  "rating": 5,
  "title": "Excellent product!",
  "comment": "Very satisfied with the quality and fast shipping.",
  "images": [
    "https://cdn.example.com/review-images/img1.jpg"
  ]
}
```

**Response** (201 Created):
```json
{
  "reviewId": "rev-uuid-789",
  "productId": "prod-uuid-123",
  "userId": "user-uuid-456",
  "rating": 5,
  "title": "Excellent product!",
  "comment": "Very satisfied with the quality and fast shipping.",
  "images": [...],
  "verifiedPurchase": true,
  "status": "pending",
  "helpfulCount": 0,
  "notHelpfulCount": 0,
  "createdAt": "2025-12-27T10:00:00Z"
}
```

**Error** (403 Forbidden - Not Purchased):
```json
{
  "error": "VerificationRequired",
  "message": "You must purchase this product before reviewing it."
}
```

**Error** (409 Conflict - Already Reviewed):
```json
{
  "error": "AlreadyReviewed",
  "message": "You have already reviewed this product."
}
```

---

**GET /api/v1/reviews?productId=:productId**

Get reviews for a product.

**Query Parameters**:
- `productId` (required) - Filter by product
- `rating` - Filter by rating (1-5)
- `verifiedOnly` (boolean) - Only verified purchases
- `sortBy` - Sort by `helpful`, `recent`, `highest`, `lowest`
- `page`, `limit` - Pagination

**Response** (200 OK):
```json
{
  "reviews": [
    {
      "reviewId": "rev-uuid-789",
      "userId": "user-uuid-456",
      "userName": "John D.",
      "rating": 5,
      "title": "Excellent product!",
      "comment": "Very satisfied with the quality and fast shipping.",
      "images": [...],
      "verifiedPurchase": true,
      "helpfulCount": 15,
      "notHelpfulCount": 2,
      "createdAt": "2025-12-27T10:00:00Z"
    }
  ],
  "aggregateRating": {
    "average": 4.3,
    "totalReviews": 150,
    "ratingDistribution": {
      "5": 80,
      "4": 40,
      "3": 20,
      "2": 7,
      "1": 3
    }
  },
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}
```

---

**GET /api/v1/reviews/:id**

Get single review details.

---

**PUT /api/v1/reviews/:id**

Update own review.

**Request**:
```json
{
  "rating": 4,
  "title": "Good product",
  "comment": "Updated my review after using it more."
}
```

**Response** (200 OK): Returns updated review with status reset to "pending".

---

**DELETE /api/v1/reviews/:id**

Delete own review (or admin delete).

**Response** (204 No Content)

---

**POST /api/v1/reviews/:id/vote**

Vote on review helpfulness.

**Request**:
```json
{
  "vote": "helpful"
}
```

**Values**: `helpful` or `not_helpful`

**Response** (200 OK):
```json
{
  "reviewId": "rev-uuid-789",
  "helpfulCount": 16,
  "notHelpfulCount": 2
}
```

---

**GET /api/v1/reviews/pending** (Admin only)

List reviews pending moderation.

**Response** (200 OK): List of pending reviews.

---

**POST /api/v1/reviews/:id/moderate** (Admin only)

Moderate review (approve/reject).

**Request**:
```json
{
  "action": "approve",
  "notes": "Review approved"
}
```

**Values**: `approve` or `reject`

**Response** (200 OK):
```json
{
  "reviewId": "rev-uuid-789",
  "status": "approved",
  "moderatedAt": "2025-12-27T10:05:00Z",
  "moderatedBy": "admin-uuid-123"
}
```

## 8. Contracts and Events

### Events Published

**review.submitted**
```json
{
  "eventType": "review.submitted",
  "data": {
    "reviewId": "rev-uuid-789",
    "productId": "prod-uuid-123",
    "userId": "user-uuid-456",
    "rating": 5
  }
}
```

**review.approved**
```json
{
  "eventType": "review.approved",
  "data": {
    "reviewId": "rev-uuid-789",
    "productId": "prod-uuid-123",
    "rating": 5,
    "newAggregateRating": 4.3
  }
}
```

**review.rejected**
```json
{
  "eventType": "review.rejected",
  "data": {
    "reviewId": "rev-uuid-789",
    "reason": "Inappropriate content"
  }
}
```

### Events Consumed

None

## 9. Data Model

### MongoDB Collections

**reviews**
```typescript
interface Review {
  _id: ObjectId;
  reviewId: string;         // UUID for external reference
  productId: string;        // Reference to product
  orderId: string;          // For purchase verification
  userId: string;           // Reference to user
  userName: string;         // Denormalized for display
  rating: number;           // 1-5 stars
  title: string;            // Review headline
  comment: string;          // Review text
  images: string[];         // Image URLs
  verifiedPurchase: boolean;
  status: string;           // pending, approved, rejected, deleted
  helpfulCount: number;
  notHelpfulCount: number;
  moderatedBy?: string;     // Admin user ID
  moderatedAt?: Date;
  moderationNotes?: string;
  createdAt: Date;
  updatedAt: Date;
}
```

**review_votes**
```typescript
interface ReviewVote {
  _id: ObjectId;
  reviewId: string;
  userId: string;
  vote: string;             // helpful, not_helpful
  createdAt: Date;
}
```

**product_ratings** (Aggregate cache)
```typescript
interface ProductRating {
  _id: ObjectId;
  productId: string;        // Unique index
  averageRating: number;
  totalReviews: number;
  ratingDistribution: {
    5: number,
    4: number,
    3: number,
    2: number,
    1: number
  };
  updatedAt: Date;
}
```

### MongoDB Indexes

```javascript
// reviews collection
db.reviews.createIndex({ productId: 1, status: 1 });
db.reviews.createIndex({ userId: 1 });
db.reviews.createIndex({ status: 1 });
db.reviews.createIndex({ rating: 1 });
db.reviews.createIndex({ helpfulCount: -1 });

// review_votes collection
db.review_votes.createIndex({ reviewId: 1, userId: 1 }, { unique: true });

// product_ratings collection
db.product_ratings.createIndex({ productId: 1 }, { unique: true });
```

## 10. Configuration

```env
# Server
PORT=3009
NODE_ENV=production

# MongoDB
MONGODB_URL=mongodb://localhost:27017/reviews
MONGODB_DB_NAME=reviews

# RabbitMQ
RABBITMQ_URL=amqp://localhost:5672
RABBITMQ_EXCHANGE=review.events

# External Services
ORDER_SERVICE_URL=http://localhost:3005
PRODUCT_SERVICE_URL=http://localhost:3002

# Review Settings
REQUIRE_VERIFIED_PURCHASE=true
AUTO_APPROVE_REVIEWS=false
MIN_REVIEW_LENGTH=10
MAX_REVIEW_LENGTH=5000
MAX_REVIEW_IMAGES=5

# Image Storage
IMAGE_STORAGE_PATH=./storage/review-images
IMAGE_BASE_URL=https://cdn.promptedforge.com/reviews
MAX_IMAGE_SIZE_MB=5
```

## 11. Local Execution

### Prerequisites

- Node.js 18+
- MongoDB 6+
- RabbitMQ 3.12+

### Installation

```bash
cd services/review-service
npm install
npm run seed  # Seed sample reviews
```

### Running the Service

```bash
# Development
npm run start:dev

# Production
npm run build
npm run start:prod

# Docker
docker build -t review-service .
docker run -p 3009:3009 --env-file .env review-service
```

### Verification

```bash
# Get reviews for a product
curl http://localhost:3009/api/v1/reviews?productId=prod-uuid-123

# Submit review (requires auth token)
curl -X POST http://localhost:3009/api/v1/reviews \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"productId":"prod-123","orderId":"order-456","rating":5,"title":"Great!","comment":"Love it!"}'
```

## 12. Testing

### Unit Tests

- Aggregate rating calculation
- Review validation logic
- Helpfulness score calculation

```bash
npm run test
```

### Integration Tests

- MongoDB CRUD operations
- Purchase verification with Order Service
- Event publishing

```bash
npm run test:e2e
```

### Test Coverage

Target: 80% code coverage

```bash
npm run test:cov
```

## 13. Observability

### Metrics

- `reviews_submitted_total{status}`
- `reviews_moderated_total{action}`
- `review_votes_total{type}`
- `aggregate_rating_calculations_total`

### Logging

- Review submissions
- Moderation actions
- Aggregate rating updates

### Health Checks

- MongoDB connectivity
- RabbitMQ connectivity
- Order Service reachability

## 14. Design Decisions

### Decision 1: Verified Purchase Requirement

**Rationale**: Ensure review authenticity and prevent fake reviews.

**Implementation**: Call Order Service to verify user purchased product.

**Configuration**: Can be disabled via `REQUIRE_VERIFIED_PURCHASE=false` for testing.

---

### Decision 2: Manual Moderation

**Rationale**: Prevent spam, inappropriate content, and maintain quality.

**Alternative**: Auto-approval with post-publication moderation (future feature).

**Configuration**: `AUTO_APPROVE_REVIEWS=false`

---

### Decision 3: MongoDB for Reviews

**Rationale**: 
- Reviews have varying content (text, images, metadata)
- Flexible schema accommodates different review types
- Good performance for read-heavy workload

---

### Decision 4: Helpfulness Voting

**Rationale**: Surface most helpful reviews to assist other shoppers.

**Implementation**: Users can vote once per review (tracked in `review_votes`).

---

### Decision 5: Aggregate Rating Cache

**Rationale**: Avoid recalculating on every product page load.

**Implementation**: Store in `product_ratings` collection, updated when reviews approved/deleted.

## 15. Versioning and Compatibility

**Current**: `/api/v1`

### Breaking Changes

- Changing rating scale (1-5 to 1-10)
- Removing review fields
- Changing moderation workflow

### Backward Compatibility

- Additive changes only (new fields)
- Old reviews remain valid

## 16. Security

### Authorization

- Submit review: Authenticated users who purchased product
- Update review: Review author only
- Delete review: Review author or admin
- Vote on review: Any authenticated user (one vote per review)
- Moderate review: Admin only

### Input Validation

- Rating: 1-5 only
- Comment length: 10-5000 characters
- Title length: Max 100 characters
- Images: Max 5 images, max 5MB each, HTTPS URLs only

### Content Moderation

- Reviews pending approval by default
- Admin review queue for moderation
- Profanity filter (basic) - future enhancement
- Spam detection (basic) - future enhancement

### Data Privacy

- User names displayed, but email never exposed
- Users can delete their own reviews
- GDPR compliance: User data deletion includes reviews

