---
Created: 2025-01-11T15:21
tags:
  - Bits-and-Bytes-of-Computer-Networking
Description: Network Layer
---
#devNotes/courseraNotes/networking/Module2/NetworkLayer


- [[#Intro]]
    - [[#Problem]]
    - [[#Solution]]
- [[#IPv4 Addresses]]
    - [[#What is an IP address]]
- [[#IPv4 Datagram and Encapsulation]]
- [[#IP address Classes]]
- [[#Address resolution protocol (ARP)]]
    - [[#Encapsulation]]
    - [[#ARP table]]
    - [[#ARP in practice]]
- [[#Subnetting]]
- [[#Basic Binary Math]]
- [[#CIDR]]
    - [[#Demarcation point]]
        - [[#CIDR Notation]]
- [[#Routing]]
    - [[#Router]]
    - [[#Basic Routing]]
    - [[#Routing table]]
        - [[#Destination Network]]
        - [[#Next hop]]
        - [[#Total hops]]
        - [[#Interface]]
- [[#Interior Gateway Protocols]]
- [[#Exterior Gateway Protocols]]
    - [[#Edge routers]]
    - [[#IANA - Internet Assigned numbers authority]]
        - [[#Autonomous System Number (ASN) ]]
- [[#Non-Routable Address Space]]
    - [[#Non-Routable Address space]]
        - [[#Nat]]
  
# Intro
## Problem
MAC addresses work as a perfect solution for physical devices connected to each other, but using MAC addresses does not scale for usage over the internet
- MAC Addresses aren’t organized in a specific way
- There are a large amount of worldwide devices
    - with the potential for many more as the internet grows
- Not ideal for communication abt distances
- The way devices learn about each other’s MAC addresses when physically connected doesn’t scale well to devices connected over the internet
  
## Solution
The network layer
# IPv4 Addresses
## What is an IP address
32-bit long (32 * 8 byte) numbers made up of four octets
- The octets are normally described in decimal numbers from 0-255
- ex ✅
    
    png
    
    - Valid bc byte math can be done on each octet and be done to validate it
- ex 2 ❌
    
    png
    
    - Invalid bc byte math cannot validate the octets (they’re larger than what can be represented by 8 bits = 255)
- The format of an IP address is known as dotted decimal notation
## How they are distributed
IP addresses are distributed by the IANA (Internet Assigned numbers authority)
- Not by individual companies that produce internet devices
- Companies are assigned the first
### Impact
Since companies request an amount of IP addresses according to what they use and their expected growth, some companies that requested IP addresses when restrictions were less strict, have a large about of IP addresses that start the same.
- IBM has all the IPv4 ip address
    - 9.x.x.x block (4 sets of 8 octets for IPv4 addresses)
  
## How IP addresses work w/ devices
The ip address is attached to the router so devices still have their individual MAC addresses
- It is up to the router to assign the IP address for devices connected to the internet
    - all devices connected to the same router has the same ip address bc the ip address is attached to the router
## Types of IP addresses
### Dynamic IP address
When most devices are connected to the internet, the ip address is added dynamically
- Generally reserved for clients
### Static ip address
For certain devices, the ip address needs to be configured manually
- generally reserved for servers & network devices
  
# IPv4 Datagram and Encapsulation
[[IPv4 Datagram and Encapsulation]]
  
# IP address Classes
Ex:
png
## Network ID
The part of the ID that identifies the ip address as part of a larger group
- Ex:
    - all IBM IPv4 address start w/ 9.x.x.x
## Host ID
The machine specific part of the ip address
  
## Address class system
A way of defining how the global IP address space is split up
  
1. Class A
    1. first octet is the network id
    2. last 3 octets are the host id
    3. identified by the left most bit being 0xxx
        1. any number from 0-127
        2. ex
            1. 9.0.0.1
2. Class B
    1. first 2 octets are the network id
    2. last 2 octets are the hosts id
    3. identified by left most bit being 10xx
        1. ex
            1. 128.0.2.0
        2. any number from 128-191
3. Class C
    1. first 3 octets are the network id
    2. the last octet is the host id
    3. identified by left bit being 110x
        1. ex:
            1. 192.4.0.0
        2. any number from 192-223
4. Class D
    1. used for multicasting
    2. 224-239
5. Class E
    1. all remaining addresses
    2. only used for testing purposes
    3. unassigned
  
# Address resolution protocol (ARP)
A protocol used to discover the hardware address of a node w/ a certain ip address
  
## Encapsulation
Once a ipv4 datagram is fully formed, it needs to be encapsulated in a ethernet frame
- The transmitting device needs a destination mac address to complete the ethernet frame header
## ARP table
A list of ip addresses and the mac addresses associated w/ them
## ARP in practice
1. A broadcast(Called a **ARP message**) is sent out from the sending machine to request the mac address that the package is meant for
2. The device on network will receive the message and determine if they are the target
3. The target device will send back it’s MAC address to confirm that it is the target ( called an **ARP response**)
4. The host machine will store the devices and their MAC addresses in it’s ARP table so that it doesn’t need to send out another ARP message when it receives a package meant for specific MAC addresses
    1. ARP addresses reset every once in a while to make sure changes are accounted for
# Subnetting
The process of taking a large network and splitting it up into many individual and smaller subnetworks, or subnets
  
- The large network can be divided to assign every router under that network, it’s own network that is then managed by the router
    - Splitting up the network this way allows for network traffic to flow w/o cloggin up one network
    - If all devices are on the same network, security breaches affecting one network would affect all
- **Address classes** give a way to break total global IP space into discreet networks
png
- The R2-R4 devices are routers that are each a subnet of R1 (the core router)
  
png
  
  
## Subnet Masks
32-bit numbers that are normally written out as four octets in decimal
or
A **subnet mask** is a 32-bit number used in IPv4 networking to divide an IP address into two parts:
1. **Network ID**: Specifies the larger network to which the device belongs.
2. **Host ID**: Identifies a specific device within that network or subnet.
- The subnet mask tells the network which part of the IP address belongs to the **Network ID** and which part belongs to the **Host ID**.
- When using subnets, some bits of the IP address will be used as the subnet ID
- The network id is the same for all devices in the same network, the subnet id is the id for the sub network
- When sending data, core routers specifically care about the network id initially - the network id is used to locate the broader network target
    - if the data is for the same broader network, the subnet id is used to determine which sub network
        - when on the proper subnet, the target is found using the host id
### **Analogy: Mail Delivery System**
1. **Network ID (City)**: The network ID is like the city name on a mailing address. It tells the postal service which city (network) the package is destined for.
2. **Subnet ID (Street)**: The subnet ID is like the street name in that city. It narrows down the location to a specific neighborhood or area.
3. **Host ID (House Number)**: The host ID is like the house number. It identifies the exact house on the street where the package needs to be delivered.
  
# Basic Binary Math
png
Binary is used as the best way for computer’s to understand data. 0 and 1 are the only 2 numbers available in binary but there is a standard for representing all whole numbers in binary
png
## Building binary table
Binary can be represented by a table for easier understanding
- The example above is 8 bits/1 byte
- 11001100 = 204
### Ex:
128 64 32 16 8 4 2 1
1 1 0 0 1 10 0
### Explained:
^ In binary 1 represents truth and 0 represents false so if this is a 8 bit number, then starting from one, you double the number until you have 8 numbers to build the graph for binary math
1 2 4 8 16 32 64 128
1 2 3 4 5 6 7 8
^ 8 numbers but the actual table is greatest to smallest
128 64 32 16 8 4 2 1
After building the table, apply the 1s and 0s left to right starting from greatest to smallest
128 64 32 16 8 4 2 1
1 1 0 0 1 10 0 = 204
  
## Finding the maximum number of a bit
To find the maximum number that a certain amount of bits can represent, 2^n is used
### Ex
8 bit 2^8 = 256
- Since the first number in this is 0 , you subtract 1 to find out how much can be represented
    - 256-1 = 255
The maximum 8 bits can represent is 255
  
# CIDR
**[Classless Inter-Domain Routing](https://www.bing.com/ck/a?!&&p=b6bf796935679023a8b929abd5404c72697c67a4310ad02a86fe59dc7e1df55aJmltdHM9MTczNjg5OTIwMA&ptn=3&ver=2&hsh=4&fclid=39d19745-609b-61f2-007c-822d61fb600b&u=a1aHR0cHM6Ly9lbi53aWtpcGVkaWEub3JnL3dpa2kvQ2xhc3NsZXNzX0ludGVyLURvbWFpbl9Sb3V0aW5n&ntb=1)**
Instead of fixed classes (A, B, C, etc.), CIDR uses **prefix notation** to define how many bits of an IP address are used for the network portion.
## Demarcation point
Describes where one network or system ends and another one begins
### **CIDR Notation**
CIDR notation is written as:
IP Address/Prefix Length
- **IP Address**: The starting address of the network.
- **Prefix Length**: The number of bits reserved for the **network portion** of the address.
192.168.1.0/24
  
# Routing
  
## Router
A network device that forwards traffic depending on the destination address of that traffic
- A device with at least 2 network interfaces
    - needs 2 to do it’s job
        - LAN - Local area network
            - the router acts as a gateway for devices in it’s local network to connect to the outside world
        - WAN - Wide area network
            - The network the router is connected to that connects the router to the rest of the world
## Basic Routing
1. Receive data packet
2. Examines destination IP
3. Looks up IP destination network in it’s routing table
4. Forwards traffic to the closest network to it’s destination
5. Repeat until data is at it’s destination
  
## Routing table
png
  
### Destination Network
Contains a row for each network that the router knows about
- Routers generally have a catch-all entry for machines w/ ip addresses it doesn’t have an explicit network listing for
The destination network in a routing table is a critical component that:
- Specifies the target network address range that incoming packets need to reach
- Can be expressed in CIDR notation (e.g., 192.168.1.0/24) to indicate both network address and subnet mask
- May include specific routes for known networks and a default route (0.0.0.0/0) for unknown destinations
For example, a routing table might contain destination network entries like:
- 192.168.1.0/24 - for local network traffic
- 10.0.0.0/8 - for corporate network traffic
- 0.0.0.0/0 - default route for all other traffic
### Next hop
IP address of the next router that should receive data intended for the data destination network
- Might state that the network is directly connected and no network hops are needed
In routing tables, the next hop represents a critical routing concept:
- It specifies the immediate next router's IP address in the path to reach the final destination
- Functions like a "next checkpoint" in the data packet's journey through the network
- Allows routers to make local forwarding decisions without needing to know the complete path
For example:
- If Router A needs to send data to Network Z, its routing table might show:
- Destination: Network Z
- Next Hop: 192.168.1.1 (Router B)
Router A doesn't need to know the full path to Network Z - it only needs to know to send the packet to Router B (192.168.1.1), which will then handle the next forwarding decision.
### Total hops
Total hops in a routing table is a critical metric that represents the number of routers (or "hops") a packet must traverse to reach its destination network. This metric is essential for several reasons:
- It helps determine the most efficient path for data transmission by choosing routes with fewer hops
- Prevents routing loops by tracking how many devices data has passed through
- Enables load balancing by allowing routers to distribute traffic across different paths based on hop counts
For example, if Router A can reach Network X through two different paths:
- Path 1: Router A → Router B → Router C → Network X (3 hops)
- Path 2: Router A → Router D → Network X (2 hops)
Router A would prefer Path 2 because it has fewer total hops, making it generally more efficient.
### Interface
The interface in a routing table indicates the physical or virtual network port through which data packets should be sent to reach their destination network.
- For example, a router might have multiple interfaces like:
- eth0 - for Ethernet connections
- wlan0 - for wireless connections
- wan0 - for wide area network connections
When a packet needs to be forwarded, the router uses this interface information to determine which physical connection to send the packet through. This ensures that data takes the correct physical path toward its destination.
  
# **Interior Gateway Protocols**
[[Interior Gateway Protocols]]
# Exterior Gateway Protocols
Used by routers when they need to share data outside of their organizations
Ex:
Different ISPs need to communicate because users of different ISPs are communicating
  
## Edge routers
Edge routers connect to networks outside of the company owning the edge router so that data connection can occur between the networks
png
  
## IANA - Internet Assigned numbers authority
Non-profit organization that helps manage things like ip address allocation
Also responsible for ASN - **Autonomous System Number** allocation
  
### Autonomous System Number (ASN)
Numbers assigned to individual autonomous systems
- 32 bit numbers
- Usually referred to by single decimal number
    - looked at by humans far less often - not required to be as readable
  
# Non-Routable Address Space
  
**Request for Comments**. RFCs started as a way for academics to discuss how their computers might talk to each other.
An RFC would be published, people would leave comments, eventually a consensus would be formed, and a new standard would be developed. Non-Routable address space was one of the standards
## Non-Routable Address space
Ranges of IPs set aside for use by anyone that cannot be routed to
- Allows for inner communication within it’s network w/o networks outside of it’s network connecting to it
    - not connected to the internet
  
png
General ranges used
  
### Nat
Allows for Non-routable address spaces to connect to the internet