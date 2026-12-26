
# Java Access Modifiers

## 1. What are Access Modifiers?

- Control the visibility (access) of classes, methods, and variables.

Types:

- ✔ public
- ✔ protected
- ✔ default (no modifier)
- ✔ private


# 2. public

Accessible from everywhere.

Example:

```java
public class Student { }

public void display() { }
```


# 3. private

Accessible only within the same class.

Example:

```java
private int age;

private void show() { }
```

Cannot be accessed outside the class.


# 4. default

(No keyword)

Accessible only within the same [[PACKAGE|package]].

Example:

```java
class Student { }

void display() { }
```


# 5. protected

Accessible:

- ✔ Same class
- ✔ Same [[PACKAGE|package]]
- ✔ Subclasses (even in different packages)

Example:

```java
protected int marks;
```


# 6. Access Table

| Modifier | Same Class | Same Package | Subclass (Other Pkg) | Other Package |
|---|---|---|---|---|
| public | ✔ | ✔ | ✔ | ✔ |
| protected | ✔ | ✔ | ✔ | ✖ |
| default | ✔ | ✔ | ✖ | ✖ |
| private | ✔ | ✖ | ✖ | ✖ |


# 7. Where Can Be Used?

### Class:

- ✔ public
- ✔ default

### Members (variable/method/constructor):

- ✔ public
- ✔ protected
- ✔ default
- ✔ private

### Top-level classes cannot be:

- ✖ private
- ✖ protected


# 8. Quick Revision

```text
public
│
└─ Everywhere

protected
│
└─ Package + Subclass

default
│
└─ Same Package

private
│
└─ Same Class Only
```
