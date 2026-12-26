

# HikariCP – Interview Notes

## 1. What is HikariCP?

- HikariCP is a **lightweight, high-performance JDBC connection pooling library** for Java applications.
- It manages and reuses database connections instead of creating a new connection for every request.
- It reduces the overhead of repeatedly establishing database connections.
- It is the default connection pool in Spring Boot when JDBC/JPA is configured and no other pool is selected.

**Example:**

When a Spring Boot application needs to fetch user details from MySQL:

1. HikariCP provides an available connection from its connection pool.
2. The application executes database operations using that connection.
3. The application returns the connection to the pool.
4. The connection becomes available for reuse.

**Key Points:**
- HikariCP is a JDBC connection pooling library.
- It improves database connection management.
- It avoids repeatedly creating and closing physical database connections.
- It is commonly used with Spring Boot applications.






### Tomcat vs HikariCP

| Feature | Tomcat | HikariCP |
|---|---|---|
| Purpose | HTTP request handling | Database connection management |
| Manages | HTTP connections and request threads | JDBC connections |
| Communicates with | Clients | Database |
| Default port | 8080 (HTTP) | No listening port |
| Used for | Running web applications | Connecting to databases |

### Important Interview Points

- Tomcat manages a thread pool to handle incoming requests.
- HikariCP manages a connection pool to handle database connections.
- Both can manage pools, but for completely different purposes.

**Remember:**

Tomcat manages how requests enter your application. 
HikariCP manages how your application connects to the database.