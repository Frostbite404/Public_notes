
# Web & HTTP Basics 

#### Web application architecture

***What "Web architecture"  means  ***

It’s the overall design of how a web application delivers content and services to users.
- **Mains Layers**
  1. Client layer(Front-End) 
     - Users browser or mobile app
     - presents the interface(HTML, CSS, JavaScript)
  2.  **Web Server / Application layer** 
	     - Web servers (Apache, ngnix, iis ) plus the application code(Node.js, Django, Java, PHP, etc.)
	     - Handling http Requests, processing buisness logic, generate dynamic response 
	3.    **Database / data layer** 
		   - Databases (Mysql, PostgresSQL, MongoDB, etc.)
		   - Stores and retrieve persistent data   
		4.  **Supporting components** 
			   - **API Layer**
			     - REST or GraphQL endpoints that the front end or third-party services consume.
    
					- Risks: Broken object-level authorization, insufficient rate limiting, insecure JWT handling.
				- **Load Balancers & Reverse Proxies**
				  - Distribute traffic and add TLS termination.
    
					- Risks: Improper header handling, outdated software.
				   

  ![[Pasted image 20250919162229.png]]

#### HTTP (HyperText Transfer Protocol)

**What is HTTP**
HTTP is the **application-layer protocol** that powers the web.  
It defines how a **client** (usually a browser or mobile app) and a **server** exchange data such as HTML pages, images, or JSON APIs.

- **Stateless**: Each request/response pair is independent.
    
- **Text-based**: You can read it easily in a proxy tool like Burp or ZAP.
    
- **Request–Response model**: The client sends a request; the server sends back a response.

#### HTTP / HTTPS Protocols

 **Methods **

| Method             | Purpose                          | Security Considerations                        |
| ------------------ | -------------------------------- | ---------------------------------------------- |
| **GET**            | Retrieve data                    | Params appear in URL → easily logged or cached |
| **POST**           | Submit/create data               | Safer for sensitive input (not in URL)         |
| **PUT / PATCH**    | Update resources                 | Check authorization carefully                  |
| **DELETE**         | Remove resources                 | Ensure strict access control                   |
| **HEAD / OPTIONS** | Metadata or capability discovery | Useful for recon if not restricted             |

**Status Codes**

- **1xx – Informational** (e.g., 101 Switching Protocols)
    
- **2xx – Success** (200 OK, 201 Created)
    
- **3xx – Redirection** (301 Moved Permanently, 302 Found)
    
- **4xx – Client Errors** (401 Unauthorized, 403 Forbidden, 404 Not Found)
    
- **5xx – Server Errors** (500 Internal Server Error, 502 Bad Gateway)

**Headers**

- **Request headers**: `Host`, `User-Agent`, `Cookie`, `Authorization`, `Referer`
    
- **Response headers**: `Set-Cookie`, `Content-Type`, `Cache-Control`
    
- **Security headers**:
    
    - `Strict-Transport-Security` (HSTS)
        
    - `X-Frame-Options` (Clickjacking protection)
        
    - `Content-Security-Policy` (XSS mitigation)
        
    - `X-Content-Type-Options: nosniff`

#### Cookies, Sessions & Token-Based Authentication

### **Cookies**

- Small key–value data stored by the browser.
    
- Used for sessions, preferences, tracking.
    
- Security flags:
    
    - `HttpOnly` – not accessible via JavaScript (mitigates XSS theft).
        
    - `Secure` – only over HTTPS.
        
    - `SameSite` – helps prevent CSRF.
        

### **Sessions**

- Server-side state for a logged-in user, identified by a **session ID** (often in a cookie).
    
- Risks: Session fixation, hijacking, weak entropy.
    

### **Token-Based Authentication**

- Instead of server-stored session, a **token (e.g., JWT)** is issued and validated on each request.
    
- Pros: Scales well for APIs and mobile.
    
- Risks: Token replay, improper validation, weak signing algorithm.

#### TLS / SSL Concepts

