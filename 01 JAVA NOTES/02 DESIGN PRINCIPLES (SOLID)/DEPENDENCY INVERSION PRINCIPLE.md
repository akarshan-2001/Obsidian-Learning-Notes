# Dependency Inversion Principle (DIP)

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

> Abstractions should not depend on details. Details should depend on abstractions.

## Simple Meaning

Don't make the main/business logic directly depend on a specific implementation.

Instead, make it depend on an **interface (abstraction)**.

## ❌ WRONG - Violates DIP

```java
class MySQLDatabase {

    void saveOrder() {
        System.out.println("Saving order in MySQL");
    }
}

class MongoDatabase {

    void saveOrder() {
        System.out.println("Saving order in Mongo");
    }
}

class OrderService {

    private MySQLDatabase database = new MySQLDatabase();

    void placeOrder() {
        database.saveOrder();
    }
}
```

### **Problem**

OrderService directly depends on `MySQLDatabase`.  (TIGHTY COUPLED WITH SQL)

If we want to change from MySQL to MongoDB, we need to modify `OrderService`.

## What if OrderService should allow saveOrder from both Mongo / SQL ? 



## **✅ CORRECT - Follows DIP**

Create an abstraction:

```java
interface Database {
    void saveOrder();
}
```

Low-level implementations depend on the abstraction:

```java
class MySQLDatabase implements Database {

    public void saveOrder() {
        System.out.println("Saving order in MySQL");
    }
}

class MongoDatabase implements Database {

    public void saveOrder() {
        System.out.println("Saving order in MongoDB");
    }
}
```


High-level `OrderService` also depends on the abstraction:

```java
class OrderService {

    private Database database;

    OrderService(Database database) {

        this.database = database;

    }

    void placeOrder() {

        database.saveOrder();

    }

}
```

## Usage :

```java
public class Main {

    public static void main(String[] args) {

        Database database = new MySQLDatabase();

        OrderService orderService = new OrderService(database);

        orderService.placeOrder();
    }
}
```


### We can easily change the implementation:

```java
Database database = new MongoDatabase();

OrderService orderService = new OrderService(database);

orderService.placeOrder();

```

❌ OrderService → MySQLDatabase

✅ OrderService → Database ← MySQLDatabase (or) MongoDatabase


## Benefits : 

- Loose coupling
- Easy to change implementations
- Easier unit testing
- Better maintainability
- More flexible code

