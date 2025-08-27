[[Tryhackme/Active Directory/Active Directory|Active Directory]] 
Date : 14 July 2024


Finally my local lab is built with 2 user computer and a windows server domain controller 
In this course we are studying attack vectors from 2018 so it is kind of outdated 


# ***LLMNR Poisoning*** [LLMNR] 

 The **Link-Local Multicast Name Resolution** (LLMNR) is a protocol based on the Domain Name System (DNS) packet format that allows both IPv4 and IPv6 hosts to perform name resolution for hosts on the same local link.

- Used to identify Host when dns fails to do so .
- previously NBT-NS(NetBIOS Name Server)
- The main flaw is when we respond to this service it responds with a username and password  hash.

   ![[Pasted image 20240714222345.png]]


   The Tool which we gonna use is ==Responder== 
   it is a python based tool 
	   Kali has it by default in /usr/share/reponder -> reponder.py



  Step 1 : Run Responder 
         python reponder.py -I tun0 -rdw -v 

   Step 2 : An event occurred like someone hit the wrong Network Drive location I.E failed to do DNS 

   step 3 : Get DEM Hash 
   step 4 : Crack The DEM hash Using Hashcat 
         hashcat -m 5600 hashes.txt rockyou.txt 



  Now What i did in Practical  
  1. I started responder in my kali machine 
     $ responder -I -wd -v 
      It gave a responder ip 
     ![[Pasted image 20240714231451.png]]
 2. I logged in User_1 which is Frank Castle 
 3. in The search window of the files menu i typed the Responder ip 
    ![[Pasted image 20240714232008.png]]


4. we get some error messages that this network storage unit cannot be reached but here in the responder we have got what we were looking for 
   ![[Pasted image 20240714232451.png]] 
5.  We got the hash we know that it uses NTLMV2 for hashing so we will select the 5600 module of hashcat for cracking this and rockyou.txt for password list 
   $ hashcat -m 5600 ntlmHash.txt /usr/share/wordlist/rockyou.txt

6. And finally we got the password for the user fcastle or frank castle 

# ***LLMNR Defense Strategy***  [LLMNR]

The Best defense in this case is to Completely Disable the LLMNR and NBT-NS 
And If a company Must use or cannot Disable LLMNR and NBT-NS 
- Require Network access control
- Strong User Password ( 14 character or Long with the use of special character and upper and lower case letter  )

# ***Discovering Host with SMB signing Disabled or Enabled***

we will be using nmap to search for SMB Signing but we can also use nessus and other script for checking it from GitHub but for now we will stick with nmap scripting engine . here we go 

so we got 
```
nmap --script=smb2-security-mode.nse -p445 192.168.250.0/24 
Starting Nmap 7.94SVN ( https://nmap.org ) at 2024-07-14 23:53 IST
Nmap scan report for 192.168.250.128
Host is up (0.00020s latency).

PORT    STATE SERVICE
445/tcp open  microsoft-ds
MAC Address: 00:0C:29:AC:42:54 (VMware)

Host script results:
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled and required

Nmap scan report for 192.168.250.130
Host is up (0.00031s latency).

PORT    STATE SERVICE
445/tcp open  microsoft-ds
MAC Address: 00:0C:29:9C:F0:20 (VMware)

Host script results:
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled but not required

Nmap scan report for 192.168.250.131
Host is up (0.00018s latency).

PORT    STATE SERVICE
445/tcp open  microsoft-ds
MAC Address: 00:0C:29:65:7F:67 (VMware)

Host script results:
| smb2-security-mode: 
|   3:1:1: 
|_    Message signing enabled but not required

Nmap scan report for 192.168.250.254
Host is up (0.000033s latency).

PORT    STATE    SERVICE
445/tcp filtered microsoft-ds
MAC Address: 00:50:56:E8:F9:E8 (VMware)

Nmap scan report for 192.168.250.1
Host is up (0.000034s latency).

PORT    STATE  SERVICE
445/tcp closed microsoft-ds

Nmap done: 256 IP addresses (5 hosts up) scanned in 4.90 seconds
```


here we can see for the IP address 192.168.250.128 is states message signing enabled and required and it is our windows server of Domain Controller
For other 2 machines we can see it states enabled but not required 

Now we have saved a IP address which is Peter parker Ip address into targets.txt file and up next we will use it for SMB relay attack. see you on the next topic.

# ***SMB Relay Attack***[SMB Relay]


didn't happen because windows 11 use smb2 in which we cannot do smbrelay attack 


# ***IPv6 Attack or DNS take-over attack using IPv6*** 

