

Session-based authentication is one of the traditional approaches used to maintain a user's authenticated state across multiple HTTP requests.

Let's understand how it works internally.

##### **1. What is a Session?**
A **session** is server-side information used to maintain a user's state across multiple requests.



When a user successfully logs in, the server:

1. Verifies the credentials.
    
2. Creates a session.
    
3. Generates a unique Session ID.
    
4. Stores the session information on the server.
    
5. Sends the Session ID to the client, usually through a cookie.


![[Pasted image 20261206183748.png]]


**Session expiration** :
- Sessions can expire after a configured period of inactivity.
- Users may need to log in again after expiration.

**Logout** :
- Server invalidates the session.
- The session ID can no longer identify an authenticated session.