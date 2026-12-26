

## **One-Line Difference**

**LSP:** Don’t create an inheritance relationship where the child cannot behave like the parent.

**ISP:** Don’t create an interface that forces classes to implement methods they don’t need.


| LSP (Liskov Substitution Principle) | ISP (Interface Segregation Principle) |
|---|---|
| Focuses on **inheritance** | Focuses on **interfaces** |
| A child class should be able to replace its parent without breaking the program | A class should not be forced to implement methods it does not need |
| Prevents **incorrect parent-child relationships** | Prevents **large/fat interfaces** |
| Question: **"Can the child safely replace the parent?"** | Question: **"Is the class forced to implement unnecessary methods?"** |
| Example: Penguin should not inherit from a `FlyingBird` class | Example: Penguin should not be forced to implement `fly()` |
| Solution: Design the inheritance hierarchy correctly | Solution: Split large interfaces into smaller interfaces |

## Easy Example -  (LSP)

> A child class should be able to replace its parent class without breaking the correctness of the program.

## ❌ Wrong Example

```java
class Bird {
    void fly() {
        System.out.println("Flying");
    }
}

class Penguin extends Bird {
    @Override
    void fly() {
        throw new UnsupportedOperationException();
    }
}
```

## ✅ Correct Example

```java
class Bird {
    void eat() {
        System.out.println("Eating");
    }
}

class FlyingBird extends Bird {
    void fly() {
        System.out.println("Flying");
    }
}

class Sparrow extends FlyingBird {
}

class Penguin extends Bird {
    void swim() {
        System.out.println("Swimming");
    }
}
```
**LSP:** Child should safely replace Parent.



----------------------------------------------------------------------


# Easy Example -  (ISP)

> A class should not be forced to implement methods it does not need.

## ❌ Wrong Example

```java
interface Bird {
    void fly();
    void swim();
}

class Penguin implements Bird {
    public void fly() {
        throw new UnsupportedOperationException();
    }

    public void swim() {
        System.out.println("Swimming");
    }
}
```

## ✅ Correct Example

```java
interface Flyable {
    void fly();
}

interface Swimmable {
    void swim();
}

class Penguin implements Swimmable {
    public void swim() {
        System.out.println("Swimming");
    }
}

class Sparrow implements Flyable {
    public void fly() {
        System.out.println("Flying");
    }
}
```
**ISP:** Don’t force a class to implement methods it doesn’t need.