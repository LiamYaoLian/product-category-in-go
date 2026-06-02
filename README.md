# product-catelog-in-go

## Functional Requirement
1. CRUD categories and products. One category only has one parent, while products can have multiple categories as parents (<10).
2. List: support expand collapsible category tree on UI

Out of scope:
1. Inventory & Price Service is managed by another team


## NFR
1. availability 99.9%, eventual consistency
2. latency: P95 list children and get product < 200ms; admin endpoints < 500ms
3. scale: 600k categories and 10M products
4. cycle detection

## Data Model

1. product: id (PK), name, is_active, ...
2. category: id (PK), parent_id, name, is_active, ...
3. product_category: product_id, category_id. PK: (product_id, category_id)
4. seed: category_id (PK)


## API

### Get seed categories
GET /v1/categories/seed -> Category[]

### Create/update/delete seed category
POST /v1/categories/seeds
PATCH /v1/categories/seeds/{category-id}
DELETE /v1/categories/seeds/{category-id}

### List category children
GET /v1/categories/{id}/children?sort={}&cursor={}&page-size={} -> (Category[] | Product[]) & cursor

### Create/update/delete category
POST /v1/admin/categories
PATCH /v1/admin/categories/{id}
DELETE /v1/admin/categories/{id}

### Create/update/delete product
POST /v1/admin/products
PATCH /v1/admin/products/{id}
DELETE /v1/admin/products/{id}


## High-level Design

client -> API Gateway & LB -> Product Catelog Service -> PostgreSQL
                                                       -> Inventory & Price Service
                                                       -> Redis (seeds, children)
                                                       -> Blob storage (product images)

Why PostgreSQL: stronger ACID support

### On clicking "expand", query children with pagination
Get children categories
```sql
SELECT *
FROM category
WHERE parent_id = {}
```

Get children products
```sql
SELECT *
FROM product_category
WHERE category_id = {}
```

TODO pagination
TODO deep pagination

### Cycle check on update parent_id of category
TODO