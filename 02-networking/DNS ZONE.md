---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[DNS Configuration]] | [[Resource Record]] | [[Network Services]]

Allows for easier control of multiple levels of a domain
  
- [[#Zone files]]
    - [[#Start of authority(SOA)]]
    - [[#NS Record ]]
- [[#Reverse lookup zone files]]
  
# Zone files
Simple config files that declare all resource records for a particular zone
  
## Start of authority(SOA)
Declares the zone and the name of the name server that is authoritative for it
  
## NS Record
Indicates other name servers that might also be responsible for this zone
  
# Reverse lookup zone files
let DNS resolver ask for an IP and get the FQDN associated with it returned