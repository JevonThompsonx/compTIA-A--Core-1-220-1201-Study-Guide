---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Network Types]] | [[Internet Connection Types]] | [[VLANS and VPNs]] | [[Network Devices]]

Acts as a single network, but spans across multiple physical locations
- Useful for businesses
- Connections multiple smaller networks like **LANs** or **MANs**
  
- [[#Ex]]
- [[#How is a WAN connected]]
    - [[#WAN Router]]
        - [[#How WAN routers work]]
- [[#Data transmission]]
- [[#Pros v Cons]]
    - [[#Pros of WAN]]
    - [[#Cons of WAN]]
- [[#SD-WAN]]
    - [[#Features]]
    - [[#How SD-WAN works: ]]
  
# Ex
png
In an example of 2 business locations, the area where the business ends their network is the ==**Demarcation point**==
The location between each _Demarcation point_ **ISP**’s actual core network is called ==**local loop**==
The local loop would be
- A T carrier line
- A high speed optical
- Connects to the provider’s local regional office
  
# How is a WAN connected
  
## WAN Router
Networking device that connects local a **LAN(also called WAN endpoints)** to a **WAN.** Routes data packets between LAN and WAN, enabling communication between different locations
The **WAN** is connected w/ multiple devices/techniques using routers, switches and other networking devices
1. **Routing :**
    1. Determines best path for data to travel
2. **Traffic Management:**
    1. Prioritizes and manages network traffic to ensure optimal performance
3. **Security:**
    1. Provides firewall, VPN, and encryption to secure data during transit
4. **Protocol support:**
    1. Supports WAN protocols such as MPLS, PPP, and Ethernet
    2. **Packet Switching**
        1. Messages are broken into multiple packets, each containing a header w/ info to reassemble. Packets are triplicated and compared against each other to detect corruption (2/3 should match). If data cannot reassembled a new request is made
    3. **Frame Relay**
5. **Centralized:**
    1. **Deduplication**
        1. Prevents file duplicates by storing a single copy in a central location
6. **Local Caching:**
    1. Stores data rather than sending a new request for the same data. Can work alongside deduplication
7. **Traffic Shaping:**
    
    Optimizes networking by controlling net traffic flow
    
    - **Bandwidth Throttling**
        - Controls net traffic volume during peak times
    - **Rate Limiting**
        - Caps max speeds if necessary
    - **Complex Algorithm use**
        - Classify and priotizes data to give preference to important traffic
            - ex: prioritizing LAN-to-LAN traffic over public internet speed
### How WAN routers work
**Data Packet Handling:**
When a device on the LAN sends data to a remote location, the WAN router receives the data packet and determines the best path to the destination.
**WAN Connection:**
The WAN router connects to the WAN via technologies like MPLS, leased lines, or broadband.
- costly
**Traffic Optimization:**
The router prioritizes critical traffic (e.g., VoIP or video conferencing) to ensure smooth performance.
**Config:**
The WAN is setup manually, requiring manual adjustments by network admins for changes
# Data transmission
Data is transmitted over the distance using:
1. **Leased Lines -** Dedicated connections (T1, T3 etc…)
2. **MPLS (Multiprotocol Label Switching):** A high-performance WAN technology that routes data efficiently.
3. **VPN (Virtual Private Network):** Encrypted connections over the internet for secure communication.
4. **Satellite or Cellular Networks:** Used in remote or mobile environments.
# Pros v Cons
## Pros of WAN
1. **Geographical Reach:**
    1. WANs enable communication and data exchange across large distances.
2. **Scalability:**
    1. WANs can be scaled to accommodate growing businesses or additional locations.
3. **Improved Collaboration:**
    1. WANs enable seamless communication and collaboration between geographically dispersed teams.
## Cons of WAN
1. **Cost:**
    1. WANs can be expensive to set up and maintain, especially for global or high-capacity networks.
2. **Complexity:**
    1. Managing a WAN requires specialized knowledge and expertise.
3. **Latency:**
    1. Data transmission over long distances can introduce latency, affecting real-time applications like VoIP or video conferencing.
  
# SD-WAN
Modern approach to **WAN** management using **Software Defined networking (SDN)** principles.
- Simplifies WAN management
- performance
- reduced cost compared to WAN w/ hardware
- centralized unit that configs connected devices
## Features
1. **Central Control -** Uses centralized controller to manage and config all devices in network
2. **Dynamic Path Selection -** Automatically selects best path for traffic based on real time conditions
3. **Multiple Connection Types -** Can mix connection types (MPLS, broadband, LTE) to reduce cost and optimize speed
4. **Application-Aware Routing -** prioritizes traffic based on app
5. **Security -** Integrates advance security features
    1. encryption
    2. firewalls
    3. threat detection
  
## How SD-WAN works:
1. **Edge Devices:**
    1. Uses Edge devices at each location to connect to WAN
2. Centralized Controller:
    1. Central controller manages edge devices, applying policies and optimizing traffic
3. Dynamic Routing:
    1. Continuously monitors network conditions and dynamically routes traffic over best path available
4. Cloud integration:
    
    1. SD-WAN can directly connect to cloud services, improving performance for cloud-based apps