Date : 24 June 2024
[[Breaching Active Directory]]  [[Tryhackme/Active Directory/Active Directory]] 
### Learning Objectives 
- [[NTLM]] authentication Service 
- [[LDAP]] Bind Credential
- [[Authentication Relays]]
- [[Microsoft Development Toolkit]]
- [[Configuration Files]]

-> Two popular methods for gaining access to that first set of AD credentials is Open Source Intelligence (OSINT) and Phishing .

# NTLM and NetNTLM
[[NTLM]] [[NetNTLM]] 

-> New Technology LAN manager (NTLM) is the suite of security protocols used to authenticate users's identity in AD 
->NTLM can be used for authentication by using a challenge-response-based scheme called NetNTLM. This authentication mechanism is heavily used by the services on a network. However, services that use NetNTLM can also be exposed to the internet 

## <Font style="color:DarkBlue">NetNTLM</font>

-> NetNTLM, also often referred to as Windows Authentication or just NTLM Authentication, allows the application to play the role of a middle man between the client and AD. All authentication material is forwarded to a Domain Controller in the form of a challenge, and if completed successfully, the application will authenticate the user.

-> This means that the application is authenticating on behalf of the user and not authenticating the user directly on the application itself. This prevents the application from storing AD credentials, which should only be stored on a Domain Controller. This process is shown in the diagram below:



![[Pasted image 20240624173257.png]]

#  <Font style="color:DarkBlue">Brute-Forcing Login Attack</font>
