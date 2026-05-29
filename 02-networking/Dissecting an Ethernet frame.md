---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Ethernet]] | [[MAC Address]] | [[Dissecting TCP segment]] | [[Introduction to IP]]

- [[#Data packet]]
- [[#Ethernet Frame]]
    - [[#Visual]]
        - [[#Preamble]]
        - [[#destination address - MAC address 🗾]]
        - [[#Source address - MAC Address 📍]]
        - [[#Ether-type field]]
        - [[#VLAN header]]
        - [[#Payload 👾]]
        - [[#Frame Check Sequence - FCS]]
- [[#Ex of data transfer & CRC ]]
# Data packet
All-encompassing term for any single set of binary data being sent across a network link
- Not tied to the data link or any other layer
- a concept for sending data from point A to B
  
# Ethernet Frame
Highly structure collection of info presented in a specific order
- Allows network interfaces at physical layer to convert a stream of bis into meaningful data
- Almost all sections are mandatoru
- most have fixed sizes
## **Visual**
png
### Preamble
1. 8 bytes /64 bits long
    1. can split self into 2 sections
    2. 1 7 bytes a series of 1s & 0s
        1. Acts as a buffer between frames
        2. also used by network interfaces to synchro internal clocks to regular data sent speed
    3. SFD - Start frame Delimiter
        
        Signals to a receiving device that the preamble is over and actual frame contents start after
        
        1. last byte of preamble
### destination address - MAC address 🗾
Hardware address of recipient
- 6 bytes
### Source address - MAC Address 📍
Hardware address of sender
- 6 bytes
### Ether-type field
1. 16 bits long ( 16 x 8bytes)
2. Used to describe protocol of the contents of frame
or
### VLAN header
1. might be found instead of ether-type field
2. Indicates frame as VLAN frame
3. if vlan frame is present, it is followed by ether type field
    
    **Virtual Lan VLAN** 💻
    
    Technique that lets u have multiple logical LANs on the same physical machine
    
    png
    
    - VLANS are used in conjunction w/ switch to seperate diff forms of traffic
        - ex:
            - phones on vlan1
            - computers on vlan2
### Payload 👾
Actual data being transported
- Everything not a header
- gen size = 46-1500 bytes of data
    
    - contains all the data from upper 3 layers
    
    png
    
### Frame Check Sequence - FCS
Number that represents a **checksum** value for entire frame
1. 4 bytes
**Checksum**
Used for data validation
- **File Integrity Verification:**
    - Ensure files downloaded or copied are intact.
    - Example: Verifying a Linux ISO file with a provided SHA-256 checksum.
- **Data Transmission:**
    - Detect errors in network packets during transmission (e.g., TCP/IP uses checksums).
- **Database Consistency:**
    - Verify data consistency between backups or mirrored systems.
- **Software Development:**
    - Validate dependencies (e.g., npm packages include checksums for integrity checks).
- **Digital Security:**
    - Ensure message or file integrity in secure communications.
Ex of using checksum
1. Check website for provided checksum value
    
    ```Plain
    9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
    ```
    
2. calculate checksum 
    
    ```Bash
    sha256sum example.iso
    ```
    
3. Compare values
    1. if values are the same, the data is what it is supposed to be
### Cyclical Redundancy check - CRC
Mathematical calculation done to create a number representing a larger amount of data
- An important concept for data integrity, and is used all over computing, not just network transmissions
- How the checksum value is calculated
- data that is unchanged should always provide the same checksum value
    - that way u can tell if the data has been altered
    - also tells if data is corrupted
# Ex of data transfer & CRC
1. Data is sent
    1. Ethernet frame is created w/ all of it’s parts
2. Checksum is calculated and attached to Ethernet frame
3. Data is sent
4. Data is received
5. Data checksum is evaluated on receiving side
6. if checksum value is diff a protocol at a higher layer is used to determine next steps
    1. Ethernet does not take action, it just reports the results