- **Purpose**: Encrypt traffic in transit and authenticate the server (and optionally the client).
    
- **How**:
    
    1. **Handshake** – Client and server agree on encryption algorithms and exchange keys.
        
    2. **Certificates** – Issued by a Certificate Authority (CA) to prove server identity.
        
    3. **Symmetric Encryption** – After handshake, fast symmetric keys secure the session.
        
- **Key Points for Testing**
    
    - Check certificate validity, expiration, and CA chain.
        
    - Identify weak ciphers or protocols (SSLv3, TLS 1.0/1.1).
        
    - Spot mixed content (HTTPS page loading HTTP resources).
        
    - Use tools: `openssl s_client`, `nmap --script ssl-enum-ciphers`, SSL Labs.

--- 

# Common Web Vulnerabilities 

#### 1. **Injection Attacks**

- **What**: Untrusted input is interpreted as a command or query.
    
- **Types**:
    
    - **SQL/NoSQL Injection** – manipulate database queries.
        
    - **Command/OS Injection** – execute system commands.
        
    - **LDAP/Template/Expression Injection** – abuse interpreters in other services.
        
- **Test Tips**: Send crafted payloads (`' OR '1'='1`, `; ls`) and observe responses or time delays.
    



#### 2. **Broken Authentication & Session Management**

- Weak login logic, predictable session IDs, or improper logout let attackers impersonate users.
    
- **Issues**: Brute-forceable credentials, session fixation/hijacking, missing multi-factor.
    
- **Test Tips**: Check for weak passwords, reuse of session IDs after logout, cookies without `HttpOnly`/`Secure`.
    



#### 3. **Broken Access Control / IDOR**

- Users can access data or actions outside their permissions (e.g., `/account?id=1234`).
    
- **Test Tips**: Change object IDs, tamper with roles, attempt vertical/horizontal privilege escalation.
    



#### 4. **Cross-Site Scripting (XSS)**

- Injecting malicious JavaScript into a page viewed by others.
    
- **Types**: Reflected, Stored, DOM-based.
    
- **Impact**: Cookie theft, session hijacking, phishing.
    
- **Test Tips**: Insert `<script>alert(1)</script>` or payloads that bypass filters.
    



#### 5. **Cross-Site Request Forgery (CSRF)**

- Tricking a user’s browser to perform actions while authenticated.
    
- **Test Tips**: Look for state-changing requests without CSRF tokens or SameSite cookie protection.
    



#### 6. **Security Misconfiguration**

- Default credentials, unnecessary services, verbose errors, directory listing, outdated software.
    
- **Test Tips**: Banner grabbing, directory scanning, reviewing error messages.
    



#### 7. **Sensitive Data Exposure**

- Insecure storage or transmission of passwords, keys, personal data.
    
- **Test Tips**: Check if data travels over plain HTTP, inspect source code/backups for secrets.
    



#### 8. **XML External Entities (XXE)**

- XML parsers process external entities and can read files or cause SSRF.
    
- **Test Tips**: Supply a malicious XML payload with `<!ENTITY>` to test parser behavior.
    



#### 9. **Server-Side Request Forgery (SSRF)**

- Application makes HTTP requests to attacker-controlled URLs.
    
- **Impact**: Access internal services, metadata endpoints.
    
- **Test Tips**: Provide internal IPs (`http://169.254.169.254`) or file:// URLs in user input.
    



#### 10. **Insecure Deserialization**

- Untrusted serialized data leads to remote code execution or privilege escalation.
    
- **Test Tips**: Modify serialized objects or tamper with base64-encoded data and watch for errors.
    



#### 11. **API-Specific Issues**

- Lack of rate limiting, excessive data exposure, weak authentication.
    
- **Test Tips**: Fuzz endpoints, over-fetch data, test for mass assignment.
--- 

# Recon & Enumeration

### 1. Reconnaissance Phases

#### a. **Passive Recon**

- Gather information **without touching the target directly**.
    
- Sources:
    
    - WHOIS, DNS records, certificate transparency logs
        
    - Public repos (GitHub, GitLab), job postings, social media
        
    - Search engines (Google dorking)
        
