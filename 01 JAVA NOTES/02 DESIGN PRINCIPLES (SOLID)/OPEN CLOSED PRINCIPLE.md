
A class should be "OPEN FOR EXTENSION, CLOSED FOR MODIFICATION".


OPEN FOR EXTENSION --> Add new functionality by **extending** existing code.

CLOSED FOR MODIFICATION --> Avoid modifying existing working code for every                                                             new requirement.



# Open/Closed Principle (OCP)

> A class should be **open for extension but closed for modification**.

## ❌ Wrong - Violates OCP

```java
class Payment {

        void pay(String type) {
        
            if (type.equals("UPI")) {
                System.out.println("Pay using UPI");
            }
            
            if (type.equals("CARD")) {
                System.out.println("Pay using Card");
            }
            
        }
    }
```
    

Problem: Adding a new payment type requires modifying the existing `Payment` class.

## ✅ Correct - Follows OCP

```java
	interface Payment {
        void pay();
    }

    class UPIPayment implements Payment {
        public void pay() {
            System.out.println("Pay using UPI");
        }
    }

    class CardPayment implements Payment {
        public void pay() {
            System.out.println("Pay using Card");
        }
    }

    class CashPayment implements Payment {
        public void pay() {
            System.out.println("Pay using Cash");
        }
    }
```


Now new payment types can be added by creating new classes without modifying existing code.