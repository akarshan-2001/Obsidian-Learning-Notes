

THERE SHOULD NEVER BE MORE THAN ONE SINGLE REASON FOR A CLASS TO CHANGE




A class should solve only : 
			
			A Focused single functionality

			Address a specific concern



## ❌ Wrong

```java
class UserService {
    void saveUser() {
        // Save user
    }

    void sendEmail() {
        // Send email
    }
}
```

## ✅ Correct

```java
class UserService {
    void saveUser() {
        // Save user
    }
}

class EmailService {
    void sendEmail() {
        // Send email
    }
}
```