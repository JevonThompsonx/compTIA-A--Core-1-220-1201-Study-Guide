---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Network Services]] | [[Network Types]] | [[VLANS and VPNs]]

A server that acts on behalf of a client in order to access another service
- Anonimity
- Security
- Content filtering
- Increased performance
  
This is a concept, not a specific implementation of the service.
- Exists at every layer of the 5 layer TCP model
  
## Web proxies
Proxies built for web traffic
png
In the earlier internet, proxies were used as a middle man to increase performance of data transfer from the internet
Data would be cached for speedy responses
  
## Blocking access
A web proxy can be used to deny access to certain sites by interpreting the page before it get’s to the web server and deeming it restricted while connected to the network
  
# Reverse proxy
Service that might appear as a single server to external clients, but represents many servers living behind it
- Useful when a business needs a single frontend for multiple servers
    
    png
    
    - **Load balancing**
  
## Encryption/Decryption
png
Reserve proxy is set up to handle encryption/decryption of data so that web servers are free of the load