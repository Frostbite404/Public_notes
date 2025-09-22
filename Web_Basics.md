# Important Web Concepts

### Web Server
A ****web server**** refers to both the hardware and software responsible for storing and delivering website data. It acts as the central system that hosts website files and responds to requests made by browsers.
#### Now, let’s get to know how servers respond.

- ***Receiving the Request***: The server receives the HTTP request from your browser.
- ***Processing***: It processes the request, fetches the right web page, or performs any necessary actions (like checking the latest deals).
- ***Response***: The server then sends the correct HTML files back to your browser. Think of this as the server handing over the pizza menu to you.

#### URL Parsing 

A URL (Uniform Resource Locator) is the address used to access resources on the web, such as websites, images, or files. Your browser breaks down the URL (`www.pizzayum.com`) into components:

- ***Protocol***: `https://` or `http://`
- ***Domain***: `pizzayum.com`
- ***Path***: `/menu` (optional part)
- ***Query parameters***: `?id=123` (optional)



#### DNS Lookup
The DNS translates the human-friendly domain name (`www.pizzayum.com`) into an IP address (for example, `192.0.2.1`), which tells your browser the exact location of the server. Without DNS, you would need to remember and type in numeric IP addresses instead of domain names. Once the browser gets the IP address, it’s ready to connect to the server and continue the process.


### Web Protocols: Communication between browser and server

Now that we know the request is sent, we need to understand the protocols that make all this communication possible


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

#### ***TCP/IP (Transmission Control Protocol/Internet Protocol)***

HTTP runs on top of TCP, which is the protocol that ensures data is correctly sent and received over the internet. It ensures that all the data you request from a website is correctly reassembled and delivered to you.
 We will discuss tcp/ip in detail further 

#### ***TLS/SSL (Transport Layer Security/Secure Sockets Layer)***

When using ***HTTPS***, TLS/SSL ensures that the data exchanged between the browser and server is encrypted, protecting you from hackers trying to intercept your data.
we will discuss this further 

---

# TCP/IP

The TCP/IP model is a framework that is used to model the communication in a network. It is mainly a collection of network protocols and organization of these protocols in different layers for modeling the network.

- It has four layers, Application, Transport, Network/Internet and Network Access.
- - While the OSI Model has seven layers, the 4 layer TCP/IP model is simpler and commonly used in today’s Internet and networking systems.

#### Role of TCP/IP
One of its main goals is to make sure that the data sent by the sender arrives safely and correctly at the receiver’s end. To do this, the data is broken down into smaller parts called packets before being sent. These packets travel separately and are reassembled in the correct order when they reach the destination.

### Layers of TCP/IP
#### 1. Application Layer

The Application Layer is the top layer of the TCP/IP model and the one closest to the user. This is where all the apps you use like web browsers, email clients, or file sharing tools connect to the network.

- It acts like a bridge between your software (like Chrome, Gmail, or WhatsApp) and the lower layers of the network that actually send and receive data.
- It supports different protocols like HTTP (for websites), FTP (for file transfers), SMTP (for emails), and DNS (for finding website addresses).
- It also manages things like data formatting, so both sender and receiver understand the data, encryption to keep data safe, and session management to keep track of ongoing connections.

#### 2. Transport Layer

The Transport Layer is responsible for making sure that data is sent reliably and in the correct order between devices. It checks that the data you send like a message, file, or video arrives safely and completely.

- ****This layer uses two main protocols:**** TCP and UDP, depending on whether the communication needs to be reliable or faster.
- TCP is used when data must be correct and complete, like when loading a web page or downloading a file.
- It checks for errors, resends missing pieces, and keeps everything in order. On the other hand, UDP (User Datagram Protocol) is faster but doesn’t guarantee delivery useful for things like live video or online games where speed matters more than perfect accuracy.

#### 3. Internet Layer

The Internet Layer is used for finding the best path for data to travel across different networks so it can reach the right destination. It works like a traffic controller, helping data packets move from one network to another until they reach the correct device.

- This layer uses the Internet Protocol (IP) to give every device a unique IP address, which helps identify where data should go.
- The main job of this layer is routing deciding the best way for data to travel.
- It also takes care of packet forwarding (moving data from one point to another), fragmentation (breaking large data into smaller parts), and addressing.

#### 4. Network Access Layer

