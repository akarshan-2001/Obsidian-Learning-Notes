
It states that object of the super class should be replaceable with objects of child class without affecting the correctness of the program. 

A child class should be able to **replace its parent class without breaking the program**.

Simply : If `Child` extends `Parent`**, wherever** `Parent` works, `Child` should also work correctly.



❌ WRONG - Violates LSP

```java


interface Bird {
    void eat();
    void fly();
}


class Sparrow implements Bird {

    public void eat() {
        System.out.println("Sparrow is eating");
    }

    public void fly() {
        System.out.println("Sparrow is flying");
    }
}


class Penguin implements Bird {

    public void eat() {
        System.out.println("Penguin is eating");
    }

    public void fly() {
        throw new UnsupportedOperationException("cannot fly");
        // OR We will implement and make it dummy "DO NOTHING"
    }
}


class BirdService {
    void makeBirdFly(Bird bird) {
        bird.fly();
    }
}


public class Main {

    public static void main(String[] args) {

        BirdService birdService = new BirdService();
        Bird sparrow = new Sparrow();
        Bird penguin = new Penguin();


        // ✅ Works
        birdService.makeBirdFly(sparrow);


        // ❌ Breaks
        // Penguin cannot properly substitute Bird
        birdService.makeBirdFly(penguin);
    }
}

```



✅ CORRECT - Follows LSP
```java

interface Bird {
    void eat();
}


interface FlyingBird extends Bird {
    void fly();
}


class Sparrow implements FlyingBird {

    public void eat() {
        System.out.println("Sparrow is eating");
    }

    public void fly() {
        System.out.println("Sparrow is flying");
    }
}


class Eagle implements FlyingBird {

    public void eat() {
        System.out.println("Eagle is eating");
    }

    public void fly() {
        System.out.println("Eagle is flying");
    }
}


class Penguin implements Bird {

    public void eat() {
        System.out.println("Penguin is eating");
    }
}


class BirdService {

    void makeBirdFly(FlyingBird bird) {
        bird.fly();
    }
}


public class Main {

    public static void main(String[] args) {

        BirdService birdService = new BirdService();

        FlyingBird sparrow = new Sparrow();
        FlyingBird eagle = new Eagle();

        // ✅ Both can safely replace FlyingBird
        birdService.makeBirdFly(sparrow);
        birdService.makeBirdFly(eagle);

        // Penguin is only a Bird, not a FlyingBird
        Bird penguin = new Penguin();
        penguin.eat();
    }
}
```




**Key point: `Sparrow` and `Eagle` can safely substitute `FlyingBird`. `Penguin` is not forced to implement `fly()`, so nothing breaks. ✅**