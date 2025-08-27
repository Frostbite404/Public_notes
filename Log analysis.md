
==Log== => Logs serve as invaluable records of past events, providing essential insights to address these questions. By preserving an archive of historical activities, we can bolster our security posture and protect our digital assets more effectively. 

Logs are a record of events within a system. These records provide a detailed account of what a system has been doing, capturing a wide range of events such as user logins, file accesses, system errors, network connections, and changes to data or system configurations. 

## The true power of logs : Contextual Co relation

A single log entry may seem insignificant on its own. But when log data is aggregated, analysed, and cross-referenced with other sources of information, it becomes a potent investigation tool. Logs can answer critical questions about an event, such as: 

- What Happened ? 
- When did it Happened ?
- Where did it happened ?
- Who is Responsible ?
- Were they Successful? 
- What is the Result of action ? 
 
#  Log Types 

- ***Application Logs:*** - Messages about specific applications, including status, errors, warnings, etc.
- ****Audit Logs:*** Activities related to operational procedures crucial for regulatory compliance.
- ***Security Logs:*** Security events such as logins, permissions changes, firewall activity, etc.
- ***Server Logs:**** Various logs a server generates, including system, event, error, and access logs.
- ***System Logs:*** Kernel activities, system errors, boot sequences, and hardware status.
- ***Network Logs:*** Network traffic, connections, and other network-related events.
- ***Database Logs:*** Activities within a database system, such as queries and updates.
- ***Web Server Logs:*** Requests processed by a web server, including URLs, response codes, etc.

# ***Log Formats***

- ***Semi-Structured Logs:*** These Logs may contain structured and unstructured data, with predictable components accommodating free-form text. Example 
	- **syslog message format:** A widely adopted logging protocol for system and network logs.
	    ```shell-session
damianhall@WEBSRV-02:~/logs$ cat syslog.txt
```
