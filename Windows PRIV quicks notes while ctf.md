
. USE whoami  /priv to know what privileges are enabled 
C:\Windows\Temp>whoami /priv
whoami /priv

PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                               State   
============================= ========================================= ========
SeAssignPrimaryTokenPrivilege Replace a process level token                                  Disabled
SeIncreaseQuotaPrivilege      Adjust memory quotas for a process                            Disabled
SeAuditPrivilege              Generate security audits                                                       Disabled
SeChangeNotifyPrivilege       Bypass traverse checking                                              Enabled 
SeImpersonatePrivilege        Impersonate a client after authentication                      Enabled 
SeCreateGlobalPrivilege       Create global objects                                                       Enabled 
SeIncreaseWorkingSetPrivilege Increase a process working set            Disabled


## Used sc query state= all
to query all the services with state = all (running stopped etc)

## to Know about any sepecific Service 
Use `sc qc "Service_Name`


## To check access control list use
`icacls <DIR>`

C:\Program Files (x86)\SystemScheduler>icacls .   %% i used "." for current directory %%
icacls .
. Everyone:(OI)(CI)(M)
  NT SERVICE\TrustedInstaller:(I)(F)
  NT SERVICE\TrustedInstaller:(I)(CI)(IO)(F)
  NT AUTHORITY\SYSTEM:(I)(F)
  NT AUTHORITY\SYSTEM:(I)(OI)(CI)(IO)(F)
  BUILTIN\Administrators:(I)(F)
  BUILTIN\Administrators:(I)(OI)(CI)(IO)(F)
  BUILTIN\Users:(I)(RX)
  BUILTIN\Users:(I)(OI)(CI)(IO)(GR,GE)
  CREATOR OWNER:(I)(OI)(CI)(IO)(F)
  APPLICATION PACKAGE AUTHORITY\ALL APPLICATION PACKAGES:(I)(RX)
  APPLICATION PACKAGE AUTHORITY\ALL APPLICATION PACKAGES:(I)(OI)(CI)(IO)(GR,GE)

Successfully processed 1 files; Failed processing 0 files



