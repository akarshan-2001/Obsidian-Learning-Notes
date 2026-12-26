
Apache Kafka is a distributed event streaming platform that enables services to communicate asynchronously through events.




----------------------------------------------
## Traditional API Approach

Traditional API communication allows two services to communicate directly using HTTP/REST APIs.

### How it works?
1. Service A sends an API request to Service B.
2. Service B processes the request.
3. Service B sends a response.
4. Service A waits until it receives the response.

### Example
In an e-commerce application:
- Order Service calls Payment Service.
- Payment Service processes the payment.
- Order Service waits for the payment response.

### Limitations
- Tight coupling between services.
- Service A depends on Service B's availability.
- Increased waiting time.
- Difficult to handle high volumes of requests.

**In short:** Traditional API communication is usually synchronous, where one service directly calls another and waits for its response.

----------------------------------------------





# Why Do We Need Streaming Platforms 
### like KAFKA & RabbitMQ ?



### 1. What is the Problem with Traditional API Communication?

In traditional API communication, one service directly calls another service using HTTP/REST APIs.

Example:
- Order Service calls Payment Service.
- Payment Service processes the payment.
- Order Service waits for the response.

### Limitations of API Approach

1. **Tight Coupling:** Services depend directly on each other.
2. **Availability:** If the receiving service is down, the API call may fail.
3. **Performance:** The calling service must wait for the response.
4. **Scalability:** Handling a large number of simultaneous requests becomes challenging.
5. **Data Loss:** If a service is unavailable and events aren't stored or retried, messages can be lost.

### 2. Why Do We Need Kafka?

Apache Kafka is a distributed event streaming platform that enables services to communicate asynchronously through events.

Instead of directly calling another service, the producer publishes an event to Kafka. The consumer processes it independently.

### Example: E-commerce Application

When a customer places an order:

1. Order Service publishes an `OrderPlaced` event to Kafka.
2. Payment Service consumes the event and processes payment.
3. Notification Service consumes the same event and sends an email.
4. Inventory Service consumes the event and updates stock.

```text
                 Order Service  - - - - - - - - - - (producer)
                       |
                       v
                 Apache Kafka
                  /    |    \
                 /     |     \
                v      v      v
           Payment  Notification Inventory. - - - - - (consumers)
           Service    Service    Service
```


----------------------------------------------




![[Pasted image 20261120003859.png]]



# Apache Kafka – Architecture and Working

## 1.  Kafka Architecture

### Main Components

1. **Producer:** Sends messages (events) to Kafka.
2. **Consumer:** Reads messages from Kafka.
3. **Topic:** A logical category where messages are stored.
4. **Partition:** Divides a topic into smaller parts for parallel processing.
5. **Broker:** A Kafka server that stores messages and serves producers and consumers.
6. **Cluster:** A group of Kafka brokers working together.
7. **Consumer Group:** A group of consumers that share the work of reading messages.
8. **Zookeeper / KRaft:** Manages Kafka cluster metadata and coordination. Modern Kafka uses KRaft; older deployments used ZooKeeper.

## 3. How Kafka Works

Example: E-commerce application

When a customer places an order:

1. Order Service acts as the **Producer**.
2. It publishes an `OrderPlaced` event to the `orders` topic.
3. Kafka stores the event in one of the topic's partitions.
4. Payment Service acts as a **Consumer** and reads the event.
5. Notification Service can also read the same event independently.
6. Each service processes the event according to its business logic.

## 4. Architecture Diagram

![[Pasted image 20261120003405.png]]


## 5. Important Concepts

- **Replication:** Maintains copies of partitions across brokers for fault tolerance.
- **Retention:** Controls how long Kafka keeps messages.
- **Acknowledgment (ACK):** Confirms that a message was successfully written according to the configured acknowledgment level.

## 6. Advantages

- Asynchronous communication.
- Loose coupling between services.
- High throughput.
- Scalability through partitions and consumer groups.
- Fault tolerance through replication.
- Ability to replay stored events.

## 7. Traditional API vs Kafka

| Traditional REST API | Kafka |
|---|---|
| Usually synchronous | Usually asynchronous |
| Direct service communication | Communication through events |
| Caller waits for response | Producer need not wait for consumer |
| Tighter service dependency | Loose coupling |
| Request-response model | Event-driven model |
