![[Pasted image JvmJreJdk.png|249]]
# What is JDK?

JDK (Java Development Kit) is a software package used to develop, compile, and run Java applications.

It contains everything required for Java development, including:

**JDK = JRE + Development Tools**

The most important development tool is the Java compiler (javac).

In simple words:

- JDK is for developers.
- [[JRE]] is for running Java programs.
- [[JVM]] is for executing Java bytecode.


# Why do we need JDK?

To create a Java application, we need more than just the ability to run it.

We need tools to:

- Write Java programs.
- Compile source code into bytecode.
- Debug applications.
- Generate documentation.
- Package applications.

These development tools are provided by the JDK.

Without the JDK, we cannot convert .java files into .class files.


# What exactly does the JDK do?

1. **Provides the Java Compiler (javac)**
   - Converts Java source code (.java) into bytecode (.class).

2. **Provides the [[JRE]]**
   - The JDK includes the [[JRE]], which is used to run Java programs.

3. **Provides the [[JVM]]**
   - Since the [[JRE]] contains the [[JVM]], the JDK also includes the [[JVM]].

4. **Provides Development Tools**
   - Some commonly used tools are:
     - javac - Java compiler
     - java - Runs Java applications
     - javadoc - Generates documentation
     - jar - Creates JAR files
     - jdb - Java debugger
     - jshell - Interactive Java shell

5. **Supports Java Application Development**
   - It provides everything needed to build, test, debug, package, and run Java applications.


# Where does JDK fit?

    Your Java Program (.java)
              │
           JDK (javac)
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


# Relationship between JVM, JRE and JDK

    JDK
    ┌───────────────────────┐
    │                       │
    │        JRE            │
    │   ┌───────────────┐   │
    │   │      JVM      │   │
    │   └───────────────┘   │
    │                       │
    │ Development Tools     │
    └───────────────────────┘

Therefore:

- JDK contains [[JRE]].
- [[JRE]] contains [[JVM]] + dev tools.


# Key points to remember

- JDK = Java Development Kit.
- It is used for developing Java applications.
- It contains the [[JRE]].
- The [[JRE]] contains the [[JVM]].
- It includes the Java compiler (javac).
- It provides development tools like javac, java, jar, javadoc, jdb, and jshell.
- With the JDK, you can write, compile, debug, package, and run Java programs.


# Quick Summary

**JVM** → Executes Java bytecode (.class).

**JRE** → Provides the JVM and Java libraries to run Java applications.

**JDK** → Provides the JRE and development tools to create, compile, and run Java applications.
