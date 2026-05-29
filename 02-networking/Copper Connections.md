---
tags: [study/comptia/a]
created: 2026-04-13
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Network Cables]] | [[568A and 568B Colors]] | [[Fiber Connectors]] | [[Optical Fiber]]

# Copper Connections

## RJ11 Connector

png

- **6-position, 2-conductor (6P2C)** modular connector
	- Some cables wire additional conductors (4 or 6), which technically makes them RJ14 or RJ25 respectively
- Used for **telephone (POTS)** and **DSL** connections

## RJ45 Connector

png

- **Registered Jack type 45**
- **8-position, 8-conductor (8P8C)** modular connector
- Standard connector for **Ethernet networking** (Cat5e, Cat6, Cat6a, etc.)

### RJ11 vs. RJ45 Comparison

png

| Feature | RJ11 | RJ45 |
|---|---|---|
| Positions/Conductors | 6P2C (up to 6P6C) | 8P8C |
| Physical size | Smaller | Larger |
| Primary use | Telephone, DSL | Ethernet LAN |
| Compatible cable | Telephone cable | Twisted pair (Cat5e+) |

RJ11 is physically smaller than RJ45 because it has fewer pin positions.

> **[Added]** An RJ11 plug can physically fit into an RJ45 jack but should never be inserted -- it can damage the RJ45 contacts. The reverse (RJ45 into RJ11) is physically impossible due to size difference.

## F Connector (Coaxial)

png

- Used with **coaxial cable** for cable television and cable internet
- **DOCSIS (Data Over Cable Service Interface Specification)** defines the standard for transmitting data over coaxial cable infrastructure
- Threaded screw-on connection provides a secure fit

png

> **[Added]** DOCSIS 3.1 supports download speeds up to approximately 10 Gbps. The F connector uses a 75-ohm impedance coaxial cable (RG-6 is the most common residential type).

## Punchdown Block

png

- Individual conductors are **punched down** (pressed) into insulation displacement contacts (IDCs) using a punchdown tool
- Used in **patch panels** and **66/110 blocks** for structured cabling termination
- The punchdown tool simultaneously seats the wire and trims the excess

png

> **[Added]** **110 blocks** are the modern standard for Cat5e and above. Older **66 blocks** are used for telephone (voice) only. A punchdown tool with the correct blade type (110 or 66) is required for proper termination.

## USB Connectors (1.1/2.0 and 3.0)

Standard copper data connections used across nearly all peripheral devices.

png

png

| Connector Type | Description | USB Standard |
|---|---|---|
| **USB Type-A** | Flat rectangular; host/PC side | 1.1, 2.0, 3.0 |
| **USB Type-B** | Square with beveled top; device side | 1.1, 2.0, 3.0 |
| **Mini-USB** | Smaller Type-B variant | 2.0 |
| **Micro-USB** | Thinnest Type-B variant | 2.0, 3.0 |
| **USB-C** | Reversible 24-pin | 3.x, 4.0 |

## USB-C

- **24-pin double-sided** reversible connector -- can be inserted either orientation
- Carries USB data, DisplayPort video, Thunderbolt, and power delivery over a single cable

## Molex

png

- **4-pin peripheral power connector** used inside desktop PCs
- Provides **+12 V** and **+5 V** DC power
- Legacy connector -- used for older hard drives, optical drives, and case fans
- Keyed to prevent incorrect insertion

## Power Supply Connectors

png

> **[Added]** Key ATX power supply connectors include: **24-pin ATX** (main motherboard power), **4/8-pin EPS** (CPU power), **6/8-pin PCIe** (GPU power), **15-pin SATA power** (storage drives), and **4-pin Molex** (legacy peripherals).

## Lightning

png

- **Apple proprietary** 8-pin connector used on iPhones (pre-iPhone 15) and some iPads
- Delivers higher power output than Micro-USB
- **Reversible** -- can be inserted in either orientation (similar to USB-C)

> **[Added]** Apple transitioned from Lightning to USB-C starting with iPhone 15 (2023). Lightning supports USB 2.0 speeds (480 Mbps) on most devices.

## DB9 (DE-9) Serial Connector

png

- **9-pin D-subminiature** connector for **RS-232 serial communication**
- Used for legacy device management: serial console connections to switches, routers, and UPS devices
- Largely replaced by USB-to-serial adapters in modern environments

> **[Added]** The correct technical name is **DE-9** (E = 9-pin shell size), though "DB9" is the widely used informal name. RS-232 serial runs at speeds up to 115.2 Kbps and is still used for out-of-band management of network infrastructure.

## CompTIA Exam Anchors

- **RJ11** = 6P2C, telephone/DSL; **RJ45** = 8P8C, Ethernet
- **F connector** = coaxial, cable TV/internet, DOCSIS standard
- **Punchdown blocks**: 110 blocks for Cat5e+ data; 66 blocks for legacy voice
- **USB-A** (host side), **USB-B** (device side), **USB-C** (reversible, universal)
- **Molex** = 4-pin, +12 V/+5 V legacy peripheral power
- **Lightning** = Apple proprietary 8-pin, reversible, replaced by USB-C in 2023
- **DB9 / DE-9** = RS-232 serial, 9 pins, used for console/management connections

> **TL;DR:** Copper connectors on the A+ exam include RJ11 (telephone), RJ45 (Ethernet), F connector (coax/DOCSIS), punchdown blocks (structured cabling), USB types A/B/C, Molex (legacy power), Lightning (Apple proprietary), and DB9 (RS-232 serial). Know the pin counts, form factors, and primary use cases for each.
