---
tags: [study/comptia/a]
created: 2026-05-16
---
---

## Poor Battery Health

Battery health degrades over time due to charge cycles, reducing capacity and runtime. Lithium-ion batteries are designed for a finite number of full charge-discharge cycles before holding less than 80% of original capacity.

**Symptoms:**
- Short battery life despite minimal usage
- Unexpected shutdowns at higher percentages
- Device warming during normal use

**Solutions:**
- Replace aging battery with OEM or certified replacement
- Calibrate battery occasionally by fully charging and discharging
- Avoid deep discharges and prolonged full charges

**Preventive Measures:**
- Keep charge between 20%–80% when possible
- Enable adaptive charging if available
- Avoid exposure to extreme temperatures

[[Battery Calibration Procedure]]  
[[Power Management Settings]]

---

## Swollen Battery

png

A swollen battery occurs when gas builds up inside the lithium-ion cell due to chemical degradation, overcharging, or manufacturing defects.

**Hazards:**
- Fire or explosion risk from puncture
- Physical damage to device casing and components
- Pressure on screen and internal circuitry

**Safety Protocol:**
- **Do not open** the battery compartment
- **Do not puncture** or compress the swollen unit
- Power off device immediately
- Place in fire-safe container during transport
- Replace battery promptly

**Handling Tips:**
- Use non-conductive tools if removal is necessary
- Avoid heat sources and static discharge
- Dispose of at designated e-waste or hazardous material facility

[[Faulty Battery]]  
[[Improper Charging]]

---

## Faulty Battery

Even if a swollen battery appears functional, it poses a critical safety risk and should be **replaced immediately**.

**Risks of Continued Use:**
- Sudden failure or thermal runaway
- Damage to charging circuitry or logic board
- Potential injury from rupture

**Best Practice:**
> "It's better to replace a questionable battery than risk a catastrophic failure."

Replacement ensures long-term reliability and prevents collateral damage to other components.

[[Swollen Battery]]  
[[Improper Charging]]

---

## Broken Screen

png

A broken screen compromises usability and safety due to sharp glass fragments.

**Immediate Actions:**
1. **Back up data** before attempting repair or replacement
2. Apply clear tape or a temporary screen protector to contain shards
3. Avoid contact with exposed glass

**Repair Notes:**
- Most modern devices integrate the digitizer, touchscreen, and display into a single assembly
- OEM parts recommended for optimal touch sensitivity and color accuracy
- Calibration may be required post-replacement

**Safety First:**
- Wear gloves and eye protection during handling
- Dispose of damaged screens properly

[[Digitizer Issues]]  
[[Data Backup Procedures]]

---

## Improper Charging

Failure to charge can stem from multiple points in the power delivery chain.

**Troubleshooting Checklist:**

| Component | Inspection Step | Action |
|--------|------------------|--------|
| Cable | Check for fraying or bent pins | Replace if damaged |
| Adapter | Verify output rating (voltage/wattage) | Use manufacturer-approved charger |
| Port | Look for debris (lint, dust) | Clean gently with plastic tool or compressed air |
| Connection | Test with known-good cable/adapter | Isolate faulty component |

**Key Principles:**
- Always test with a known working cable and adapter
- Avoid third-party chargers without proper certification (e.g., USB-IF)
- Inspect charging port regularly, especially in high-use environments

[[Physically Damaged Ports]]  
[[Overheating]]

---

## Poor or No Connectivity

png

Connectivity issues affect both cellular and Wi-Fi performance. Location significantly impacts signal strength and reliability.

**General Diagnosis:**
- Confirm airplane mode is off
- Toggle radio interfaces (Wi-Fi, Bluetooth, Cellular)
- Reboot device to reset network stack

[[Cellular Connectivity]]  
[[Wi-Fi Connectivity]]

---

### Cellular Connectivity

Signal strength depends on proximity to the nearest cell tower and environmental factors.

**Improvement Strategies:**
- Move near windows or outdoors
- Enable LTE/5G if available
- Use Wi-Fi calling in low-signal areas
- Reset network settings (erases saved Wi-Fi passwords)

**Carrier-Level Fixes:**
- Update carrier settings
- Refresh SIM card registration
- Check for account/service outages

[[Poor or No Connectivity]]

---

### Wi-Fi Connectivity

Wi-Fi has limited range and is susceptible to interference from physical obstacles and electronic devices.

**Common Interference Sources:**
- Microwaves
- Cordless phones
- Bluetooth devices
- Thick walls or metal structures

**Optimization Steps:**
1. Reboot router and device
2. Forget and rejoin network
3. Change Wi-Fi channel via router settings
4. Update firmware on both device and access point

**Advanced Tip:**
Use 5 GHz band for speed (shorter range), 2.4 GHz for coverage (more interference).

[[Poor or No Connectivity]]  
[[Network Troubleshooting Commands]]

---

## Liquid Damage

png

Even small amounts of liquid can cause corrosion and short circuits. Modern devices often include some level of water resistance, but this is not waterproofing.

**Immediate Response:**
- **Power off immediately**
- Disconnect from charger
- Remove SIM tray, case, and external accessories
- Do **not** charge or press buttons

**Liquid Contact Indicator (LCI):**
- Found in many smartphones and tablets
- Changes color (usually red or pink) upon contact with moisture
- Located near charging port, SIM tray, or under battery

**Myth Busting: Rice ≠ Solution**
- Rice has low moisture absorption efficiency
- Does not reach internal components
- Can introduce dust and starch residue

**Better Alternatives:**
- Silica gel desiccant packs
- Commercial drying kits with vacuum chambers
- Leave in dry, ventilated area for 48+ hours

