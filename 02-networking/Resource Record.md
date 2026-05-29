---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[DNS Configuration]] | [[DNS ZONE]] | [[Network Services]]

Is used to store information about domain names and their associated resources.
  
- [[#Resource Record Types]]
    - [[#A Record (Address Record) ]]
        - [[#Round Robin ]]
    - [[#AAAA Record/ Quad A Record (IPv6 Address Record) ]]
    - [[#CNAME (Canonical Name Record) ]]
    - [[#MX (Mail Exchange Record) ]]
    - [[#SRV (Service record) ]]
    - [[#Text Record (TXT) ]]
# Resource Record Types
## **A Record (Address Record)**
Maps a domain name to an IPv4 address.
- Example: [example.com](http://example.com) → 192.0.2.1
- Used for resolving a domain name to its corresponding IPv4 address.
- A single, A record may have a single domain name but a domain name may have multiple A records
    - ex:
        - 192.0.2.1 leads to [example.com](http://example.com)
        - [example.com](http://example.com) may have many ip addresses that are all under that domain name
            - having multiple ip addresses is beneficial because a website can have many different servers across different locations that all lead back to it. Doing this allows **Round Robin**
### Round Robin
A concept that involves iterating over a list of items one by one in a orderly fashion
**Steps**
1. When a domain name is searched, a list of the available IP addresses are given
    
    ex
    
    ```JavaScript
    10.1.1.2
    10.1.1.3
    10.1.1.4
    10.1.1.1
    ```
    
2. The connection be attempted in the order they appear in the list
    1. if a connection fails, a connection with the next available IP address is attempted
3. The next time a computer tries to connect using the same domain name, the list of ip addresses they are given will be in a different order
**Benefits**
- Load balancing
- Backup ip address if needed to connect to
## **AAAA Record/ Quad A Record (IPv6 Address Record)**
Maps a domain name to an IPv6 address.
Example: [example.com](http://example.com) → 2001:0db8:85a3::8a2e:0370:7334
Similar to the A record but for IPv6 addresses.
## **CNAME (Canonical Name Record)**
Maps an alias (subdomain) to another domain name (canonical name).
Example: [www.example.com](http://www.example.com) → [example.com](http://example.com)
Used for creating aliases or pointing subdomains to the same IP address as the main domain.
  
**Benefit**
- Allows changing just the ip address for the _canonical name(_the one that the alias’ lead back to) if needed
## **MX (Mail Exchange Record)**
Specifies the mail server responsible for accepting email messages for a domain.
- Example: [example.com](http://example.com) → [mail.example.com](http://mail.example.com)
- Includes a priority value to determine the order of mail servers.
## **SRV (Service record)**
Used to define the location of various specific services
- Example: _sip._tcp.example.com → 10 60 5060 [sipserver.example.com](http://sipserver.example.com/)
- Includes priority, weight, port, and target information.
- While MX (mail) is used for just the mail service, the SRV can be used for everything else
    - ex: a calendar service
## **Text Record (TXT)**
Originally intended to be used only for associating some _descriptive text_ with a domain name for human consumption
More recently used to give additional data for computers to process
- Commonly used for config services entrusted to other orgs
    - ex: providing additional info to email service provider