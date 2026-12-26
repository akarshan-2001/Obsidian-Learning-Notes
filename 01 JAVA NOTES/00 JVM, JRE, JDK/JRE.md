![[Pasted image JvmJreJdk.png|249]]
# What is JRE?

JRE (Java Runtime Environment) is the software package that provides everything needed to run Java applications.

It contains the [[JVM]] and the required libraries (Java API) that Java programs use during execution.

In simple words:

**JRE = JVM + Java Class Libraries + Supporting Files**

It does NOT contain the Java compiler (javac), so you cannot develop or compile Java programs using only the JRE.


# Why do we need JRE?

The [[JVM]] alone cannot run most Java programs because Java applications use many built-in classes like:

- [[STRING|String]]
- System
- Math
- ArrayList
- Scanner

These classes are provided by the Java Class Libraries inside the JRE.

Therefore, to run a Java program, we need:

- [[JVM]] to execute bytecode.
- Java libraries required by the program.
- Supporting files and resources.

All these together are provided by the JRE.


# What exactly does the JRE do?

1. **Provides the [[JVM]]**
   - The JRE includes the [[JVM]], which executes Java bytecode.

2. **Provides Java Class Libraries**
   - It includes thousands of built-in classes and [[PACKAGE|packages]] such as:
     - java.lang
     - java.util
     - java.io
     - java.time
     - java.net

3. **Provides Runtime Environment**
   - It supplies all the files, resources, and configuration needed to run Java applications.

4. **Loads Required Libraries**
   - Whenever your program uses built-in Java classes, the JRE loads them automatically.

5. **Supports Program Execution**
   - It works together with the [[JVM]] to execute Java applications successfully.


# Where does JRE fit?

    Your Java Program (.java)
              │
           javac
              │
       Bytecode (.class)
              │
             JRE
        ┌─────────────┐
        │     JVM     │
        │ + Libraries │
        └─────────────┘
              │
       Operating System
              │
       Computer Hardware


# Relationship between JVM and JRE

JRE contains the [[JVM]].

[[JVM]] cannot work alone because it needs the Java libraries provided by the JRE.

Therefore:

          JRE
         │
    ┌──────┴──────┐
    │             │
   JVM                 Java Libraries


# Key points to remember

- JRE = Java Runtime Environment.
- It is used only to run Java applications.
- It contains the [[JVM]].
- It is included inside the [[JDK]].
- It provides Java Class Libraries (Java API).
- It provides all runtime files required for executing Java programs.
- It does NOT contain the Java compiler (javac).
- If you only want to run Java programs, installing the JRE is sufficient.