- Purpose: Build a target profile while staying stealthy.
    

#### b. **Active Recon**

- Directly interact with the target’s infrastructure.
    
- Examples: Port scanning, subdomain brute-forcing, HTTP header analysis.
    
- Purpose: Map live hosts, services, and endpoints.

### 2. Key Enumeration Tasks

| Task                               | What to Find                              | Typical Tools                                   |
| ---------------------------------- | ----------------------------------------- | ----------------------------------------------- |
| **DNS & Subdomains**               | A, MX, TXT records; hidden subdomains     | `dig`, `nslookup`, `amass`, `subfinder`         |
| **Technology Fingerprinting**      | Web server, frameworks, language versions | Wappalyzer, `whatweb`, `nmap -sV`               |
| **Directory & File Discovery**     | Hidden paths, admin panels, backups       | `dirb`, `gobuster`, `feroxbuster`               |
| **Virtual Hosts**                  | Alternate sites on same IP                | `ffuf`, `vhost` brute forcing                   |
| **Parameter & Endpoint Discovery** | GET/POST parameters, API endpoints        | Burp Suite spider, `ParamSpider`, `waybackurls` |
| **Service Enumeration**            | Open ports, services, versions            | `nmap`, `masscan`                               |
| **Third-Party Integrations**       | Analytics IDs, CDN details, API keys      | Source-code review, response headers            |

### 3. What to Record

- Full list of subdomains and IPs
    
- Open ports and running services
    
- Technology stack (server type, framework, language)
    
- Discovered directories/endpoints with HTTP response codes
    
- Potential sensitive files (backups, config files, `.git/` folders)

### 4. Security Testing Angle

- Recon results guide your next steps:
    
    - **Unpatched services** → version-specific exploits.
        
    - **Admin panels** → brute force or authentication testing.
        
    - **Hidden parameters** → injection/XSS tests.
        
- A thorough recon can reveal _low-hanging fruit_ like exposed secrets or forgotten test servers.
    

---

# Authentication & Autrhorization 

Authentication verifies **who you are**.  
Authorization decides **what you can do**.  
Weaknesses in either can lead to account compromise or privilege escalation.
### 1. **Authentication Fundamentals**

**Types**

- **Password-based**: Username/password, with or without multi-factor.
    
- **Token-based**: JWT, OAuth2, API keys.
    
- **Certificate-based**: Client TLS certificates.
    
- **Biometric / Single Sign-On (SSO)**: e.g., SAML, OpenID Connect.
    

**Common Flaws**

|Issue|Example Impact|
|---|---|
|Weak password policy|Easy brute force or credential stuffing|
|No account lockout|Unlimited guessing|
|Insecure password recovery|Bypass via weak “forgot password” questions|
|Session fixation|Attacker forces victim to use known session ID|
|Reuse of session tokens|Hijack after logout|

### 2. **Authorization Fundamentals**

**Models**

- **Role-Based Access Control (RBAC)**: Permissions tied to roles (admin, user).
    
- **Attribute/Policy-Based**: Conditions such as location or time.
    
- **Discretionary (DAC)** / **Mandatory (MAC)**: Less common but important in enterprise apps.
    

**Common Flaws**

|Issue|Example|
|---|---|
|**Broken Access Control / IDOR**|Changing `/profile?user=123` to `124` reveals another user’s data.|
|Vertical privilege escalation|Normal user gains admin rights.|
|Horizontal privilege escalation|One user views/edits another user’s records.|
|Missing server-side checks|Relying only on hidden fields or client-side code for access rules.|

### 3. **Best Practices / Mitigations**

- Strong password policies + multi-factor authentication (MFA).
    
- Secure session management: regenerate IDs on login, set short lifetimes, use `Secure`/`HttpOnly` cookies.
    
- Enforce least privilege: every action checked server-side.
    
- Centralized authorization logic (avoid scattered “if admin” checks).
    
