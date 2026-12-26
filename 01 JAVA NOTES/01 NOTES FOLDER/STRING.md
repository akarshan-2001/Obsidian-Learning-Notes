# Java String Notes

## 1. What is String?

- String is a class (`java.lang.String`).
- Used to store text (sequence of characters).
- Strings are **IMMUTABLE**.

Example:

```java
String s = "Hello";
```


# 2. Immutable

Once created, a String cannot be changed.

```java
String s = "Java";
s = s + " Programming";
```

Diagram:

```text
s --> "Java"
```

After concatenation:

```text
s --> "Java Programming"

(New object created)
```


# 3. String Constant Pool (SCP)

String literals are stored in the String Pool.

```java
String a = "Java";
String b = "Java";
```

```text
      +--------+
a --->| "Java" |<--- b
      +--------+
```

Only **ONE object** is created.


# 4. new String()

```java
String a = new String("Java");
String b = new String("Java");
```

Heap:

```text
a --> "Java"
b --> "Java"
```

Two separate objects.


# 5. == vs equals()

**==** → Compares reference (memory)

**equals()** → Compares content

Example:

```java
String a = "Java";
String b = "Java";

a == b
```

Result:

```text
true
```

Example:

```java
String c = new String("Java");

a == c
```

Result:

```text
false
```

But:

```java
a.equals(c)
```

Result:

```text
true
```


# 6. Common Methods

- `length()` → Number of characters
- `charAt(i)` → Character at index
- `substring()` → Extract part of string
- `contains()` → Checks text exists
- `replace()` → Replace text
- `toUpperCase()` → Uppercase
- `toLowerCase()` → Lowercase
- `trim()` → Remove leading/trailing spaces
- `startsWith()` → Prefix check
- `endsWith()` → Suffix check
- `indexOf()` → First occurrence
- `isEmpty()` → Length == 0
- `isBlank()` → Empty or only spaces


# 7. StringBuilder

- Mutable
- Fast
- Not Thread Safe

Example:

```java
StringBuilder sb = new StringBuilder("Java");
sb.append(" 17");
```

Result:

```text
Java 17
```


# 8. StringBuffer

- Mutable
- Thread Safe
- Slower than StringBuilder


# 9. Comparison

### String

- Immutable
- Thread Safe
- Slow for frequent modifications

### StringBuilder

- Mutable
- Fast
- Not Thread Safe

### StringBuffer

- Mutable
- Thread Safe


# 10. Quick Revision

```text
String
│
├─ Immutable
├─ Literals → String Pool
├─ new String() → Heap
├─ == → Reference
├─ equals() → Content
├─ StringBuilder → Mutable + Fast
└─ StringBuffer → Mutable + Thread Safe
```
