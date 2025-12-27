# Product Catalog Service

## 1. Service Name

**Product Catalog Service**

Technical Identifier: `product-catalog-service`

## 2. General Description

The Product Catalog Service manages all product information for the PromptedForgeCommerce platform. It provides comprehensive product data including descriptions, attributes, categories, variants (SKUs), images, and search capabilities.

### Primary Responsibility

Maintain the product catalog with all product details, support product search and filtering, and manage product categorization and taxonomy.

### Out of Scope

- **Inventory Levels**: Managed by Inventory Service
- **Pricing Calculations** (with discounts): Managed by Cart/Order Service
- **Product Reviews**: Managed by Review Service
- **Product Recommendations**: Future feature

## 3. Domain Context

### Bounded Context

**Product Catalog Management**

This service operates within the Product domain, focusing on product information, attributes, and organization.

### Responsibility Boundaries

**In Scope**:
- Product CRUD operations
- Product variants and SKUs
- Category and taxonomy management
- Product attributes (size, color, material, etc.)
- Product images and media URLs
- Product search and filtering
- Product availability flags (active/inactive)

**Out of Scope**:
- Stock quantities (Inventory Service)
- Price calculations with promotions (Cart Service)
- Product ratings/reviews (Review Service)

### Relationship with Other Services

- **Upstream**: API Gateway
- **Downstream**: None
- **Event Publishers**: `product.created`, `product.updated`, `product.deleted`
- **Event Consumers**: `inventory.out_of_stock` (mark product as unavailable)

## 4. Role within the Architecture

### Service Type

**Domain Service** - Core business capability

### Upstream Dependencies

None

### Downstream Dependencies

- MongoDB (product data)
- RabbitMQ (event publishing)

## 5. Architecture and Design Principles

### Architectural Style

**Clean Architecture** with flexible document storage

### Relevant Patterns

- **Repository Pattern**: Abstract MongoDB access
- **Aggregate Pattern**: Product is the aggregate root with variants
- **Specification Pattern**: Complex product search queries
- **CQRS**: Separate read models for search optimization

### Applied Principles

- **Flexible Schema**: MongoDB allows varying product attributes
- **Search Optimization**: Indexed fields for fast queries
- **Eventual Consistency**: Updates propagate via events

## 6. Use Cases / Capabilities

### UC-01: Create Product

**Description**: Add a new product to the catalog.

**Steps**:
1. Validate product data (name, description, base price)
2. Generate unique SKU if not provided
3. Create product document in MongoDB
4. Publish `product.created` event

**Expected Outcome**: Product available in catalog.

---

### UC-02: Update Product

**Description**: Modify product information.

**Steps**:
1. Validate product ID
2. Update specified fields
3. Maintain audit trail (updated_at)
4. Publish `product.updated` event

**Expected Outcome**: Product information updated.

---

### UC-03: Search Products

**Description**: Find products using text search and filters.

**Steps**:
1. Parse search query and filters
2. Build MongoDB aggregation pipeline
3. Execute search with text index
4. Return paginated results

**Expected Outcome**: List of matching products.

---

### UC-04: Get Product by ID/SKU

**Description**: Retrieve detailed product information.

**Steps**:
1. Query MongoDB by ID or SKU
2. Include all variants and attributes
3. Return product details

**Expected Outcome**: Complete product data.

---

### UC-05: Manage Categories

**Description**: Create and organize product categories.

**Steps**:
1. Create category with parent-child relationships
2. Support category hierarchies
3. Associate products with categories

**Expected Outcome**: Organized product taxonomy.

---

### UC-06: Manage Product Variants

**Description**: Handle product variations (size, color, etc.).

**Steps**:
1. Define variant options (size: S/M/L)
2. Create SKU per variant
3. Associate pricing per variant
4. Track variant-specific data

**Expected Outcome**: Products with multiple purchasable variants.

## 7. API / Endpoints

### Product Endpoints

**GET /api/v1/products**

List products with pagination and filters.

**Query Parameters**:
- `page` (default: 1)
- `limit` (default: 20)
- `category` (filter by category ID)
- `minPrice` / `maxPrice` (price range)
- `brand` (filter by brand)
- `inStock` (boolean, requires Inventory Service check)

