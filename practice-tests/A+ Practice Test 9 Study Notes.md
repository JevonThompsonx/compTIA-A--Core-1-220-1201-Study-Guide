---
tags: [study/comptia/a, practice-test/9]
created: 2026-05-22
score: 56% (14/25)
topics: [usb, sata, thunderbolt, video-connectors, rs232]
---

# CompTIA A+ 220-1201 Practice Test 9 — Missed Questions Deep Dive

> Score: 56% | 14/25 correct | 11 missed
> Focus areas: USB specs, SATA specs, Thunderbolt, RS-232 connectors

---

## USB Specifications — High-Yield

### USB Version Cheat Sheet

| Version | Name | Max Speed | Max Cable Length |
|---------|------|-----------|------------------|
| USB 1.x | Full Speed USB | 12 Mbps | 3m (5m for 1.1 low-speed) |
| USB 2.0 | Hi-Speed USB | 480 Mbps | **5 meters** ← Missed |
| USB 3.0 | **SuperSpeed USB** ← Missed | **5 Gbps** ← Missed | 3m (practical) |
| USB 3.1 | SuperSpeed+ | **10 Gbps** ← Missed | 3m |
| USB 3.2 | SuperSpeed USB 20 Gbps | **20 Gbps** ← Missed | 3m |
| USB4 | — | 40 Gbps | 3m |

### Key Takeaways (Missed):

