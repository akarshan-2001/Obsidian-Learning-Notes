# Java Packages Notes

## 1. What is a Package?

- A package is used to organize related classes and [[INTERFACE|interfaces]].
- Similar to folders in your computer.

Example:

```java
package OOPS;
```


# 2. Why Packages?

- ✔ Organize code
- ✔ Avoid class name conflicts
- ✔ Easy maintenance
- ✔ [[ACCESS MODIFIER|Access control]]


# 3. Creating a Package

```java
package OOPS;

public class Bike {

}
```

File Location:

```text
src/
└── OOPS/
    └── Bike.java
```


# 4. Import Package

```java
import OOPS.Bike;

public class Main {

}
```

**OR**

```java
import OOPS.*;
```

(Imports all classes)


# 5. Built-in Packages

```text
java.lang
java.util
java.io
java.time
```

Examples:

```java
import java.util.Scanner;
import java.util.Arrays;
```


# 6. Package Naming

Convention: lowercase

Examples:

```java
package com.company.project;

package oops;
```


# 7. Default Package

No package statement.

Example:

```java
public class Hello {

}
```

Cannot be imported by packaged classes.


# 8. Package Rule

Package statement must be the **FIRST line**.

✔ Correct:

```java
package OOPS;

import java.util.*;

public class Test {}
```


# 9. Quick Revision

```text
Package
│
├─ Organizes classes
├─ Similar to folders
├─ Avoids name conflicts
├─ package → Create package
├─ import → Use package
├─ Default package → No package statement
└─ Package name should match folder structure
```
