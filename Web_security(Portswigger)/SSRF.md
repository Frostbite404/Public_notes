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