- Log and monitor failed login and privilege-escalation attempts.


---

# Client-Side Security

Client-side security protects the **browser environment** where the user’s code and data live.  
Because attackers can manipulate everything running in their own browser, defences must assume **zero trust** on the client.

### 1. Key Concepts

**a. Same-Origin Policy (SOP)**

- **Purpose:** Stops one website from reading/modifying data of another origin (scheme + host + port).
    
- **Importance:** Forms the foundation of browser security.
    
- **Weaknesses:** Misconfigured CORS can deliberately relax SOP and expose data.
    

**b. Cross-Origin Resource Sharing (CORS)**

- Mechanism to allow controlled cross-domain requests.
    
- **Risk:** Wildcard (`Access-Control-Allow-Origin: *`) with credentials can leak sensitive data.
    
- **Test Tip:** Check headers; try cross-domain fetch requests to confirm restrictions.
    

**c. Content Security Policy (CSP)**

- HTTP header (`Content-Security-Policy`) that restricts what scripts, styles, or frames can load.
    
- Helps mitigate XSS by disallowing inline scripts or unknown sources.
    
- **Test Tip:** Look for absence or overly permissive policies (e.g., `unsafe-inline`).

### 2. Common Client-Side Vulnerabilities

| Vulnerability                  | Description                                                                            | Example Impact                            |
| ------------------------------ | -------------------------------------------------------------------------------------- | ----------------------------------------- |
| **Cross-Site Scripting (XSS)** | Inject malicious JavaScript into pages viewed by others.                               | Session hijacking, keylogging, defacement |
| **Clickjacking (UI Redress)**  | Trick user into clicking hidden elements inside an invisible iframe.                   | Unauthorized actions, e.g., “Like” fraud  |
| **DOM-based Attacks**          | Manipulate client-side scripts or the DOM to change behavior.                          | Execute JS without touching the server    |
| **Client-Side Storage Risks**  | Sensitive data in `localStorage`, `sessionStorage`, or IndexedDB can be stolen by XSS. | Theft of tokens or credentials            |
| **Mixed Content**              | HTTPS page loads HTTP resources.                                                       | Downgrade attacks, eavesdropping          |

### 3. Security Headers to Check

- `Content-Security-Policy` (CSP)
    
- `X-Frame-Options` or `Frame-Options` (mitigates clickjacking)
    
- `X-Content-Type-Options: nosniff`
    
- `Referrer-Policy`
    
- `Strict-Transport-Security` (HSTS)

---

# Testing Methodology 

## OWASP Top 10

The **OWASP Top 10** is a community-driven list of the **most critical web application security risks**.  
The current edition (2021) groups issues into broad risk categories to help organizations prioritize testing and remediation.

| ID                                                      | Risk                                                                           |
| ------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **A01:2021 – Broken Access Control**                    | Users can act outside intended permissions (e.g., IDOR, privilege escalation). |
| **A02:2021 – Cryptographic Failures**                   | Weak or missing encryption, exposure of sensitive data in transit or at rest.  |
| **A03:2021 – Injection**                                | SQL, NoSQL, OS command, or other interpreter injections.                       |
| **A04:2021 – Insecure Design**                          | Flaws in logic/architecture (e.g., lack of threat modeling).                   |
| **A05:2021 – Security Misconfiguration**                | Default creds, unnecessary services, verbose error messages.                   |
| **A06:2021 – Vulnerable & Outdated Components**         | Unpatched frameworks, libraries, or servers.                                   |
| **A07:2021 – Identification & Authentication Failures** | Weak login/session handling, brute-forceable credentials.                      |
| **A08:2021 – Software & Data Integrity Failures**       | Insecure deserialization, CI/CD pipeline risks, untrusted code updates.        |
| **A09:2021 – Security Logging & Monitoring Failures**   | Inadequate logs or alerting, delayed breach detection.                         |
| **A10:2021 – Server-Side Request Forgery (SSRF)**       | Application makes unauthorized internal or external requests.                  |

## OWASP Testing Guide (OTG)

