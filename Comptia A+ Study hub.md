---
tags: [study/comptia/a]
created: 2026-05-12
---
#education/CompTIA/A/Hub

# CompTIA A+ Study Hub

> **Exams:** Core 1 (220-1101 / 220-1201) · Core 2 (220-1102 / 220-1202)
> Use this hub to navigate all study material. Each domain links to dedicated notes.

---

## 🗂️ Quick Navigation

## Start Here

1. [[How to pass comptia a+]] — understand exam format, WRAP method, and how to study.
2. [[Comptia Study Guide v2]] — use as the main walkthrough for the current exam series.
3. Follow the Core 1 path below in order: Mobile Devices -> Networking -> Hardware -> Virtualization & Cloud -> Troubleshooting.
4. Use [[CompTIA/game/CompTIA A+ Quiz]] after each domain to check recall.
5. Finish with [[Comptia A+ Practice test]] or [[Comptia A+ Practice Test v2]] for longer exam-style review.

## Recommended Core 1 Path

> Best order for most learners: [[Laptop Hardware]] and [[Mobile Devices]] -> [[Network Types]] and [[Introduction to IP]] -> [[Motherboard Form Factors]] and [[Storage Devices]] -> [[Comptia Study Guide v2]] virtualization section -> [[Network Tools]] and troubleshooting scenarios.

## Last-Minute Review

- [[Common Ports]]
- [[Wireless Network Standards]]
- [[Network Cables]]
- [[Storage Devices]]
- [[BIOS]]
- [[POST and Boot Errors]] — Beep codes, boot order, CMOS battery, MBR repair
- [[Network Tools]]

---

## Core 1 First

| Step | Focus | Best Notes |
|------|-------|------------|
| 1 | Mobile Devices | [[Laptop Hardware]] · [[Mobile Devices]] · [[Display Types]] |
| 2 | Networking | [[Network Types]] · [[Introduction to IP]] · [[Common Ports]] · [[Wireless Network Standards]] |
| 3 | Hardware | [[Motherboard Form Factors]] · [[Overview of Memory]] · [[Storage Devices]] · [[BIOS]] |
| 4 | Virtualization & Cloud | [[Comptia Study Guide v2]] |
| 5 | Troubleshooting | [[Network Tools]] · [[Comptia A+ Practice test]] |

---

| Domain | Core 1 | Core 2 |
|--------|--------|--------|
| Mobile Devices | [[Laptop Hardware]] · [[Mobile Devices]] · [[Display Types]] | — |
| Networking | [[Network Types]] · [[Network Devices]] · [[Common Ports]] · [[Wireless Network Standards]] | [[VLANS and VPNs]] |
    - [[SOHO Router Configuration]] — DHCP, NAT, port forwarding, guest networks, common setup
| Hardware | [[Motherboard Form Factors]] · [[Overview of Memory]] · [[Storage Devices]] · [[BIOS]] · [[RAID - Redundant Array of Independent Disk]] | — |
| Virtualization & Cloud | *(see Study Guides)* | — |
| Hardware Troubleshooting | *(see Practice Tests)* | — |
| Operating Systems | — | [[Operating Systems Intro - Basic Commands]] · [[Operating Systems - Permissions]] · [[Operating Systems - Users and Groups]] |
| Security | — | *(see Study Guides)* |
| Software Troubleshooting | — | *(see Practice Tests)* |
| Operational Procedures | — | *(see Study Guides)* |

---

## 📚 Core Study Material

### Study Guides
- [[Comptia Study Guide v1]] — Full walkthrough, Core 1 + Core 2, analogies + exam flags
- [[Comptia Study Guide v2]] — Detailed guide, 1200 series, updated content
- [[How to pass comptia a+]] — WRAP study method, exam format, test-taking strategies

### Best Way To Use This Vault
- Learn the big idea first in [[Comptia Study Guide v2]] or [[Comptia Study Guide v1]].
- Use the domain lists below to drill details one note at a time.
- Use [[CompTIA/game/CompTIA A+ Quiz]] when you want fast recall practice.
- Use the practice tests when you want longer, exam-style sessions.

### Practice Tests
- [[Comptia A+ Practice test]] — 90-question exam (1101 / 1102) with full answer key
- [[Comptia A+ Practice Test v2]] — 90-question exam (1201 / 1202) with full answer key

---

## 🔌 Domain 1: Mobile Devices

**Learn first:** [[Laptop Hardware]] and [[Mobile Devices]]

