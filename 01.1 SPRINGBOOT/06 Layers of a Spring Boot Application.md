

A Spring Boot application commonly follows a **Layered Architecture**, where each layer has a specific responsibility.

## 1. Main Layers

### 1. Presentation Layer (Controller)
- Handles incoming HTTP requests and sends HTTP responses.
- Acts as the entry point of the application.
- Uses `@RestController` or `@Controller`.

### 2. Business Layer (Service)
- Contains business logic and validations.
- Processes data received from the controller.
- Uses `@Service`.

### 3. Persistence Layer (Repository / DAO)
- Handles database operations (CRUD).
- Communicates with the database.
- Uses `@Repository` or Spring Data interfaces.


-----


## 2. Supporting Components

| Component | Responsibility |
|---|---|
| Configuration Layer | Manages application configuration (`@Configuration`, `@Bean`) |
| Model / Entity Layer | Represents application data (`@Entity`, POJOs) |
| DTO Layer | Transfers data between client and application |
| Exception Handling Layer | Handles exceptions (`@ControllerAdvice`, `@ExceptionHandler`) |
| Security Layer | Handles authentication and authorization (Spring Security) |

## 3. Request Flow Example

Example: User Registration

```text
Client (React)
     |
     v
UserController (Presentation layer - API layer)
     |
     v
UserService
     |
     v
UserRepository
     |
     v
Database (MongoDB)
```

## 4. Quick Interview Revision

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests and responses |
| Service | Implements business logic |
| Repository | Performs database operations |
| Database | Stores application data |

**Remember:**
- Controller → What request came in?
- Service → What should the application do?
- Repository → How do we access the data?
- Database → Where is the data stored?

> **Note:** Layered architecture is a common design approach, not a mandatory Spring Boot project structure.
