
## DNS (Domain Name System)

DNS converts a domain name into an IP address.

Think of it as the **phonebook of the internet**.

### Example:
1. You enter `www.google.com` in your browser.
2. DNS finds Google's IP address (e.g., `142.250.x.x`).
3. Your browser uses that IP address to connect to Google's server.
4. Google loads.

**In short:** DNS translates human-readable domain names into machine-readable IP addresses.







## A Record vs CNAME in DNS



### 1. A Record (Address Record)

An A Record maps a domain name directly to an IPv4 address.

Think of it as **mapping a website name to its server's IP address**.

Example:

`example.com → 192.168.1.10`

When someone visits `example.com`, DNS returns the IP address `192.168.1.10`.



### 2. CNAME (Canonical Name)

A CNAME record maps one domain name to another domain name.

Think of it as **an alias or nickname for another domain**.

Example:

`www.example.com → example.com`

DNS follows the CNAME to resolve the destination IP address.

### Key Differences

| A Record | CNAME |
|---|---|
| Points to an IP address | Points to another domain |
| Uses IPv4 address | Uses domain name |
| Example: `192.168.1.10` | Example: `example.com` |

**In short:**
- A Record = Domain → IP Address
- CNAME = Domain → Another Domain