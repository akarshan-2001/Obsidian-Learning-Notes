

## 1. What is a Webhook?

- A **Webhook is an HTTP callback mechanism** through which one application automatically notifies another application when a specific event occurs.
  
- Instead of continuously checking whether something has happened, an application sends an HTTP request to another application's predefined URL whenever an event occurs.
  
- Usually uses HTTP POST requests.
  
- Enables event-driven communication between applications.
  
- Eliminates the need for continuous polling.

### Example: Payment Gateway

Suppose a customer makes a payment using Razorpay.

1. Customer makes a payment.
2. Razorpay processes the payment.
3. Payment succeeds.
4. Razorpay automatically sends an HTTP POST request to our application's webhook URL.
5. Our Spring Boot application receives the notification.
6. Our application updates the payment status in the database.

### Spring Boot Example

```java
@RestController
@RequestMapping("/webhooks")
public class PaymentWebhookController {

    @PostMapping("/payment")
    public String handlePayment(
            @RequestBody String payload) {

        // Process payment notification

        return "Webhook received";
    }
}
```


-----------------


![[Pasted image 20261129002115.png]]


---------------


## How Webhooks work internally 

![[2026-11-29_00-24-29.png]]


-----------



# Webhook vs REST API

**Remember:**
- REST API → We ask another application for information.
- Webhook → Another application notifies us when something happens.

| REST API                                      | Webhook                                                                         |
| --------------------------------------------- | ------------------------------------------------------------------------------- |
| Client initiates the HTTP request.            | Event-producing application initiates the HTTP request.                         |
| request-response model.                       | event-driven notification model.                                                |
| Client requests data whenever needed.         | Application automatically sends notifications when an event occurs / completed. |
| Polling may be required to check for updates. | No continuous polling is required.                                              |
| Client controls when to make the request.     | Triggered automatically by a specific event.                                    |
| Used to fetch data or perform operations.     | Mainly used to notify other applications about events.                          |

## Payment Example

| REST API Approach                                                    | Webhook Approach                                                         |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Customer makes a payment.                                            | Customer makes a payment.                                                |
| Our application periodically calls Razorpay to check payment status. | Razorpay detects a payment success event.                                |
| Razorpay responds with the current payment status.                   | Razorpay sends an HTTP POST request to our Spring Boot webhook endpoint. |
| Our application updates the payment status.                          | Our application receives the event and updates the payment status.       |

## Key Points

- Both REST APIs and Webhooks commonly use HTTP.
- Webhooks typically use HTTP POST to deliver event notifications.
- Webhooks eliminate the need for continuous polling.
- Webhook endpoints can be implemented using `@PostMapping` in Spring Boot.
- Webhook processing should handle duplicate events using idempotency.


