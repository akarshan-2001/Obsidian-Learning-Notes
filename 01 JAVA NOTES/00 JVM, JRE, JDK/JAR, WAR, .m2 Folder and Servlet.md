
## 1. JAR (Java Archive)

Packages Java classes, resources and metadata into a single `.jar` file.

- Used for Java libraries and applications.
- Spring Boot executable JARs can include dependencies and embedded Tomcat.
- Not every JAR is executable.

Run an executable JAR:
```bash
java -jar app.jar
```

## 2. WAR (Web Application Archive)

Packages a Java web application into a `.war` file.

- Typically deployed to an external servlet container like Tomcat.
- Contains compiled classes, dependencies and web resources.
- Spring Boot supports both JAR and WAR packaging.

### JAR vs WAR

| JAR | WAR |
|---|---|
| General Java packaging | Web application packaging |
| Commonly used for Spring Boot microservices | Commonly used for traditional web apps |
| Can include embedded Tomcat | Typically deployed to external Tomcat |

## 3. Maven `.m2` Folder

Maven's default user configuration directory.

- `~/.m2/repository`: Stores downloaded dependencies, plugins and locally installed artifacts.
- `~/.m2/settings.xml`: Optional Maven configuration file.
- Multiple projects can reuse the same local repository.
- `mvn install` installs the project artifact into the local repository.

### Dependency flow

```text
Maven → Local repository
             |
        Not available?
             |
             v
       Remote repository
             |
             v
       Download to .m2
```

## 4. Servlet

A server-side Java component that handles requests and produces responses inside a servlet container like Tomcat.

### Servlet lifecycle

- `init()`: Called once per servlet instance for initialization.
- `service()`: Called for each request.
- `destroy()`: Called before the servlet is taken out of service.

### HTTP request handlers

- `doGet()` — GET
- `doPost()` — POST
- `doPut()` — PUT
- `doDelete()` — DELETE

### Servlet in Spring Boot

Spring MVC uses `DispatcherServlet` as its front controller to route requests to the appropriate controller.

```text
Client → Tomcat → DispatcherServlet → Controller
```

A servlet instance typically handles multiple requests concurrently. Avoid storing request-specific mutable data in instance variables.