The Network Access Layer is the bottom layer of the TCP/IP model. It deals with the actual physical connection between devices on the same local network like computers connected by cables or communicating through Wi-Fi.

- This layer makes sure that data can travel over the hardware, such as wires, switches, or wireless signals.
- It also handles important tasks like using MAC addresses to identify devices, creating frames (the format used to send data over the physical link), and checking for basic errors during transmission.

### Working Of TCP/IP Model

![[Pasted image 20250920183641.png]]

#### When Sending Data (From Sender to Receiver)

- ***Application Layer***: Prepares user data using protocols like HTTP, FTP, or SMTP.
- ***Transport Layer (TCP/UDP)***: Breaks data into segments and ensures reliable (TCP) or fast (UDP) delivery.
- ***Internet Layer (IP)***: Adds IP addresses and decides the best route for each packet.
- ***Link Layer (Network Access Layer)***: Converts packets into frames and sends them over the physical network.

#### When Receiving Data (At the Destination)

- ***Link Layer***: Receives bits from the network and rebuilds frames to pass to the next layer.
- ***Internet Layer***: Checks the IP address, removes the IP header, and forwards data to the Transport Layer.
- ***Transport Layer***: Reassembles segments, checks for errors, and ensures data is complete.
- ***Application Layer***: Delivers the final data to the correct application (e.g., displays a web page in the browser).

###  Why TCP/IP is used over OSI Model

| Reason                              | Explanation                                                                                                               |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| ***Simpler Structure***             | TCP/IP has only 4 layers, compared to 7 in OSI, making it easier to implement and understand in real systems.             |
| **Protocol-Driven Design***         | TCP/IP was designed based on working protocols, while the OSI model is more of a theoretical framework.                   |
| **Flexibility and Robustness***     | TCP/IP adapts well to different hardware and networks and includes error handling, routing, and congestion control.       |
| **Open Standard***                  | TCP/IP is open, free to use, and not controlled by any single organization, helping it gain universal acceptance.         |
| **Actual Use vs Conceptual Model*** | The OSI model is great for education and design principles, but TCP/IP is the one actually used in real-world networking. |

### Advantages of TCP/IP Model

- ***Interoperability*** : The TCP/IP model allows different types of computers and networks to communicate with each other, promoting compatibility and cooperation among diverse systems.
- ***Scalability*** : TCP/IP is highly scalable, making it suitable for both small and large networks, from local area networks (LANs) to wide area networks (WANs) like the internet.
- ***Standardization*** : It is based on open standards and protocols, ensuring that different devices and software can work together without compatibility issues.
- ***Flexibility*** : The model supports various routing protocols, data types, and communication methods, making it adaptable to different networking needs.
- ***Reliability*** : TCP/IP includes error-checking and retransmission features that ensure reliable data transfer, even over long distances and through various network conditions.

### Disadvantages of TCP/IP Model

- ***Security Concerns*** : TCP/IP was not originally designed with security in mind. While there are now many security protocols available (such as SSL/TLS), they have been added on top of the basic TCP/IP model, which can lead to vulnerabilities.
- ***Inefficiency for Small Networks*** : For very small networks, the overhead and complexity of the TCP/IP model may be unnecessary and inefficient compared to simpler networking protocols.
- ***Limited by Address Space*** : Although IPv6 addresses this issue, the older IPv4 system has a limited address space, which can lead to issues with address exhaustion in larger networks.
- ***Data Overhead*** : TCP the transport protocol, includes a significant amount of overhead to ensure reliable transmission

---

# What is SSL/TLS Handshake

The network is important for office, home, and business networks. The problem is at the utmost places wireless communication is used or we can say the wireless network is used which is effortlessly hackable and the router can be freely exploited if not secured rightly. So there's a need for security in the network. To fulfill this need we can use security protocols or cryptographic protocols to deliver authentication and data security.

###  What is Secure Socket Layer(SSL)?
It provides protection to the data that are aligned between the web browser and server. SSL encrypts the link between a web server and a browser which ensures that all data passed between them stay private and separate from attack.

#### Secure Socket Layer Protocols:

- SSL record protocol
- Handshake protocol
- Change-cipher spec protocol
- Alert protocol

### Transport Layer Securities (TLS)

Transport Layer Securities (TLS) are aimed to give security at the transport layer. TLS was concluded from a security protocol called Secure Socket Layer (SSL). TLS ensures that no third affair may overhear or tampers with any communication.

