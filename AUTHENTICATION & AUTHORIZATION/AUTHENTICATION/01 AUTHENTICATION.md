

To answer the question **WHO ARE YOU ?**

Authentication verifies the identity of a user.

Example:

- User enters email and password. **Login API:**   `POST /api/login`
    
- Backend verifies the credentials.
    
- If valid, the user is authenticated.
  


---------


## HTTP :

HTTP (Hypertext Transfer Protocol) is the communication protocol used between clients and servers.

HTTP is a **stateless protocol.**


## WHAT IS STATELESS : 

Stateless means the server does not automatically remember previous requests made by a client. Every HTTP request is treated as an independent request.

#### PROBLEM WITH STATELESS : 

![[2026-12-06_18-15-03.png|292]]




Two commonly used approaches to solve this issue with stateless are:

A.  [[02 SESSION BASED AUTHENTICATION]]
B. Token-based authentication (JWT)
	





----------



In the previous concept, we learned that the server creates a session and sends a Session ID to the browser.

But **how does the browser store and send that Session ID automatically?**

That's where **cookies** come in.  [[07 COOKIE BASED AUTHENTICATION]]


   --------
   

### B. Token-Based Authentication : 

