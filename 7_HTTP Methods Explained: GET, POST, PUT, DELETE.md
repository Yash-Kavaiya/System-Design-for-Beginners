# HTTP Methods - Complete Guide

## Introduction to HTTP Methods

HTTP (Hypertext Transfer Protocol) methods are the fundamental operations that enable client-server communication over the internet. These methods define the type of action being requested and how the server should process that request.

**Core Concept**: HTTP methods allow us to perform CRUD operations (Create, Read, Update, Delete) on resources stored in a database through a server.

---

## System Architecture Overview

```mermaid
graph LR
    A[User/Client] -->|HTTP Request| B[Server]
    B -->|Query/Modify| C[(Database)]
    C -->|Response Data| B
    B -->|HTTP Response| A
    
    C --> D[Users Table]
    C --> E[Products Table]
    C --> F[Other Tables]
```

**Architecture Explanation**:
- **Client**: The user or application making requests
- **Server**: The intermediary that processes requests and manages database operations
- **Database**: Storage system containing structured data in tables
- **Tables**: Organized collections of data (e.g., users, products)

---

## 1. GET Method

### Purpose
The GET method is used to **retrieve** or **read** information from the server without modifying any data.

### Use Cases

#### Case 1: Get All Products

```
Request:
GET /products

Response:
[
  { "id": 1, "name": "Laptop", "price": 999 },
  { "id": 2, "name": "TV", "price": 599 },
  { "id": 3, "name": "Refrigerator", "price": 799 }
]
```

**What happens**:
1. Client sends GET request to `/products` endpoint
2. Server queries the entire products table
3. Database returns all product records
4. Server sends array of product objects to client

#### Case 2: Get Single Product by ID

```
Request:
GET /products/2

Response:
{
  "id": 2,
  "name": "TV",
  "price": 599
}
```

**What happens**:
1. Client requests specific product using ID in URL path
2. Server queries database: `SELECT * FROM products WHERE id = 2`
3. Database returns single matching record
4. Server sends single product object to client

### Why Get By ID?

| Scenario | Get All Products | Get By ID |
|----------|------------------|-----------|
| **Data Transfer** | Large payload (all products) | Small payload (one product) |
| **Performance** | Slower (more data) | Faster (less data) |
| **Network Usage** | High bandwidth | Low bandwidth |
| **Use Case** | Product catalog page | Product detail page |

**Key Advantage**: Getting by ID is more efficient because you only retrieve exactly what you need, reducing server load and network traffic.

---

## 2. POST Method

### Purpose
The POST method is used to **create** or **add** new resources to the database.

### How It Works

```
Request:
POST /products
Content-Type: application/json

Body:
{
  "id": 3,
  "name": "Refrigerator",
  "price": 799,
  "category": "Appliances"
}

Response:
{
  "message": "Product created successfully",
  "id": 3
}
```

### Step-by-Step Process

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant D as Database
    
    C->>S: POST /products + Request Body
    S->>S: Validate data
    S->>D: INSERT INTO products VALUES(...)
    D->>S: Confirmation
    S->>C: 201 Created + New Resource ID
```

**Detailed Steps**:
1. Client prepares new product data as JSON object
2. Client sends POST request with data in request body
3. Server receives and validates the data
4. Server executes INSERT query in database
5. Database adds new record to products table
6. Server confirms success with status code 201 (Created)

### Request Body Structure

The request body contains the complete object with all required fields:

```json
{
  "id": 3,                        // Unique identifier
  "name": "Refrigerator",         // Product name
  "price": 799,                   // Product price
  "category": "Appliances",       // Category
  "description": "...",           // Optional fields
  "manufacturer": "..."
}
```

---

## 3. PUT Method

### Purpose
The PUT method is used to **update** or **replace** an entire existing resource.

### How It Works

```
Request:
PUT /products/3
Content-Type: application/json

Body:
{
  "id": 3,
  "name": "Washing Machine",
  "price": 899,
  "category": "Appliances",
  "description": "Front-load washing machine",
  "manufacturer": "BrandX"
}

Response:
{
  "message": "Product updated successfully"
}
```

### Complete Replacement Concept

**Before PUT**:
```json
{
  "id": 3,
  "name": "Refrigerator",
  "price": 799,
  "category": "Appliances"
}
```

**After PUT**:
```json
{
  "id": 3,
  "name": "Washing Machine",      // Changed
  "price": 899,                    // Changed
  "category": "Appliances",        // Unchanged but sent
  "description": "Front-load...",  // New field
  "manufacturer": "BrandX"         // New field
}
```

### Important Characteristics

| Aspect | Behavior |
|--------|----------|
| **Data Sent** | Complete object with ALL fields |
| **Database Operation** | Replace entire record |
| **Missing Fields** | May be set to null or default values |
| **Idempotent** | Yes (same request multiple times = same result) |

---

## 4. PATCH Method

### Purpose
The PATCH method is used to **partially update** a resource by modifying only specific fields.

### How It Works

```
Request:
PATCH /products/3
Content-Type: application/json

