---
Created: 2025-01-23T14:38
tags:
  - Bits-and-Bytes-of-Computer-Networking
Description: Into to networking
---
#devNotes/courseraNotes/networking/Module4/NetworkingServices


- [[#Intro|Intro]]
- [[#DNS|DNS]]
		- [[#Note|Note]]
	- [[#DNS#Name Resolution|Name Resolution]]
	- [[#DNS#Standard modern network configuarions|Standard modern network configuarions]]
	- [[#DNS#5 Types of DNS servers|5 Types of DNS servers]]
	- [[#DNS#Steps to finding ip address|Steps to finding ip address]]
		- [[#Steps to finding ip address#Visualized|Visualized]]
	- [[#DNS#Anycast|Anycast]]
	- [[#DNS#DNS and UDP|DNS and UDP]]
		- [[#DNS and UDP#UDP ex|UDP ex]]
		- [[#DNS and UDP#EX w/ TCP|EX w/ TCP]]
- [[#Name Resolution(DNS) in practice|Name Resolution(DNS) in practice]]
	- [[#Name Resolution(DNS) in practice#Resource Record|Resource Record]]
	- [[#Name Resolution(DNS) in practice#Anatomy of a Domain name|Anatomy of a Domain name]]
	- [[#Name Resolution(DNS) in practice#DNS Zone|DNS Zone]]
- [[#Dynamic Host Configuration Protocol|Dynamic Host Configuration Protocol]]
- [[#NAT - Network Address Translation|NAT - Network Address Translation]]
- [[#VPN - Virtual Private Networks|VPN - Virtual Private Networks]]
	- [[#VPN - Virtual Private Networks#Connecting offices|Connecting offices]]
		- [[#Connecting offices#Two-factor Authentication|Two-factor Authentication]]
- [[#Proxy services|Proxy services]]

  
# Intro
The primary goal of networking is to keep network services available to answer requests from clients
  
Name resolution, dns lookup, dhcp, NAT, dns record types, vpns and proxies
  
# DNS
Domain name system
  
A global, highly distributed network service that resolves strings of letters into IP addresses for users
- Makes it so that you don’t have to remember octets of IP addresses in order to get to a website
- The IP address is meant for the computers while the strings are meant for humans
- Since, IP addresses can change, dns services makes it so that the domain name always leads to the correct ip address for a website
- Since many websites are distributed across the globe, a DNS service also helps to make sure that users are served from the server closest to them for the fastest service
  
Ex:
[www.bing.com](http://www.google.com) = [204.79.197.200](http://204.79.197.200/)
  
### Note
This is just one of bing’s ip addresses and ip addresses can change all the time. They aren’t meant to be used by humans instead of the domain name so it won’t lead u to the website as you might expect. The DNS service is best at resolving domain names rather than trying to do it yourself
  
## Name Resolution
Process of using DNS to turn a domain name into an IP address
  
## Standard modern network configuarions
What most devices need in order to be configured to have internet access
- IP Address
    - Identifier to the outside world
- Subnet Mask
- Gateway for a host
    - Bridge to the outside internet
- DNS server
    - Internet phonebook
- Physical or wireless connection
    - Used to gain connection
- Network protocols
    - To communicate w/ other devices in a way that’s understandable
  
## 5 Types of DNS servers
DNS servers can handle the role of multiple types of servers at once so they’re not necessarily assigned to one type only
  
  
1. Recursive DNS Resolver
    1. Receives user request for a website and fetches associated IP address
2. Root name Server
    1. Translating human-readable domain into IP address
    2. There are 13 root servers
        1. The root servers are identified by letters (A-M) and their domain names follow this pattern:
            - [letter].root-servers.net
            - For example: a.root-servers.net, b.root-servers.net, etc.
        2. These root servers handle queries for all top-level domains (TLDs) including:
            - .com (Commercial)
            - .org (Organization)
            - .net (Network)
            - .gov (Government)
            - .edu (Education)
            - .mil (Military)
            - Country code TLDs (like .uk, .jp, .ca)
        3. Each root server directs queries to the appropriate TLD name servers rather than storing TLD information directly
        4. Root servers are **anycasted**
            1. There aren’t 13 total servers just 13 groups of what the server could be. There are more than 13 since the servers are anycasted
3. Top-Level Domain (TLD) name server
    1. Directs Resolver to Authoritative Name server for specific domain
        1. ex: [example.com](http://example.com) will be lead to the **.com** name server
    2. Also **anycasted**
        1. there are many more servers than 13 but there are 13 groups of servers
4. Authoritative Name server
    1. Houses the exact IP addresses
    2. The exact organization that houses the ip address
        1. ex [weather.com](http://weather.com) = the weather channel
5. Caching name servers
    1. A reference of frequently visited servers
        1. ex: 
            
            ```Markdown
            1. www.google.com
            2. www.bing.com
            3. www.github.com
            
            all saved because they’re
            visited frequently by a specific user
            ```
            
    2. Generally handled by ISP
        1. stored in ur network for ex
    3. All names in this list have a TTL (Time to live)
        1. if a certain amount of times passes, the domain name and it’s corresponding IP address will be dropped
        2. saves space for frequently looked up domain names
        3. Can be configured by owner of the domain name
            1. These used to be up to a day but more recently, they’re generally a few minutes to a few hours
  
## Steps to finding ip address
1. Request is received
2. Recursive Resolver receives requests
    1. Prompts root server to figure out which TLD Name server houses the ip address
3. The proper TLD Name server is found
    1. (The group that the ip address belongs in)
4. The authoritative server housing the ip address returns the ip address
5. If the website is frequently requested, it’s cached
or
1. User Query: [www.example.com](http://www.example.com)
2. Local Cache Check: Is the IP cached? If not, proceed.
3. Recursive Resolver: Queries root servers.
4. Root Servers: Refer to .com TLD servers.
5. TLD Servers: Refer to authoritative name servers for [example.com](http://example.com).
6. Authoritative Name Servers: Provide the IP address for [www.example.com](http://www.example.com).
7. Result Returned: IP address is sent back to the user.
### Visualized
png
```Markdown
[Your Device]
     |
     v
[Recursive Resolver] --queries--> [Root Server]
                                    |
                                    v
                          [TLD Name Server]
                                    |
                                    v
                           [Authoritative Server]
                                    |
                                    v
                        [IP Address Returned]
```
## Anycast
A technique that’s used to route traffic to diff destinations depending on factors like location, congestion, or link health
- W/ root servers, many servers are given the same IP address and anycast is used to route traffic to the one that is closest to the server
- Allows global coverage
- Load balancing
- Improved performance
  
## DNS and UDP
DNS uses **UDP** for the **transport layer rather than UDP**
- UDP is all about sending the connection through w/o complicated overhead
    - allows DNS to just do it’s job, especially since DNS itself already has a system for enabling accurate domain name → IP address lookup
- A single DNS lookup and it’s response can fit inside of the UDP datagram which makes them a good fit
  
### UDP ex
With UDP there are about 8 packets sent between computers
- If this fails, the DNS server just asks again which is the same error handling that a TCP connection would do at the transport layer
### EX w/ TCP
png
If TCP was used, there would be 44 packets send between computers _minimum_ for the whole process
- UDP is primary used for DNS lookups
- In the case of the dns lookup not being able to fit in a UDP datagram, a TCP connection is used instead
    - can handle a larger set of data by splitting the data
# Name Resolution(DNS) in practice
  
## Resource Record
[[Resource Record]]
  
## Anatomy of a Domain name
[[Anatomy of a domain name]]
  
## DNS Zone
[[DNS ZONE]]
  
# Dynamic Host Configuration Protocol
[[Overview of Dynamic Host Configuration Protocol (DHCP)]]
DHCP in action
  
# NAT - Network Address Translation
[[NAT - Network Address Translation]]
  
# VPN - Virtual Private Networks
The extension of a private or local network to hosts that might not be on the same local network
- Commonly used for employees to access a network while not in office
- VPNs are considered a tunneling protocol - meaning to provide access to a network not locally available
png
- The connection allows for the device to connect to connect to resources internally available from the VPN server as if it were apart of that network locally
  
## Connecting offices
png
A VPN can be used to connect 2 different offices that can act as a single network to share resources
### Two-factor Authentication
Technique used to require more than a username and password to authenticate a connection
- VPNs were one of the first spaces where this was used
  
  
# Proxy services
[[Proxy services]]