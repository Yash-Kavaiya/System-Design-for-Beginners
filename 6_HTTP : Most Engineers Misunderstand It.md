# HTTP Protocol - Complete Study Notes

## Overview

HTTP (HyperText Transfer Protocol) is a protocol that builds on top of TCP to enable actual data transfer between devices after a connection is established. While TCP handles the connection establishment through the three-way handshake (SYN, SYN-ACK, ACK), HTTP defines how information is requested and exchanged.

## Foundation: TCP Connection

Before HTTP can work, a TCP connection must be established:

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: SYN (Synchronize)
    Server->>Client: SYN-ACK (Synchronize-Acknowledge)
    Client->>Server: ACK (Acknowledge)
    Note over Client,Server: TCP Connection Established
    Client->>Server: HTTP Request
    Server->>Client: HTTP Response
```

**Key Point**: HTTP operates on top of an established TCP connection. TCP creates the connection, HTTP transfers the data.

## How HTTP Works

HTTP follows a simple request-response model:

1. **Client (Receiver)** sends a request to the server
2. **Server (Sender)** sends back a response to the client

### Example Flow
When you type `http://www.google.com` in your browser:
- Your browser (client) makes an HTTP request to Google's server
- The server sends back an HTTP response containing the HTML page
- Your browser renders this HTML page for you to see

## HTTP Request Structure

An HTTP request consists of two main parts:

### 1. Request Header

The request header contains metadata about the request:

| Header Field | Example Value | Description |
|--------------|---------------|-------------|
| **HTTP Method** | GET | The action to perform (GET, POST, etc.) |
| **HTTP Version** | HTTP/1.1 | Version of HTTP protocol being used |
| **Host** | developer.mozilla.org | The server domain being contacted |
| **User-Agent** | Mozilla/5.0 (Macintosh; Intel Mac OS X 10.9) | Browser and OS information |
| **Accept** | text/html, application/xhtml+xml | What content types the client can handle |
| **Accept-Language** | en-US, en | Preferred language for response |
| **Accept-Encoding** | gzip, deflate, br | Supported compression methods |
| **Connection** | keep-alive | Whether to keep the TCP connection open |
| **Referer** | https://developer.mozilla.org/page.html | The page that linked to this request |

**Example Request Header:**
```
GET /home.html HTTP/1.1
Host: developer.mozilla.org
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.9; rv:50.0) Gecko
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Referer: https://developer.mozilla.org/page.html
Connection: keep-alive
```

### 2. Request Body

The request body contains data being sent to the server (commonly used with POST method):

**Example Request Body (JSON):**
```json
{
  "name": "Foo",
  "description": "An optional description",
  "price": 45.2,
  "tax": 3.5
}
```

**When is Request Body Used?**
- With POST method to create new data on the server
- The server receives this data and creates a new entry in the database
- GET requests typically don't have a body (they only request data)

## HTTP Response Structure

An HTTP response also has two main parts:

### 1. Response Header

The response header contains metadata about the response:

| Header Field | Example Value | Description |
|--------------|---------------|-------------|
| **Status Code** | 200 OK | Indicates success/failure of request |
| **Content-Type** | text/html; charset=utf-8 | Type of content being returned |
| **Date** | Mon, 18 Jul 2016 16:06:00 GMT | When response was generated |
| **Server** | Apache | Web server software being used |
| **Connection** | Keep-Alive | Connection management directive |
| **Keep-Alive** | timeout=5, max=997 | Connection timeout parameters |
| **Last-Modified** | Mon, 18 Jul 2016 02:36:04 GMT | When the resource was last changed |
| **ETag** | "c561c68d0ba92bbeb8b0f612a91997722e3a621a" | Resource version identifier |
| **Content-Encoding** | gzip | Compression method used |
| **Transfer-Encoding** | chunked | How data is transferred |

