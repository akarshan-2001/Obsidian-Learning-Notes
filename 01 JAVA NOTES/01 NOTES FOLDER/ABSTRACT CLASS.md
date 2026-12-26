

## Definition

An abstract class is a class that **cannot be instantiated**.
It acts as a blueprint for child classes.

---

## Syntax

```java
abstract class Employee {

}

class Developer extends Employee {

}
```

---

## Cannot Create Object

❌

```java
Employee e = new Employee();
```

✔

```java
Developer d = new Developer();
```

---

## Why Abstract Class?

Use when the parent is a **general concept**.

Example

```
Vehicle
   │
Car Bike Bus
```

You don't create a generic Vehicle.

---

## Features

- ✅ Cannot create object
- ✅ Can have constructors
- ✅ Can have variables
- ✅ Can have normal methods
- ✅ Can have abstract methods
- ✅ Can be extended

---

## Example

```java
abstract class Employee {

    String company = "Responsive";

    Employee() {}

    public void login() {
        System.out.println("Login");
    }

}
```

```java
class Developer extends Employee {

}
```

---

## Memory Trick

```
IS-A Relationship

Developer IS AN Employee

Car IS A Vehicle
```

---

## Interview Points

- Cannot instantiate.
- Can contain implementation.
- Can contain abstract methods.
- If one method is abstract, class must be abstract.

---

## Related

- [[ABSTRACTION]]
- [[ABSTRACT METHOD]]