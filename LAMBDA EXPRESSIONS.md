

# BEFORE LAMBDA:


## 1. Functional interface : 

An interface that has only one method defined is called as **Functional interface**

It serve as the foundation for using lambda expressions and method reference

```java
@FunctionalInterface
interface Vehicle {
	void start
}
```


## 2. Anonymous Class :

An Anonymous Class is a class that has no name and is declared and instantiated at the same time. 

Not mandatory to be a Functional interface.

Normally, when implementing an interface, we create a separate class.

##### Normal implementation : 

```java
// normal interface
 interface Vehicle { 
	 void start(); 
 }
 
 
 // We create a separate class to implement it
class Car implements Vehicle {
    public void start() {
        System.out.println("Car started");
    }
}


// Now to use it
public class Main {
    public static void main(String[] args) {
        Vehicle vehicle = new Car();
        vehicle.start();
    }
}
```


##### Anonymous class implementation : 

```java
 interface Vehicle { 
	 void start(); 
 }


// Now to implement & create object & to use it
public class Main {
    public static void main(String[] args) {
        Vehicle vehicle = new Vehicle() {
            public void start() {
                System.out.println("Car started");
            }
        };
        vehicle.start();
    }
}
```



## Lambda Expression :

A Lambda Expression is a concise way to implement a Functional Interface without writing an anonymous class.

Mandatory to be a Functional interface.

Needed interface : 
```java
interface Calculator {
    void calculate();
}
```


To implement it without Anonymous class / lambda :

```java

public class CalculatorClass implements Calculator {
    System.out.println("Calculating...");
}


public class Main {
    public static void main(String[] args) {
        Calculator calculator = new Calculator();
        calculator.calculate();
    }
}
```


To implement it using Anonymous class :

```java
public class Main {
    public static void main(String[] args) {

        Calculator calculator = new Calculator() {
            public void calculate() {
                System.out.println("Calculating...");
            }
        };
        calculator.calculate();
    }
}
```

To implement it using Lambda :

```java
// Now to implement & create object & to use it
public class Main {
    public static void main(String[] args) {
	Calculator calculator = () -> System.out.println("Calculating...");
    calculator.calculate();
    }
}
```



### **Different Lambda syntaxes**

|Scenario|Syntax|
|---|---|
|No parameters|`() -> doSomething()`|
|One parameter|`name -> print(name)`|
|Multiple parameters|`(a, b) -> a + b`|
|Single expression|`a -> a * 2`|
|Multiple statements|`a -> { int b = a * 2; return b; }`|
|Explicit types|`(int a, int b) -> a + b`|


## Important:

1. If you use `{}` for a lambda that returns a value, you must explicitly write `return`
   
2. local variables accessed inside a lambda must be either:
	`final`  (OR)   Effectively final (assigned once and never reassigned)



