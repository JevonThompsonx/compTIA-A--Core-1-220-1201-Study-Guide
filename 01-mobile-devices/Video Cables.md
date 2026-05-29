---
tags: [study/comptia/a]
created: 2026-04-13
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Display Types]] | [[Peripheral Cables]] | [[Adapters and Converters]]

# Video Cables

png

## HDMI (High-Definition Multimedia Interface)

- Transmits **digital audio and video** through a single connection
- All digital signal -- no analog component
- Maximum cable length: approximately **20 meters** before signal degradation
- **19-pin Type A** connector is the standard full-size variant

> **[Added]** HDMI versions relevant to CompTIA A+:

| HDMI Version | Max Resolution | Key Feature |
|---|---|---|
| HDMI 1.4 | 4K @ 30 Hz | Added Ethernet channel |
| HDMI 2.0 | 4K @ 60 Hz | Increased bandwidth to 18 Gbps |
| HDMI 2.1 | 10K @ 120 Hz | 48 Gbps bandwidth, Dynamic HDR |

> **[Added]** HDMI connector types: **Type A** (full-size, 19-pin, standard), **Type C** (mini-HDMI, tablets/cameras), **Type D** (micro-HDMI, small devices).

## DisplayPort

png

- Transmits digital data in **packetized form** (similar to Ethernet and PCIe)
- Carries **both audio and video**
- Compatible with HDMI and DVI via adapters:
	- **Passive adapter** converts DisplayPort to HDMI or DisplayPort to DVI (when using DisplayPort++ / dual-mode)
- Full-size DisplayPort has a **locking clip** that must be pressed to release the cable

> **[Added]** **Mini DisplayPort** is a smaller form factor used on older MacBooks and Microsoft Surface devices. DisplayPort 1.4 supports 8K @ 60 Hz with DSC (Display Stream Compression). DisplayPort 2.0 supports up to 16K resolution.

## DVI (Digital Visual Interface)

- Single connector shell with **multiple signal variants**:

png

| DVI Type | Signal | Pins | Compatible With |
|---|---|---|---|
| **DVI-A** | Analog only | Analog pins only | VGA (passive adapter) |
| **DVI-D** | Digital only | Digital pins only | HDMI (passive adapter) |
| **DVI-I** | Integrated (analog + digital) | Both pin sets | VGA or HDMI (passive adapter) |

> **[Added]** **DVI single-link** supports up to 1920x1200 @ 60 Hz. **DVI dual-link** doubles the bandwidth and supports up to 2560x1600 @ 60 Hz. Dual-link uses additional pins in the center of the connector.

## VGA (Video Graphics Array)

png

- **DB-15 (DE-15)** connector with 15 pins in three rows
- Legacy analog video standard -- identified by the **standard blue color** (per PC System Design Guide)
- Transmits **video only** (no audio)
- **Analog signal** that degrades over distance -- quality loss after approximately 5 to 10 meters
- Used for legacy display connections; largely replaced by HDMI and DisplayPort

## USB-C (as a Video Interface)

- USB-C is a **physical connector type**, not a signal protocol
- A single USB-C port can carry multiple signal types simultaneously:
	- USB data
	- Thunderbolt data
	- **DisplayPort video** (via DisplayPort Alt Mode)
	- **HDMI video** (via HDMI Alt Mode)
	- Power delivery (up to 240 W with USB PD 3.1)
	- MHL (Mobile High-Definition Link)

> **[Added]** Not all USB-C ports support video output -- the device must support **DisplayPort Alt Mode** or **Thunderbolt**. Check the port markings: a DisplayPort icon or Thunderbolt lightning bolt indicates video capability.

## Video Cable Comparison

| Cable | Signal Type | Audio + Video? | Max Resolution (Common) | Connector |
|---|---|---|---|---|
| **HDMI** | Digital | Yes | 4K--10K (version dependent) | 19-pin Type A |
| **DisplayPort** | Digital (packetized) | Yes | 8K+ (version dependent) | 20-pin with latch |
| **DVI-D** | Digital | Video only | 2560x1600 (dual-link) | DVI shell |
| **VGA** | Analog | Video only | 2048x1536 (theoretical) | DB-15 (blue) |
| **USB-C** | Multiple (Alt Mode) | Yes (via DP/HDMI Alt) | Depends on mode | 24-pin reversible |

## CompTIA Exam Anchors

- **HDMI** = digital audio + video, 19-pin Type A, up to 20 meters
- **DisplayPort** = packetized digital audio + video, locking clip, passive adapter to HDMI/DVI
- **DVI-D** = digital only; **DVI-A** = analog only; **DVI-I** = integrated (both)
- **VGA** = DB-15, analog video only, blue connector, legacy
- **USB-C** = physical connector that can carry DisplayPort, HDMI, Thunderbolt, USB data, and power
- DVI-D to HDMI = passive adapter; VGA to DVI-D = active converter required

> **TL;DR:** HDMI and DisplayPort are the modern digital standards carrying audio and video. DVI comes in three variants (A/D/I) for analog, digital, or both. VGA is legacy analog video only. USB-C can carry video via DisplayPort Alt Mode or Thunderbolt but not all USB-C ports support video output.
