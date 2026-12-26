

**Spring Validation** is a mechanism used to validate incoming data (request body, parameters, etc.) before processing it in a Spring Boot application.

**Example:**

- `@NotNull` – Value must not be null.
    
- `@NotBlank` – String must not be null, empty, or whitespace.
    
- `@Email` – Value must be a valid email format.




```java
@Entity
public class ToDoVO {

    @Id
    @GeneratedValue
    private Long id;

    // @NotBlank - Cannot be null, empty ("") or whitespace ("   ")
    @NotBlank

    // @NotNull - Value cannot be null
    @NotNull

    // @Size - Limits the string length. min and max are inclusive.
    @Size(min = 3, max = 100)

    // @Pattern - Must match the given regular expression
    @Pattern(regexp = "^[A-Za-z0-9 .,'!?-]+$")
    public String tittle;

    public boolean isComplete;
    public LocalDate createdDate;

    // @Email - Must follow a valid email format
    @Email

    // @Size - Email cannot be longer than 120 characters
    @Size(max = 120)
    public String email;

    // @Min - Number cannot be smaller than 1
    @Min(1)

    // @Max - Number cannot be larger than 5
    @Max(5)
    public Integer priority;
}
```