#### When Does a TLS Handshake Occur?

In the startup of a protected relationship between a customer (such as an internet browser) and an expert organization (like a website), there is a TLS handshake. A secret exchange of greetings is like a handshake between two people, but in this case, it is where they agree on what information they want to keep safe before sharing anything. This process involves agreeing on ECMs through which they will communicate safely through the division of pairs while confirming identity integrity Through the use of encryption keys. The action of ensuring privacy besides safety measures for information being conveyed is also very significant.

#### What Happens During a TLS Handshake?

A secure connection is established by the client and server during TLS handshake. Here are the main steps :

***C​lientHello : ​***This is where the client begins its handshake with a "hello" message sent to a server which includes supported encryption methods as well as other parameters.

***ServerHello :*** In response, the server also sends its own hello message selecting an encryption method before sending over its digital certificate for authentication.

***Key Exchange :*** In this step, both client and server agree on a shared symmetric key that will be used for client data encryption/decryption during their session. It may involve Diffie-Hellman key exchange or other ways.

​***Authentication :*** To prove its identity, the server presents a digital certificate. Then, it is up to the client to verify if such certificate is from a trusted source.

***Session*** Key Generation :Both sides are able to use these exchanged keys in order to generate session keys that will be used for encryption/decryption of data while they are in session.

***Finished :*** To confirm that the handshake went through successfully and that encryption is properly established both parties send 'finished' message.

After finishing these steps, they create secure connection which allows safe transfer of information between client and server at all times.

#### What is SSL/TLS Handshake?

The SSL and TLS handshake establishes a system for SSL/TLS clients and servers to start communication between them in other words it is a negotiation between two parties on a network. Handshake Protocol is used to establish sessions. This protocol allows the client and server to verify each other by transferring a series of messages to each distance. Handshake protocol uses four phases to finalize its circle.

---

# DataBase 
A database is like a digital filing cabinet where information is stored. Web servers interact with databases to fetch, insert, update, or delete data, depending on the website's needs.

For instance, when you visit `www.pizzayum.com/menu`, the server might query a database to pull up all the pizza options, prices, and descriptions. It then sends that data (usually in the form of HTML and JSON) to your browser to render the page

#### ***Database Interaction:***

- ***SQL (Structured Query Language)***: The server uses SQL to talk to the database, requesting specific pieces of data.
- ***NoSQL Databases***: Some websites use non-relational databases (like MongoDB) to store data in a more flexible, unstructured format. This is often used for larger, more complex applications (like social networks or large e-commerce platforms).

---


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


---

# Front-end 

With the data now in hand (HTML, CSS, images, etc.), the browser’s job is to render the page and display it for you.

#### ***How Rendering Works:***

- ***HTML to Visuals***: The browser reads the ***HTML*** (Hypertext Markup Language) to structure the content of the page. This includes headers, paragraphs, and links.
- ***CSS Styling***: The browser then reads ***CSS*** (Cascading Style Sheets), which adds color, layout, fonts, and spacing.
- ***JavaScript Magic***: If the page has interactive elements (like selecting pizza toppings or checking out), **JavaScript*** is loaded. It makes sure these dynamic features work smoothly.



---

# Modern Web concepts 

## API

#### What is an API (Application Programming Interface)

An API is a set of rules that allow different software applications to communicate with each other .Think of it as a ***bridge*** that connects two systems—such as a client and a server—and enables them to work together seamlessly.

To understand it better, imagine you're at a restaurant: the **waiter*** (API) takes your order (request), gives it to the ***chef*** (server), and then brings the prepared food (response) back to your table. Similarly, when you search for a course on a website, your request goes through an API, which then fetches the data from the database and sends it back as a response.

Today, over ***80% of modern web applications*** rely on APIs to fetch data, integrate with third-party services, or enable features like login, payments, or real-time updates. APIs play a crucial role in building flexible, scalable, and connected software systems.

#### Why Do We Need APIs?

APIs help developers to create software programs more easily. Instead of writing complex code from scratch, they can call APIs that already provide the functions they need. For example, if a developer wants to display a weather report, they can use an API to get the data instead of creating the entire system to gather weather data themselves.

APIs are also crucial in building modern websites, where heavy data transfers happen between the client (user) and the server.

#### How Do APIs Work?

APIs work in a simple step-by-step process:

