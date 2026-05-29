---
Created: 2025-01-06T23:29
tags:
  - Bits-and-Bytes-of-Computer-Networking
Description: Physical & Data link layers
---
#devNotes/courseraNotes/networking/Module1/Intro


- [[#Intro 🐣]]
    - [[#Protocols]]
    - [[#Node]]
    - [[#Computer Networking]]
    - [[#TCP/IP Model for networking]]
- [[#TCP/IP - five layer network model 🐔]]
    - [[#1. Physical Layer]]
    - [[#2. Data Link Layer/ Network interface]]
        - [[#Ethernet ]]
    - [[#3. Network Layer / Internet layer]]
        - [[#Internetwork]]
        - [[#Data Link vs Network Layer]]
        - [[#Network Layer Ex: ]]
    - [[#4. Transport Layer]]
    - [[#5. Application Layer]]
    - [[#7 OSI layers]]
- [[#Layer1 (Physical) 🚠🚡 - Networking cables]]
    - [[#Parts that make up physical layer 🖥️]]
    - [[#Cables 🚠]]
        - [[#Cabling tools]]
- [[#Layer 2 (Data Link) 💽 - Hubs and Switches]]
    - [[#Cables]]
    - [[#Hub]]
    - [[#Network Switch / Switching hub]]
    - [[#Ethernet and MAC addresses]]
    - [[#Unicast, Multicast, and Broadcast]]
    - [[#Dissecting an Ethernet Frame]]
- [[#Routers - Layer 3 (Network) 🧩]]
    - [[#Core ISP router]]
    - [[#Server and Clients 📤 📥]]
    - [[#Node]]
    - [[#Server]]
    - [[#Client]]
    - [[#Something]]
# Intro 🐣
Communication between computers can be thought of similar to how people talk to each other in that there are **general standards** that are followed and if these are deviated from, there might be some confusion
- Greetings
- Goodbyes
- Needing to speak the same language
  
## Protocols
The defined set of standards computers must follow are **Protocols**
  
## Node
A device connected to the network
## Computer Networking
Name given to the full scope of how computers communicate
Ensures
- Computers connect
- Computers understand each other
- Messages are repeated if not follow delivered
## TCP/IP Model for networking
png
  
# TCP/IP - five layer network model 🐔
## 1. Physical Layer
Physical devices that interconnect computers
Includes
- Specifications for the network cables & connectors that join devices together
## 2. Data Link Layer/ Network interface
Responsible for defining a common way of interpreting network device signals
ex:
### Ethernet
standards to define a protocol responsible for getting data to nodes on the same network or link
## 3. Network Layer / Internet layer
Allows diff networks to communicate w/ each other through devices known as routers
### Internetwork
A collection of networks connected together through routers
- EX:
    - The internet
### Data Link vs Network Layer
Data link is responsible for connected devices in a single connection, the network layer is responsible for connecting a network of computers
**Ex**
When a home computer connects to the internet, that’s the network layer in action
### Network Layer Ex:
**IP** - Internet protocol
## 4. Transport Layer
Sorts out which client and server programs are supposed to get specific data
_or_
Ensures reliable data delivery between applications, handles flow control and error recovery.
## 5. Application Layer
The topmost layer where network applications and their protocols operate.
## 7 OSI layers
7. Application: Provides different services to the application  
6. Presentation: Converts the information  
5. Session: Handles problems which are not communication issues  
4. Transport: Provides end to end communication control  
3. Network: Routes the information in the network  
2. Data Link: Provides error control  
1. Physical: Connects the entity to the transmission media
# Layer1 (Physical) 🚠🚡 - Networking cables
## Parts that make up physical layer 🖥️
- Devices
- Means of transmitting **bits** across computer network (cables)
## Cables 🚠
Connects diff devices together, allowing data transfer.
Most can be split into 2 types:
[[Copper]]
[[Fiber ( Fiber Optic Cables) 👓]]
### Cabling tools
[[Cabling tools]]
# Layer 2 (Data Link) 💽 - Hubs and Switches
Primary devices used to connect computer’s on a single network (LAN - local area network)
## Cables
Allow point to point network connects
- Only connects devices at each end of cable
## Hub
Physical layer device that allows connections from many computers at once
- Devices connected to the hub will be able to communicate with each other at the same time
    - It’s up to the individual computer to determine if the data was meant for them or another computer connected to the hub
        - at some point, a collision domain occurs
**Collision domain**
A network segment where only once device can communicate at a time
- If multiple systems try to send data at once, the electrical pulses sent across the cable can interfere with each other
- This issue is the main reason hubs are rare
## Network Switch / Switching hub
A data link layer device that physically connects computers using LAN similar to a hub but instead of sending all of the data at once to all connected computers, the switch can interpret the data to figure out then send the data to it’s proper recipient
### Full-Duplex Communication
Allows network switch devices to transfer data to & from devices simultaneously
### Bandwidth use
- Much more efficient data transfer
## How
1. Learning - the switch records a device’s MAC address and associates it with the port of the device
2. Forwarding - when data is sent, the switch uses it’s lookup table to determine which port to send data to
  
## Ethernet and MAC addresses
[[Ethernet]]
[[MAC Address]]
## Unicast, Multicast, and Broadcast
### Unicast
Data meant for one receiving address. Will be sent to all devices connected but only interpreted by one
- Ethernet uses a certain lookup condition to check if data being sent is unicast
    - If the least significant bit in  
        the first octet of a destination address is set to zero,it means that ethernet frame  
        is intended for only the destination address.  
        
### Multicast
Will be sent to all devices connected but uses a criteria other than MAC address to be receieved
- If the least significant bit in  
    the first octet of a destination address is set to 1,it means that ethernet frame  
    is intended for only the destination address.  
    
- Devices can be configured to receive these transmissions
### Broadcast
Sent to all devices on a LAN
**How**
Broadcast address is set to FF:FF:FF:FF:FF
## Dissecting an Ethernet Frame
[[Dissecting an Ethernet frame]]
# Routers - Layer 3 (Network) 🧩
Device that knows how to forward data to independent networks
- Uses IP data to determine where to send data
1. Data is received from local devices
2. Data is sent to ISP
    
    1. **core ISP router** takes over
    
      
    
### Core ISP router
ISP router that handles data transfer between consumer devices
**Border Gateway Protocol** (BGP)
Protocol for let’s routers learn the best route to forward traffic
- Routers share data with each other via BGP
## Server and Clients 📤 📥
## Node
Device connected to the internet
## Server
_Something_ that sends data to _client_ that requests data
- Also a term to describe the primary purpose of a node
    - an email _server_
## Client
_Something_ requesting data from a _server_
## _Something_
Nodes don’t have to be just whole computers. Individual programs on a device may be servers or clients as well
- When computers are connected to the internet they switch from being a server/client depending on their tasks
    - a computer may have many nodes that are clients while also having nodes that are servers
    - A email server, is the client of a D.N.S server but since it’s role is to serve emails to a client, it is the server for the client that requests emails