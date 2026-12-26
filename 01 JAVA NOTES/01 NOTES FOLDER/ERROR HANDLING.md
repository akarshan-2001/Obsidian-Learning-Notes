
# Java Exception Handling

## 1. What is an Exception?

- An exception is an event that interrupts the normal flow of a program.
- Occurs during program execution.

Example:

```java
int a = 10 / 0;
```

↓

```text
ArithmeticException
```


# 2. Types of Errors

Serious [[JVM]] errors fall under `Error`.

```text
Throwable
│
├── Error
│   └── Serious JVM errors
│
└── Exception
    ├── Checked Exception
    └── Unchecked Exception
```


# 3. Checked Exception

- Checked at compile time.
- Must be handled or declared.

Examples:

- ✔ IOException
- ✔ SQLException
- ✔ ClassNotFoundException


# 4. Unchecked Exception

- Occurs at runtime.
- No mandatory handling.

Examples:

- ✔ ArithmeticException
- ✔ NullPointerException
- ✔ [[ARRAY|ArrayIndexOutOfBoundsException]]
- ✔ NumberFormatException


# 5. try-catch

```java
try {
    // Risky code
}
catch(Exception e) {
    // Handle exception
}
```


# 6. Multiple catch

```java
try {

}
catch(ArithmeticException e) {

}
catch(NullPointerException e) {

}
catch(Exception e) {

}
```

Specific exceptions first, generic Exception last.


# 7. finally

Always executes  
(whether exception occurs or not).

Do not confuse `finally` with the [[FINAL|final]] keyword.

```java
try {

}
catch(Exception e) {

}
finally {
    System.out.println("Always Runs");
}
```

Commonly used to close resources.


# 8. throw

Used to explicitly throw an exception.

Example:

```java
throw new ArithmeticException("Invalid");
```


# 9. throws

Declares that a method may throw exceptions.

Example:

```java
void readFile() throws IOException {

}
```


# 10. throw vs throws

### throw

- ✔ Actually throws exception
- ✔ Used inside method

### throws

- ✔ Declares exception
- ✔ Used in method signature


# 11. Common Exceptions

### ArithmeticException

→ Divide by zero

### NullPointerException

→ Accessing null object

### ArrayIndexOutOfBoundsException

→ Invalid array index

### NumberFormatException

→ Invalid number conversion

### IOException

→ File/Input Output errors


# 12. Custom Exception

```java
class MyException extends Exception {

}
```

```java
throw new MyException();
```


# 13. Exception Flow

```text
try
 │
 ▼
Exception?
 │
 ├── No
 │     ▼
 │  finally
 │
 └── Yes
       ▼
     catch
       ▼
    finally
```


# 14. Quick Revision

```text
Exception Handling
│
├─ try → Risky code
├─ catch → Handle exception
├─ finally → Always executes
├─ throw → Throw exception
├─ throws → Declare exception
├─ Checked → Compile time
└─ Unchecked → Runtime
```
