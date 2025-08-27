  

Power Shell is an object-oriented programming language executed from the Dynamic Language Runtime (DLR) in .NET with some exceptions for legacy uses.

- ==Power Shell is an object-oriented programming language executed from the Dynamic Language Runtime (DLR) in .NET with some exceptions for legacy uses.==

  

## Execution Policies

PowerShell's execution policy is a

**security option**

to protect the system from running malicious scripts. By default, Microsoft disables executing PowerShell scripts .ps1 for security purposes. The PowerShell execution policy is set to Restricted, which means it permits individual commands but not run any scripts.

### We can check the execution policy by :

  
  
`PS C:\Users\thm> Get-ExecutionPolicy`

![[Screenshot_from_2024-04-10_15-29-50.png]]

  

### We can also change the execution policy:  
  
==`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`==

  

  

## ==Bypass execution policy==

Microsoft provides ways to disable this restriction. One of these ways  
is by giving an argument option to the PowerShell command to change it  
to your desired setting. For example, we can change it to bypass policy which means nothing is blocked or restricted. This is useful since that lets us run our own PowerShell scripts.  

  

![[Screenshot_from_2024-04-14_16-47-09.png]]

  
  
`powershell -ex bypass -File thm.ps1`

  

# Exploitation Time !

Now, we need to set up a web server on that AttackBox to serve the powercat.ps1 that will be downloaded and executed on the target machine. Next, change the directory to powercat and start listening on a port of your choice. In our case, we will be using port 8080.

  

![[Screenshot_from_2024-04-14_16-49-41.png]]

  

![[Screenshot_from_2024-04-14_16-50-26.png]]