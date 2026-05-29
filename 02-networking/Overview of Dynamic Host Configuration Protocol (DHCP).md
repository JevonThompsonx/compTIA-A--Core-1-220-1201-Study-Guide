---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[DHCP - Dynamic Host Configuration Protocol]] | [[Assigning IP Addresses]] | [[Introduction to IP]] | [[Network Services]]

## Intro
Every computer on a modern network need to have these four things
- IP address
- ==Subnet mask==
- ==Gateway==
- ==Name server==
The highlighted 3 are likely the same for every node on the network
The ip address needs to be diff on every node
DHCP solves this ^
  
## What is it?
An appl layer protocol that automates the config process of hosts on a network, simplifying the process of setting up multiple devices on a single network
  
## How?
1. Device connects to network and sends a **DHCPDISCOVER** message to find a DHCP server
    1. broadcast to all devices on network since clients don’t yet have IP addresses
        
        png
        
        - Since there is no ip address given yet, the request is sent from 0.0.0.0:68
2. DHCP server responds w/ **DHCPOFFER** to send available IP addresses and other network config settings(subnet mask, default gateway, DNS servers)
    
    png
    
    - The Client machine would be able to tell that it is the target of this offer by the inclusion of it’s MAC address
3. Client selects one of the offered ip addresses and sends **DHCPREQUEST** to confirm choice
    
    1. The selected option is removed from the available list
    
    png
    
4. **DCHP** Server responds w/ **DHCPACK** message confirming ip address assignment and giving client full network config
    
    png
    
    - The source IP from the server is sent as it’s actual address now
## Types of DHCP ip address allocation
### Dynamic Allocation
Range of IP address set aside for client devices and a single ip address is assigned when requested
- Most common config of DHCP
- **The IP address of a device might be diff every time it connects to the network**
    - within the list of available ips ofc
  
### Automatic Allocation
Range of IP addresses set aside for assignment so whenever the same device reconnects it is given the same IP address it had before
  
### Fixed Allocation
Requires manual list of MAC addresses and corresponding IP addresses
- If no MAC address→ IP address pair is found, there might be a default to Automatic/Dynamic Allocation or not allowing internet access at all
  
  
### Components of DHCP
1. **DHCP Server:**
    1. Device that manages pool of IP addresses and assigns them
        1. router or dedicated server
        2. listens on **UDP port 67**
2. **DHCP Client:**
    1. Device that requests and receives config
        1. computer, smartphone, IoT device, etc..
        2. Listens on **UDP port 68**
3. **IP Address Pool:**
    1. Range of IP addresses available
4. **Lease Time:**
    1. Duration that the IP address is assigned to client
        1. after expiration, client requests new ip address
5. **Subnet mask:**
    1. Defines network & host portions of the IP address
6. **Default Gateway:**
    1. IP address of router that connects local network to other networks (the internet)
7. **DNS Servers:**
    1. IP addresses of the DNS servers used to resolved domain names
## Benefits of DHCP
1. **Automation**: Eliminates the need for manual IP address configuration, reducing human error.
2. **Efficiency**: Reuses IP addresses dynamically, ensuring optimal use of available addresses.
3. **Scalability**: Easily supports large networks with many devices.
4. **Centralized Management**: Network administrators can manage IP addresses and configurations from a single DHCP server.
5. **Reservations:**
    1. A specific IP address or range of IP addresses can be assigned to specific devices based on their MAC address
  
## DHCP Lease Process
1. **Lease Assignment:** When a client first connects to the network, it is assigned an IP address with a specific lease time.
2. **Lease Renewal:** When half of the lease time has passed, the client attempts to renew its lease by sending a DHCPREQUEST to the server.
3. **Lease Expiration:** If the lease expires and the client cannot renew it, the IP address is returned to the pool and can be assigned to another device.
  
## Example Scenario:
1. **Initial Connection:** When your laptop connects to the Wi-Fi, it sends a **DHCPDISCOVER** message.
    
2. **Router Response:** The router (DHCP server) responds with a **DHCPOFFER**, offering an IP address like 192.168.1.10.
3. **Acceptance:** Your laptop sends a **DHCPREQUEST** to accept the offer.
4. **Configuration:** The router confirms with a **DHCPACK**, and your laptop is now configured with:
5. IP address: 192.168.1.10
6. Subnet mask: 255.255.255.0
7. Default gateway: 192.168.1.1
8. DNS server: 8.8.8.8
  
## Other uses of DHCP
Can be used to assign Network Time protocol servers
### Network Time protocol (NTP)
Used to keep all computers on a network synchronized in time