1. **USB 2.0 max cable length = 5 meters**
   - Common misconception: 4.5m (that's a different standard)
   - USB 3.x max practical = 3 meters (shorter due to higher frequency signal degradation)

2. **USB 3.0 = SuperSpeed USB @ 5 Gbps** (not 3 Gbps, not "High Speed")
   - USB 3.0 IS backward compatible with earlier USB versions
   - "High Speed USB" = USB 2.0 (480 Mbps)
   - "Full Speed USB" = USB 1.x (12 Mbps)
   - "SuperSpeed USB" = USB 3.0 (5 Gbps)

3. **USB 3.1 = 10 Gbps** (not 6 Gbps)
   - Also called SuperSpeed+ or USB 3.1 Gen 2
   - USB 3.1 Gen 1 = 5 Gbps (same as USB 3.0, renamed)

4. **USB 3.2 = 20 Gbps** (not 10 Gbps)
   - USB 3.2 Gen 2×2 = two lanes of 10 Gbps = 20 Gbps
   - USB 3.2 Gen 2 = 10 Gbps (same as USB 3.1)
   - USB 3.2 Gen 1 = 5 Gbps (same as USB 3.0)

### Mnemonic:
> **USB speeds double: 1.5 → 12 → 480 Mbps, then 5 → 10 → 20 → 40 Gbps**
> Cable length: USB 2.0 = **5m**, USB 3.x = **3m** (higher speed = shorter reach)

---

## RS-232 Serial Interface

**Missed:** Identified RJ11 instead of RS-232

- **RS-232**: Old serial port standard (DB-9 or DB-25 connector)
  - Used for: modems, printers, mice, industrial equipment
  - Serial communication (1 bit at a time)
  - Being replaced by USB in modern systems

- **RJ11**: Telephone connector (6P2C or 6P4C)
  - 2-4 wires, smaller than RJ45
  - Used for: analog phone lines, DSL

- **RJ45**: 8P8C connector for Ethernet

### Quick ID:
- RS-232 → DB-9 (9-pin D-sub) or DB-25 — older serial
- RJ11 → Smaller than RJ45, 2-4 wires — telephone
- RJ45 → 8 wires, Ethernet — networking

---

## Thunderbolt — Missed Both Properties

### Thunderbolt Evolution:

| Version | Speed | Channel Architecture | Cable (Copper) | Cable (Fiber) |
|---------|-------|---------------------|----------------|---------------|
| TB1 | 10 Gbps per channel | Dual 10 Gbps channels, single task limited to 10 Gbps | 3m | — |
| TB2 | **20 Gbps unified** ← Missed | Bonds two channels → single 20 Gbps pipe | **3m** ← Missed | 60m |
| TB3 | 40 Gbps | 40 Gbps (USB-C connector) | 3m | 60m |

### Key Facts:

1. **Thunderbolt bonding statement: TRUE** ← Missed (answered False)
   - TB1: separate 10 Gbps channels, single task = 10 Gbps max
   - TB2: bonds channels → unified 20 Gbps for single high-bandwidth task
   - TB3: 40 Gbps

2. **Thunderbolt copper cable max length = 3m** ← Missed (answered 15m)
   - Copper Thunderbolt: up to 3 meters
   - Fiber Thunderbolt: up to **60 meters** ← Got this right

3. Thunderbolt uses PCIe and DisplayPort protocols
4. TB3 uses USB-C connector, supports USB-C Alt Mode

---

## SATA Specifications — Most Missed Topic

### SATA Revision Comparison:

| Feature | SATA I (1.0) | SATA II (2.0) | SATA III (3.0) |
|---------|-------------|---------------|----------------|
| Speed | 1.5 Gbps | **3 Gbps** ← Missed | **6 Gbps** ← Missed |
| Cable length | **1 meter** ← Missed for SATA II & III | 1 meter | 1 meter |
| Got right? | ✅ Yes (SATA I = 1.5 Gbps, 1m) | ❌ Answered 2m, correct = 1m | ❌ Answered 3m, correct = 1m |

### CRITICAL: ALL SATA revisions use 1m max cable length
- SATA I: 1.5 Gbps, 1m
- SATA II: 3 Gbps, 1m
- SATA III: 6 Gbps, 1m

### SATA Connectors:

| Connector Type | Pins | Got It? |
|----------------|------|---------|
| **SATA Power** | **15 pins** ← Missed (answered 12) | Provides 3.3V, 5V, 12V |
| **SATA Data** | **7 pins** ← Missed (answered 8) | 4 data + 3 ground |
| PATA/IDE (old) | 40 pins (data), 4-pin Molex (power) | — |

### SATA vs PATA:
- **SATA**: 1 device per cable (point-to-point) ✅ Got this right
- **PATA/IDE**: 2 devices per cable (master/slave, 40/80-pin ribbon)

### Mnemonic:
> **SATA pins: Data 7, Power 15** (15 power pins feel like a lot — makes sense for hot-swap)
> **All SATA = 1m cable** (doesn't matter if it's I, II, or III — max is 1 meter)

---

## Video Connectors — Got These Right ✅

Good news: you correctly identified:
- DVI, DisplayPort, HDMI, VGA as video standards
- HDMI & DisplayPort carry both video and audio
- HDMI = digital, video + audio
- DisplayPort = digital audio/video
- DVI-D = digital only (no analog)
- DVI-A = analog only (no digital)
- DVI-I = integrated (both digital and analog)
- VGA = analog video only

### Keep these right for the exam!

---

## Quick Reference Card (Missed Topics Summary)

### USB Speeds:
```
USB 1.1 → 12 Mbps     (Full Speed)
USB 2.0 → 480 Mbps    (Hi-Speed)  ← 5m cable
USB 3.0 → 5 Gbps      (SuperSpeed)
USB 3.1 → 10 Gbps     (SuperSpeed+)
USB 3.2 → 20 Gbps
USB4   → 40 Gbps
```

### USB 3.0 Select-3 (memorize):
> ✅ SuperSpeed USB
> ✅ 5 Gbps data transfer rate
> ✅ Backward compatibility with earlier USB versions

### Thunderbolt:
```
TB1: dual 10 Gbps channels, single task = 10 Gbps → True (TB bonds channels)
TB2: unified 20 Gbps                               → True statement
Copper max: 3m                                     ← Remember: 3m!
Fiber max: 60m                                     ← Got this right
```

### SATA:
```
Cable: 1m (ALL revisions)
Data pins: 7
Power pins: 15
Devices per cable: 1
```

### RS-232:
```
RS-232 = DB-9/DB-25 serial connector
Used for: modems, printers, mice (legacy)
NOT RJ11 (telephone)
```

---

## Exam Tips

1. **USB cables lengths**: USB 2.0 = 5m, USB 3.x = 3m, USB 1.1 = 3m
2. **USB 3.0 = SuperSpeed + 5 Gbps** (NOT High Speed, NOT Full Speed)
3. **All SATA = 1m cable** — this is a very common trick question!
4. **Thunderbolt copper = 3m** — always shorter than you think
5. **Thunderbolt fiber = 60m** — much longer than copper
6. **RS-232** is the legacy serial port, not RJ11
7. **SATA data = 7 pins, power = 15 pins**