The **OWASP Web Security Testing Guide (WSTG)** is a detailed **manual for performing web penetration tests**.

### Key Features

- **Phased Approach**: From information gathering to business-logic testing.
    
- **Over 80 individual test cases**, each with objective, tools, and detailed steps.
    
- **Living document**: Updated regularly to reflect new attack techniques.
    

### Structure (Main Sections)

1. **Information Gathering (WSTG-INFO)**
    
    - E.g., Fingerprinting web servers, identifying application entry points.
        
2. **Configuration & Deployment Management (WSTG-CONFIG)**
    
    - Checking default files, misconfigured HTTP headers.
        
3. **Identity Management Testing (WSTG-IDM)**
    
    - User account provisioning, password policy enforcement.
        
4. **Authentication Testing (WSTG-AUTH)**
    
    - Brute force, bypasses, session management flaws.
        
5. **Authorization Testing (WSTG-AUTHZ)**
    
    - Vertical/horizontal privilege escalation.
        
6. **Session Management Testing (WSTG-SESS)**
    
    - Cookie attributes, session fixation.
        
7. **Input Validation Testing (WSTG-INPV)**
    
    - SQLi, XSS, command injection.
        
8. **Testing for Error Handling (WSTG-ERR)**
    
    - Verbose stack traces, information leakage.
        
9. **Testing for Weak Cryptography (WSTG-CRYP)**
    
    - SSL/TLS issues, improper key management.
        
10. **Business Logic Testing (WSTG-BUSL)**
    
    - Flaws unique to application workflows.
        
11. **Client-Side Testing (WSTG-CLNT)**
    
    - CORS misconfig, DOM XSS, clickjacking.

---

# Manual Testing vs Automated testing 

### Automated Scanning

**What It Is**  
Using software to automatically crawl and probe the application for known vulnerability patterns.

**Examples of Tools**

- **Dynamic**: Burp Suite Scanner, OWASP ZAP, Nikto, Acunetix
    
- **Static/Dependency**: Snyk, npm audit, pip-audit
    
- **Infrastructure**: Nmap NSE scripts, Nessus
    

**Strengths**

- **Speed & Coverage**: Quickly tests hundreds of endpoints.
    
- **Consistency**: Same rules each run → repeatable.
    
- **Good for Baselines**: Detects common issues (XSS, outdated components).
    

**Limitations**

- **False Positives / Negatives**: Tools may miss context or misinterpret responses.
    
- **Business Logic Gaps**: Can’t understand complex workflows or abuse cases.
    
- **Authentication & State**: Struggles with multi-step logins, CSRF tokens, or dynamic content.


### Manual Testing

**What It Is**  
Hands-on investigation by a skilled tester who thinks like an attacker.

**Typical Activities**

- Crafting custom payloads for SQLi, XSS, SSRF, etc.
    
- Testing multi-step processes (shopping cart, payment flows).
    
- Verifying and exploiting scanner findings.
    
- Analyzing source code or API logic when available.
    

**Strengths**

- **Context Awareness**: Understands business logic and user roles.
    
- **Exploitation & Proof-of-Concept**: Can safely confirm real-world impact.
    
- **Adaptability**: Handles custom protocols, complex authentication, chained vulnerabilities.
    

**Limitations**

- **Time & Effort**: Slower than automated scans.
    
- **Requires Skill**: Needs experienced testers to avoid gaps.


---

# Common Tools for Web application testing 

## Reconnaissance & Discovery

Tools to map the target and uncover hidden assets.

|Tool|Purpose|
|---|---|
|**Amass / Subfinder**|Automated subdomain enumeration using DNS, certificate transparency, APIs.|
|**Masscan**|Ultra-fast port scanner for large IP ranges.|
|**WhatWeb / Wappalyzer CLI**|Fingerprint frameworks, CMSs, server technologies.|
|**theHarvester**|Gather emails, subdomains, IPs from public sources.|
|**Aquatone / EyeWitness**|Take screenshots of discovered hosts for quick visual review.|


