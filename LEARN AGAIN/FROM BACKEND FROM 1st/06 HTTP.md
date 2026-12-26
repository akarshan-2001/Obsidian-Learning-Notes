

## What is HTTP?

**HTTP = HyperText Transfer Protocol**

HTTP is a **communication protocol used between a client and a server**.

It defines how requests are sent and how responses are returned.

```
Client
   |
   | HTTP Request
   ↓
Server
   |
   | HTTP Response
   ↓
Client
```

### HTTP Request

A request can contain:

```
Request
├── Method
├── URL
├── Headers
├── Query Parameters
└── Body
```

Example:

```
POST /users?notify=true HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer ABC123

{
  "name": "John",
  "age": 25
}
```

### HTTP Response

A response contains:

```
Response
├── Status Code
├── Headers
└── Body
```

Example:

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 123,
  "name": "John"
}
```

---

# Two Fundamental Concepts of HTTP

## 1. Client-Server Model

HTTP follows the **client-server model**.

- **Client** → Initiates the request.
    
- **Server** → Processes the request and returns a response.
    

Examples of clients:

- Browser
    
- React application
    
- Mobile app
    
- Postman
    

Example:

```
React UI
   ↓ HTTP Request
Spring Boot
   ↓
MongoDB
   ↓
Spring Boot
   ↓ HTTP Response
React UI
```

**Definition:**

> Client-server model is a model where the client sends requests and the server processes them and returns responses.

---

## 2. Statelessness

HTTP is **stateless**.

It means:

> Each HTTP request is independent and contains the information required for the server to process it.

The server does **not inherently remember previous HTTP requests**.

```
Request 1 → Server → Response
Request 2 → Server → Response
Request 3 → Server → Response
```

The server should be able to process Request 2 without depending on Request 1.

Example:

```
GET /projects/123
Authorization: Bearer ABC123
```

The request contains the required authentication information.

### Important

HTTP being stateless does **not** mean applications cannot maintain state.

Applications can maintain state using:

- Cookies
    
- Sessions
    
- JWT
    
- Databases
    
- Server-side storage
    

So:

```
HTTP
 ↓
Stateless by nature
 ↓
Application can maintain state separately
```

---

# Client-Server vs Stateless

|Concept|Question it answers|
|---|---|
|Client-Server|**Who communicates with whom?**|
|Stateless|**Does HTTP remember previous requests?**|

### Easy way to remember 🧠

**Client-Server:**

> Client sends request → Server processes → Server sends response.

**Stateless:**

> Every request is independent; HTTP itself does not maintain client state between requests.