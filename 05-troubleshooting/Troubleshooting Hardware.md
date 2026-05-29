
**Tags:** `#education/comptia/A+` `#troubleshooting` `#hardware` `#os` `#zettelkasten`

---

## AI Generated Summary

This study guide synthesizes core CompTIA A+ troubleshooting methodologies for common hardware and operating system failures. It breaks down symptoms into atomic concepts—ranging from POST (Power-On Self-Test) failures and [[Blue Screen of Death (BSOD)]] occurrences to thermal, power, and acoustic anomalies. By mapping physical symptoms (like specific noises or visual indicators) to underlying root causes, this document serves as a foundational reference for diagnosing and resolving system-level IT issues.

---

## POST (Power-On Self-Test) and Boot Issues

**POST** is the diagnostic testing sequence executed by a computer's [[BIOS/UEFI]] to test major system components (CPU, memory, video) before booting the operating system.

- **Beep Codes:** Failures are often indicated by a series of audio beeps or on-screen hex codes.
    
- **Documentation is Key:** Do not memorize beep codes; they vary heavily by motherboard manufacturer. Always consult the specific model's documentation to translate the code.
    
- **Audio but No Display:** If you hear POST completing normally but see no display, suspect a bad video card, bad RAM, or a failed CPU.
    
- **Incorrect Boot Priority:** If a system fails to load the OS, it may be trying to boot from an accidentally connected USB drive. Check the internal boot priority list in the BIOS/UEFI.
    

---

## [[Blue Screen of Death (BSOD)]] and System Errors

When Windows encounters a fatal, unrecoverable system-level error, it halts to protect data, resulting in a BSOD.

- **Error Information:** The BSOD displays vital diagnostic data, including stop codes and specific driver names causing the fault.
    
- **Windows Stop Error Troubleshooting:** Boot into **Safe Mode** to bypass third-party drivers and fix persistent boot issues. Run comprehensive hardware diagnostics.
    
- **Application-Level Errors:** Unlike BSODs, app crashes are isolated. Technicians should request screenshots from users before generating helpdesk tickets to capture specific error syntax.
    
- **Reliability Monitor:** Use this built-in Windows tool or [[Event Viewer]] to trace the date and time history of application and system errors.
    

---

## [[Display Troubleshooting]] (Blank or Dim Screens)

A blank or dim monitor does not immediately mean the hardware has failed. Work through the physical layer first.

- **Physical Connections:** Verify the monitor is plugged into an active power source and the display cable is securely seated.
    
- **Input Selection:** Ensure the monitor's input source is actively pointed to the correct interface (e.g., HDMI 1 vs DisplayPort).
    
- **Brightness Controls:** If the screen is excessively dim, check the hardware brightness buttons.
    
- **Component Swapping:** Swap the monitor with a known-good unit. If the new monitor remains blank, the issue lies with the PC's video output.
    
- **VGA Mode:** If the display works during POST but goes black when the OS loads, boot into VGA mode (Low-Resolution Video). This uses basic display settings, bypassing potentially corrupted GPU drivers.
    

---

## [[Power Supply and Thermal Failures]]

### No Power Diagnosis

- **Multimeter Testing:** Use a multimeter to verify voltage at the wall outlet and from the [[Power Supply Unit (PSU)]] connectors.
    
- **Partial Power:** If case fans spin but the system does not POST, the motherboard may have failed. Case fans have lower voltage requirements than CPUs or GPUs, meaning a failing PSU might only output enough power for the fans.
    

### Overheating and Shutdowns

Heat generation primarily comes from the CPU, GPU, and RAM. Systems will purposefully enact **Random Shutdowns** with no warning if internal thresholds are exceeded.

- **Cooling Solutions:** Check case fans, heat sinks, and overall airflow.
    
- **Physical Maintenance:** Keep the interior clear of dust and debris.
    
- **Monitoring Tools:** Use software like HWMonitor (or BIOS built-in tools) to verify internal component temperatures.
    
- **Log Checking:** Review [[Event Viewer]] for thermal warnings leading up to a sudden shutdown.
    

### Smoke and Burning Smells

- **Immediate Action:** Disconnect power immediately. There should never be an electrical, burning odor coming from a PC.
    
- **Resolution:** Allow the system to cool, locate the burned components, and replace all damaged hardware. Do not attempt to repair burnt components.
    

---

## [[System Performance]] Diagnostics

Sluggish system performance can stem from hardware limitations, OS misconfigurations, or power states.

- **Task Manager:** Check for high CPU, Memory, or I/O utilization to pinpoint resource-heavy processes.
    
- **Updates:** Ensure the latest OS patches and hardware drivers are installed.
    
- **Storage Capacity:** Verify available disk space. The OS will drastically slow down if it lacks adequate space to write temporary files or manage the pagefile. Defragmenting magnetic drives can also help.
    
- **Power Profiles:** Laptops heavily throttle down CPU performance when placed in "Power Saving" mode to conserve battery life.
    

---

## [[Hardware Audio Diagnostics]] (Unusual Noises)

Computers should emit a steady, quiet hum. Unexpected noises are strong indicators of mechanical or electrical failure.

|**Acoustic Symptom**|**Potential Hardware Cause**|**Diagnostic Action**|
|---|---|---|
|**Grinding**|Severe mechanical failure|Shut system off immediately to prevent further damage.|
|**Scraping**|Failing spinning Hard Disk Drive (HDD)|Back up data immediately; replace drive.|
|**Rattling**|Loose components or screws|Open case and secure loose hardware.|
|**Clicking**|Fan obstruction or fan bearing failure|Check if cables are hitting fan blades; verify fan operates properly.|
|**Popping**|Blown motherboard or PSU capacitor|Check for smoke; replace the affected hardware.|

---

## [[CMOS Battery]] Failure

**Symptom:** The most common indicator of a dead motherboard battery is an inaccurate system date and time upon booting.

- **Function:** This battery provides continuous trickle power to the motherboard to retain BIOS settings and the Real-Time Clock (RTC).
    
- **Resolution:** Replace the button-style battery (usually a standard CR2032 found in retail stores). Modern BIOS systems recover easily from this replacement; simply input the correct date and time on the next boot to clear the prompt.