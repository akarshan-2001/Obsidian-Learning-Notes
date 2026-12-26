
# Abstract Method

## Definition

An abstract method is a method **without implementation**.

---

## Syntax

```java
public abstract void work();
```

---

## Rules

- ✅ No method body
- ✅ Ends with ;
- ✅ Must be inside an abstract class
- ✅ Child must implement
- ✅ Otherwise child must also be abstract

---

## Example

```java
abstract class Employee {

    public abstract void work();

}
```

```java
class Developer extends Employee {

    @Override
    public void work() {
        System.out.println("Writing Code");
    }

}
```

---

## Normal Method vs Abstract Method

### Normal Method

```java
public void login() {
    System.out.println("Login");
}
```

- Has implementation
- Child inherits directly

---

### Abstract Method

```java
public abstract void login();
```

- No implementation
- Child must implement
- Defines a contract

---

## Interview Points

- Abstract methods have no body.
- Must be overridden.
- Cannot exist inside a normal class.

---

## Related

- [[ABSTRACT CLASS]]
- [[INTERFACE]]