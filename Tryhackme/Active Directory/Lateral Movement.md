
=> Lateral Movement is a group of techniques used by attacker to move around a Network 

# Attackers Perspective 
There are several ways in which an attacker can move laterally. The simplest way would be to use standard administrative protocols like WinRM, RDP, VNC or SSH to connect to other machines around the network. This approach can be used to emulate regular users' behaviours somewhat as long as some coherence is maintained when planning where to connect with what account. While a user from IT connecting to the web server via RDP might be usual and go under the radar, care must be taken not to attempt suspicious connections (e.g. why is the local admin user connecting to the DEV-001-PC from the Marketing-PC?).

# Administrator and User access control (UAC)

- Local accounts part of the local Administrator groups 
- Domain accounts part of the local Administrator groups
The differences we are interested in are restrictions imposed by **User Account Control (UAC)** over local administrators (except for the default Administrator account). By default, local administrators won't be able to remotely connect to a machine and perform administrative tasks unless using an interactive session through RDP. Windows will deny any administrative task requested via RPC, SMB or WinRM since such administrators will be logged in with a filtered medium integrity token, preventing the account from doing privileged actions. The only local account that will get full privileges is the default Administrator account.


# Psexec [[Attack vectors]]


- **PORT**:445 (SMB)
- **Required Group Membership**: Administrators

==Psexec==  has been a go-to method when needing to execute process remotely for years. It allows an Administrator user to run commands remotely on any PC Where he has access.
Psexec is one of the many sysinternals tools 

## The way Psexec works is as follows: 
1. Connect to Admin$ share and upload a service binary. Psexec uses psexecvc.exe as the name.
2. Connect to the service  control manager to create and run a service named PSEXESVC and associate the service binary with `C:\Windows\psexesvc.exe`.
3. Create some named pipes to handle stdin/stdout/stderr.

![[Pasted image 20240828142717.png]]
To run psexec, we only need to supply the required administrator credentials for the remote host and the command we want to run (`psexec64.exe` is available under `C:\tools` in THMJMP2 for your convenience):

`psexec64.exe \\MACHINE_IP -u Administrator -p Mypass123 -i cmd.exe`


# Remote Process Creation using WinRM

- ***PORT*** : 5985/TCP (WinRM HTTP) or 5986/TCP (WinRM HTTPS)
- ***Required Group Memberships***: Remote Management Users

Windows remote Management (WinRM) is a Web-Based protocol used to send PowerShell commands to windows hosts remotely. Most Windows Server installations will have WinRM enabled by default, Making it an attractive attack vector 



To connect to a remote Powershell session from the command line, we can use the following command:

`winrs.exe -u:Administrator -p:Mypass123 -r:target cmd`

We can achieve the same from Powershell, but to pass different credentials, we will need to create a PSCredential object:

```powershell
$username = 'Administrator';
$password = 'Mypass123';
$securePassword = ConvertTo-SecureString $password -AsPlainText -Force; 
$credential = New-Object System.Management.Automation.PSCredential $username, $securePassword;
```

Once we have our PSCredential object, we can create an interactive session using the Enter-PSSession cmdlet:

```powershell
Enter-PSSession -Computername TARGET -Credential $credential
```

Powershell also includes the Invoke-Command cmdlet, which runs ScriptBlocks remotely via WinRM. Credentials must be passed through a PSCredential object as well:

```powershell
Invoke-Command -Computername TARGET -Credential $credential -ScriptBlock {whoami}
```


# remotely Creating Services Using sc

- ***ports***:
  - - 135/TCP, 49152-65535/TCP (DCE/RPC)
 - 445/TCP (RPC over SMB Named Pipes)
 - 139/TCP (RPC over SMB Named Pipes)

- ***Required Group Membership***: Administrator 

```
```