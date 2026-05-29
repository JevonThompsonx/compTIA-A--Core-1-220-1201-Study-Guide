---
tags: [study/comptia/a]
created: 2026-04-13
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Storage Cables]] | [[Video Cables]] | [[Adapters and Converters]] | [[motherboard connections]]

# Peripheral Cables

png

## USB (Universal Serial Bus)

USB simplifies peripheral connectivity by providing a standardized interface for printers, storage devices, keyboards, mice, and more.

### USB Speed Standards

| USB Version | Marketing Name | Max Speed | Max Cable Length |
|---|---|---|---|
| **USB 1.1** | Low Speed / Full Speed | 1.5 Mbps (low) / 12 Mbps (full) | 3 m (low) / 5 m (full) |
| **USB 2.0** | Hi-Speed | 480 Mbps | 5 m |
| **USB 3.0** | SuperSpeed | 5 Gbps | ~3 m (no spec, practical limit) |
| **USB 3.1** | SuperSpeed+ | 10 Gbps | ~3 m |
| **USB 3.2** | SuperSpeed 20 Gbps | 20 Gbps | ~3 m |

png

> **[Added]** USB 3.0 ports and connectors are typically identified by **blue color** on the internal plastic. USB 3.x is backward compatible with USB 2.0 devices, but will run at USB 2.0 speeds. **USB4** (based on Thunderbolt 3) supports up to 40 Gbps and uses USB-C exclusively.

### USB-C Connector

png

- Designed to **replace all previous USB connector types** with a single universal form factor
- **Reversible** 24-pin connector -- can be inserted in either orientation
- USB-C describes the **physical connector shape**, not the signal protocol or speed
- Can carry USB 2.0, USB 3.x, USB4, Thunderbolt 3/4, DisplayPort, and power delivery

## Serial Cables

### DB Serial Connectors

The "DB" designation refers to the D-subminiature connector family; the number indicates pin count.

png

- Most common signal type: **RS-232** (Recommended Standard 232)
	- Industry standard since 1969
	- Originally used for mice, keyboards, modems, and printers
	- Now used primarily with **legacy equipment** and network device console ports

### Serial Console Cables

png

- Provide a **direct management connection** to network devices (switches, routers, firewalls)
- Deliver a serial console session for **CLI-based configuration**
- Connector options: DB9, RJ45 (rollover cable), or USB
- Best method to connect when no network or remote access is available
	- Accesses a **text-based command-line interface** for initial device setup

> **[Added]** A **rollover cable** (also called a console cable) typically has an RJ45 connector on one end and a DB9 (or USB) on the other. Cisco devices traditionally use light-blue rollover cables. Modern devices often include a **USB Mini-B or USB-C console port** instead of or in addition to the RJ45 console port.

## Thunderbolt

High-speed serial interface that carries **data, video, and power** on a single cable. Co-developed by Intel and Apple, based on Mini DisplayPort and PCIe technologies.

### Thunderbolt Version Comparison

| Version | Max Throughput | Connector | Max Length (Copper) | Key Features |
|---|---|---|---|---|
| **Thunderbolt 1** | 20 Gbps (2x 10 Gbps channels) | Mini DisplayPort | 3 m | Dual-channel, daisy-chain |
| **Thunderbolt 2** | 20 Gbps (aggregated) | Mini DisplayPort | 3 m | Aggregated channels for 4K video |
| **Thunderbolt 3** | 40 Gbps (aggregated) | USB-C | 2 m (passive), 60 m (optical) | USB-C connector, daisy-chain up to 6 devices |
| **Thunderbolt 4** | 40 Gbps (aggregated) | USB-C | 2 m (passive) | Dual 4K display support, increased PCIe bandwidth |

png

> **[Added]** Thunderbolt 3 and 4 use the **USB-C connector** but not all USB-C ports support Thunderbolt. Look for the **lightning bolt icon** next to the port to confirm Thunderbolt support. Thunderbolt 4 requires a minimum of 32 Gbps PCIe tunneling (double that of Thunderbolt 3). **Thunderbolt 5** supports up to 80 Gbps (120 Gbps with bandwidth boost).

## CompTIA Exam Anchors

- USB 2.0 = 480 Mbps; USB 3.0 = 5 Gbps; USB 3.1 = 10 Gbps; USB 3.2 = 20 Gbps
- USB 3.0 ports are identified by **blue color**; USB-C is reversible 24-pin
- USB-C is a **physical connector**, not a speed standard -- it can carry USB 2.0 through USB4
- RS-232 serial (DB9) is used for **console management** of network devices
- Serial console cables (rollover cables) provide out-of-band CLI access
- Thunderbolt 1/2 use Mini DisplayPort; Thunderbolt 3/4 use **USB-C**
- Thunderbolt 3/4 both run at 40 Gbps; TB4 guarantees dual 4K and higher PCIe bandwidth
- Look for the **lightning bolt icon** to identify Thunderbolt-capable USB-C ports

> **TL;DR:** USB standards range from 1.5 Mbps (USB 1.1) to 20 Gbps (USB 3.2), with USB-C as the universal reversible connector. Serial DB9/RS-232 cables provide console access to network devices. Thunderbolt 3/4 use USB-C and deliver 40 Gbps for data, video, and power on one cable -- identify them by the lightning bolt icon.