**Memorize:** connector names, display types, docks vs port replicators, laptop replaceable parts

**Practice:** identify what part or connector fits the scenario

**Common exam traps:** mixing up [[Adapters and Converters]] vs [[Peripheral Cables]], or confusing display tech names

- [[Laptop Hardware]] — SO-DIMM, M.2, Wi-Fi cards, biometrics, SIM/eSIM, GPS
- [[Mobile Devices]] — USB connectors, NFC, Bluetooth, hotspot/tethering
- [[Display Types]] — LCD (TN/IPS/VA), OLED, Mini-LED, resolution, refresh rate, PPI, color gamut
- [[Video Cables]] — HDMI, DisplayPort, VGA, DVI
- [[Peripheral Cables]] — USB types, Thunderbolt, eSATA
- [[Adapters and Converters]]

---

## 🌐 Domain 2: Networking

**Learn first:** [[Network Types]], [[Introduction to IP]], and [[Network Devices]]

**Memorize:** [[Common Ports]], Wi-Fi standards, cable categories, IP ranges, and DHCP/DNS behavior

**Practice:** read short scenarios and decide what tool, protocol, or device solves the problem

**Common exam traps:** mixing TCP vs UDP, confusing APIPA with static addressing, and mixing up copper/fiber connector names

### Fundamentals
- [[Network Types]] — LAN, WAN, PAN, MAN, SAN, WLAN definitions
- [[Introduction to IP]] — TCP vs UDP, OSI layers, ports and sockets
- [[IPv4 and Ipv6]] — Address structure, private ranges (RFC 1918), CIDR, NAT
- [[Assigning IP Addresses]] — Static, DHCP, APIPA (169.254.x.x)
- [[Common Ports]] — Master port reference table (all exam ports)

### Infrastructure
- [[Network Devices]] — Router, Switch, AP, Firewall, PoE, Cable/DSL modem, ONT, NIC
- [[VLANS and VPNs]] — VLAN segmentation, 802.1Q trunking, VPN types
    - [[SOHO Router Configuration]] — DHCP, NAT, port forwarding, guest networks, common setup
- [[Network Services]] — DHCP, DNS, NTP, SNMP
- [[DHCP - Dynamic Host Configuration Protocol]] — DORA process, leases, reservations
- [[DNS Configuration]] — A, MX, CNAME, TXT records
- [[NAT - Network Address Translation]]
- [[Proxy services]]

### Cables & Physical Layer
- [[Network Cables]] — Cat5e/Cat6/Cat6a, UTP vs STP, plenum-rated, 100m limit
- [[Copper]] — Twisted pair, crosswalk, duplex modes, RJ45
- [[Copper Connections]] — Pinouts, straight-through vs crossover
- [[568A and 568B Colors]] — Wiring color standards
- [[Fiber Connectors]] — LC, SC, ST, MTRJ
- [[Optical Fiber]] — Single-mode vs multimode, distance ratings
- [[Cabling tools]] — Crimpers, punchdown tools, cable testers
    - [[Cable Testing Tools]] — Crimper vs punchdown, tone probe, cable tester, multimeter, loopback

### Wireless
- [[Wireless Network Standards]] — 802.11a/b/g/n/ac/ax comparison, RFID, NFC
- [[Wireless Network Technologies]] — Authentication, WPA2/WPA3, SSID
- [[IEEE 802.11 Major update list]]

### Internet & WAN
- [[Internet Connection Types]] — Satellite, Fiber, Cable/DOCSIS, DSL, Cellular, WISP
- [[Wide Area Network]] — WAN technologies and topology
- [[Mobile networks]] — Cellular generations, 5G

### Protocols (Deep Dive)
- [[Dissecting an Ethernet frame]]
- [[Dissecting TCP segment]]
- [[Ethernet]]
- [[MAC Address]]
- [[IPv4 Datagram and Encapsulation]]
- [[Network Tools]] — ping, tracert, nslookup, ipconfig

---

## 🖥️ Domain 3: Hardware

**Learn first:** [[Motherboard Form Factors]], [[Overview of Memory]], and [[Storage Devices]]

**Memorize:** RAM types, storage interfaces, RAID levels, motherboard slots, and video cable capabilities

**Practice:** compare technologies side by side and pick the best fit for a build or repair

**Common exam traps:** mixing form factor with interface, and mixing speed-focused RAID with safety-focused RAID

