TAGS: [[LDAP]]  [[Tryhackme/Active Directory/Active Directory]] [[Breaching Active Directory]]
Date: 24 Jun 2024

-> Another method of AD authentication that applications can use is Lightweight Directory Access Protocol (LDAP) authentication. LDAP authentication is similar to NTLM authentication.

LDAP authentication is a popular mechanism with third-party (non-Microsoft) applications that integrate with AD. These include applications and systems such as:

    Gitlab
    Jenkins
    Custom-developed web applications
    Printers
    VPNs

![[Pasted image 20240624231736.png]]
# LDAP Pass-back Attacks

=> LDAP Pass-back attacks can be performed when we gain access to a device's configuration where the LDAP parameters are specified. This can be, for example, the web interface of a network printer. Usually, the credentials for these interfaces are kept to the default ones, such as ==admin:admin== or ==admin:password== 