## Web Application Analysis

Beyond Burp Suite and ZAP, these help dig into app logic and APIs.

|Tool|Purpose|
|---|---|
|**Postman / Insomnia**|Manual API testing and fuzzing.|
|**GraphQL Voyager / InQL**|Enumerate GraphQL schemas and test queries.|
|**wfuzz / ffuf / gobuster / dirsearch**|Brute-force directories, files, or parameters.|
|**Arjun**|Parameter discovery for GET/POST endpoints.|
|**XSStrike**|Advanced XSS detection and exploitation.|
|**SQLMap**|Automated detection and exploitation of SQL injection.|


## Authentication & Authorization Testing

Specialized utilities for login, token, and session checks.

|Tool|Purpose|
|---|---|
|**jwt_tool / jwt-cracker**|Inspect and tamper with JSON Web Tokens.|
|**Hashcat / John the Ripper**|Password hash cracking when legal and in-scope.|
|**Hydra / Medusa**|Credential brute forcing on web forms or services.|

## Server & Infrastructure

Useful for testing configurations and SSL/TLS.

| Tool                        | Purpose                                                           |
| --------------------------- | ----------------------------------------------------------------- |
| **SSLyze / testssl.sh**     | Assess TLS/SSL configuration and cipher strength.                 |
| **Nikto** (already covered) | Quick scan for web server misconfigurations.                      |
| **OpenVAS / Greenbone**     | Broad vulnerability scanning across networks and hosts.           |
| **Metasploit Framework**    | Exploitation and post-exploitation for confirmed vulnerabilities. |

## Client-Side & Browser

Focus on front-end and user interaction.

| Tool                                      | Purpose                                           |
| ----------------------------------------- | ------------------------------------------------- |
| **BeEF (Browser Exploitation Framework)** | Demonstrate browser-based attacks and XSS impact. |
| **DOM Invader (Burp extension)**          | Detect client-side injection issues.              |
| **Csrf-Tester**                           | Create and verify CSRF proofs of concept.         |


## Miscellaneous / Automation

For workflow, scripting, and CI/CD integration.

| Tool         | Purpose                                                       |
| ------------ | ------------------------------------------------------------- |
| **Nuclei**   | YAML-based fast vulnerability scanning with custom templates. |
| **Faraday**  | Collaborative penetration testing and reporting platform.     |
| **Recon-ng** | Modular framework for automated reconnaissance.               |

---

# Reporting 

### Report Structure

Typical sections:

1. **Executive Summary** – High-level overview for non-technical stakeholders.
    
    - Engagement scope, timeline, and methodology.
        
    - Overall risk posture (e.g., “High,” “Moderate”).
        
2. **Technical Findings** – Detailed vulnerability list.
    
    - For each finding: description, risk rating, proof-of-concept, and remediation advice.
        
3. **Supporting Evidence** – Screenshots, logs, tool outputs.
    
4. **Appendices** – Glossary, CVSS scoring details, or raw scan data.
    


### Risk Rating with CVSS

**CVSS (Common Vulnerability Scoring System)** is an industry standard to quantify severity.

| Metric            | Purpose                                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Base**          | Intrinsic qualities: attack vector, complexity, privileges required, user interaction, impact on confidentiality/integrity/availability. |
| **Temporal**      | Exploit maturity, remediation level, report confidence.                                                                                  |
| **Environmental** | Custom factors (business criticality, compensating controls).                                                                            |

**Scoring Scale (CVSS v3.1)**

- 0.0 – **None**
    
- 0.1–3.9 – **Low**
    
- 4.0–6.9 – **Medium**
    
- 7.0–8.9 – **High**
    
- 9.0–10.0 – **Critical**

### Proof-of-Concept (PoC)

A PoC demonstrates the vulnerability in a controlled, reproducible way.

- **Purpose:** Prove the flaw is real without harming production.
    
- **Components:**
    
    - Step-by-step reproduction instructions.
        
    - Sample requests (e.g., HTTP payloads).
        
    - Screenshots or short terminal output.