### Motherboard & CPU
- [[Motherboard Form Factors]] — ATX, MicroATX, Mini-ITX with dimensions
- [[motherboard compatibility]] — Socket types, chipsets
- [[motherboard connections]] — Headers, connectors, power
- [[MotherBoard Expansion Slots]] — PCIe, PCI, M.2 slots
- [[BIOS]] — Legacy BIOS vs UEFI, boot options, fast startup, TPM
- [[POST and Boot Errors]] — Beep codes, boot order, CMOS battery, MBR repair

### Memory
- [[Overview of Memory]] — DIMM vs SO-DIMM, DRAM, SDRAM, DDR generations

### Storage
- [[Storage Devices]] — HDD, SSD, NVMe, SATA, M.2 interface comparison
- [[RAID - Redundant Array of Independent Disk]] — RAID 0/1/5/6/10 comparison
- [[CompTIA A+ Troubleshooting Methodology]] — The 6-step process (exam-critical order)
- [[ESD and Safety Procedures]] — ESD protection, PSU safety, fuser safety, fire safety
- [[Storage Cables]] — SATA, SAS, NVMe connections

---

## ☁️ Domain 4: Virtualization & Cloud

**Learn first:** the virtualization and cloud section inside [[Comptia Study Guide v2]]

**Memorize:** Type 1 vs Type 2 hypervisors, SaaS/PaaS/IaaS, and cloud characteristics like elasticity

**Practice:** map each scenario to the correct service model or VM type

**Common exam traps:** confusing cloud service models and overthinking simple VM resource questions

> See [[Comptia Study Guide v2]] — Virtualization & Cloud section

Key topics: Type 1 / Type 2 hypervisors, IaaS / PaaS / SaaS, rapid elasticity, resource pooling

---

## 🔧 Domain 5: Hardware & Network Troubleshooting

**Learn first:** the CompTIA troubleshooting order, then common hardware/network symptoms

**Memorize:** the 6-step troubleshooting flow, printer symptoms, boot issues, and network failure clues

**Practice:** use scenario questions and explain why each wrong answer is wrong

**Common exam traps:** skipping steps in the methodology and choosing a repair before confirming the cause

> See [[Comptia A+ Practice test]] and [[Comptia A+ Practice Test v2]] for scenario-based questions

- [[Network Tools]] — Diagnostic commands (ping, ipconfig, tracert, nslookup)
- [[BIOS]] — POST codes, boot errors
- [[POST and Boot Errors]] — Beep codes, boot order, CMOS battery, MBR repair
- [[RAID - Redundant Array of Independent Disk]] — Drive failure scenarios
- [[CompTIA A+ Troubleshooting Methodology]] — The 6-step process (exam-critical order)
- [[ESD and Safety Procedures]] — ESD protection, PSU safety, fuser safety, fire safety

---

## 💻 Domain 1 (Core 2): Operating Systems

- [[Operating Systems Intro - Basic Commands]] — Windows + Linux CLI, file system navigation
- [[Operating Systems Intro - File and Text Manipulation]] — grep, find, text editing
- [[Operating Systems - Permissions]] — NTFS permissions, Linux chmod
- [[Operating Systems - Users and Groups]] — User accounts, groups, admin

---

## 📖 Reference & Glossary

- [[Fundamentals Glossary]] — Comprehensive IT terms reference
- [[Networking Glossary]] — Networking-specific definitions
- [[Common Ports]] — Quick port number lookup

---

## 🎮 Interactive Study Game

- [[CompTIA/game/CompTIA A+ Quiz]] — Core 1 interactive quiz with study mode, exam mode, and weak-domain review

---

## 📊 All CompTIA A+ Notes (Auto-Index)

```dataview
TABLE file.name AS "Note", file.mtime AS "Last Modified"
FROM ""
WHERE contains(file.tags, "education/comptia/A") AND file.name != "Comptia A+ Study hub"
SORT file.name asc
```

---

## 📝 Practice Test Results & Missed Topic Deep Dives

| Test | Score | Weak Areas | Notes |
|------|-------|------------|-------|
| 220-1201 Practice Test 9 | 56% (14/25) | USB specs, SATA specs, Thunderbolt, RS-232 | [[A+ Practice Test 9 Study Notes]] |
| — | — | Previously: SMTP, port numbers | [[Comptia Practice Tests Results]] |

### Quick References for Missed Topics:
- [[USB SATA Thunderbolt Flash Cards]] — Drill mode for weak areas
- [[A+ 220-1201 Exam Objectives Connectors and Cables]] — One-page spec reference
- [[Comptia Practice Tests Results]] — Full test log with checkboxes
