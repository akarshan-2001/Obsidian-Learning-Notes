

## What is an API Gateway?

- An API Gateway is a single entry point through which clients access multiple backend services in a microservices architecture.
  
- It acts as an intermediary between clients and microservices.
  
- It forwards incoming requests to the appropriate backend service based on routing rules.

---------

## How does API Gateway work?

## Example

Consider an e-commerce application with multiple microservices:

- User Service
- Product Service
- Order Service
- Payment Service
  
  ![[Pasted image 20261129010953.png]]

Instead of frontend directly communicating with each microservice, all requests go through the API Gateway.

Example routing:

| Incoming Request | Destination |
|---|---|
| `/api/users/**` | User Service |
| `/api/products/**` | Product Service |
| `/api/orders/**` | Order Service |
| `/api/payments/**` | Payment Service |



------



## Responsibilities of API Gateway

![[Pasted image 20261129010805.png]]



------


## Implementing API Gateway in Spring Boot 
## (Spring Cloud Gateway) : 

- **Spring Cloud Gateway** is commonly used to implement API Gateway in Spring Boot applications.
- Routing rules can be configured using application.yml or Java configuration.
- It supports routing, filters, security integration and other gateway features.



------

## API Gateway vs Load Balancer

| API Gateway | Load Balancer |
|---|---|
| Acts as an entry point for multiple backend services. | Distributes traffic across multiple instances of a service. |
| Handles routing based on paths, headers and other conditions. | Primarily distributes incoming traffic. |
| Can handle authentication, rate limiting and filters. | Primarily focuses on traffic distribution and availability. |


------

## Key Interview Points

- API Gateway is a single entry point for microservices.
- It acts as an intermediary between clients and backend services.
- It reduces direct communication between frontend and individual microservices.
- Spring Cloud Gateway is commonly used in Spring Boot applications.
- API Gateway does not replace service discovery or load balancing.
- It can become a single point of failure if not deployed with high availability.