**Example Response Header:**
```
200 OK
Access-Control-Allow-Origin: *
Connection: Keep-Alive
Content-Encoding: gzip
Content-Type: text/html; charset=utf-8
Date: Mon, 18 Jul 2016 16:06:00 GMT
ETag: "c561c68d0ba92bbeb8b0f612a91997722e3a621a"
Keep-Alive: timeout=5, max=997
Last-Modified: Mon, 18 Jul 2016 02:36:04 GMT
Server: Apache
Set-Cookie: my-key=my-value; expires=Mon, 17-Jul-2017 16:06:00 GMT; Max-Age=31449600; Path=/; secure
Transfer-Encoding: chunked
Vary: Cookie, Accept-Encoding
X-Backend-Server: developer2.webapp.scl3.mozilla.com
X-Cache-Info: not cacheable; meta data too large
X-kuma-revision: 1085259
x-frame-options: DENY
```

### 2. Response Body

The response body contains the actual data requested:
- For a website: HTML content that the browser renders
- For an API: JSON, XML, or other structured data
- For images: Binary image data
- For files: File content

**Example Response Body (HTML):**
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Example Page</title>
  </head>
  <body>
    <h1>Welcome to the Website</h1>
  </body>
</html>
```

## HTTP Status Codes

Status codes indicate the result of the HTTP request:

| Code | Status | Meaning | Example Use Case |
|------|--------|---------|------------------|
| **200** | OK | Request successful | Page loaded successfully |
| **401** | Unauthorized | Authentication required | Need to log in |
| **404** | Not Found | Resource doesn't exist | Page URL is incorrect |
| **500** | Internal Server Error | Server-side problem | Server crashed or has a bug |

### Status Code Categories

```mermaid
graph TD
    A[HTTP Status Codes] --> B[1xx: Informational]
    A --> C[2xx: Success]
    A --> D[3xx: Redirection]
    A --> E[4xx: Client Error]
    A --> F[5xx: Server Error]
    
    C --> C1[200 OK]
    E --> E1[401 Unauthorized]
    E --> E2[404 Not Found]
    F --> F1[500 Internal Server Error]
```

## HTTP Methods

HTTP methods define the action to be performed on the server:

### Common HTTP Methods

| Method | Purpose | Has Request Body? | Example Use |
|--------|---------|-------------------|-------------|
| **GET** | Retrieve data from server | No | Loading a webpage, fetching user info |
| **POST** | Create new data on server | Yes | Submitting a form, creating a new user |
| **PUT** | Update existing data | Yes | Updating user profile |
| **DELETE** | Remove data from server | No | Deleting a post |
| **PATCH** | Partially update data | Yes | Updating only the email field |

### GET vs POST Comparison

```mermaid
flowchart LR
    A[Client] -->|GET Request<br/>No Body| B[Server]
    B -->|Response with Data| A
    
    C[Client] -->|POST Request<br/>With Body Data| D[Server]
    D -->|Creates Entry in DB| E[Database]
    D -->|Response Confirmation| C
```

**GET Method:**
- Used to request/retrieve information
- No request body needed
- Parameters sent in URL (e.g., `example.com/search?query=http`)
- Should not modify server data

**POST Method:**
- Used to create new information on server
- Requires request body with data
- Server receives data and creates database entry
- Changes server state

## HTTP Versions

HTTP has evolved through multiple versions:

| Version | Key Features |
|---------|--------------|
| **HTTP/1.1** | Most common, one request per connection (or uses keep-alive), text-based protocol |
| **HTTP/2** | Multiplexing (multiple requests on one connection), binary protocol, header compression |
| **HTTP/3** | Uses QUIC instead of TCP, better performance on unreliable networks, faster connection |

The transcript mentions HTTP/1.1, which is still widely used today.

## Complete HTTP Transaction Flow

```mermaid
sequenceDiagram
    participant Browser as Browser (Client)
    participant Server as Web Server
    participant DB as Database
    
    Note over Browser,Server: 1. TCP Connection Established
    
    Browser->>Server: HTTP GET Request<br/>(Request Header)
    Note right of Browser: Includes: Method, Host,<br/>User-Agent, Accept types
    
    Server->>DB: Query for requested resource
    DB->>Server: Return data
    
    Server->>Browser: HTTP Response<br/>(Response Header + Body)
    Note left of Server: Status: 200 OK<br/>Content-Type: text/html<br/>+ HTML content
    
    Browser->>Browser: Render HTML page
    
    Note over Browser,Server: 2. POST Request Example
    
    Browser->>Server: HTTP POST Request<br/>(Header + Body with JSON)
    Note right of Browser: Body: {"name": "Foo",<br/>"price": 45.2}
    
    Server->>DB: Create new entry
    DB->>Server: Confirmation
    
    Server->>Browser: HTTP Response<br/>Status: 200 OK