**Post-Drying:**
- Wait at least 24–48 hours before powering on
- If device powers on, back up data immediately
- Monitor for delayed failures (corrosion may develop over time)

[[Overheating]]  
[[Malware]]

---

## Overheating

png

Devices automatically throttle performance or shut down to prevent thermal damage.

**Common Causes:**
- High CPU/GPU usage (gaming, video editing)
- Bright display settings
- Charging while under load
- Direct sunlight or hot environments
- Background app activity

**Prevention:**
- Avoid using phone in direct sun
- Close unused apps
- Disable haptic feedback or animations
- Use lightweight cases that allow heat dissipation

**When to Worry:**
- Device overheats during idle
- Frequent shutdowns
- Swelling or odor present → stop use immediately

[[Battery Health]]  
[[Degraded Performance]]

---

## Digitizer Issues

The digitizer interprets touch input. Failure results in unresponsiveness or ghost touches.

**Troubleshooting Steps:**
1. Reboot the device
2. Remove case and screen protector
3. Clean screen with microfiber cloth
4. Test in safe mode (Android) or DFU mode (iOS)

**Manufacturer-Specific Reset Methods:**
- **Apple iOS:** Hold Side + Volume button until slider appears
- **Android:** Varies by brand; often Power + Volume Down
- **Samsung:** Power + Volume Down + Bixby (if applicable)

If screen remains black but device functions (e.g., receives calls), consider display failure rather than digitizer.

[[Broken Screen]]  
[[Cursor Drift]]

---

## Physically Damaged Ports

png

Charging and data ports suffer wear from repeated plugging and unplugging.

**Symptoms:**
- Intermittent charging
- Loose cable fit
- Data transfer failures
- Port wobbling or visible misalignment

**Repair Outlook:**
- Not user-serviceable in most devices
- Requires microsoldering or logic board replacement
- Often bundled with battery or dock connector repairs

**Prevention:**
- Insert/extract cables straight (no side-to-side motion)
- Use dust plugs when not in use
- Avoid cheap or poorly fitting cables

[[Improper Charging]]

---

## Malware

png

Mobile malware includes spyware, adware, ransomware, and trojans.

**Red Flags:**
- Unexpected data usage spikes
- Pop-up ads (even outside browsers)
- Unknown apps appearing
- Rapid battery drain
- Overheating without cause
- Redirected web searches

**Remediation:**
- Boot in safe mode (Android) to disable third-party apps
- Uninstall suspicious applications
- Run scan with trusted antivirus app
- Factory reset if infection persists

**Prevention:**
- Only install apps from official stores
- Review app permissions carefully
- Keep OS and apps updated

[[Degraded Performance]]  
[[Overheating]]

---

## Cursor Drift

Random cursor movement or phantom touches indicate input system malfunction.

**Likely Causes:**
- Damaged digitizer
- Faulty touchscreen controller
- Software glitch
- Interference from case or screen protector

**Solutions:**
- Recalibrate using built-in **Touch Calibration Tool**
- Restart device
- Remove accessories
- Update OS

If recalibration fails or drift returns quickly, treat as a hardware fault.

**Hardware Pathway:**
- Digitizer replacement → if issue persists
- Logic board diagnosis → possible controller IC failure

[[Digitizer Issues]]  
[[Broken Screen]]

---

## Unable to Install New Apps

png

Installation failure has multiple potential root causes.

**Diagnostic Table:**

| Cause | Check | Fix |
|------|------|-----|
| Storage Full | Settings > Storage | Delete unused apps/media |
| Network Issue | Test browser connectivity | Switch Wi-Fi/network |
| App Compatibility | Check OS version requirement | Update OS or find alternative |
| Authentication | Sign-in prompt? | Log into app store account |
| Corrupted Cache | Failed install retry | Clear app store cache |

**System-Level Fixes:**
- Restart device
- Sign out and back into app store
- Reset app preferences (Android)
- Update operating system

[[Low Storage Warnings]]  
[[Network Troubleshooting]]

---

## Stylus Doesn't Work

png

For active styluses (e.g., S Pen, Apple Pencil), issues often relate to pairing or power.

**Troubleshooting Flow:**

1. **Power Check:**
   - Recharge stylus (if rechargeable)
   - Replace battery (if applicable)

2. **Pairing:**
   - Remove and re-pair via Bluetooth settings
   - Ensure no interference from other devices

3. **Hardware:**
   - Replace worn nib/tip
   - Inspect for physical damage

4. **Software:**
   - Restart host device
   - Update stylus firmware (if available)

5. **Calibration:**
   - Use built-in calibration tool
   - Recalibrate touch input

[[Digitizer Issues]]  
[[Cursor Drift]]

---

## Degraded Performance

png

Slow operation and app crashes degrade user experience and productivity.

**Root Cause Analysis:**

| Factor | Indicators | Solutions |
|-------|------------|-----------|
| Outdated OS/Apps | Missing updates, compatibility warnings | Install latest patches |
| Low Storage | “Storage Full” alerts, slow launches | Free up space (≥10% free recommended) |
| Hardware Failure | Frequent crashes, boot loops | Test RAM/storage health |
| Obsolete Hardware | Can't install current OS | Consider upgrade path |

**Performance Optimization:**
- Clear cache and temporary files
- Disable startup apps
- Use lightweight app alternatives
- Factory reset as last resort

**CompTIA A+ Insight:**
> "When software fixes fail, suspect hardware. Test memory and storage subsystems first."

[[Malware]]  
[[Overheating]]  
[[Operating System Updates]]
