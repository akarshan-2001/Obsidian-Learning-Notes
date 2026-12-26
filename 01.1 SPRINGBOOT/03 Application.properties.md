# Spring Boot Application Configuration

Spring Boot uses configuration files to define application settings without hardcoding them in Java.

Common settings include:

- Application name
- Server port
- Database connection
- Logging levels
- Custom application values

## Configuration files

Spring Boot supports these standard filenames:

```text
application.properties
application.yml
application.yaml
```

They are usually placed in:

```text
src/main/resources/
```

Spring Boot automatically loads the configuration when the application starts.

## `application.properties` vs `application.yml`

Both configure the same settings. The main difference is the **syntax**.

### `application.properties`

Uses `key=value` pairs. Nested settings use dots.

```properties
# Application name
spring.application.name=employee-service

# Server port
server.port=8081

# Database configuration
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root

# Logging level
logging.level.root=INFO
```

### `application.yml`

Uses YAML syntax. Related settings are grouped using indentation.

```yaml
spring:
  application:
    name: employee-service

  datasource:
    url: jdbc:mysql://localhost:3306/employee_db
    username: root

server:
  port: 8081

logging:
  level:
    root: INFO
```

Both examples configure the same values.

| Feature | `application.properties` | `application.yml` |
|---|---|---|
| Syntax | `key=value` | Indented key-value pairs |
| Nested settings | Dots in keys | Indentation |
| Suitable for | Simple configuration | Grouping related settings |

> [!note]
> In YAML, use **spaces**, not tabs, for indentation.



---------


## Custom properties

You can define your own properties.

```properties
# application.properties
app.message=Hello from Spring Boot!
```

Read the value in a Spring-managed class using `@Value`:

```java
import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @Value("${app.message}")
    private String message;

    @GetMapping("/hello")
    public String hello() {
        return message;
    }
}
```

**Response from `/hello`:**

```text
Hello from Spring Boot!
```

## Environment-specific configuration

Use **profiles** to maintain different settings for environments such as development and production.

```text
application.properties
application-dev.properties
application-prod.properties
```

Example:

```properties
# application-dev.properties
server.port=8081
```

```properties
# application-prod.properties
server.port=8082
```

Activate a profile in `application.properties`:

```properties
spring.profiles.active=dev
```

Or pass it when starting the application:

```bash
java -jar app.jar --spring.profiles.active=dev
```

Spring Boot loads the common configuration and the active profile’s configuration. Profile-specific values can override common values.

The same naming works with YAML:

```text
application-dev.yml
application-prod.yml
```

## Overriding properties

You can override file-based settings using command-line arguments:

```bash
java -jar app.jar --server.port=9090
```

Here, the application runs on port `9090`, even if another port is configured in the file.

## Secrets

Avoid committing passwords or API keys to Git. Use environment variables instead:

```properties
spring.datasource.password=${DB_PASSWORD}
```

Here, `${DB_PASSWORD}` reads the value from the `DB_PASSWORD` environment variable.

## Key points

- Use `application.properties`, `application.yml`, or `application.yaml`.
- `.properties` and `.yml` provide the same configuration capability with different syntax.
- Prefer one format consistently across the application.
- If `.properties` and YAML files exist in the same location, `.properties` takes precedence.
- `application.prop` is not automatically loaded by default.
- Use profiles for environment-specific settings.