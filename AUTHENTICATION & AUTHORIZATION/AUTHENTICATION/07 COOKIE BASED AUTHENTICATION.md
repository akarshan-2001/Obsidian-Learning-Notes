
## What is a Cookie?

A cookie is a small piece of data stored in the user's browser by a website.

The browser can automatically send matching cookies along with subsequent HTTP requests.

------


### **How does Cookie-Based Authentication work?**

![[Pasted image 20261206191135.png|565]]



-------



### **Cookie Attributes** :

```
Set-Cookie: JSESSIONID=ABC123; HttpOnly; Secure; SameSite=Lax; Max-Age=3600; Path=/
```

Cookie attributes as additional rules that tell the browser how a cookie should behave.

When the backend sends a cookie, it can attach these attributes to control its security, lifetime and usage.

For example:

```
Set-Cookie: JSESSIONID=ABC123; HttpOnly; Secure; SameSite=Lax; Max-Age=3600; Path=/
```







1. **HttpOnly** ->  **Prevent JavaScript access**

	Imagine an attacker injects malicious JavaScript into your website through an XSS vulnerability.
	
	Without HttpOnly, JavaScript might access cookies using:
	
	```
	document.cookie
	```
	
	With HttpOnly enabled, JavaScript cannot read that cookie


2.  **Secure – HTTPS only**

		Suppose your application supports HTTP and HTTPS.
		
		If a cookie has the Secure attribute:
			 -> Browser sends it only over HTTPS.
		     -> Browser does not send it over ordinary HTTP.
  
  
  
  3.  **SameSite – Cross-site request control**

		Suppose you are logged in to your banking application.
		
		You visit a malicious website in another tab. That website attempts to make a request to your banking application.
		
		The browser may automatically attach your banking cookie to certain cross-site requests.
		
		SameSite controls when cookies are sent in these situations.
		
		Three values:
		
		|Value|Meaning|
		|---|---|
		|Strict|Generally blocks cookies on cross-site requests|
		|Lax|Allows cookies on certain cross-site navigations|
		|None|Allows cross-site cookie sending; requires Secure|


4. **Max-Age – Cookie lifetime**
	   
		Set-Cookie: userId=101; Max-Age=3600
		
		The cookie expires after 3600 seconds (1 hour).
		
	
	
5. **Expires – Specific expiration date**
   
   Set-Cookie: userId=101; Expires=Wed, 09 Dec 2026 10:00:00 GMT

		The cookie expires at the specified date and time.
		
	
6. **Domain – Which domain can receive the cookie**
   
	Set-Cookie: userId=101; Domain=example.com
	
	This allows the cookie to be sent to the specified domain and its eligible subdomains.
	
	
7. **Path – Where the cookie applies**

	Set-Cookie: userId=101; Path=/admin
	
	The browser sends this cookie for matching paths under /admin, subject to other cookie rules.
	
	
	
	
	---
	