---
tags: [study/networking]
created: 2026-05-19
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Introduction to IP]] | [[Dissecting an Ethernet frame]] | [[Ethernet]] | [[Network Devices]]

# MAC Address

## What is it?
A globally unique identifier attached to an individual network interface

## How are they unique?
It's a really long number — 2^48 = 281 trillion unique possibilities

## Format
48-bit number, represented by six groupings of 2 hexadecimal numbers

### Hexadecimal
A way to represent numbers using 16 digits

### Octet
Any number that can be represented by 8 bits

### Organizationally Unique Identifier (OUI)
The first 3 octets of a MAC address, assigned by IEEE to manufacturers

The last 3 octets are organized any way the manufacturer wants, assigned once per address globally

## Structure
- 48-bit address, shown as 6 hex octets (e.g., `00:1A:2B:3C:4D:5E`)
- **First 3 octets (OUI)**: Identifies the manufacturer
- **Last 3 octets**: Device-specific serial number

## How MAC Addressing Works
- MAC addresses operate at Layer 2 (Data Link layer) of the OSI model
- ARP (Address Resolution Protocol) maps IP -> MAC on a local network
- Switches build MAC address tables to learn which port leads to which MAC
- MAC addresses are globally unique (burned into NIC at factory)

## Switching Behavior
- Switch receives frame -> looks up destination MAC in MAC table
- If found: forward only to that port (reduces collisions)
- If not found: flood to all ports (unknown unicast)
- Broadcast MAC (`FF:FF:FF:FF:FF:FF`) -> floods to all ports

## CompTIA Exam Anchors
- MAC addresses are Layer 2 (hardware); IP addresses are Layer 3 (logical)
- Switches forward by MAC; Routers forward by IP
- MAC filtering on SOHO routers restricts which devices connect (weak security)
- ARP resolves IP -> MAC; `arp -a` shows the local ARP table

> **TL;DR:** MAC = physical NIC address (48-bit). Switch forwards by MAC table. ARP maps IP to MAC.
