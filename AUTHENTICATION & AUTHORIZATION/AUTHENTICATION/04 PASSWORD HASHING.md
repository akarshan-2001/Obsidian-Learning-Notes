
## **What is password hashing?**

Password hashing is the process of converting a plain-text password into a fixed-length, irreversible hash value before storing it in the database.


### What is BCrypt ? 

Unlike fast general-purpose hashes (like SHA-256) or reversible encryption, bcrypt is intentionally slow and one-way. When a user logs in, the system hashes their entered password and compares it to the stored hash rather than decrypting it.


#### **Important BCrypt concepts**

Three things you should understand:

1. **Salt:** A random value added during hashing. It ensures that the same password produces different hashes.
    
2. **Work factor (strength):** Controls how computationally expensive hashing is. A higher strength takes more time.
    
3. **One-way hashing:** You cannot decrypt a BCrypt hash to retrieve the original password.

![[Pasted image 20261206194548.png]]


![[Pasted image 20261206194621.png]]


![[Pasted image 20261206195416.png]]