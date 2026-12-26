

> A class should not be forced to implement methods that it does not need.

Simply: Instead of having one large interface, create smaller and specific interfaces so that each class implements only what it needs.

## ❌ WRONG - Violates ISP

```java
interface Bird {
    void eat();
    void fly();
    void swim();
}


class Sparrow implements Bird {

    public void eat() {
        System.out.println("Sparrow is eating");
    }

    public void fly() {
        System.out.println("Sparrow is flying");
    }

    public void swim() {
        throw new UnsupportedOperationException("Sparrow cannot swim");
        // OR We will implement and make it dummy "DO NOTHING"
    }
}


class Penguin implements Bird {

    public void eat() {
        System.out.println("Penguin is eating");
    }

    public void fly() {
        throw new UnsupportedOperationException("Penguin cannot fly");
    }

    public void swim() {
        System.out.println("Penguin is swimming");
    }
}
```

### **Problem:** 

`Sparrow` is forced to implement `swim()` and `Penguin` is forced to implement `fly()`, even though they don’t need them.


##  **✅ CORRECT - Follows ISP**

```java
interface Bird {
    void eat();
}


interface FlyingBird extends Bird {
    void fly();
}


interface SwimmingBird extends Bird {
    void swim();
}


class Sparrow implements FlyingBird {

    public void eat() {
        System.out.println("Sparrow is eating");
    }

    public void fly() {
        System.out.println("Sparrow is flying");
    }
}


class Penguin implements SwimmingBird {

    public void eat() {
        System.out.println("Penguin is eating");
    }

    public void swim() {
        System.out.println("Penguin is swimming");
    }
}


class BirdService {

    void makeBirdFly(FlyingBird bird) {
        bird.fly();
    }

    void makeBirdSwim(SwimmingBird bird) {
        bird.swim();
    }
}


public class Main {

    public static void main(String[] args) {

        BirdService birdService = new BirdService();

        FlyingBird sparrow = new Sparrow();
        SwimmingBird penguin = new Penguin();

        // ✅ Sparrow only implements what it needs
        birdService.makeBirdFly(sparrow);

        // ✅ Penguin only implements what it needs
        birdService.makeBirdSwim(penguin);
    }
}
```



## **Key point:** 
`Sparrow` is not forced to implement `swim()`, and `Penguin` is not forced to implement `fly()`. Each class implements only the interface it needs. ✅