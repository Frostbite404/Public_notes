
# Weaknesses in the 2025 CWE Top 25 Most Dangerous Software Weaknesses


## 1.CWE-79: Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')

![[Pasted image 20260222012052.png]]

The product does not neutralize or incorrectly neutralizes user-controllable input before it is placed in output that is used as a web page that is served to other users.


### Extended Description 
The product does not neutralize or incorrectly neutralizes user-controllable input before it is placed in output that is used as a web page that is served to other users.

### Alternate Terms
|   |   |
|---|---|
|XSS|A common abbreviation for Cross-Site Scripting.|
|HTML Injection|Used as a synonym of stored (Type 2) XSS.|
|Reflected XSS / Non-Persistent XSS / Type 1 XSS|Used when a server application reads data directly from the HTTP request and reflects it back in the HTTP response.|
|Stored XSS / Persistent XSS / Type 2 XSS|Used when a server-side application stores dangerous data in a database, message forum, visitor log, or other trusted data store. At a later time, the dangerous data is subsequently read back into the application and included in dynamic content.|
|DOM-Based XSS / Type 0 XSS|Used when a client-side application performs the injection of XSS into the page by manipulating the Domain Object Model (DOM).|
|CSS|In the early years after initial discovery of XSS, "CSS" was a commonly-used acronym. However, this would cause confusion with "Cascading Style Sheets," so usage of this acronym has declined significantly.|