**Response** (200 OK):
```json
{
  "products": [
    {
      "id": "prod-uuid-123",
      "sku": "TSHIRT-BLU-M",
      "name": "Classic Blue T-Shirt",
      "description": "100% cotton comfortable t-shirt",
      "basePrice": 29.99,
      "brand": "FashionCo",
      "category": {
        "id": "cat-uuid-1",
        "name": "Clothing"
      },
      "images": [
        "https://cdn.example.com/products/tshirt-blue-1.jpg"
      ],
      "attributes": {
        "color": "Blue",
        "material": "Cotton",
        "size": "Medium"
      },
      "active": true
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "totalPages": 8
  }
}
```

---

**GET /api/v1/products/:id**

Get product details by ID.

**Response** (200 OK):
```json
{
  "id": "prod-uuid-123",
  "sku": "TSHIRT-BLU-M",
  "name": "Classic Blue T-Shirt",
  "description": "100% cotton comfortable t-shirt",
  "basePrice": 29.99,
  "brand": "FashionCo",
  "category": {
    "id": "cat-uuid-1",
    "name": "Clothing",
    "path": "Clothing > T-Shirts"
  },
  "images": [
    "https://cdn.example.com/products/tshirt-blue-1.jpg",
    "https://cdn.example.com/products/tshirt-blue-2.jpg"
  ],
  "attributes": {
    "color": "Blue",
    "material": "Cotton",
    "size": "Medium",
    "weight": "200g"
  },
  "variants": [
    {
      "sku": "TSHIRT-BLU-S",
      "size": "Small",
      "price": 29.99
    },
    {
      "sku": "TSHIRT-BLU-M",
      "size": "Medium",
      "price": 29.99
    },
    {
      "sku": "TSHIRT-BLU-L",
      "size": "Large",
      "price": 31.99
    }
  ],
  "active": true,
  "createdAt": "2025-01-01T00:00:00Z",
  "updatedAt": "2025-12-27T10:00:00Z"
}
```

---

**POST /api/v1/products** (Admin only)

Create new product.

**Request**:
```json
{
  "name": "Classic Blue T-Shirt",
  "description": "100% cotton comfortable t-shirt",
  "basePrice": 29.99,
  "brand": "FashionCo",
  "categoryId": "cat-uuid-1",
  "images": [
    "https://cdn.example.com/products/tshirt-blue-1.jpg"
  ],
  "attributes": {
    "color": "Blue",
    "material": "Cotton"
  },
  "variants": [
    {"size": "Small", "sku": "TSHIRT-BLU-S", "price": 29.99},
    {"size": "Medium", "sku": "TSHIRT-BLU-M", "price": 29.99},
    {"size": "Large", "sku": "TSHIRT-BLU-L", "price": 31.99}
  ]
}
```

**Response** (201 Created): Returns created product.

---

**PUT /api/v1/products/:id** (Admin only)

Update product.

**DELETE /api/v1/products/:id** (Admin only)

Delete product (soft delete, marks as inactive).

---

**GET /api/v1/products/search?q=:query**

Full-text search products.

**Query Parameters**:
- `q` - Search query
- `page`, `limit` - Pagination

**Response**: Same structure as GET /products

---

### Category Endpoints

**GET /api/v1/categories**

List all categories with hierarchy.

**Response** (200 OK):
```json
{
  "categories": [
    {
      "id": "cat-uuid-1",
      "name": "Clothing",
      "slug": "clothing",
      "parentId": null,
      "children": [
        {
          "id": "cat-uuid-2",
          "name": "T-Shirts",
          "slug": "t-shirts",
          "parentId": "cat-uuid-1"
        }
      ]
    }
  ]
}
```

---

**POST /api/v1/categories** (Admin only)

Create category.

**PUT /api/v1/categories/:id** (Admin only)

Update category.

**DELETE /api/v1/categories/:id** (Admin only)

Delete category (if no products assigned).

## 8. Contracts and Events

### Events Published

**product.created**
```json
{
  "eventId": "evt-uuid-123",
  "eventType": "product.created",
  "timestamp": "2025-12-27T10:00:00Z",
  "version": "1.0",
  "data": {
    "productId": "prod-uuid-123",
    "sku": "TSHIRT-BLU-M",
    "name": "Classic Blue T-Shirt",
    "basePrice": 29.99
  }
}
```

**product.updated**
```json
{
  "eventId": "evt-uuid-456",
  "eventType": "product.updated",
  "timestamp": "2025-12-27T10:05:00Z",
  "version": "1.0",
  "data": {
    "productId": "prod-uuid-123",
    "changedFields": ["basePrice", "description"]
  }
}
```

