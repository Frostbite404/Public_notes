**Name:** Ayush Jha  
**Role:** VAPT Trainee  
**Organization:** CybersmithSecure  
**Duration:** 17 September 2025 – Present

---

# Overview

Since joining CybersmithSecure on 17th September 2025, I have been actively involved in Web Application VAPT, API security testing, Thick Client assessments, Network VAPT support, Active Directory testing, revalidation activities, vulnerability research, and report writing. My responsibilities included testing live client applications and infrastructure, validating security issues, analyzing business impact, and documenting findings as per internal and client reporting standards.

---

# 1. Skill Development & Continuous Learning

- Completed PortSwigger Web Security Academy labs as advised
- Practiced vulnerabilities including:
    - Authentication & Authorization flaws
    - IDOR
    - SSRF
    - File Upload vulnerabilities
    - Business Logic vulnerabilities
    - OAuth & JWT issues
    - Web Cache Deception
    - CORS, Clickjacking, SQL Injection, XSS
- Solved TryHackMe labs to strengthen exploitation and logic-testing skills
- Followed OWASP Web Security Testing Guide (WSTG) during application testing
- Worked on CEO-assigned custom web labs and successfully solved 3 web machines within the assigned timeline
- Currently studying **Lumina Firewall and Switch Configuration Review**, including firewall rule review, ACL validation, segmentation checks, and misconfiguration analysis

---

# 2. EDUSPHERE – Web Application & Infrastructure VAPT

Performed extensive testing on assessments.edusphere.in and related components.

### Key Findings

**Critical (CVSS 9.8):**

- Unauthenticated access to Janus WebRTC Admin API allowing enumeration of sessions and administrative actions

**High:**

- Hardcoded administrative credentials exposed in client-side JavaScript
- Ability to terminate active exam/WebRTC sessions leading to service disruption
- RudderStack analytics write key exposed allowing unauthorized data injection

**Medium:**

- Publicly accessible Prometheus metrics endpoint exposing system-level information

**Low:**

- Missing HTTP security headers (HSTS, X-Frame-Options, X-Content-Type-Options)

### Additional Work

- Session lifecycle testing (creation, takeover, termination)
- Validation of exploitability and impact
- POCs captured and findings documented
- Report submitted

---

# 3. Capita Engagements

**Capita Exion**

- Identified 4 High severity vulnerabilities
- Identified 1 Low severity vulnerability

**Capita PCSE**

- Identified 4 High severity vulnerabilities

---

# 4. Arjas Steel – Network & Active Directory VAPT

Participated in network and Active Directory security assessment.

### Findings Summary

**Critical**

- Privilege escalation paths identified in Active Directory environment

**High**

- Group Policy Object (GPO) abuse (CWE-269)
- ADCS misconfiguration (ESC1 & ESC4) enabling certificate-based attacks

**Medium**

- SSH service exposed on non-standard host
- IIS web server running over HTTP with default directory exposure

**Low**

- Outdated and expired SSL/TLS certificates

---

# 5. API Testing – AMCS

- Performed API security testing for AMCS application
- Tested authentication and authorization mechanisms
- Tested IDOR scenarios and access control issues
- Tested business logic vulnerabilities
- Endpoint validation and parameter testing
- Documented findings as per reporting standards

---

# 6. Thick Client Security Assessment & Report Writing

- Enocra Thick Client security assessment report writing
- AMCS Thick Client VAPT report preparation
- Identified security risks and documented exploitation steps
- Provided impact analysis and remediation recommendations

---

# 7. Revalidation & Follow-Up Testing

**RIXIL**

- Identified 2 High severity vulnerabilities during revalidation

Additional Activities:

- Assisted in revalidation activities for AngelOne
- Assisted in revalidation activities for Coforge
- Assisted in revalidation activities for RXIL
- Verified fixes and updated reports accordingly

---

# 8. Reporting & Documentation

- Created and updated Web Application VAPT reports
- Created API security assessment reports
- Prepared Thick Client VAPT reports
- Assisted in Network VAPT documentation
- Documented vulnerability description, impact, POC, and remediation
- Worked on VAPT report for omnenest.com
- Assisted in tracker updates and internal documentation

---

# 9. Ongoing Work

Currently preparing for **Lumina Firewall and Switch Configuration Review**, including:

- Firewall rule review
- Switch configuration review
- Access control validation
- Network segmentation verification
- Misconfiguration identification
- Security hardening recommendations

---

# Conclusion

During this period, I have worked on live client web applications, APIs, thick client assessments, Active Directory environments, and network security reviews. I have also contributed to revalidation tasks, vulnerability research, and report preparation while continuously improving my VAPT skills.

The exposure provided at CybersmithSecure has enabled me to apply security testing methodologies in real-world scenarios and contribute effectively across multiple engagements.