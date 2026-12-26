
**Apache Tomcat** is an open-source web server and Servlet container developed by the Apache Software Foundation.

In simple terms, Tomcat is software that provides an environment to run Java web applications.





## 1. What is Apache Tomcat?

- Apache Tomcat is an **open-source web server and Servlet container** developed by the Apache Software Foundation.
- It provides an environment to run Java web applications.
- It receives HTTP requests from clients, invokes the appropriate Servlet/application component and returns HTTP responses.
- Supports Java Servlets and Jakarta Server Pages (JSP).
- Default HTTP port: `8080`.
- Spring Boot uses embedded Tomcat by default with Spring MVC.

## 2. Why do we need Apache Tomcat?

A normal Java application cannot automatically handle HTTP requests and responses.

Tomcat provides the necessary environment to:

1. Listen for incoming HTTP requests.
2. Accept client connections.
3. Map URLs to appropriate Servlets.
4. Execute Servlets and manage their lifecycle.
5. Send HTTP responses back to clients.

**Example:**

When a client sends `GET /users`:

- Tomcat receives the HTTP request.
- Identifies the appropriate Servlet.
- Invokes the application component.
- The application processes the request and generates a response.
- Tomcat sends the response back to the client.

**Key Point:** Tomcat handles HTTP communication and Servlet execution, while the Java application handles business logic.