Body:
{
  "name": "Washing Machine"
}

Response:
{
  "message": "Product updated successfully"
}
```

### Comparison: PUT vs PATCH

#### Example Scenario
Suppose a product has these fields:

```json
{
  "id": 3,
  "name": "Refrigerator",
  "price": 799,
  "category": "Appliances",
  "description": "Energy-efficient refrigerator",
  "manufacturer": "CoolBrand",
  "year": 2024,
  "lastServiced": "2024-01-15"
}
```

**Task**: Change only the name from "Refrigerator" to "Washing Machine"

#### Using PUT

```json
// You must send ALL fields
{
  "id": 3,
  "name": "Washing Machine",              // ✓ Changed
  "price": 799,                           // Must include
  "category": "Appliances",               // Must include
  "description": "Energy-efficient...",   // Must include
  "manufacturer": "CoolBrand",            // Must include
  "year": 2024,                           // Must include
  "lastServiced": "2024-01-15"           // Must include
}
```

**Risk**: If you accidentally type `"prise": 799` (typo), the `price` field might become null or cause an error.

#### Using PATCH

```json
// You only send changed fields
{
  "name": "Washing Machine"              // ✓ Only what changes
}
```

**Advantage**: No risk of accidentally modifying other fields.

### Efficiency Comparison Table

| Metric | PUT | PATCH |
|--------|-----|-------|
| **Data Sent** | ~500 bytes (all fields) | ~50 bytes (one field) |
| **Network Bandwidth** | High | Low |
| **Error Risk** | High (typos in any field) | Low (only changed fields) |
| **Processing Time** | Longer (validate all fields) | Shorter (validate few fields) |
| **Database Load** | Update entire record | Update specific columns |

### When to Use Each

**Use PUT when**:
- You want to completely replace a resource
- You have all the data available
- You need to ensure consistency of the entire object

**Use PATCH when**:
- You only need to update specific fields
- You want to minimize data transfer
- You want to reduce the risk of accidental changes

---

## 5. DELETE Method

### Purpose
The DELETE method is used to **remove** a resource from the database.

### How It Works

```
Request:
DELETE /products/3

Response:
{
  "message": "Product deleted successfully"
}
```

### Step-by-Step Process

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant D as Database
    
    C->>S: DELETE /products/3
    S->>S: Validate ID exists
    S->>D: DELETE FROM products WHERE id = 3
    D->>S: Confirmation (1 row affected)
    S->>C: 204 No Content (or 200 OK)
```

**Detailed Steps**:
1. Client sends DELETE request with resource ID in URL
2. Server validates that resource with ID=3 exists
3. Server executes DELETE query: `DELETE FROM products WHERE id = 3`
4. Database removes the record
5. Server responds with success status

### Before and After

**Before DELETE (Products Table)**:
```
| id | name           | price |
|----|----------------|-------|
| 1  | Laptop         | 999   |
| 2  | TV             | 599   |
| 3  | Refrigerator   | 799   |
```

**After DELETE (Products Table)**:
```
| id | name    | price |
|----|---------|-------|
| 1  | Laptop  | 999   |
| 2  | TV      | 599   |
```

### Important Considerations

- **Irreversible**: Once deleted, data is permanently removed (unless you have backups)
- **Cascade Effects**: Deleting a product might affect related records (e.g., order history)
- **Authorization**: DELETE operations typically require higher privileges
- **Status Codes**: 
  - `204 No Content` - Successful deletion, no response body
  - `404 Not Found` - Resource doesn't exist
  - `403 Forbidden` - Not authorized to delete

---

## HTTP Methods Summary Table

| Method | Purpose | Body Required | Idempotent | Safe | Common Status Codes |
|--------|---------|---------------|------------|------|---------------------|
| **GET** | Retrieve resource(s) | No | Yes | Yes | 200, 404 |
| **POST** | Create new resource | Yes | No | No | 201, 400 |
| **PUT** | Replace entire resource | Yes | Yes | No | 200, 404 |
| **PATCH** | Partially update resource | Yes | Yes* | No | 200, 404 |
| **DELETE** | Remove resource | No | Yes | No | 204, 404 |

**Definitions**:
- **Idempotent**: Making the same request multiple times produces the same result
- **Safe**: Does not modify data on the server

---

## CRUD Operations Mapping

