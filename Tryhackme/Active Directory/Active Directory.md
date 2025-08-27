---
Created by: Frostbite Defense
Created time: 2024-04-24T17:02
---
# What is Active Directory? 
[[Tryhackme/Active Directory/Active Directory]]


- Stores information related to objects, such as Computers, Users, Printers, etc.  
      
    ==Think about it as a Phone book for windows==
- Authenticates using Kerberos tickets.  
      
    ==Non-windows device, such as Linux machine, firewalls, etc. can also authenticate to Active directory via RADIUS or LDAP==

## A ==window domain== is group of users and computers under administration of a given Business. The main idea behind a domain is to centralise the administration of common components of a Windows computer network in a single repository called Active Directory (AD). The server that runs the Active Directory services is known as a Domain Controller (DC).

![[Pasted image 20240624153954.png]]


# Why active Directory?

- Active Directory is most commonly used identity management service in the world
- more than 95% of fortune 1000 companies implement the service in their networks
- Can be exploited without attacking patch-able exploits.
- instead, we abuse feature, trust, components, and more

  

# Physical AD Components

- [[Domain controllers]]

    
    A domain controller is a server with AD DS server role installed that has specifically been promoted to a domain controller
    
    ==Domain Controllers  
      
    ==
    
    - Host a copy of the AD DS directory store
    - Provide authentication and authorization services
    - Replicate updates to other domain controllers in the domain and forest
    - Allow administrative access to manage user accounts and network resources
- AD DS data Store
    
    The AD DS data store contains the database files and processes that store and manage directory information or users, service, and applications
    
    ==The AD DS Data stores:==
    
    - Consists of Ntds.dit file (Very Very important file we will cover this in few topics)
    - Lets give a hint about Ntds.dit, This file allow you to pull stored password hashes
    - is stored by default in the %SystemRoot%\NTDS folder on all domain controllers
    - is accessible only through the domain controller processes and protocols

  

# Logical Active Directory components

The AD DS schema

![[Module2_IntroductiontoActiveDirectoryDomainServices.jpg]]

  

  

## ==Domains==

- Domains are used to group and manage objects in an organization
- An administrative boundary for applying policies to group of objects
- A replication boundary for replicating data between domain controllers
- An authentication and authorization boundary that provides a way to limit the scope of access to resources


# User access control (UAC)