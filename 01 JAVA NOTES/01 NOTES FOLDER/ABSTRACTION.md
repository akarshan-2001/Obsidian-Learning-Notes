

# Abstraction

## Definition

Abstraction is the process of **hiding implementation details** and exposing **only the essential features** to the user.

---

## Memory Trick

> Show WHAT

> Hide HOW

---

## Examples

### ATM

User knows:

- Withdraw Money

Hidden:

- PIN Validation
- Database Update
- Cash Counting
- Server Communication

---

### TV Remote

User:

- Presses Power Button

Hidden:

- Internal circuits
- Voltage flow
- Processor instructions

---

### Payment

```java
payment.pay();
```

User only knows:

```java
pay();
```

Hidden:

- Card Validation
- Encryption
- Bank Communication
- Database Update

---

## Why Abstraction?

- ✅ Hides complexity
- ✅ Easier to use
- ✅ Improves security
- ✅ Easier maintenance
- ✅ Reduces dependency

---

## Important

Abstraction is a **concept**.

Java achieves abstraction using:

- [[ABSTRACT CLASS]]
- [[INTERFACE]]

---

## Interview Points

- Abstraction hides implementation.
- User knows WHAT.
- Developer knows HOW.
- Abstract Class and Interface are ways to achieve abstraction.

---

## Quick Revision

```
Show WHAT
Hide HOW
```