- ***Request:*** A client (user) sends a request through the API's URI (Uniform Resource Identifier).
- ***Processing:*** The API forwards the request to the server.
- ***Response:*** The server processes the request and sends the response back to the API.
- ***Delivery:*** The API returns the server's response to the client.

#### Types of API Architectures:

1. ***REST (Representational State Transfer)***:A simple, flexible API architecture that uses HTTP methods (GET, POST, PUT, DELETE) for communication.
2. ***SOAP (Simple Object Access Protocol)*** :A more rigid protocol that requires XML-based messaging for communication.

#### How is an API Different From a Web Application?

An API acts as an interface that allows proper communication between two programs whereas a web application is a network-based resource responsible for completing a single task. Also, it's important to know that **"All web services are APIs, but not all APIs are web".***

The difference between an API and a web application is that API allows two-way communication and web applications are just a way for users to interact through a web browser. A web application may have an API to complete the requests.

#### Types of APIs

There are three basic forms of API -

### 1. WEB APIs

A ***Web API*** also called Web Services is an extensively used API over the web and can be easily accessed using the HTTP protocols. A Web **application programming interface is*** an open-source interface and can be used by a large number of clients through their phones, tablets, or PCs.

### ****2. LOCAL APIs***

In this type of API, the programmers get the local middleware services. TAPI (Telephony Application Programming Interface), and .NET are common examples of Local APIs.

### **3. PROGRAM APIs***

It makes a remote program appear to be local by making use of RPCs (Remote Procedural Calls). SOAP is a well-known example of this type of API.

***Few other types of APIs:***

- **SOAP (SIMPLE OBJECT ACCESS PROTOCOL):*** It defines messages in XML format used by web applications to communicate with each other.
- ***REST (Representational State Transfer):*** It makes use of HTTP to GET, POST, PUT, or DELETE data. It is basically used to take advantage of the existing data.
- ***JSON-RPC:*** It uses JSON for data transfer and is a lightweight remote procedural call defining a few data structure types.
- ***XML-RPC:*** It is based on XML and uses HTTP for data transfer. This API is widely used to exchange information between two or more networks.

#### What are REST APIs?

REST stands for Representational State Transfer, and follows the constraints of REST architecture allowing interaction with RESTful web services. It defines a set of functions (GET, PUT, POST, DELETE) that clients use to access server data. The functions used are:

- GET (retrieve a record)
- PUT (update a record)
- POST (create a record)
- DELETE (delete the record)

Its main feature is that REST API is stateless, i.e., the servers do not save clients' data between requests.

#### What is a Web API?

Web API Is simply an API for the web. It is an API that can be accessed using the HTTP protocol. It can be built using Java, .nET, etc. It is implemented to extend the functionality of a browser, simplify complex functions, and provide easy syntax to complex code.

The four main types of web APIs are:

- Open API
- Partner API
- Internal API
- Composite API

### SOAP vs. REST

| SOAP                                                                                                   | REST                                                                                                                       |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| SOAP (Simple Object Access Protocol) is a ***protocol*** with specific requirements like XML messaging | REST (Representational State Transfer) is a set of guidelines ***(architectural style)*** offering flexible implementation |
| Heavier and needs more bandwidth                                                                       | Lightweight and needs less bandwidth                                                                                       |
| It defines its own security                                                                            | It inherits security from the underlying transport                                                                         |
| It permits XML-based data format only                                                                  | It permits different data formats such as plain text, HTML, XML, JSON, etc.                                                |
| SOAP calls cannot be cached                                                                            | REST calls can be cached                                                                                                   |

#### Restrictions of Using APIs

When an API (Application Programming Interface) is made it's not really released as software for download and it has some policies governing its use or restricting its use to everyone, usually, there are three main types of policies governing APIs, are:

- **Private:*** These APIs are only made for a single person or entity (like a company that has spent the resources to make it or bought it).
- ***Partner:*** Just like the name it gives the authority to use APIs to some partners of entities that own APIs for their private use.
- ***Public:*** You should be aware of them cause you can only find these APIs in the market for your own use if you don't own specific API access from some entity that owns private these APIs for their private use. An example of a Public API is 'Windows API' by Microsoft for more public APIs you can visit this GitHub repository -> [https://github.com/public-apis/public-apis](https://github.com/public-apis/public-apis)

#### Advantages of APIs

