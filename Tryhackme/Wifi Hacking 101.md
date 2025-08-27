---
Created by: Frostbite Defense
Created time: 2024-04-27T00:20
---
Key Terms —>

- ==SSID== The network "name" that you see when you try and connect
- ==ESSID==: An SSID that _may_ apply to multiple access points, eg a company office, normally forming a bigger network. For Aircrack they normally refer to the network you're attacking
- ==BSSID==: An access point MAC (hardware) address
- ==WPA2-PSK==: WiFi networks that you connect to by providing a password that's the same for everyone
- ==WPA2-EAP==: WiFi networks that you authenticate to by providing a username and password, which is sent to a RADIUS server.
- ==RADIUS==: A server for authenticating clients, not just for WiFi.

  

WPA2 uses 4 way handshake for authentication

  

- Questions in this task
    
    Q What type of attack on the encryption can you perform on WPA(2) personal? : ==brute force==
    
    Q Can this method be used to attack WPA2-EAP handshakes? (Yea/Nay): ==nay==
    
    Q What three letter abbreviation is the technical term for the "wifi code/password/passphrase"?:==PSK==
    
    Q What's the minimum length of a WPA2 Personal password?: ==8==
    

  

# Capturing packets to attack

Using the Aircrack-ng suite, we can start attacking a WiFi network.  
This will walk you through attacking a network yourself, assuming you  
have a monitor mode enabled NIC.  

The aircrack-ng suite consists of:

- aircrack-ng
- airdecap-ng
- airmon-ng
- aireplay-ng
- airodump-ng
- airtun-ng
- packetforge-ng
- airbase-ng
- airdecloak-ng
- airolib-ng
- airserv-ng
- buddy-ng
- ivstools
- easside-ng
- tkiptun-ng
- wesside-ng

We'll want to use aircrack-ng, airodump-ng and airmon-ng to attack WPA networks.