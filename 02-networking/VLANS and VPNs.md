---
tags: [study/comptia/a]
created: 2026-04-13
---
> **Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Network Devices]] · [[Network Types]] · [[IPv4 and Ipv6]] · [[Internet Connection Types]]

# VLANs and VPNs

## LAN (Local Area Network)

A LAN is a group of devices connected to the same **broadcast domain** -- any device on the LAN can communicate directly with any other device on the same LAN via Layer 2 (MAC address) forwarding.

png

- In the diagram above, the red devices share one LAN and the blue devices share a separate LAN. There is no direct communication between red and blue without a router
- If the switches are physically co-located, a trunk or uplink cable can connect them to extend or bridge VLANs

## VLAN (Virtual Local Area Network)

A VLAN logically segments a single physical switch into multiple isolated broadcast domains, making devices behave as if they were connected to separate switches.

png

- Devices assigned to the blue VLAN can only broadcast to and communicate with other blue VLAN members
- Devices on different VLANs **cannot communicate** without a Layer 3 device (router or Layer 3 switch) performing **inter-VLAN routing**

png

### VLAN Configuration

- VLAN membership is typically assigned **per switch port** (port-based VLANs)
- Inter-VLAN communication (crosstalk) can be enabled or disabled via routing rules on the router or Layer 3 switch
- **Trunk ports** carry traffic for multiple VLANs between switches using 802.1Q VLAN tagging

> **[Added]** VLANs improve **security** (isolate sensitive traffic), **performance** (reduce broadcast domain size), and **management** (group devices logically regardless of physical location). 802.1Q is the IEEE standard for VLAN tagging on trunk links. Each VLAN is identified by a **VLAN ID** (1-4094).

## VPN (Virtual Private Network)

A VPN creates an encrypted tunnel over a public network (typically the internet), allowing secure communication between remote endpoints as if they were on the same private network.

- Encryption prevents data from being intercepted or read by unauthorized parties (man-in-the-middle protection)

### VPN Concentrator

A VPN concentrator is a dedicated device (or software service) that handles encryption and decryption for VPN tunnels.

- Often integrated into a firewall appliance
- Deployment options:
  - **Hardware-based**: Specialized cryptographic acceleration hardware (higher throughput)
  - **Software-based**: VPN software running on general-purpose hardware (more common for consumer/small business use)

### VPN Types

| VPN Type | Description | Connection | Always On? | Common Use |
|----------|-------------|------------|------------|------------|
| **Client-to-Site** (Remote Access) | Remote device connects to a corporate network via VPN client software | Client software connects to a VPN concentrator | Optional (can be configured as always-on) | Remote workers, mobile users |
| **Site-to-Site** | Connects two or more physical office networks over the internet | Firewall-to-firewall tunnel | Yes (persistent) | Branch offices, data center interconnection |

> **[Added]** Common VPN protocols include **IPsec** (Internet Protocol Security), **SSL/TLS VPN** (often used for client-to-site via a web browser), and **WireGuard** (modern, lightweight). **Split tunneling** routes only corporate-bound traffic through the VPN while general internet traffic goes directly out -- this reduces VPN bandwidth usage but may be a security concern. **Full tunnel** routes all traffic through the VPN.

## CompTIA Exam Anchors

- **LAN**: Devices in the same broadcast domain; communicate via Layer 2 (MAC addresses)
- **VLAN**: Logically segments one physical switch into multiple broadcast domains; uses 802.1Q tagging on trunk ports
- **Inter-VLAN routing**: Requires a router or Layer 3 switch to allow communication between VLANs
- **VPN**: Encrypted tunnel over a public network; protects data in transit
- **Client-to-site VPN**: Remote user connects via software client; can be on-demand or always-on
- **Site-to-site VPN**: Permanent tunnel between two networks, typically firewall-to-firewall
- **VPN concentrator**: Handles encryption/decryption; often integrated into the firewall
- **Split tunneling**: Only VPN-bound traffic goes through tunnel; other traffic goes direct

> **TL;DR:** VLANs logically separate a physical switch into isolated broadcast domains using 802.1Q tagging -- inter-VLAN traffic requires a router. VPNs create encrypted tunnels over public networks: client-to-site for remote users, site-to-site for connecting offices. Know that VLANs improve security/performance by reducing broadcast domains and that VPN encryption prevents man-in-the-middle attacks.
