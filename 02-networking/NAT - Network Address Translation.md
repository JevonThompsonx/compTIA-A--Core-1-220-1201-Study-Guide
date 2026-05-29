- [[#Nat at the network layer ]]
    - [[#IP masquerading]]
        - [[#EX]]
        - [[#One to many NAT ]]
        - [[#Summary]]
- [[#NAT at the transport layer ]]
    - [[#Port Preservation]]
    - [[#Port Forwarding]]
        - [[#Port forwarding in practice]]
        - [[#Example 2]]
        - [[#Port forwarding benefits]]
    - [[#Summary ]]
- [[#NAT transport vs network ]]
# Nat at the network layer
Technology that allows a gateway, usually a router or firewall, to rewrite source IP on an outgoing IP datagram while retaining original IP in order to rewrite it into the response
  
## IP masquerading
Takes 1 IP address and translates it to another so that outgoing traffic is linked to the router not the specific device. For incoming data transfer, the NAT device(router) will interpret traffic that has it’s ip address to the right device
- for security
- preserving limited IPV4 space
    - allows multiple devices to retain a single ip address
- A technique, not a standard
  
### EX
- A device with a private IP address 192.168.1.10 sends a packet to the internet.
- The NAT device (router) replaces the source IP address (192.168.1.10) with a public IP address (203.0.113.1).
- The destination IP address remains unchanged.
### One to many NAT
One NAT device is used to masked many devices’ private IP addresses to their own unique public IP address
  
### Summary
NAT at the network layer, hides IP addresses by masking private ip addresses w/ public ip addresses
# NAT at the transport layer
On the transport layer, NAT works by using the same ip addresses for all devices connecting but separating them by port numbers
This allows for device to share a single ip address
They are differentiated by the port number alone
## Port Preservation
Source port chosen by a client is the same port used by the router
png
- The Router, changes the destination IP address to it’s own but keeps the port number from the original computer
    - When data transfer comes from the destination port and changed IP address back to computer 1, the same port will be used but the data will be sent back to Computer 1’s ip address
  
## Port Forwarding
A technique where specific destination ports can be configured to always be delivered to specific nodes
  
### Port forwarding in practice
1. **Incoming Traffic**: An external device sends a request to the router's public IP address on a specific port (e.g., 203.0.113.1:80 for HTTP traffic).
2. **Router Configuration**: The router is configured to forward traffic arriving on a specific port to a specific device and port on the local network.
3. **Traffic Redirection**: The router redirects the incoming traffic to the internal device (e.g., 192.168.1.10:80).
4. **Response**: The internal device processes the request and sends a response back through the router to the external device.
png
In the example above, any traffic sent to port 80 on the router 192.168.1.1, will be redirected to the web server’s IP address
When the web server responds, it’s ip address will be rewritten to the router’s
  
### Example 2
png
A business w/ a web server and mail server has it’s router publicly available for connection to the internet. Whenever clients try to reach the domain address of the router, the web server or mail server is connected to depending on the connection type
If emails are sent, they’re sent on port 25 which will go to the mail server
### Port forwarding benefits
- The host ip address is hidden, devices transmitting will only need to know the network(router) ip address
## Summary
NAT at the transport layer, hides IP address by masking private IP addresses w/ one shared ip address and unique port numbers
  
# NAT transport vs network
|   |   |   |
|---|---|---|
|Feature|NAT at Network Layer (Layer 3)|NAT at Transport Layer (Layer 4)|
|What is modified|IP addresses only|IP addresses and port numbers|
|Type of NAT|Static NAT, Dynamic NAT|PAT (Port Address Translation)|
|Use case|One-to-one IP mapping|Many-to-one IP mapping using ports|
|Example|192.168.1.10 → 203.0.113.1|192.168.1.10:5000 → 203.0.113.1:6000|
|Efficiency|Less efficient (requires more public IPs)|More efficient (allows many devices to share one public IP)|