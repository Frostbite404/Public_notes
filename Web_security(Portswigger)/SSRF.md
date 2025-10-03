**Server Side Request Forgery** 

Server-side request forgery is a web security vulnerability that allows an attacker to cause the server-side application to make requests to an unintended location.

![[Pasted image 20250831182238.png]]
In a typical SSRF attack, the attacker might cause the server to make a connection to internal-only services

## What is the impact of SSRF attack

#### 1. Unauthorized Actions or Access to Data

This is the most direct impact. The attacker can steal sensitive information.

- **In the vulnerable application itself:** Using our analogy, the "mailroom" is the application's own database. An attacker could trick the assistant into fetching everyone's usernames and passwords, personal data, or secret keys instead of just the public data it's supposed to show.
    
- **On other back-end systems:** This is where it gets dangerous. The company's internal network (behind the firewall) is supposed to be a "safe space." Many services there aren't designed to be exposed to the internet. The obedient assistant has access to all of them.
    
    - **Example:** The attacker tricks the application into making a request to `http://internal-database.local/company/employees/salaries.csv`. The database, seeing the request come from a "trusted" internal server (the application), happily sends the salary list back to the attacker.
        

#### 2. Arbitrary Command Execution

This is a more severe version. It's like tricking the office assistant not just to fetch a document, but to _execute a command_ in the mailroom.

- **How?** Some internal services have APIs (Application Programming Interfaces) that let you tell them what to do, not just ask for data.
    
- **Example:** An attacker finds an internal service that manages servers. They can trick the web application into sending a command _to that service_ saying: _"Hey, create a new admin user on this server for me"_ or _"Delete all the data on this server."_ The internal service trusts the request because it appears to come from the trusted application.
    

#### 3. Malicious Onward Attacks (The Most Insidious Part)

This is the trickiest consequence to deal with. The attack doesn't just hit your systems; it uses your reputation to attack others.

- **The Problem:** The outgoing request to the third party comes **from your company's servers**. To the outside world, it looks like **your company** is attacking someone.
    
- **Real-World Example:**
    
    1. An attacker finds an SSRF vulnerability in `your-company.com`.
        
    2. They trick your server into making a request to `http://bad-site.com/steal-data.php?secret=abc123`.
        
    3. The owner of `bad-site.com` sees this request in their logs. The request didn't come from the attacker's computer; it came from an IP address owned by **Your Company Inc.** It looks like _your company_ is trying to hack them or scan their website.
        
    4. This can damage your company's reputation and even lead to legal trouble if the victim decides to take action against who they think is the attacker (you!).
        

This is also used to attack cloud infrastructures (like AWS or Google Cloud). Attackers trick the application into asking the cloud's own internal metadata service for secret access keys. They then use those keys to take over the entire cloud account.


## Common SSRF attacks

SSRF attacks often exploit trust relationships to escalate an attack from the vulnerable application and perform unauthorized actions. These trust relationships might exist in relation to the server, or in relation to other back-end systems within the same organization.

### SSRF attacks against the server

In an SSRF attack against the server, the attacker causes the application to make an HTTP request back to the server that is hosting the application, via its loopback network interface. This typically involves supplying a URL with a hostname like `127.0.0.1` (a reserved IP address that points to the loopback adapter) or `localhost` (a commonly used name for the same adapter).

Why do applications behave in this way, and implicitly trust requests that come from the local machine? This can arise for various reasons:

- The access control check might be implemented in a different component that sits in front of the application server. When a connection is made back to the server, the check is bypassed.
- For disaster recovery purposes, the application might allow administrative access without logging in, to any user coming from the local machine. This provides a way for an administrator to recover the system if they lose their credentials. This assumes that only a fully trusted user would come directly from the server.
- The administrative interface might listen on a different port number to the main application, and might not be reachable directly by users.

These kind of trust relationships, where requests originating from the local machine are handled differently than ordinary requests, often make SSRF into a critical vulnerability.

### SSRF attacks against other back-end systems

In some cases, the application server is able to interact with back-end systems that are not directly reachable by users. These systems often have non-routable private IP addresses. The back-end systems are normally protected by the network topology, so they often have a weaker security posture. In many cases, internal back-end systems contain sensitive functionality that can be accessed without authentication by anyone who is able to interact with the systems.

## Circumventing common SSRF defenses

It is common to see applications containing SSRF behavior together with defenses aimed at preventing malicious exploitation. Often, these defenses can be circumvented.

Some applications block input containing hostnames like `127.0.0.1` and `localhost`, or sensitive URLs like `/admin`. In this situation, you can often circumvent the filter using the following techniques:

- Use an alternative IP representation of `127.0.0.1`, such as `2130706433`, `017700000001`, or `127.1`.
- Register your own domain name that resolves to `127.0.0.1`. You can use `spoofed.burpcollaborator.net` for this purpose.
- Obfuscate blocked strings using URL encoding or case variation.
- Provide a URL that you control, which redirects to the target URL. Try using different redirect codes, as well as different protocols for the target URL. For example, switching from an `http:` to `https:` URL during the redirect has been shown to bypass some anti-SSRF filters.

