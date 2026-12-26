
# Java final Keyword

## 1. What is final?

- Used to restrict modification.
- Can be applied to:
  - ✔ Variable
  - ✔ Method
  - ✔ Class


# 2. final Variable

Value cannot be changed after assignment.

Example:

```java
final int AGE = 25;

AGE = 30;    // ❌ Error
```


# 3. final Method

Cannot be overridden by subclasses.

Example:

```java
class A {
    final void display() { }
}

class B extends A {
    // display() ❌ Error
}
```


# 4. final Class

Cannot be inherited.

Example:

```java
final class Animal { }

class Dog extends Animal { }   // ❌ Error
```


# 5. Blank final Variable

Assigned only once (usually in constructor).

Example:

```java
final int age;

Student() {
    age = 20;
}
```


# 6. final vs finally vs finalize()

### final

→ Keyword  
→ Prevents modification

### finally

→ Block used with try-catch  
→ Always executes

### finalize()

→ Method called by Garbage Collector  
→ Deprecated


# 7. Quick Revision

```text
final
│
├─ Variable → Cannot change value
├─ Method → Cannot override
├─ Class → Cannot inherit
└─ Assigned only once
```
