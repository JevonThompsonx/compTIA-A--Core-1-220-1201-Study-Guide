---
tags: [study/comptia/a]
created: 2026-02-21
---
If we think of the internet as a highway, the IP (Internet Protocol) is our method of delivering information across that highway. It traverses the global interconnected net 

TCP and UDP are the boxes of data. The boxes are packaged differently depending on if it's a tcp box or a udp box. TCP/UDP is the box **packaging the data** while the truck that is **IP**

IP is the truck that delivers the data, tcp and udp are the way that the data is packaged 

## Simple data transfer example 

png

This is an ethernet transfer of data. The packaging for this ethernet transferred data has the **ethernet header**, **ethernet payload** and **ethernet trailer**. Having these dedicated header and trailer sections helps to separate the data itself from the information being transferred along with the data. eg of this info: 
- where this data is going
- where this data is from
- metadata for the data

## TCP and UDP 
- two different ways to send data across network connected devices 
- operates at osi layer 4
- Multiplexing
	- tcp and udp using many different applications at the same time 

### TCP 

A more formal sort of connection between devices for transporting data 
- Considered a **reliable connection oriented** data transfer method since TCP is oriented in a 2 way connection sort of way. The devices involved need to confirm their connection start, connection end and any interactions in between.  The device sending the data gets confirmation that the data was received so if the delivery fails or is corrupted, the device sending the data can retry sending. Also in the communication, the client receiving the data can submit that it cannot receive the data or that the speed needs to be throttled. 
	- very 2 way oriented
- as opposed to udp which can be one way without needing to confirm every step 
- slower than udp since confirmations add overhead 

#### Examples 

Some sorts of data transfer prefer TCP for making sure that the data transfer is reliable 

- HTTPS - Hyper Text Transfer Protocol Secure 
- SSH - Secure Shell 
	- resends data using tcp and confirmations using tcp 
	- no work needed on the app level to handle the connection 
- 
### UDP 

A informal data delivery method
- Considered a more **speedy** data transfer method since the confirmations seen in TCP connections are not present 
	- reduces overhead 
- No formal connection start and connection end like in tcp 
	- low overhead
- Since there is no confirmation of receipt, this transfer type is seen as more unreliable/unstable
	- no way involved to confirm data being sent
	- no way to retry the data transfer built in 
	- no control flow
		- sender decides how much data is being sent and it's speed. no valves on the end of the client

#### Making udp reliable 

Data transfer w/ udp can be made reliable by applications specifically keeping track of data being transferred so that it has confirmations, can handle resends, can throttle speed etc. It becomes a choose your own adventure sort of overhead rather than the built in overhead of udp 
#### Examples 
Real time communications use UDP for fast data transfer. 

- VoIP (Voice over IP) prefer udp connections since the data transfer is as fast as possible 
	- no way to rewind time on the call 
	- users can just ask the person on the other end to repeat so it's less needed
- DHCP - Dynamic Host Config Protocol
	- used to automatically assign ip addresses to new devices connected to a network 
- TFTP - Trivial File Transfer Protocol 
	- small amounts of data sent across network 



## Speedy delivery 

Ip addresses are the to and from locations of the data 
	From this ip 
	To this ip 
	Ip addresses describe the exact computer/network that the data is being transferred to 
Ports are the specific applications/services that data is being transferred between. 
	The ip address is the computer. The port is the app 

### General useful info when transferring data
- ip address
- protocol (tcp/udp)
- port number 
	- port number sending from
	- port number going to 

### Non Ephemeral ports (permanent)
Some services use the same port number
- generally from 0 to 1,023 
	- can be anything
- usually on a server or service 
	- mail services, web servers etc are generally always on the same port

### Ephemeral ports (temporary)
- Generally client port numbers
- Generally between 1,024 through 65,535
- Randomly determined in real time by client 
	- the client generates a random port number to send a request to the server's common port (egs below)

TCP ports and UDP ports don't have the same ports
- The numbers on the outside are the same 
- 0 to 65,535 but the underlying method of handling these ports and communication between are not the same 
	- 2 diff services running on port 80 tcp and port 80 udp are completely different

png

png
