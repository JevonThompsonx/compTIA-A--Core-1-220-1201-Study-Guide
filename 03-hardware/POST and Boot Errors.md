---
tags: [study/comptia/a]
created: 2026-05-12
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[BIOS]] · [[Troubleshooting Hardware]] · [[Windows Diagnostic Tools]] · [[Safe Mode]]

# POST and Boot Errors

POST (Power-On Self-Test) runs when PC turns on — checks hardware before OS loads. Errors manifest as beeps, lights, or blank screen.

## POST Process

1. Power supply sends **Power Good** signal to motherboard
2. CPU initializes and runs BIOS/UEFI code
3. POST checks: CPU, RAM, video card, storage, keyboard
4. If critical component fails → beep codes or LED indicator
5. If POST passes → BIOS/UEFI loads boot device → OS starts

## Beep Code Reference

Beep codes vary by BIOS manufacturer. Most common:

| Beeps | Likely Cause | Action |
|-------|-------------|--------|
| **Continuous short** | Power supply failure | Test/replace PSU |
| **1 long, 2 short** | Video card error | Reseat GPU, check power cables |
| **Continuous long** | RAM not detected | Reseat RAM, try one stick at a time |
| **1 long, 3 short** | Keyboard controller error | Check keyboard connection |
| **1 short** | POST passed (normal) | OK — no action needed |
| **No beeps, fans spin** | CPU/motherboard issue | Check CPU power, reseat components |
| **No power, no beeps** | Dead PSU or motherboard | Check power outlet, PSU switch, PSU cables |

> **Note:** Modern UEFI systems often use **diagnostic LEDs** on motherboard instead of speaker beeps. Check motherboard manual for LED code meanings.

## Boot Error Messages

| Error | Meaning | Fix |
|-------|---------|-----|
| **No boot device found** | BIOS can't find bootable drive | Check SATA/NVMe connection, check boot order |
| **Invalid boot disk** | Corrupt MBR/GPT or wrong boot device selected | Check boot order in BIOS, run `bootrec /fixmbr` |
| **Operating System Not Found** | MBR/GPT or bootloader corruption | Boot from recovery media → `bootrec /fixboot` / `bootrec /rebuildbcd` |
| **NTLDR is missing** | Legacy Windows boot file missing | Boot from install media → repair |
| **CMOS Checksum Error** | CMOS battery (CR2032) failing | Replace motherboard coin cell battery |
| **Disk Boot Failure** | Drive not detected or corrupted | Check cables, SFC scan |
| **SMART status bad** | Drive predicted imminent failure | **Back up data immediately**, replace drive |

## Boot Order & Device Selection

- BIOS/UEFI checks each device in configured order
- Typical order: USB → Optical → Internal SSD/HDD → Network (PXE)
- UEFI vs Legacy: UEFI can only boot GPT drives; Legacy BIOS boots MBR
- **Secure Boot** prevents unsigned bootloaders (requires UEFI)
- **Fast Boot** skips some POST checks for quicker start

## Common Boot Issue Flow

1. **No power** → Check outlet, PSU switch, PSU cables
2. **Fans spin, no display** → Check GPU seating, RAM seating, monitor cable
3. **Beep codes** → Look up in mobo manual, reseat indicated component
4. **POST passes but "No boot device"** → Check storage connection, boot order
5. **OS loads but crashes** → Driver issue, Safe Mode → rollback driver

## CompTIA Exam Anchors

- **POST** runs before OS — hardware check
- **Beep codes** diagnose hardware (RAM, GPU, PSU, keyboard)
- UEFI uses diagnostic LEDs instead of speaker
- **CMOS battery (CR2032)** fails = clock reset, checksum errors
- **SMART failure** = backup immediately
- **No boot device** = check connection, boot order, MBR/GPT
- **bootrec /fixmbr** + **/fixboot** + **/rebuildbcd** = MBR repair commands
- Secure Boot requires UEFI, prevents unsigned bootloaders

> **TL;DR:** POST beep codes diagnose hardware failures. Boot errors = check connections, boot order, MBR/GPT. CMOS battery fails = clock resets. SMART warning = backup NOW. UEFI has LED indicators instead of speaker beeps.
