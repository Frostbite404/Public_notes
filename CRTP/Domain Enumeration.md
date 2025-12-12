
We can use Powerview for domain enumeration 

- Get-Domain (PowerView)
  Get-ADDomain (ActiveDirectory Module)
- Get-DomainSID
  (Get-ADDomain) . DomainSID



- Get-DomainPolicy
  we get to see the password policy & Kerberos policy 
  - Get domain Policy for the Current Domain
    Get-DomainPolicyData
    (Get-DomainPolicyData).systemaccess

- get Domain policy for other Domain 
  
  
  
  Inshort 
  
  ### Stage 1
  - Enumerate following for the dollarcorp domain:
    - users
    - Computers
    - Domain Adminstrator
    - Enterprice Administrator
- 