---
tags: [study/networking]
created: 2026-05-19
---
- [[#Instantiation ]]
- [[#TCP States]]
    - [[#Listen]]
    - [[#SYN_SENT]]
    - [[#SYN-RECIEVED]]
    - [[#Established]]
    - [[#Fin_WAIT ]]
    - [[#CLOSE_WAIT ]]
    - [[#Closed]]
- [[#Full Duplex Connection]]
- [[#Sockets in practice]]
  
Instantiation of an end-point in a potential TCP connection
- Endpoint for sending or receiving data cross network
- ports by themselves are just the gateway but nothing happens unless a program opens a socket on the specified port number
# Instantiation
Actual implementation of something defined elsewhere
TCP sockets require something else to instantiate them
  
# TCP States
## Listen
An TCP socket is ready and waiting for incoming connections
- Happens on the server side only
  
## SYN_SENT
A synchronization request has been sent, but the connection hasn’t been established yet
- Client side only
## SYN-RECIEVED
A socket prev in **LISTEN** state has received a sync request and sent a SYN/ACK back
- Hasn’t received the final ACK from the client yet
- server side only
  
## Established
The TCP connection is in working order and both sides are free to send each other data
- Client and server side
  
## Fin_WAIT
Fin has been sent but corresponding ACK hasn’t been received yet
  
## CLOSE_WAIT
The connection has been closed at the TCP layer, but the application that opened the socket hasn’t released its hold on the socket yet
  
## Closed
Connection is fully terminated and connection is no longer possible
  
  
# Full Duplex Connection
TCP sockets enable two way communications - Both devices can send and receive data at the same time
  
# Sockets in practice
1. **Create the Socket**
    1. Both client and server create sockets using system calls (e.g., `socket()` in C or Python).
2. **Bind to an Address (Server Only)**
    1. The server binds its socket to a specific IP address and port number.
3. **Listen for Connections (Server Only)**
    1. The server listens for incoming connection requests.
4. **Establish a Connection**
    1. When a client wants to communicate, it connects to the server's socket.
5. **Data Exchange**
    1. Both ends can now send and receive data using the connection.
6. **Close the Connection**
    1. Once the communication is complete, the connection is closed.