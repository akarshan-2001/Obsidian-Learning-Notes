
An interface is a **contract** that specifies **WHAT** a class must do but not **HOW** it should do it.

---

## Memory Trick

```
Contract

WHAT to do

NOT

HOW to do it
```

---

## Syntax

```java
interface Payment {

    void pay();

}
```

Implementation

```java
class UPI implements Payment {

    @Override
    public void pay() {
        System.out.println("UPI Payment");
    }

}
```

---

## Keywords

Class → Class

```java
extends
```

Class → Interface

```java
implements
```

---

## Why Interface?

Use when unrelated classes share a capability.

Example

```
Flyable

Bird
Airplane
Superman
```

All can fly.

---

## Multiple Interfaces

```java
interface Camera {

}

interface MusicPlayer {

}

class Phone implements Camera, MusicPlayer {

}
```

A class can implement multiple interfaces.

---
## Multiple Inheritance & Interface Ambiguity

Java does **not support multiple class inheritance**.

```java
class C extends A, B // ❌ Not allowed
```

But a class can implement **multiple interfaces**.

```java
class C implements A, B // ✅ Allowed
```

### Same Abstract Method → No Ambiguity

```java
interface A {
    void show();
}

interface B {
    void show();
}

class C implements A, B {
    public void show() {
        System.out.println("Hello");
    }
}
```

Both interfaces only define a contract, so `C` implements `show()` once.

### Same Default Method → Ambiguity

```java
interface A {
    default void show() {
        System.out.println("A");
    }
}

interface B {
    default void show() {
        System.out.println("B");
    }
}
```

```java
class C implements A, B { } // ❌ Error
```

Java doesn't know which `show()` implementation to use.

### Solution

Child must override and resolve it:

```java
class C implements A, B {

    @Override
    public void show() {
        A.super.show();
    }
}
```

## Quick Revision

- Multiple class inheritance → ❌ Not supported
- Multiple interfaces → ✅ Supported
- Same abstract method → ✅ No ambiguity
- Same default method → ⚠️ Ambiguity
- Child must override conflicting default methods → ✅

**Memory Trick:**

> Abstract methods = only contract → no implementation conflict  
> Default methods = implementation → conflict is possible





## Interview Points

- Interface is a contract.
- Uses implements.
- Supports multiple inheritance.
- Represents capability.

---

## Memory Trick

```
CAN-DO Relationship

Bird CAN Fly

Phone CAN Play Music

UPI CAN Pay
```

---

## Related

- [[ABSTRACTION]]
- [[ABSTRACT CLASS VS INTERFACE]]