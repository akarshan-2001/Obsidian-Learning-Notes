

# Abstract Class vs Interface

## When to use Abstract Class?

Use when classes share:

- Common variables
- Common implementation
- IS-A relationship

Example

```
Vehicle
   │
 Car
```

---

## When to use Interface?

Use when classes share only a capability.

Example

```
Flyable

Bird
Airplane
Superman
```

---

## IS-A vs CAN-DO

### Abstract Class

```
Developer IS AN Employee

Car IS A Vehicle
```

---

### Interface

```
Bird CAN Fly

Phone CAN Play Music

UPI CAN Pay
```

---

## Comparison

| Feature | Abstract Class | Interface |
|----------|----------------|-----------|
| Keyword | `abstract class` | `interface` |
| Object Creation | ❌ | ❌ |
| Constructor | ✅ | ❌ |
| Instance Variables | ✅ | ❌ (Only Constants) |
| Normal Methods | ✅ | ✅ (default/static) |
| Abstract Methods | ✅ | ✅ |
| Uses | `extends` | `implements` |
| Multiple Inheritance | ❌ | ✅ |
| Relationship | IS-A | CAN-DO |
| Purpose | Common State + Behaviour | Common Capability |

---

## Golden Rule

```
Abstract Class

↓

IS-A

Common State

Common Behaviour

-------------------------

Interface

↓

CAN-DO

Common Capability
```

---

## Related

- [[ABSTRACT CLASS]]
- [[INTERFACE]]