CRUD is a fundamental concept in database operations:

| CRUD Operation | HTTP Method | SQL Equivalent |
|----------------|-------------|----------------|
| **C**reate | POST | INSERT |
| **R**ead | GET | SELECT |
| **U**pdate | PUT / PATCH | UPDATE |
| **D**elete | DELETE | DELETE |

### Complete CRUD Workflow

```mermaid
graph TD
    A[Client Application] -->|POST| B[Create Product]
    A -->|GET| C[Read Product]
    A -->|PUT/PATCH| D[Update Product]
    A -->|DELETE| E[Delete Product]
    
    B --> F[(Database)]
    C --> F
    D --> F
    E --> F
```

---

## REST API Connection

### What is REST API?

REST (Representational State Transfer) is an architectural style that uses HTTP methods to perform operations on resources.

**Key REST Principles**:
1. **Resources**: Everything is a resource (e.g., products, users)
2. **URLs**: Each resource has a unique URL
3. **HTTP Methods**: Standard methods for operations (GET, POST, PUT, PATCH, DELETE)
4. **Stateless**: Each request is independent

### RESTful Endpoints Example

```
GET    /api/products           → Get all products
GET    /api/products/3         → Get product with ID 3
POST   /api/products           → Create new product
PUT    /api/products/3         → Replace product with ID 3
PATCH  /api/products/3         → Update product with ID 3
DELETE /api/products/3         → Delete product with ID 3
```

### REST API Design Pattern

```mermaid
graph LR
    A[Client] -->|HTTP Methods| B[REST API]
    B --> C[Business Logic]
    C --> D[(Database)]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
```

**Benefits of REST**:
- Standardized approach to API design
- Easy to understand and use
- Scalable and stateless
- Works with existing HTTP infrastructure
- Language and platform independent

---

## Practical Example: E-commerce Product Management

Let's walk through a complete scenario of managing products in an e-commerce application.

### Scenario Flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant S as Server
    participant D as Database
    
    Note over U,D: 1. View All Products
    U->>A: Browse catalog
    A->>S: GET /products
    S->>D: SELECT * FROM products
    D-->>S: All products
    S-->>A: JSON array
    A-->>U: Display products
    
    Note over U,D: 2. View Product Details
    U->>A: Click on TV
    A->>S: GET /products/2
    S->>D: SELECT * WHERE id=2
    D-->>S: TV details
    S-->>A: JSON object
    A-->>U: Show TV details
    
    Note over U,D: 3. Add New Product
    U->>A: Create "Monitor"
    A->>S: POST /products + body
    S->>D: INSERT INTO products
    D-->>S: Success
    S-->>A: 201 Created
    A-->>U: Confirmation
    
    Note over U,D: 4. Update Price
    U->>A: Change TV price
    A->>S: PATCH /products/2 {"price":549}
    S->>D: UPDATE products SET price=549
    D-->>S: Success
    S-->>A: 200 OK
    A-->>U: Updated
    
    Note over U,D: 5. Delete Product
    U->>A: Remove Monitor
    A->>S: DELETE /products/4
    S->>D: DELETE WHERE id=4
    D-->>S: Success
    S-->>A: 204 No Content
    A-->>U: Deleted
```

---

## Best Practices

### 1. Use Appropriate Methods
- Don't use GET to modify data
- Don't use POST when PUT/PATCH is more appropriate
- Use DELETE only for actual deletion, not hiding/archiving

### 2. Include Proper Headers
```
Content-Type: application/json
Authorization: Bearer <token>
Accept: application/json
```

### 3. Handle Errors Gracefully
```json
{
  "error": {
    "code": 404,
    "message": "Product not found",
    "details": "No product exists with ID 999"
  }
}
```

### 4. Version Your API
```
GET /api/v1/products
GET /api/v2/products
```

### 5. Use Meaningful Status Codes

| Code | Meaning | When to Use |
|------|---------|-------------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid data in request |
| 401 | Unauthorized | Missing/invalid authentication |
| 403 | Forbidden | Authenticated but not authorized |
| 404 | Not Found | Resource doesn't exist |
| 500 | Server Error | Unexpected server problem |

---

## Conclusion

HTTP methods are the foundation of web communication and REST APIs. They provide a standardized way to:
- **Retrieve** data (GET)
- **Create** new resources (POST)
- **Update** existing resources (PUT/PATCH)
- **Delete** resources (DELETE)

Understanding these methods is crucial for:
- Building web applications
- Designing REST APIs
- Working with databases through servers
- Creating efficient client-server architectures

The combination of HTTP methods with proper URL design creates powerful, intuitive APIs that form the backbone of modern web applications and services.
