
# Constructor in Java

## 1. What is a Constructor?
- A constructor is a special method used to initialize an object.
- It is automatically called when an object is created using the `new` keyword.
- Constructor name must be the same as the class name.
- A constructor does not have a return type, not even `void`.

### Example

```java
class Employee {
    String name;
    int age;

    Employee() {
        name = "Akarshan";
        age = 25;
    }
}

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee();

        System.out.println(emp.name);
        System.out.println(emp.age);
    }
}
```

**Output:**
```text
Akarshan
25
```

## 2. Types of Constructors

### 1. Default Constructor
- If we don't define any constructor, Java automatically provides a default constructor.
- It initializes instance variables with their default values.
- For example: `null`, `0`, `false`.

```java
class Employee {
    String name;
    int age;
}

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee();
    }
}
```

**Note:** If we define any constructor ourselves, Java will NOT provide the default constructor automatically.

### 2. No-Argument Constructor
- A constructor explicitly defined by the developer without parameters.

```java
class Employee {
    Employee() {
        System.out.println("Object Created");
    }
}
```

### 3. Parameterized Constructor
- A constructor that accepts parameters to initialize an object with specific values.

```java
class Employee {
    String name;
    int age;

    Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

## 3. Constructor Overloading

- Constructor overloading means defining multiple constructors in the same class with different parameter lists.
- Each constructor can initialize objects in different ways.
- It is an example of compile-time polymorphism.

### Example

```java
class Employee {
    String name;
    int age;

    // No-argument constructor
    Employee() {
        name = "Unknown";
        age = 0;
    }

    // One-parameter constructor
    Employee(String name) {
        this.name = name;
        age = 0;
    }

    // Two-parameter constructor
    Employee(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

public class Main {
    public static void main(String[] args) {

        Employee emp1 = new Employee();
        Employee emp2 = new Employee("Akarshan");
        Employee emp3 = new Employee("Akarshan", 25);
    }
}
```

### Important Points
- Constructors can be overloaded by changing the number of parameters.
- They can also be overloaded by changing parameter types or their order.
- Changing only parameter names is NOT constructor overloading.
- Constructors cannot be overridden because they are not inherited.
- Constructors can have access modifiers such as `public`, `protected`, `private`, or package-private.

## 4. Constructor vs Method

| Constructor | Method |
|---|---|
| Initializes an object | Performs an operation |
| Same name as class | Can have any valid name |
| No return type | Has a return type (or `void`) |
| Called during object creation | Called explicitly or through other code |
| Cannot be overridden | Can be overridden |

## 5. Interview Quick Revision

**Q: What happens if we don't create a constructor?**

Java provides a default no-argument constructor.

**Q: Can a constructor be overloaded?**

Yes. By defining multiple constructors with different parameter lists.

**Q: Can a constructor be overridden?**

No. Constructors are not inherited.

**Q: Can a constructor be private?**

Yes. Private constructors are commonly used in Singleton and utility classes.

**Q: Can a constructor call another constructor?**

Yes, using `this()`. It must be the first statement in the constructor.

**Q: Can a constructor return a value?**

No. Constructors do not have a return type.

