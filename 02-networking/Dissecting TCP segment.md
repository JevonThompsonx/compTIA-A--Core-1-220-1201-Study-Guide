---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Dissecting an Ethernet frame]] | [[Introduction to IP]] | [[Common Ports]] | [[IPv4 Datagram and Encapsulation]]

- [[#TCP Segment]]
- [[#TCP header]]
- [[#TCP Control Flags]]
    - [[#URG (1 bit): Urgent Pointer is valid]]
    - [[#ACK (1 bit): Acknowledgment field is valid]]
    - [[#PSH (1 bit): Push function for prompt delivery]]
    - [[#RST (1 bit): Reset the connection]]
    - [[#SYN (1 bit): Synchronize sequence numbers]]
    - [[#FIN (1 bit): No more data from sender]]
  
  
png
The TCP segment is encapsulated in the IP datagram which is encapsulated in the ethernet frame
- The payload section of the internet frame is the IP datagram
- The payload section of the IP datagram is the TCP segment
# TCP Segment
Made up of a TCP header and a data section
- The payload section of the TCP segment is where the application layer places it’s data
# TCP header
png
1. Source Port(16 bits)
    1. Port number for Source application of the data
        1. A high numbered port chosen from a special section of ports known as ephemeral ports
    2. Useful for sending the data back to the requesting application/service
2. Destination Port(16 bits)
    1. The port of the service the traffic is intended for
3. Sequence number(32 bits)
    1. 32-bit number used to keep track of where in a sequence of TCP segments this one is expected to be
    2. Needed because large data is split up and the sequence number is used to put it back together in the correct order
    3. Used to order packets.
    4. Indicates the position of the first byte of data in this segment relative to the start of the data stream.
    5. **Key Use:** Ensures that data arrives in the correct order.
4. Acknowledgment Number (32 bits)
    
    The number of the next expected segment
    
    - If the ACK flag is set, contains the next expected sequence number from sender
    - Key Use: Confirms receipt of data up to a specific byte
        
        png
        
    - In the example above,
        - the sequence number is 1 meaning this data is the first in line
        - The acknowledgment number says to expect 2 next
5. Data Offset (4 bits)
    
    4-bit number that communicates how long the TCP header for this segment is
    
    1. Indicates TCP header size
    2. Minimum Value: 5 (20 bytes)
    3. Key Use: Helps locate start of data payload
6. Reserved (3 bits)
    1. Reserved for future use
    2. Set to zero in current implementations
7. Flags (9 bits)
    1. URG (1 bit): Urgent Pointer is valid
    2. ACK (1 bit): Acknowledgment field is valid
    3. PSH (1 bit): Push function for prompt delivery
    4. RST (1 bit): Reset the connection
    5. SYN (1 bit): Synchronize sequence numbers
    6. FIN (1 bit): No more data from sender
8. Window Size (16 bits)
    1. Specifies size of sender's receive buffer
    2. Key Use: Controls data flow before acknowledgment
9. Checksum (16 bits)
    
    Specifies the range of sequence numbers that might be sent before an acknowledgement is requited
    
    1. Error-checking for header and data
        1. verifies validity
    2. Makes sure time isn’t wasted sending data that isn’t received
    3. Key Use: Ensures data integrity
10. Urgent Pointer (16 bits)
    
    Points to urgent data sequence number
    
    1. Key Use: Prioritizes certain data with URG flag
    2. Generally not used
11. Options (Variable Length)
    
    Sometimes used for more complicated flow control protocols
    
    1. Maximum Segment Size (MSS): Largest handleable segment
    2. Window Scaling: Enhances window size
    3. Padding: Ensures header is 32-bit multiple
    4. Also rarely used
12. Padding
    
    Used To make sure the data length is a multiple of 32 bits (4 bytes)
    
    Necessary since the data offset field specifies the header length to be in 32-bit words
    
    - Avoids misalignment
13. Data (Variable Length)
    1. Contains the actual payload
    2. Size depends on MSS and other constraints
    3. The payload (application data) follows the header.
    4. The amount of data depends on the **MSS** and other constraints.
  
# TCP Control Flags
### URG (1 bit): Urgent Pointer is valid
Value of 1 indicates that the segment is considered urgent and that the urgent pointer field has more data abt this
- No widespread adoption
### ACK (1 bit): Acknowledgment field is valid
Value of one indicates that the acknowledgement field should be examined
### PSH (1 bit): Push function for prompt delivery
The transmitting device wants the receiving device to push currently-buffered data to the application on the receiving end as soon as possible
  
Generally a buffer is used to more efficiently send data but the PSH flag says to just send the data as soon as possible. Especially useful for very small but meaningful data
### RST (1 bit): Reset the connection
One side of the TCP connection hasn’t been able to properly recover from a series of missing or malformed segments
  
A way from one part of the connection to say it needs to start over to understand the data
### SYN (1 bit): Synchronize sequence numbers
Used when first establishing a TCP connection to make sure the receiving end knows to examine the sequence number field
### FIN (1 bit): No more data from sender
When flag is set to one, it means the connection can be closed because all the data has been sent