- ***Efficiency:*** API produces efficient, quicker, and more reliable results than the outputs produced by human beings in an organization.
- ***Flexible delivery of services:*** API provides fast and flexible delivery of services according to developers' requirements.
- ***Integration:*** The best feature of API is that it allows the movement of data between various sites and thus enhances the integrated user experience.
- ***Automation:*** As API makes use of robotic computers rather than humans, it produces better and more automated results.
- ***New functionality*** : While using API the developers find new tools and functionality for API exchanges.

#### Disadvantages of APIs

- ***Cost:*** Developing and implementing API is costly at times and requires high maintenance and support from developers.
- ***Security issues:*** Using API adds another layer of surface which is then prone to attacks, and hence the security risk problem is common in APIs.


## SPA (Single Page Application)

A ***Single Page Application (SPA)*** is a type of web application that loads and updates content dynamically without refreshing the entire page. Unlike traditional websites, SPAs use modern technologies to enhance the user experience by minimizing interruptions and providing a smoother interface. Users can interact with the application seamlessly, similar to using desktop software. The main advantage is the elimination of full-page reloads, resulting in a more responsive and engaging web experience. This is achieved by ensuring that the browser obtains all essential HTML, JavaScript, and CSS codes in one request or updates the necessary content based on user actions.

#### SPA Architecture and How Does it Work?

Imagine a Single Page Application (SPA) to be like a magical book. In a traditional book, you flip pages to move to different chapters. However, in the magical SPA book, every chapter appears instantly with a wave of your hand, without having to flip pages. You get fully absorbed in the story without any interruptions. Similarly, SPAs function on the web by smoothly loading and updating content, allowing users to explore the digital world without any delays that come with traditional websites.It includes three renderings :

### ***Client-side rendering***

- First browser requests HTML from the server.
- Then server swiftly responds with a basic HTML file and linked styles/scripts.
- Now user sees a blank page or loader while JavaScript executes.
- App fetches data, creates views, and injects them into the DOM.

Client-Side Rendering (CSR) can be slower for basic websites because it uses a lot of device resources. Yet, it's good for busy websites, making things faster for users. Just remember, if you want different social sharing options, you might need Server-Side Rendering (SSR) or Static Site Generation (SSG) instead.


### ***Server-side rendering (SSR)***

- The browser first asks the server for an HTML file.
- Now server gathers necessary data, builds the SPA, and creates an HTML file instantly.
- Now user sees the content ready to go.
- Single-page app structure adds events, makes a virtual DOM, and gets things ready.
- Now, the application is set for use.

## ***Benefits of SPAs***

- ***Faster User Experience:*** SPAs load once, and only fetch the necessary data, reducing page reloads and providing a smoother, more responsive experience.
- ***Caching for Offline Access:*** SPAs can implement caching strategies, allowing users to access certain parts of the application even when offline.
- ***Improved Performance:*** By minimizing server requests and only updating the required components, SPAs significantly reduce the load on servers, resulting in faster load times and better overall performance.
- ***Reduced Bandwidth Usage:*** Since SPAs only fetch the data needed for specific interactions, they minimize the amount of data transferred between the client and server, reducing bandwidth usage and improving efficiency.
- ***Enhanced Responsiveness:*** It enable dynamic content updates without requiring full page reloads.
- ***Seamless User Navigation:*** SPAs use client-side routing, enabling seamless navigation between sections of the application without the need for full page reloads.
- ***Cross-Platform Compatibility:*** SPAs are inherently compatible with various devices and platforms, promoting a consistent user experience across desktops, tablets, and mobile devices.
- ***Scalability:*** SPAs support the scalability of web applications by efficiently managing client-server interactions.

## Disadvantages of SPAs

- ***Slower Initial Load:*** Can be slower initially, affecting users with slower internet.
- ***SEO Challenges***: SEO can be tricky due to heavy reliance on JavaScript.
- ***Limited Browser Support:*** Advanced features may not work well on older browsers.
- ***Security Risks:*** Vulnerable to security issues like Cross-Site Scripting (XSS).
- ***Client-Side Resource Intensity:*** Places a heavy load on the client side, impacting older devices.
- ***Dependency on JavaScript:*** Essential functionality may break if users disable JavaScript.
- ***Browser History Management:*** Handling navigation dynamically poses challenges with browser history.
- ***Complex Development:*** Developing SPAs is more complex, requiring a learning curve.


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