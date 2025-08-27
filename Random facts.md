
1. ***Round robin DNS [RRDNS]:  


2. DNS A records hold the ip address of the server for example if you pull the DNS records of cloudflare.com, the A record currently returns an IP address of: 104.17.210.9.[A records]

3. The vast majority of websites only have one A record, but it is possible to have several. Some higher profile websites will have several different A records as part of a technique called [round robin load balancing](https://www.cloudflare.com/learning/dns/glossary/round-robin-dns/), which can distribute request traffic to one of several IP addresses, each hosting identical content.

![[Pasted image 20240702233831.png]] 


4. There are 2 types of proxies 
   -> Forward proxy used by users 
   -> Reverse proxy used by web applications 