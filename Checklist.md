
# Exion v2 VAPT — Simple Vulnerability Checklist

> Use this simple markdown checklist in Sublime Text. Mark completed tests with `[x]`.

---

## 🔍 Reconnaissance

-  Subdomain Enumeration
    
-  Port Scanning
    
-  Directory Enumeration
    
-  Technology Fingerprinting
    
-  API Endpoint Discovery
    
-  Parameter Enumeration
    

---

## 🔑 Authentication

-  Weak Password Policy
    
-  Brute Force Protection
    
-  Session Fixation
    
-  Session Timeout
    
-  Token Validation
    
-  Password Reset Token Security
    
-  MFA Enforcement
    

---

## 🧱 Authorization

-  IDOR (Insecure Direct Object Reference)
    
-  BOLA (Broken Object Level Authorization)
    
-  Horizontal Privilege Escalation
    
-  Vertical Privilege Escalation
    
-  Role Misconfiguration
    
-  Access Control Bypass
    

---

## 💉 Injection

-  SQL Injection
    
-  NoSQL Injection
    
-  Command Injection
    
-  Cross-Site Scripting (Stored)
    
-  Cross-Site Scripting (Reflected)
    
-  Cross-Site Scripting (DOM)
    
-  Cross-Site Request Forgery (CSRF)
    
-  XML External Entity (XXE)
    
-  Server-Side Template Injection (SSTI)
    

---

## 📁 File Uploads

-  Unrestricted File Upload
    
-  File Type Validation
    
-  MIME Type Validation
    
-  Path Traversal
    
-  File Execution (RCE)
    
-  File Access Control
    

---

## 🌐 API

-  Missing Authentication
    
-  Broken Object Level Authorization
    
-  Excessive Data Exposure
    
-  Rate Limiting
    
-  CORS Misconfiguration
    
-  GraphQL Introspection (if applicable)
    

---

## 🧩 Multi-Tenancy

-  Cross-Tenant Data Access
    
-  Tenant ID Manipulation
    
-  Data Isolation in Reports
    
-  Shared File Storage
    

---

## ⚙️ Configuration

-  Default Credentials
    
-  Directory Listing
    
-  Debug Mode Enabled
    
-  Outdated Software / Libraries
    
-  Missing Security Headers
    
-  HTTP instead of HTTPS
    

---

## 🔒 Data Protection

-  Passwords Stored in Plaintext
    
-  Weak Hashing Algorithm
    
-  Missing Encryption at Rest
    
-  Missing Encryption in Transit
    
-  Hardcoded Secrets
    

---

## 🧠 Business Logic

-  Role Change Without Re-login
    
-  Abuse of Bulk Upload
    
-  Skipping Approval Steps
    
-  Incorrect Time Tracking Logic
    
-  Unauthorized Report Access
    

---

## 🧰 Client-Side

-  Sensitive Data in HTML/JS
    
-  Missing CSP Header
    
-  Clickjacking
    
-  HSTS Missing
    
-  Insecure CORS Policy
    

---

## ⚡ DoS

-  No Rate Limiting on Login
    
-  File Upload DoS
    
-  Resource Exhaustion via API
    
-  Oversized Input Handling
    

---

## 🪵 Logging & Monitoring

-  Missing Audit Logs
    
-  Sensitive Data in Logs
    
-  Log Tampering
    
-  No Alerting on Critical Actions
    

---

## 📦 Third-Party

-  Outdated Dependencies
    
-  Unverified External Integrations
    
-  Subscription Bypass
    
-  Exposed Support/Super Admin Endpoints