**product.deleted**
```json
{
  "eventId": "evt-uuid-789",
  "eventType": "product.deleted",
  "timestamp": "2025-12-27T10:10:00Z",
  "version": "1.0",
  "data": {
    "productId": "prod-uuid-123",
    "sku": "TSHIRT-BLU-M"
  }
}
```

### Events Consumed

**inventory.out_of_stock** - Mark product variant as unavailable (future feature)

## 9. Data Model

### MongoDB Collections

**products**
```typescript
interface Product {
  _id: ObjectId;
  sku: string;              // Unique index
  name: string;             // Text index
  description: string;      // Text index
  basePrice: number;
  brand: string;
  categoryId: ObjectId;
  images: string[];         // URLs
  attributes: Record<string, any>;  // Flexible schema
  variants: ProductVariant[];
  active: boolean;
  createdAt: Date;
  updatedAt: Date;
}

interface ProductVariant {
  sku: string;
  attributes: Record<string, string>;  // e.g., {size: "M", color: "Blue"}
  price: number;
  active: boolean;
}
```

**categories**
```typescript
interface Category {
  _id: ObjectId;
  name: string;
  slug: string;             // URL-friendly, unique
  description?: string;
  parentId?: ObjectId;      // For hierarchy
  path: string;             // e.g., "Clothing > T-Shirts"
  level: number;            // 0 for root, 1 for children, etc.
  createdAt: Date;
  updatedAt: Date;
}
```

### MongoDB Indexes

```javascript
// products collection
db.products.createIndex({ sku: 1 }, { unique: true });
db.products.createIndex({ name: "text", description: "text" });
db.products.createIndex({ categoryId: 1 });
db.products.createIndex({ brand: 1 });
db.products.createIndex({ basePrice: 1 });
db.products.createIndex({ active: 1 });

// categories collection
db.categories.createIndex({ slug: 1 }, { unique: true });
db.categories.createIndex({ parentId: 1 });
```

## 10. Configuration

### Required Environment Variables

```env
# Server
PORT=3002
NODE_ENV=production

# MongoDB
MONGODB_URL=mongodb://localhost:27017/products
MONGODB_DB_NAME=products

# Search
SEARCH_INDEX_NAME=products_search
SEARCH_MIN_SCORE=0.5

# RabbitMQ
RABBITMQ_URL=amqp://localhost:5672
RABBITMQ_EXCHANGE=product.events

# Pagination
DEFAULT_PAGE_SIZE=20
MAX_PAGE_SIZE=100

# CDN
CDN_BASE_URL=https://cdn.promptedforge.com
```

## 11. Local Execution

### Prerequisites

- Node.js 18+
- MongoDB 6+
- RabbitMQ 3.12+

### Installation

```bash
cd services/product-catalog-service

# Install dependencies
npm install

# Seed database with sample products
npm run seed
```

### Running the Service

```bash
# Development
npm run start:dev

# Production
npm run build
npm run start:prod

# Docker
docker build -t product-catalog-service .
docker run -p 3002:3002 --env-file .env product-catalog-service
```

## 12. Testing

### Unit Tests

- Product entity validation
- Search query building
- Category hierarchy logic

```bash
npm run test
```

### Integration Tests

- MongoDB CRUD operations
- Full-text search functionality
- Event publishing

```bash
npm run test:e2e
```

## 13. Observability

### Health Checks

- MongoDB connectivity
- RabbitMQ connectivity
- Text search index status

### Logging

- Product CRUD operations
- Search queries (for analytics)
- Failed operations

### Metrics

- `products_created_total`
- `products_search_total`
- `products_search_latency_seconds`

## 14. Design Decisions

### Decision 1: MongoDB for Product Data

**Rationale**: Products have varying attributes (clothing vs electronics). MongoDB's flexible schema is ideal.

### Decision 2: Text Search with MongoDB

**Rationale**: Built-in text search sufficient for MVP. Can migrate to Elasticsearch later if needed.

### Decision 3: Variants as Embedded Documents

**Rationale**: Variants are tightly coupled to products. Embedding avoids joins and improves read performance.

## 15. Versioning and Compatibility

### API Versioning

**Current**: `/api/v1`

### Breaking Changes

- Removing product fields
- Changing SKU format
- Removing endpoints

## 16. Security

### Authorization

- Product listing: Public (no auth)
- Product creation/update/delete: Admin only
- API Gateway enforces role checks

### Input Validation

- Product names: Max 200 characters
- Prices: Must be positive numbers
- SKUs: Alphanumeric with hyphens only
- Image URLs: Valid HTTPS URLs only

