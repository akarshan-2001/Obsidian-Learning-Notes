

## Nginx

Nginx (pronounced **Engine-X**) is a web server that can also work as a reverse proxy, load balancer, and HTTP cache.

It sits between users and backend applications and manages incoming HTTP/HTTPS requests.

### 1. Web Server

Nginx serves static files such as HTML, CSS, JavaScript, and images directly to users.

### 2. Reverse Proxy

Nginx receives requests from clients and forwards them to backend servers.

Example:

`User → Nginx → Spring Boot Application`

The user sends a request to Nginx, and Nginx forwards it to the Spring Boot application.

### 3. Load Balancer

Nginx distributes incoming requests across multiple backend servers to improve performance and availability.

Example:

`Nginx → Server 1 / Server 2 / Server 3`

### Key Features

- **Web Server:** Serves static content.
- **Reverse Proxy:** Forwards requests to backend applications.
- **Load Balancer:** Distributes traffic across servers.
- **SSL/TLS Termination:** Handles HTTPS connections.
- **Caching:** Stores responses to reduce backend workload.

### In a Java Backend Project

A typical architecture:

`Client → Nginx → Spring Boot → Database`

**In short:** Nginx acts as a gateway between clients and backend servers, helping manage traffic, improve performance, and provide security.