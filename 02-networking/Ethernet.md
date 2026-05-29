---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Dissecting an Ethernet frame]] | [[MAC Address]] | [[Network Cables]] | [[Network Devices]]

Protocol most widely used to send data across individual links
- Abstracts away the need for software at higher level of TCP/IP layers to care about the physical layer and what hardware is in use
- largely unchanged from when first created
png
- Layers 3-5 can operate the same no matter what device is connected
### CSMA/CD
Used to determine when communication channels are clear, and when a device is free to transmit data
**How**
1. Data is sent across devices
    
    png
    
2. If data collision occurs, both devices wait a random interval to resent data
    1. the random intervals makes it so that devices don’t send at the same time
**Collision domain**
When a network segment is a collision domain, it means that all devices on that segment receive all communication across the entire segment.
- A way to know which node the data was from & for is needed
    - enter MAC address

> **[Added]**

## Ethernet Frame Structure

| Field | Size | Description |
|---|---|---|
| Preamble | 7 bytes | Synchronization |
| SFD | 1 byte | Start Frame Delimiter |
| Destination MAC | 6 bytes | Target NIC address |
| Source MAC | 6 bytes | Sending NIC address |
| EtherType/Length | 2 bytes | Protocol type (e.g., 0x0800 = IPv4) |
| Payload | 46-1500 bytes | Data |
| FCS | 4 bytes | Error detection (CRC) |

## Ethernet Speeds & Standards

| Standard | Speed | Cable | Max Distance |
|---|---|---|---|
| 10BASE-T | 10 Mbps | Cat3+ | 100m |
| 100BASE-TX | 100 Mbps | Cat5 | 100m |
| 1000BASE-T | 1 Gbps | Cat5e | 100m |
| 10GBASE-T | 10 Gbps | Cat6a | 100m |

## CompTIA Exam Anchors

- CSMA/CD is how Ethernet handles collisions on a shared medium
- Auto-MDI/X allows crossover detection — modern switches auto-sense
- Half-duplex = one direction at a time; Full-duplex = both directions simultaneously
- Jumbo frames support up to 9000 bytes payload but not tested on A+

> **TL;DR:** Ethernet frame = MAC addresses + payload + CRC. Max copper distance = 100m.
