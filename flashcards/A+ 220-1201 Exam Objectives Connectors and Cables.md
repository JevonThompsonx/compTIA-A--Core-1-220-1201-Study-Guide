---
tags: [study/comptia/a, exam-objectives]
created: 2026-05-22
topic: [connectors, cables, usb, sata, thunderbolt, rs232]
---

# 220-1201 Connectors & Cables — Consolidated Reference

> One-page reference for all connector/cable specs tested in 220-1201.
> Covers everything from Practice Test 9 weak areas + related topics.

---

## USB

| Version | Speed | Name | Max Cable | Connector |
|---------|-------|------|-----------|-----------|
| 1.1 | 12 Mbps | Full Speed USB | 3m | USB-A, USB-B |
| 2.0 | 480 Mbps | Hi-Speed USB | **5m** | USB-A, USB-B, Mini, Micro |
| 3.0 | 5 Gbps | SuperSpeed USB | 3m | USB-A, USB-B, USB-C |
| 3.1 | 10 Gbps | SuperSpeed+ | 3m | USB-C |
| 3.2 | 20 Gbps | SuperSpeed 20Gbps | 3m | USB-C |
| USB4 | 40 Gbps | — | 3m | USB-C |

### USB 3.0 = Select 3:
- ✅ SuperSpeed USB
- ✅ 5 Gbps data transfer rate
- ✅ Backward compatibility with earlier USB versions

---

## SATA

| Feature | SATA I | SATA II | SATA III |
|---------|--------|---------|----------|
| Speed | 1.5 Gbps | 3 Gbps | 6 Gbps |
| Cable length | 1m | 1m | 1m |
| Devices/cable | 1 | 1 | 1 |
| Data pins | 7 | 7 | 7 |
| Power pins | 15 | 15 | 15 |

### SATA Pinout:
- **Data connector**: 7 pins (4 data, 3 ground)
- **Power connector**: 15 pins (3.3V, 5V, 12V + ground)
- Single device per SATA cable (point-to-point)

---

## Thunderbolt

| Version | Max Speed | Architecture | Copper | Fiber |
|---------|-----------|--------------|--------|-------|
| TB1 | 20 Gbps (aggregate) | Dual 10 Gbps channels, 10 Gbps/task | 3m | — |
| TB2 | **20 Gbps (unified)** | Bonds channels → single 20 Gbps | **3m** | — |
| TB3 | 40 Gbps | USB-C connector, PCIe + DisplayPort | 3m | **60m** |
| TB4 | 40 Gbps | USB4 compatible | 3m | 60m |

### Key Facts:
- TB1 statement: **TRUE** — dual 10 Gbps channels, single task uses one channel = 10 Gbps limit
- TB2 fixes this: bonds channels for unified 20 Gbps
- Copper max: 3m
- Fiber max: 60m

---

## RS-232 (Legacy Serial)

- **Connector**: DB-9 or DB-25 (D-sub)
- **Signal**: Serial, asynchronous
- **Used for**: Modems, printers, mice, industrial equipment
- **Status**: Legacy — replaced by USB

---

## Video Connectors

| Connector | Signal Type | Audio | Notes |
|-----------|-------------|-------|-------|
| **VGA** | Analog video | No | DB-15, legacy |
| **DVI-A** | Analog video only | No | Old |
| **DVI-D** | Digital video only | No | Common |
| **DVI-I** | Both analog + digital | No | Most versatile DVI |
| **HDMI** | Digital video + audio | Yes | Consumer standard |
| **DisplayPort** | Digital video + audio | Yes | PC standard, daisy-chain |
| **USB-C Alt Mode** | Digital video (DP/HDMI) | Yes | Requires adapter |

### DVI Quick Guide:
- **DVI-A** = Analog only → no digital support ← Got Right
- **DVI-D** = Digital only → no analog support ← Got Right
- **DVI-I** = Integrated → both digital + analog ← Got Right

---
