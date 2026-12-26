
# The main() Method in Java

## Syntax → `public static void main(String[] args)`

The main() method is the entry point of every Java application.

When you run a Java program:

```bash
java Main
```

the [[JVM]] looks for the main() method and starts execution from there.


# Let's understand each keyword

## 1. public

**Meaning:**

The method is accessible from anywhere.

**Why?**

The [[JVM]] is outside your class, so it must be able to access the main() method.

If main() is private or protected ([[ACCESS MODIFIER|access modifiers]]), the [[JVM]] cannot call it.


---

## 2. static

**Meaning:**

The method is [[STATIC VARIABLE|static]] — it belongs to the class, not to an object.

**Why?**

When the program starts, no object has been created yet.

So the [[JVM]] calls:

```java
Main.main(args);
```

instead of:

```java
Main obj = new Main();
obj.main(args);
```

Therefore, main() must be static.


---

## 3. void

**Meaning:**

The method does not return any value.

**Why?**

The [[JVM]] only starts the program.

It does not expect any value back from main().


---

## 4. main

**Meaning:**

This is the special method name recognized by the [[JVM]].

When you execute:

```bash
java Main
```

the [[JVM]] searches for:

```java
main()
```

If it is not found, the program cannot start.


---

## 5. String[] args

**Meaning:**

It stores command-line arguments as a [[STRING|String]] [[ARRAY|array]].

Example:

```bash
java Main Hello Java
```

Then,

```text
args[0] = "Hello"
args[1] = "Java"
```

Program:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(args[0]);
        System.out.println(args[1]);
    }
}
```

Output:

```text
Hello
Java
```

If no arguments are passed,

```text
args.length = 0
```


# Program Execution Flow

```text
Your Program (Main.java)
          │
        javac
          │
      Main.class
          │
      java Main
          │
         JVM
          │
   Loads Main.class
          │
Calls main(String[] args)
          │
  Executes your code
```


# Memory Relation

```text
        JVM
         │
         ▼
  Loads Main.class
         │
         ▼
Calls Main.main(args)
         │
Stack Frame for main()
         │
         ▼
 Executes Statements
```


# Example

```java
public class Main {

    public static void main(String[] args) {

        System.out.println("Program Started");

        int x = 10;

        System.out.println(x);
    }
}
```

**Execution:**

1. [[JVM]] loads Main.class.
2. [[JVM]] calls main().
3. Stack frame for main() is created.
4. Variable x is stored in the stack.
5. Statements execute one by one.
6. main() finishes.
7. Stack frame is removed.
8. Program ends.


# Can we overload main()?

Yes.

Example:

```java
public static void main() {}

public static void main(int x) {}
```

But the [[JVM]] only calls:

```java
public static void main(String[] args)
```


# Can we make main() non-static?

No.

The [[JVM]] starts execution before creating any object.

Therefore, it cannot call a non-static method.


# Can we make main() private?

No.

The [[JVM]] must access the method.

Therefore, it should be public.


# Can we change the return type?

No.

The return type must be void.


# Can we change the parameter type?

No.

The [[JVM]] expects:

```java
String[] args
```

(or `String... args`)


# Quick Interview Answers

**Q: Why is main() public?**  
A: So the [[JVM]] can access it.

**Q: Why is main() static?**  
A: So the [[JVM]] can call it without creating an object.

**Q: Why is main() void?**  
A: The [[JVM]] does not expect any return value.

**Q: Why is it named main()?**  
A: The [[JVM]] recognizes "main" as the entry point.

**Q: What is String[] args?**  
A: It stores command-line arguments passed to the program.


# Golden Rule

**public** → JVM can access it.

**static** → JVM can call it without creating an object.

**void** → Returns nothing to the JVM.

**main** → Entry point recognized by the JVM.

**String[] args** → Receives command-line arguments.
