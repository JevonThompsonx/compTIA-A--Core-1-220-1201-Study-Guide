---
tags: [study/comptia/a]
created: 2026-04-13
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Optical Fiber]] | [[Network Cables]] | [[Copper Connections]]

# Fiber Connectors

## ST (Straight Tip) Connector

png

- **Bayonet-style coupling** -- push in and twist clockwise to lock; reverse to remove
- The bayonet mechanism ensures a secure physical connection that resists accidental disconnection
- Uses a **round, keyed ferrule** (2.5 mm)
- Older connector type, commonly found in legacy multimode fiber installations

## SC (Subscriber Connector)

png

- **Push-pull latching mechanism** -- push to lock, pull to release
- No twisting required, making it simpler to connect/disconnect than ST
- Commonly used in **data centers** and telecom environments

png

- Available in **duplex configuration** -- two SC connectors joined side by side for simultaneous send (Tx) and receive (Rx) on separate fibers
- Uses a **square-shaped** 2.5 mm ferrule

## LC (Lucent Connector)

png

- **Latch-clip retention** -- a small lever/clip holds the connector in place; press the clip to release
- Uses a **1.25 mm ferrule** -- half the size of SC/ST ferrules
- Most popular connector in modern deployments due to its small form factor and high port density

png

> **[Added]** The **MT-RJ (Mechanical Transfer Registered Jack)** connector is another compact fiber connector that uses a single ferrule with two fibers (duplex in one connector). It resembles an RJ45 and appears on the CompTIA A+ exam. Also note that **APC (Angled Physical Contact)** connectors have a green boot and reduce back-reflection; **UPC (Ultra Physical Contact)** connectors have a blue boot.

## Fiber Connector Comparison

| Connector | Ferrule Size | Coupling Mechanism | Form Factor | Typical Use |
|---|---|---|---|---|
| **ST** | 2.5 mm | Bayonet (twist-lock) | Round | Legacy multimode installations |
| **SC** | 2.5 mm | Push-pull snap | Square | Data centers, telecom |
| **LC** | 1.25 mm | Latch clip | Small form factor | Modern LAN, SAN, high-density |
| **MT-RJ** | Single dual-fiber ferrule | Latch clip (RJ-style) | Very compact | Duplex in tight spaces |

## CompTIA Exam Anchors

- **ST** = bayonet twist-lock, 2.5 mm ferrule, round -- legacy connector
- **SC** = push-pull, 2.5 mm ferrule, square -- common in data centers, available in duplex
- **LC** = latch clip, 1.25 mm ferrule, small form factor -- most popular modern connector
- Fiber connectors use a **ferrule** to align the glass core precisely
- APC connectors (green) reduce back-reflection; UPC connectors (blue) are standard

> **TL;DR:** The three main fiber connectors for CompTIA A+ are ST (bayonet twist-lock, legacy), SC (push-pull, data centers), and LC (latch clip, small form factor, modern standard). SC and LC are most common today. LC is half the size of SC/ST, enabling higher port density.
