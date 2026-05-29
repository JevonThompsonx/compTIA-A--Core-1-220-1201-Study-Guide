---
Created: 2025-01-19T16:44
tags:
  - Bits-and-Bytes-of-Computer-Networking
Description: Transport
---
  #devNotes/courseraNotes/networking/Module3/ApplicationLayer  

- [[#Intro|Intro]]
	- [[#Intro#TCP/IP|TCP/IP]]
		- [[#TCP/IP#TCP|TCP]]
	- [[#Intro#IP|IP]]
	- [[#Intro#Transport layer|Transport layer]]
	- [[#Intro#Application Layer|Application Layer]]
- [[#Transport layer|Transport layer]]
	- [[#Transport layer#Multiplexing|Multiplexing]]
		- [[#Multiplexing#Port|Port]]
		- [[#Multiplexing#port exs|port exs]]
		- [[#Multiplexing#Types of ports|Types of ports]]
		- [[#Multiplexing#Socket address/ Socket number|Socket address/ Socket number]]
		- [[#Multiplexing#Types of multiplexing|Types of multiplexing]]
	- [[#Transport layer#Demultiplexing|Demultiplexing]]
		- [[#Demultiplexing#Process|Process]]
	- [[#Transport layer#Exs:|Exs:]]
- [[#Connection-oriented protocol|Connection-oriented protocol]]
- [[#TCP|TCP]]
	- [[#TCP#Dissecting TCP segment|Dissecting TCP segment]]
	- [[#TCP#TCP handshakes|TCP handshakes]]
		- [[#TCP handshakes#Handshake|Handshake]]
	- [[#TCP#Three way handshake - TCP|Three way handshake - TCP]]
	- [[#TCP#Four way handshake - TCP|Four way handshake - TCP]]
	- [[#TCP#TCP Sockets|TCP Sockets]]
	- [[#TCP#Ensuring data integrity|Ensuring data integrity]]
- [[#Connectionless protocols|Connectionless protocols]]
	- [[#Connectionless protocols#UDP|UDP]]
- [[#Port security|Port security]]
	- [[#Port security#Firewall|Firewall]]

  
# Intro
  
## TCP/IP
### TCP
Handles data integrity
Reliable, ordered, and error-checked delivery of data over a network
  
## IP
Handles routing of data
## Transport layer
Allows traffic to be directed to specific network applications
## Application Layer
Allows applications to communicate in a way they understand
  
# Transport layer
Allows traffic to be directed to specific network applications
  
Multiplexing and de multiplexing traffic is the responsibility of the transport layer
  
## Multiplexing
Combining multiple data streams into one output for transmission
- Allows efficient bandwidth use
### Port
16-bit number used to direct traffic to specific services running on a networked computer
- Used to distinguish different applications/services on the same device
    - since each device has the a unique ip address, the ip address is used to identify specific apps/services
        - ex: an apartment building w/ different apartment numbers
- In multiplexing, the ports are used to combine data into a singular stream
- In de multiplexing, ports are used to separate data so that it goes to the correct app/service
- Different services run while requesting or sending data from specific ports
    - this way one app can do multiple things like sending an email while requesting emails to fill an inbox
### port exs
http - 80
ftp - 21
  
### Types of ports
- **System Ports** are identified as ports 1 through 1023. System ports are reserved for common applications like FTP (port 21) and Telnet over TLS/SSL (port 992). Many still are not assigned. Note: Modern operating systems do not use system ports for outbound traffic.
- **User Ports** are identified as ports 1024 through 49151. Vendors register user ports for their specific server applications. The IANA has officially registered some but not all of them.
- **Ephemeral Ports (Dynamic or Private Ports)** are identified as ports 49152 through 65535. Ephemeral ports are used as temporary ports for private transfers. Only clients use ephemeral ports.
### Socket address/ Socket number
When the full ip address and ports are written out, the format is called a socket address/number
ex:
10.1.1.100:80
- Socket address for a http request on 10.1.1.100 as the ip address
10.1.1.100:21
- Socket address for ftp (file transfer protocol)
png
^ Ex of ports being used w/ ip address to separate apps/servers in data transfer
  
### Types of multiplexing
1. Time Division Multiplexing
    1. Dives channels into time slots
    2. Each data stream gets its own dedicated time slot
        1. Ex: Synchronous communication
2. Frequency Division Multiplexing(FDM)
    1. Divides channel into frequency bands
    2. Each data stream transmits using its own unique frequency
        1. ex: Radio and TV
3. Wave Division Multiplexing
    1. Used in fiber optic communication
    2. Each signal transmits using a diff wavelength of light
## Demultiplexing
Reverse of multiplexing. Extracts individual data streams from combined signal at receiving end
- Splits multiplexed signal into original components
- Ensures data reaches correct destination
- Requires knowledge of multiplexing method used
### Process
1. Demultiplexer receives combined signal
2. Uses predefined rules (eg, time slots/frequencies) to separate data streams
3. directs each stream to appropriate receiver
  
## Exs:
**Multiplexing** occurs at the sender's end:
- Multiple application-layer messages (e.g., HTTP, FTP, SMTP) are combined into one transport-layer segment using protocols like TCP or UDP.
- The segment is then transmitted over the network using a single IP address and port.  
      
    
**Demultiplexing** occurs at the receiver's end:
- The transport layer separates the incoming data based on port numbers (e.g., 80 for HTTP, 443 for HTTPS).
- Each segment is delivered to the appropriate application.  
      
    
  
# Connection-oriented protocol
Establishes a connected and uses it to ensure all data has been properly transmitted
  
An example of a connection oriented protocol is **TCP**
  
- As a connection oriented protocol on the transport layer, TCP is in charge of whether a failed data transfer needs to be redone.
    - TCP transfer require a ACK (acknowledgement) in every step of it’s data transfer between machines which puts it in a good position to know if data transfer fails and if it needs to be reiniated
# TCP
## Dissecting TCP segment
[[Dissecting TCP segment]]
  
## TCP handshakes
### Handshake
A way for 2 devices to ensure they’re speaking the same protocol and that they can understand each other
## Three way handshake - TCP
png
1. SYN
    1. One computer sends a SYN(synchronization request) flag to tell the other computer to examine the sequence number field
2. SYN/ACK
    1. The second computer sends back a response w/ a SYN(Sync request) field and an acknowledgement(ACK) of the connection
3. ACK  
    The first computer acknowledges the acknowledgement  
    
4. Once the handshake is complete, the connection is established and both sides can send data
    
    png
    
    Each transfer of data should have the ACK field set so that each computer knows what data has previously been received
    
      
    
## Four way handshake - TCP
png
1. FIN
    1. Computer B says to computer A to end their connection
2. ACK
    1. Computer A acknowledges ending the connection
3. FIN
    1. Computer A says it’s also ready to close the connection
    2. possible for a one way connection to stay open but it’s not common
4. ACK
    1. Computer B acknowledges Computer A ending the connection
  
## TCP Sockets
[[TCP Sockets]]
  
## Ensuring data integrity
TCP ensures data integrity by requiring data transfers to also come w/ many device to device acknowledgements about the data being transferred.
1. Data being transferred send information about the data along w/ it
2. A data checksum is calculated to compare w/ the data
3. acknowledgements are sent to verify that the data has been sent
# Connectionless protocols
For the alternative of having the overhead that comes w/ a connection oriented protocol, a connectionless protocol is useful
  
Connectionless protocols don’t require the same “check if the data has been sent” acknowledgement that happens in connection oriented protocols
  
## UDP
UDP is the most popular example of a connectionless protocol
- Doesn’t support acknowledgements
- Just select destination port and send
    - ex: A video
        - doesn’t require that every single frame transfers so you end up being able to send faster
  
# Port security
Ports allow services to send data to your computer but can also send malware into a client program.  Malicious actors might also use port scanning to search for open and unsecured ports or to find weak points in your network security. To protect your network, you should use a firewall to secure your ports and only open sockets as needed.
  
## Firewall
Blocks traffic that meets certain criteria
- Critical for keeping networks secure
- Can operate at diff levels of a network for security
    - ex:
        - blocking a range of ip address
        - inspect application layer traffic
- Most commonly used at transportation layer
    - blocks traffic from certain ports and allows traffic to certain ports
  
png
An example of a firewall allowing port 80 request but denying requests to any other port