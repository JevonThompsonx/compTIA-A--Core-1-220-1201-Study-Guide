---
tags: [study/networking]
created: 2026-05-19
---
Each part of the domain name, tells something about it
Ex = www.google.com
  
- [[#Top Level Domain (TLD) ]]
- [[#Domain name]]
    - [[#Domains]]
- [[#Subdomain ]]
- [[#Fully qualified domain name (FQDN) ]]
# **Top Level Domain (TLD)**
The last part of a domain name
- There are only a certain number of TLDs available
- most common
    - .com
    - .net
    - .edu
    - .gov
- country specific
    - .de - germany
    - .cn - china
- Vanity TLDS
    
    Since the internet has grown, the original TLDs have become crowded so vanity TLDs have become available
    
    - .museum
    - .pizza
The assignment and defining of TLDs is handled by **ICANN**
## **ICANN**
The internet corporation for assigned names and numbers
- Sister organization to IANA
  
# Domain name
www.**google**.com
## Domains
Used to demarcate where control moves from a TLD name server to an authoritative name server
- Managed by a third party outside of ICANN
- Can be registered by any individual or company as they end in a predefined TLD
  
# Subdomain
**www.**google.com
the first part of a domain address is known as the subdomain or host name
  
# Fully qualified domain name (FQDN)
The combined subdomain, domain name and TLD
  
Section: means the characters in between the dots
DNS can support up to 127 levels of domain in total if each section is a single character
- All sections must add up to 255 chars or less
- Each section can only be 63 chars long
- The dots are included in the character count
ex: www.google.bing.arc.browser.search.give.me.info.com