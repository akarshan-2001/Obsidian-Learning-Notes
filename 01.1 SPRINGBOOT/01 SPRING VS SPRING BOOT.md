

### Relationship

Java
 └── Spring Framework
      └── Spring Boot

### What is what?

- **Java**: A programming language used to write applications.
  
- **Spring Framework**: A Java framework that provides tools for building applications, such as dependency injection and web APIs.
  
- **Spring Boot**: Built on Spring Framework; it makes Spring applications easier to set up and run using auto-configuration and an embedded server.

#### Example

To build a REST API:

1. Write the code in **Java**.
2. Use **Spring** features like `@RestController` and `@GetMapping`.
3. Use **Spring Boot** to configure and run the application easily.

-----


## Spring vs Spring Boot

```mermaid
flowchart TD
    Java["Java — programming language"]
    Spring["Spring Framework — application framework"]
    Boot["Spring Boot — simplifies Spring setup"]

    Java --> Spring --> Boot
```

|                   | Spring Framework                          | Spring Boot                                           |
| ----------------- | ----------------------------------------- | ----------------------------------------------------- |
| **Purpose**       | Provides tools to build Java applications | Makes Spring applications easier to configure and run |
| **Configuration** | Often requires more manual setup          | Provides auto-configuration                           |
| **Dependencies**  | Usually managed individually              | Provides starter dependencies                         |
| **Server**        | Requires server setup                     | Can run with an embedded server, such as Tomcat       |

**Example:** Build a REST API using Spring’s `@RestController` and `@GetMapping`, and use Spring Boot to simplify configuration and run it.