```

## Understanding URL Structure with HTTP

When you type a URL in your browser:

```
http://www.google.com/search?q=example
│    │   │            │      │
│    │   │            │      └─ Query Parameters
│    │   │            └──────── Path
│    │   └───────────────────── Domain
│    └───────────────────────── Subdomain (www)
└────────────────────────────── Protocol
```

- **http://** - Indicates HTTP protocol is being used
- **www.google.com** - The server domain
- **/search** - The resource path on the server
- **?q=example** - Query parameters (for GET requests)

## Security: HTTPS

The transcript mentions HTTPS (HTTP Secure):

**HTTP vs HTTPS:**
- **HTTP**: Data transmitted in plain text, can be intercepted
- **HTTPS**: Data encrypted using TLS/SSL, secure transmission

```mermaid
graph LR
    A[HTTP] -->|Plain Text| B[Vulnerable to<br/>Interception]
    C[HTTPS] -->|Encrypted with<br/>TLS/SSL| D[Secure<br/>Transmission]
```

Modern websites use HTTPS to protect sensitive information like passwords, credit card numbers, and personal data.

## Key Terminology

**Client**: The device or application making the HTTP request (e.g., web browser, mobile app)

**Server**: The computer that receives requests and sends back responses (connected to a database)

**Header**: Metadata about the request or response

**Body**: The actual content being sent (data for POST, HTML for response)

**Protocol**: A set of rules for communication (HTTP is the protocol for web communication)

**Rendering**: The process of displaying HTML content in a browser

**Keep-Alive**: A connection setting that allows multiple requests to use the same TCP connection instead of creating new ones

## Important Concepts to Remember

1. **HTTP builds on TCP**: TCP establishes the connection, HTTP defines how to communicate over that connection

2. **Request-Response Cycle**: Every HTTP interaction involves a request from the client and a response from the server

3. **Rich Metadata**: Both requests and responses contain extensive header information beyond just the core data

4. **Multiple Methods**: Different HTTP methods (GET, POST, etc.) serve different purposes

5. **Status Codes Matter**: The status code tells you immediately whether the request succeeded or failed and why

6. **Version Evolution**: HTTP has multiple versions (1.1, 2, 3) with different capabilities and performance characteristics

## Practical Example: Creating a Database Entry

**Scenario**: A user fills out a form to add a new product

**Step 1 - Client sends POST request:**
```
POST /api/products HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "name": "Foo",
  "description": "An optional description",
  "price": 45.2,
  "tax": 3.5
}
```

**Step 2 - Server processes:**
- Receives the request
- Validates the data
- Creates new entry in database

**Step 3 - Server sends response:**
```
200 OK
Content-Type: application/json

{
  "id": 123,
  "name": "Foo",
  "description": "An optional description",
  "price": 45.2,
  "tax": 3.5,
  "created_at": "2026-01-26T10:30:00Z"
}
```

## Summary

HTTP is the fundamental protocol for web communication that:
- Operates on top of TCP connections
- Uses a request-response model
- Includes rich metadata in headers
- Supports different methods for different operations
- Uses status codes to communicate results
- Has evolved through multiple versions for better performance

Understanding HTTP is essential for anyone working with web technologies, as it forms the backbone of how browsers, mobile apps, and servers communicate on the internet.
