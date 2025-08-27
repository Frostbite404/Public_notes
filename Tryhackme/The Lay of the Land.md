

# A Demilitarized zone [DMZ]
A DMZ Network is an edge network that protects and adds an extra security layer to a corporation's internal local-area network from untrusted traffic. A common design for DMZ is a subnetwork that sits between the public internet and internal networks.

![[Pasted image 20241024163206.png]]


# NetWork Enumeration
! Using a windows rdp in this case 


```cmd
PS C:\Users\thm> netstat -na

Active Connections

  Proto  Local Address          Foreign Address        State
  TCP    0.0.0.0:80             0.0.0.0:0              LISTENING
  TCP    0.0.0.0:88             0.0.0.0:0              LISTENING
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING
  TCP    0.0.0.0:389            0.0.0.0:0              LISTENING
  ```


Here we are using netstat utility to find open ports 
checking the target machine's TCP and UDP open ports. This can be done using the netstat command as shown below.

### Now we will be using arp to find other devices that communicated with the target and we will get 
- IP addresses
- physical address 

```shell-session
PS C:\Users\thm> arp -a

Interface: 10.10.141.51 --- 0xa
  Internet Address      Physical Address      Type
  10.10.0.1             02-c8-85-b5-5a-aa     dynamic
  10.10.255.255         ff-ff-ff-ff-ff-ff     static
```

This could be helpful to see the communications within the network to scan the other machines for open ports and vulnerabilities.


# What is an Active Directory Environment  
[[Active Directory]]

It is a Windows-based directory service that stores and provides data objects to the internal network environment. It allows for centralized management of authentication and authorization. The AD contains essential information about the network and the environment, including users, computers, printers, etc. For example, AD might have users' details such as job title, phone number, address, passwords, groups, permission, etc.

![[Pasted image 20241024164652.png]]

## The following is a list of Active Directory components that we need to be familiar with:
- [[Domain Controllers]]
- [[Organizational Units]]
- [[AD objects]]
- [[AD Domains]]
- [[Forest]]
- [[AD Service Accounts]]: Built-in local users, Domain users, Managed service accounts
- [[Domain Administrators]]

### Domain Controller
A **Domain Controller** is a Windows server that provides Active Directory services and controls the entire domain. It is a form of centralized user management that provides encryption of user data as well as controlling access to a network, including users, groups, policies, and computers. It also enables resource access and sharing. These are all reasons why attackers target a domain controller in a domain because it contains a lot of high-value information.

![[Pasted image 20241024165154.png]]

### Organizational Units or (OU's)
**Organizational Units (OU's)** are containers within the AD domain with a hierarchical structure.

### Active Directory
**Active Directory Objects** can be a single user or a group, or a hardware component, such as a computer or printer. Each domain holds a database that contains object identity information that creates an AD environment, including:

- Users - A security principal that is allowed to authenticate to machines in the domain
- Computers - A special type of user accounts
- GPOs - Collections of policies that are applied to other AD objects


### AD Domains
AD domains are a collection of Microsoft components within an AD network.

### AD Forest
AD Forest is a collection of domains that trust each other. 

![[Pasted image 20241024173755.png]]



### The following are Active Directory Administrators accounts:


|                       |                                                            |
| --------------------- | ---------------------------------------------------------- |
| BUILTIN\Administrator | Local admin access on a domain controller                  |
| Domain Admins         | Administrative access to all resources in the domain       |
| Enterprise Admins     | Available only in the forest root                          |
| Schema Admins         | Capable of modifying domain/forest; useful for red teamers |
| Server Operators      | Can manage domain servers                                  |
| Account Operators     | Can manage users that are not in privileged groups         |


## Active Directory Enum

```PowerShell
PS C:\Users\thm> Get-ADUser  -Filter *
DistinguishedName : CN=Administrator,CN=Users,DC=thmredteam,DC=com
Enabled           : True
GivenName         :
Name              : Administrator
ObjectClass       : user
ObjectGUID        : 4094d220-fb71-4de1-b5b2-ba18f6583c65
SamAccountName    : Administrator
SID               : S-1-5-21-1966530601-3185510712-10604624-500
Surname           :
UserPrincipalName :
PS C:\Users\thm>
```

The following PowerShell command is to get all active directory user accounts. Note that we need to use  -Filter argument.

```
PowerShell
PS C:\Users\kkidd> Get-ADUser -Filter * -SearchBase "OU=THM,DC=THMREDTEAM,DC=COM"


DistinguishedName : CN=Pierre Pittman,OU=THM,DC=thmredteam,DC=com
GivenName         : Pierre
Name              : Pierre Pittman
ObjectClass       : user
ObjectGUID        : 34febcdd-49dc-4160-b88e-7e6323f40dba
SamAccountName    : ppittman
SID               : S-1-5-21-1966530601-3185510712-10604624-1113
Surname           : Pittman
UserPrincipalName : ppittman@thmredteam.com

DistinguishedName : CN=Dario Philips,OU=THM,DC=thmredteam,DC=com
GivenName         : Dario
Name              : Dario Philips
ObjectClass       : user
ObjectGUID        : 3cc9cfc7-3c62-4d46-8a83-b8c02f45efbb
SamAccountName    : dphilips
SID               : S-1-5-21-1966530601-3185510712-10604624-1114
Surname           : Philips
UserPrincipalName : dphilips@thmredteam.com

DistinguishedName : CN=Weronika Burgess,OU=THM,DC=thmredteam,DC=com
GivenName         : Weronika
Name              : Weronika Burgess
ObjectClass       : user
ObjectGUID        : 88e2935a-2b50-4510-816d-8eab5b06f548
SamAccountName    : wburgess
SID               : S-1-5-21-1966530601-3185510712-10604624-1116
Surname           : Burgess
UserPrincipalName : wburgess@thmredteam.com

DistinguishedName : CN=Cecil Solomon,OU=THM,DC=thmredteam,DC=com
GivenName         : Cecil
Name              : Cecil Solomon
ObjectClass       : user
ObjectGUID        : 88ca7ae9-0f03-4956-8916-b0cbd985520c
SamAccountName    : csolomon
SID               : S-1-5-21-1966530601-3185510712-10604624-1120
Surname           : Solomon
UserPrincipalName : csolomon@thmredteam.com

DistinguishedName : CN=Kevin Kidd,OU=THM,DC=thmredteam,DC=com
Enabled           : True
GivenName         : Kevin
Name              : Kevin Kidd
ObjectClass       : user
ObjectGUID        : 42353060-b13d-48b4-af2f-70543e6ca8f8
SamAccountName    : kkidd
SID               : S-1-5-21-1966530601-3185510712-10604624-1122
Surname           : Kidd
UserPrincipalName : kkidd@thmredteam.com

DistinguishedName : CN=THM Admin,OU=THM,DC=thmredteam,DC=com
Enabled           : True
GivenName         : THM
Name              : THM Admin
ObjectClass       : user
ObjectGUID        : 8974cd3d-9bf0-4c43-ac7d-068413fb462c
SamAccountName    : thmadmin
SID               : S-1-5-21-1966530601-3185510712-10604624-1124
Surname           : Admin
UserPrincipalName : thmadmin@thmredteam.com



PS C:\Users\kkidd>
```

