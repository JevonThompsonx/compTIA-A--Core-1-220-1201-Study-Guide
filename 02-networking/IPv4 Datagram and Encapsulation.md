---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Introduction to IP]] | [[IPv4 and Ipv6]] | [[Dissecting an Ethernet frame]] | [[Dissecting TCP segment]]

- [[#IP datagram]]
- [[#Parts of the datagram]]
    - [[#Header]]
    - [[#Body]]
  
IP datagrams are similar in function to the ethernet frames used at the physical layer
- They are a certain structure used for data transfer w/ meta data attached to the data
# IP datagram
Highly structure series of fields that are strictly defined
  
# Parts of the datagram
## Header
png
1. **Version:** Indicates the IP protocol version
    1. **IPv4** is the most common
    2. **IPv6** is the most modern
    3. 4 bits ( 1/2 byte)
2. **Header Length:** Specifies the length of the header in 32-bit words
    1. 4 bits (1/2 byte)
    2. Almost always 20 bytes (20 * 8 bits) for IPv4
    3. 20 bytes is the minimum for an ip header
3. **Type of Service:** Defines quality of service parameters
    1. There are services that let the router determine which datagrams are more important than others
    2. 8 bits (1 byte)
4. **Total Length:** Total length of the datagram (header + data)
    1. 16 bits ( 2 bytes)
    2. indicates total length of the ip datagram it’s attached to
    3. max size of a single datagram is the largest num u can rep w/ 16 bits ( 65,535)
        
        1. if the total data is larger than what can fit into a single datagram, the data is split into individual packets
        
        png
        
        - When data is split, the receiving end can identify that the split data is together by seeing that the value in the identification field for the set of data is the for the same transmission
5. **Identification:** Used for identifying fragments of a datagram
    1. 16 bits
    2. Used to group messages together
6. **Flags:** Control fragmentation of the datagram
    1. Indicates if the data is allowed to be fragmented or if it’s already been fragmented
        
        **Fragmentation**
        
        Taking a single IP Datagram and splitting it up into several smaller Datagrams
        
        1. Data fragmentation can vary per network settings (thought most should be the same). If the settings are different, the allowed size for the fragmented data may be different
            1. If the data moves a network w/ a larger allowed data size to a smaller one, the data is fragmented even more
        2. After the fragmented data is received it’s put back together using the data from the **fragment offset**
7. **Fragment Offset:** Indicates position of fragment in original datagram
    1. Useful in putting back fragmented data together
8. **Time to Live (TTL):** Limits datagram lifetime to prevent endless loops
    1. 8 bit field
    2. Indicates how many router hops data can traverse before it’s discarded
    3. Can be visualized as a number that lessens every time the data hops from one router to another & dies when it reaches 0
9. **Protocol:** Identifies the next level protocol (TCP, UDP, etc.)
    1. 8 bit field
    2. TCP/UDP - most common
10. **Header Checksum:** Error detection for the header
11. **Source IP Address:** 32-bit address of the sender
12. **Destination IP Address:** 32-bit address of the intended recipient
13. **IP Options:** Optional field for additional control information
    1. primarily used for testing
14. Padding field - series of 0s used to make sure datagram is the correct size
    1. useful since the ip options field is optional
## Body
The ip address datagram is encapsulated in a ethernet frame body so that it is the package of the ethernet frame