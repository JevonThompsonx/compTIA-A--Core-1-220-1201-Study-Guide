---
tags: [study/hardware]
created: 2026-05-19
---
#devNotes/courseraNotes/technicalSupportFundamentals 
```table-of-contents
```
# Basics
Multiple pairs of copper wires inside of a plastic layer
- Most common networking cable
- Common forms of copper twisted-pair cables in networking
    
    - Cat5 - older and mostly phased out because of CrossTalk 👴🏾
    
    - Cat5e 👦🏾
        - replaces Cat5 cables because their internals reduce _crosstalk_
            - makes it so that data is less likely to be re transmitted bc crosstalk caused an error sending data
    - Cat6 👨🏾
        - Shorter maximum distance when used at higher speeds
        - Faster than Cat5e
    
    png
    
    - Differences in how the physical wires are arranged inside these cables affect speed & the wire’s resistance to interference
# **CrossTalk - issue w/ Cat5** ❌
When an electrical pulse on one wire is accidentally detected on another wire
- Results in receiving end not being able to understand data
- higher level protocols have methods for sensing missing data and asking for the data to be resent
    - time consuming
# **How data transfer occurs** ⏭️ ⏪
A standard copper cable emits a constant charge through a copper wire. To adjust the charge as a 1/0, the charge is modulated. Billions of 1s & 0s are sent across the network every second, resulting in data transfer
### Modulation
(In this instance)
A way of varying voltage of a charge moving across a cable. The technique for this in networking is called line coding
  
**Line coding**
Line coding is a technique used in digital communication to  
convert binary data into digital signals for transmission over a communication channel. It involves representing ones and zeros as voltage levels or transitions that can be easily transmitted and interpreted by the receiver  
- Ensures synchronization between transmitter and receiver
- Reduces errors in data transmission
- Optimizes bandwidth utilization
- Maintains signal integrity over the transmission medium
# Standard home connection
1. Connection delivered through coaxial cable and/or fiber cable from ISP
2. Connection fed into gateway modem located in home
3. Modem connected to router/computer via twisted pair ethernet cables
    1. INTERNET YAY
# Twisted pair cables & duplexing
## Twisted pair cable
Most common type of cabling used for connecting computer devices
- Created as a solution for EMI, EFI & crosstalk
    - EMI - Electromagnetic Interference
    - RMI - Radio Frequency Interference
    - Crosstalk - wires touching would interfere which each other’s connection
- Features pairs of copper wires that are twisted together
- Pairs act as single conduit for information
    - Being twisted prevents **crosstalk** from neighboring pairs
- Cost effective solutions that are low level
- Thin, light weight & malleable cables
    - easily moved
    - easily installed
- Range suitable for short distance connections in buildings and homes
- Transmits both data & telephone/voice communication
  
## Types of twisted cables
### Unshielded twisted pair(UTP)
Most common and least expensive ethernet cable in business & homes
- Basic protection
### Shielded twisted pair (STP)
Uses braided aluminum and/or copper shielding to encase the four twisted pairs
- Used in environments where EMI, RFI and crosstalk are issues
### Foiled Twisted pair (FTP)
Uses thin foil shield that wraps around twisted pair bundle
- Used where EMI, RFI and crosswalk are a problem
  
### Straight-through cable
Identified by comparing both ends. Color and stripe are in same position on both ends.
- Gen used to connect computers and routers to hubs and Ethernet switches
    - Ethernet cable can also connect servers to Ethernet switches
Straight-through cable key:
- Computers and routers use:
    - Pins 1 & 2 - Orange wires for sending data
    - Pins 3 & 6 - Green wires for receiving data
- Hubs and switches use:
    - Pins 1 & 2 - Green wires for sending data
    - Pins 3 & 6 - Orange wires for receiving data
# Network Ports and Patch Panels
Twisted pair network cables end with a plug that exposes individual wires
## RJ45
Most common cable plug in computer networking
png
- RJ45 plug connects to RJ45 network port
- ports are directly on device
    
    ex:
    
    - switches have many ports to connect many devices together
    - desktops have one because ethernet is plugged directly into the computer
### **Lights on RJ45 port**
1. **Link LED**
    1. Lit w/ cable is properly connected to 2 devices that are both on
        
        png
        
2. **Activity Led**
    1. Flashes when data is actively transmitted across the cable
        
        png
        
### Wall ports
Some ports are in a building’s wall rather than a device, these ports connect to a patch panel
png
1. Patch panel
    
    png
    
    - Contains many ports
    - Just a container for end points
        - Does nothing else otherwise
    - Connections are connected from switches/routers to provide network access
  
## Duplex Communication
Information flowing from both directions of the cable
- One or two pairs are reserved for unidirectional communication
    - The other 1/2 pairs are used for communicating the opposite direction
### **Full Duplex**
png
When data is received and sent from both ends of a connection at the same time, it’s a full duplex connection
### **Half duplex**
png
If there is an issue(degradation or other damage) in a wire of the connection, the connection may become half duplex
- Communication is possible in both directions but not at the same time
### Simplex communication
Unidirectional data flowing across cable