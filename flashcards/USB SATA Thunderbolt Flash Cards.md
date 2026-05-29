---
tags: [study/comptia/a, flashcards]
created: 2026-05-22
topic: [usb, sata, thunderbolt, rs232]
---

# USB / SATA / Thunderbolt / RS-232 Flashcards

> Weak areas from Practice Test 9. Drill these until automatic.

---

## USB

### Q1: USB 1.x max cable length?
**A:** 3 meters

### Q2: USB 2.0 max cable length?
**A:** **5 meters** ← Missed Test 9

### Q3: USB 3.x max practical cable length?
**A:** 3 meters (higher frequency signals degrade faster)

### Q4: What speed is USB 1.x?
**A:** 12 Mbps (Full Speed USB)
- USB 1.1 Low-Speed = 1.5 Mbps

### Q5: What speed is USB 2.0?
**A:** 480 Mbps (Hi-Speed USB)

### Q6: What speed is USB 3.0?
**A:** **5 Gbps** (SuperSpeed USB) ← Missed Test 9
- NOT "High Speed" (that's USB 2.0)
- NOT "Full Speed" (that's USB 1.x)

### Q7: What speed is USB 3.1?
**A:** **10 Gbps** ← Missed Test 9
- Also called SuperSpeed+ or USB 3.1 Gen 2
- USB 3.1 Gen 1 = 5 Gbps (same as USB 3.0)

### Q8: What speed is USB 3.2?
**A:** **20 Gbps** ← Missed Test 9
- USB 3.2 Gen 2×2 = two 10 Gbps lanes
- USB 3.2 Gen 2 = 10 Gbps
- USB 3.2 Gen 1 = 5 Gbps

### Q9: Is USB 3.0 backward compatible?
**A:** **Yes** ← This was correct in your answer

### Q10: What are the 3 correct attributes of USB 3.0? (Select 3)
**A:**
1. ✅ SuperSpeed USB
2. ✅ 5 Gbps data transfer rate
3. ✅ Backward compatibility with earlier USB versions
✗ NOT "High Speed USB" (USB 2.0)
✗ NOT "Full Speed USB" (USB 1.x)

---

## SATA

### Q11: SATA data cable = how many pins?
**A:** **7 pins** ← Missed Test 9 (answered 8)
- 4 data + 3 ground

### Q12: SATA power cable = how many pins?
**A:** **15 pins** ← Missed Test 9 (answered 12)
- Provides 3.3V, 5V, 12V

### Q13: How many devices per SATA cable?
**A:** 1 device (point-to-point)
- PATA/IDE = 2 devices per cable (master/slave)

### Q14: SATA I speed and cable length?
**A:** 1.5 Gbps, 1 meter ✅ Got this right

### Q15: SATA II speed and cable length?
**A:** **3 Gbps, 1 meter** ← Missed cable length (answered 2m)
- Speed was correct ✓, cable was wrong ✗

### Q16: SATA III speed and cable length?
**A:** **6 Gbps, 1 meter** ← Missed cable length (answered 3m)
- Speed was correct ✓, cable was wrong ✗

### Q17: Trick question — Which SATA version has a longer cable than 1m?
**A:** None! ALL SATA revisions use **1 meter** max cable length.

### Mnemonic:
> SATA pins: Data is lucky **7**, Power is more (**15**)
> All SATA cables = 1 meter (I, II, III — same)

---

## Thunderbolt

### Q18: Thunderbolt 1 max speed per channel?
**A:** 10 Gbps per channel (two channels, but single task limited to 10 Gbps)

### Q19: Thunderbolt 2 max speed?
**A:** **20 Gbps unified** (bonds two 10 Gbps channels) ← This is what the "True" statement was about

### Q20: Statement: "TB1 = two 10 Gbps channels, single task = 10 Gbps. TB2 = unified 20 Gbps. TB3 = 40 Gbps." True or False?
**A:** **TRUE** ← Missed Test 9 (answered False)

### Q21: Thunderbolt copper cable max length?
**A:** **3 meters** ← Missed Test 9 (answered 15m)
- Copper can only carry high-speed signals ~3m

### Q22: Thunderbolt fiber optic cable max length?
**A:** **60 meters** ✅ Got this right

### Quick Reference:
| Version | Speed | Copper | Fiber |
|---------|-------|--------|-------|
| TB1 | 10 Gbps/channel (20 Gbps aggregate) | 3m | — |
| TB2 | 20 Gbps (unified) | 3m | — |
| TB3 | 40 Gbps | 3m | 60m |

---

## RS-232

### Q23: What connector is RS-232?
**A:** DB-9 or DB-25 (D-sub serial connector)

### Q24: What was RS-232 used for?
**A:** Connecting modems, printers, mice, and other peripherals (older standard)

### Q25: RS-232 vs RJ11 — which is serial cable?
**A:** **RS-232** is the serial cable. RJ11 is telephone.

### Quick ID:
- **RS-232** → DB-9 connector, 9 pins, serial port (legacy)
- **RJ11** → smaller than RJ45, 2-4 wires, telephone
- **RJ45** → 8 wires, Ethernet

---

## Video Connectors (Got Right ✅)

### Q26: Which are video connection standards? (Select all)
**A:** DVI, DisplayPort, HDMI, VGA ✅ Got this right
- NOT SATA, USB, eSATA

### Q27: Which interfaces carry both video AND audio? (Select 2)
**A:** HDMI, DisplayPort ✅ Got this right
- NOT S/PDIF (audio only), DVI (video only), VGA (video only)

### Q28: HDMI signal characteristics? (Select 2)
**A:** Digital signal, Video and audio ✅ Got this right
- NOT analog, NOT video-only, NOT audio-only

### Q29: DisplayPort signal capabilities?
**A:** Digital audio/video ✅ Got this right

### Q30: Which DVI version has NO digital support?
**A:** DVI-A (Analog only) ✅ Got this right

### Q31: Which DVI version has NO analog support?
**A:** DVI-D (Digital only) ✅ Got this right

### Q32: DVI-I supports both digital and analog?
**A:** True ✅ Got this right

### Q33: VGA signal characteristics? (Select 2)
**A:** Video, Analog ✅ Got this right
- NOT audio, NOT digital

### Q34: USB-C Alt Mode for video?
**A:** True — USB-C can transmit DisplayPort/HDMI via Alt Mode ✅ Got this right

---
