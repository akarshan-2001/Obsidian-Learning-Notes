

## Controller Annotations

| Annotation | Description |
|---|---|
| `@RestController` | Marks a class as a REST API controller. Combines `@Controller` and `@ResponseBody`. |
| `@RequestMapping` | Defines a common base URL for all endpoints in a controller. |

## HTTP Mapping Annotations

| Annotation | HTTP Method | Purpose |
|---|---|---|
| `@GetMapping` | GET | Retrieve data |
| `@PostMapping` | POST | Create data |
| `@PutMapping` | PUT | Replace an entire resource |
| `@PatchMapping` | PATCH | Partially update a resource |
| `@DeleteMapping` | DELETE | Delete a resource |

## Request Data Annotations

| Annotation | Reads data from | Example |
|---|---|---|
| `@PathVariable` | URL path | `/employee/1234` |
| `@RequestParam` | URL query parameters | `/employee?id=1234` |
| `@RequestBody` | HTTP request body | JSON, plain text |


## Complete Controller Example

```java
package com.example.demo.SpringRest;

import org.springframework.web.bind.annotation.*;

// Marks the class as a REST API controller.
@RestController

// Defines the common base URL.
@RequestMapping("/api/to-do")
public class ToDoController {

    // ==================== GET ====================

    // Retrieves data.
    // URL: http://localhost:8080/api/to-do/get-name
    @GetMapping("/get-name")
    public String getName() {
        return "AKARSHAN";
    }


    // @PathVariable - Extracts values from the URL path.
    // URL: http://localhost:8080/api/to-do/get-name/788
    @GetMapping("/get-name/{id}")
    public String getNamePath(@PathVariable String id) {
        return "AKARSHAN " + id;
    }


    // @RequestParam - Extracts query parameters.
    // Required by default.
    // URL: http://localhost:8080/api/to-do/get-name-request-param?id=1234
    @GetMapping("/get-name-request-param")
    public String getNameRequest(@RequestParam String id) {
        return "AKARSHAN " + id;
    }


    // Multiple request parameters.
    // '?' starts the query parameters.
    // '&' separates multiple parameters.
    // URL: http://localhost:8080/api/to-do/get-name-request-param-two-param?EmpId=1234&Age=24
    @GetMapping("/get-name-request-param-two-param")
    public String getNameRequestTwoParam(
            @RequestParam String EmpId,
            @RequestParam String Age) {
        return "AKARSHAN " + EmpId + " " + Age;
    }


    // Request parameter with a different variable name.
    // Maps EmpId from the URL to id in Java.
    // URL: http://localhost:8080/api/to-do/get-name-request-param-diff-param-name?EmpId=1234
    @GetMapping("/get-name-request-param-diff-param-name")
    public String getNameRequestParamDifferent(
            @RequestParam("EmpId") String id) {
        return "AKARSHAN " + id;
    }


    // Optional request parameter.
    // Returns null if the parameter is not provided.
    // URL: http://localhost:8080/api/to-do/get-name-optional
    @GetMapping("/get-name-optional")
    public String getNameOptional(
            @RequestParam(required = false) String id) {
        return "AKARSHAN " + id;
    }


    // Request parameter with a default value.
    // Uses the default if the parameter is missing or empty.
    // URL: http://localhost:8080/api/to-do/get-name-default
    @GetMapping("/get-name-default")
    public String getNameDefault(
            @RequestParam(defaultValue = "1234") String id) {
        return "AKARSHAN " + id;
    }


    // ==================== POST ====================

    // Used to create new data.
    // @RequestBody - Reads the HTTP request body.
    // URL: http://localhost:8080/api/to-do/add-to-do
    // Body: {"task": "Learn Spring Boot"}
    @PostMapping("/add-to-do")
    public String addToDo(@RequestBody String body) {
        return body;
    }


    // ==================== PUT ====================

    // Used to replace an entire resource.
    // URL: http://localhost:8080/api/to-do/update-to-do/1234
    // Body: {"task": "Learn Java", "status": "Completed"}
    @PutMapping("/update-to-do/{id}")
    public String updateToDo(
            @PathVariable String id,
            @RequestBody String body) {
        return "Updated ID: " + id + " Data: " + body;
    }


    // ==================== PATCH ====================

    // Used to partially update a resource.
    // URL: http://localhost:8080/api/to-do/patch-to-do/1234
    // Body: {"status": "Completed"}
    @PatchMapping("/patch-to-do/{id}")
    public String patchToDo(
            @PathVariable String id,
            @RequestBody String body) {
        return "Patched ID: " + id + " Data: " + body;
    }


    // ==================== DELETE ====================

    // Used to delete a resource.
    // URL: http://localhost:8080/api/to-do/delete-to-do/1234
    @DeleteMapping("/delete-to-do/{id}")
    public String deleteToDo(@PathVariable String id) {
        return "Deleted ID: " + id;
    }

}
```

## PUT vs PATCH

| PUT | PATCH |
|---|---|
| Replaces the entire resource | Updates specific fields |
| Typically sends the complete object | Sends only the required changes |
| Idempotent by HTTP semantics | Not necessarily idempotent |

## @RequestBody Support

| HTTP Method | Usage |
|---|---|
| GET | Possible, but not recommended |
| POST | Commonly used |
| PUT | Commonly used |
| PATCH | Commonly used |
| DELETE | Possible, but uncommon |

> [!NOTE]
> `@RequestBody` is not restricted to `@PostMapping`.
> `@PathVariable`, `@RequestParam` and `@RequestBody` can be combined within the same method.

## CRUD Operations

| Operation | HTTP Method | Annotation |
|---|---|---|
| Create | POST | `@PostMapping` |
| Read | GET | `@GetMapping` |
| Update | PUT / PATCH | `@PutMapping` / `@PatchMapping` |
| Delete | DELETE | `@DeleteMapping` |

> [!IMPORTANT]
> Mapping annotations only route HTTP requests to Java methods. They do not automatically perform database CRUD operations. The actual business logic must be implemented separately.

#Java #Spring #SpringBoot #REST #API #Annotations