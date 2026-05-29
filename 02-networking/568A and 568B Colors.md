---
tags: [study/comptia/a]
created: 2026-04-13
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Copper Connections]] | [[Network Cables]] | [[Cabling tools]]

# T568A and T568B Wiring Color Standards

## Overview

The Ethernet cable wiring standard is defined in the **ISO/IEC 11801** cabling standards document and implemented through TIA/EIA-568 specifications.

## TIA (Telecommunications Industry Association)

- Created the standard for structured cabling inside commercial buildings
- Defines which wire conductors connect to which pins on an RJ45 connector
- Specifies two color-code schemes: **T568A** and **T568B**

png

- Both schemes use the same **RJ45 (8P8C)** connector; they differ only in the **pin-to-wire color assignment**
- **T568B is the most commonly used** standard in commercial installations
	- Organizations typically pick one standard and use it consistently throughout the facility
- **Never mix wiring schemes** on different ends of the same cable unless intentionally creating a crossover cable

## Pin Assignments

| Pin | T568A Color | T568B Color |
|---|---|---|
| 1 | White/Green | White/Orange |
| 2 | Green | Orange |
| 3 | White/Orange | White/Green |
| 4 | Blue | Blue |
| 5 | White/Blue | White/Blue |
| 6 | Orange | Green |
| 7 | White/Brown | White/Brown |
| 8 | Brown | Brown |

> [Notice] that T568A and T568B only swap the **green pair (pins 1,2)** and the **orange pair (pins 3,6)**. Pins 4, 5, 7, and 8 are identical in both standards.

## Cable Types by Wiring Scheme

| Cable Type | End 1 | End 2 | Use Case |
|---|---|---|---|
| **Straight-through (patch)** | T568B | T568B (or both T568A) | PC to switch, PC to router |
| **Crossover** | T568A | T568B | Switch to switch, PC to PC (legacy) |

> **[Added]** Most modern network devices support **Auto-MDI/MDI-X**, which automatically detects and adjusts for straight-through or crossover cables. This makes crossover cables largely unnecessary in current networks, but the concept is still tested on the CompTIA A+ exam.

## Termination References

png

png

**Keystone jacks** have the T568A and T568B color schemes printed directly on them, providing a visual guide during termination.

png

## CompTIA Exam Anchors

- **T568A** and **T568B** define the wire color-to-pin mapping for RJ45 connectors
- T568B is the **most commonly used** standard in commercial environments
- The two standards differ only in the placement of the **green and orange pairs** (pins 1/2 and 3/6)
- **Straight-through cable**: same standard on both ends (T568B-to-T568B)
- **Crossover cable**: T568A on one end, T568B on the other (swaps transmit and receive)
- **Auto-MDI/MDI-X** on modern devices eliminates the need for crossover cables
- Never mix wiring standards within the same installation unless creating a crossover cable

> **TL;DR:** T568A and T568B define which colored wires go to which pins on an RJ45 connector. T568B is the dominant standard. The only difference is that the green and orange pairs swap positions. Same standard on both ends = straight-through cable; different standards on each end = crossover cable. Modern Auto-MDI/MDI-X makes crossover cables largely obsolete.
