---
tags: [study/comptia/a]
created: 2026-05-12
---
---

## Storage Failure Symptoms

When encountering errors like **"Cannot read from the source disk"**, the issue typically involves inability to read from or write to a storage drive.

### Common Indicators of Drive Degradation

- **Slow performance**: The system may retry reading the same disk sector repeatedly.
  - Can result in a loud **clicking noise** — often called the **"click of death"**.
- **Constant LED activity**: Persistent blinking or solid light on drive indicators.
- **Mechanical failure signs**:
  - Audible **grinding or clicking** due to metal-on-metal contact.
  - Complete loss of access or severely degraded performance.

> 🔧 **Atomic Insight**: A single failing component can render an entire mechanical hard drive unusable.

### Critical Response Steps

- **Back up data immediately** if the drive shows early failure signs.
- Check for:
  - Loose or damaged data/power cables.
  - Overheating (ensure proper airflow).
  - Power supply issues — especially after adding new drives.
- Run **manufacturer diagnostics**:
  - Tools often available online.
  - Perform full read/write scans to detect bad sectors.

---

## Boot Failure & Diagnostics

### Symptoms of Boot Device Issues

png

- **"Drive not recognized"** or **"Boot device not found"**
- No POST lights or unusual beeps
- Error messages during startup
- **"Operating system not found"**: Drive detected, but no bootable OS present

### Troubleshooting Workflow

1. ✅ **Check physical connections** — SATA, power, M.2 seating
2. 🔁 **Verify boot order** in BIOS/UEFI
3. ❌ **Remove unintended boot devices** (e.g., USB drives)
4. ⚙️ **Ensure storage interfaces are enabled** (SATA, NVMe)
5. 🔌 For new hardware: reseat cables, test in different ports
6. 🛠️ Use built-in or manufacturer tools to test drive health

> 🔗 Related: [[BIOS/UEFI Configuration]], [[POST Troubleshooting]], [[Cable Types and Interfaces]]

---

## Data Loss & Corruption

### Why Data Becomes Unavailable

- Mechanical drives eventually fail due to wear.
- SSDs may fail silently or lose write capability while still readable.
- Corruption can occur from improper shutdowns, power surges, or firmware bugs.

> ⚠️ **Key Principle**: Data recovery is often **impossible**. Always maintain backups.

### RAID Failure in Server Environments

RAID arrays improve performance and/or redundancy.

#### Signs of RAID Failure

- Email alerts from RAID controller
- Audible alarms or beeping
- Log entries indicating degraded array
- Missing drives in management console

> 🎯 **Pro Tip**: Identify the correct physical drive using labels or hot-swap LEDs before replacement.

png  
*Example RAID error code*

png  
*Healthy RAID array indicator*

> 🔗 Related: [[RAID Recovery Procedures]], [[Server Hardware Diagnostics]]

---

## RAID Levels Explained

| RAID Level | Type | Minimum Drives | Fault Tolerance | Notes |
|-----------|------|----------------|------------------|-------|
| **RAID 0** | Striping | 2 | ❌ None | Fast, but single drive failure = total data loss |
| **RAID 1** | Mirroring | 2 | ✅ 1 drive | Full copy; ideal for critical small datasets |
| **RAID 5** | Striping + Parity | 3 | ✅ 1 drive | Good balance of speed, capacity, and redundancy |
| **RAID 6** | Striping + Dual Parity | 4 | ✅ 2 drives | Enhanced fault tolerance; survives two drive failures |
| **RAID 10** | Mirroring + Striping | 4 | ✅ Up to half (one per mirror set) | High performance and redundancy; expensive in capacity |

> 💡 **Zettelkasten Tip**: Create a [[Map of Content (MOC)]] for "RAID Concepts" once you have multiple related notes.

---

## SMART Monitoring & Preventive Maintenance

png

### What is SMART?

**Self-Monitoring, Analysis, and Reporting Technology (SMART)** tracks drive health metrics using third-party utilities.

#### Key Metrics to Monitor

- Power-on hours
- Power cycle count
- Reallocated sectors
- Temperature
- Read/write error rates

### Best Practices

- Use tools like **CrystalDiskInfo**, **smartmontools**, or vendor-specific software.
- Schedule regular disk checks.
- Set up automated alerts:
  - Email
  - Text message
  - Console notifications

> 🛑 **Actionable Insight**: Replace drives at first sign of SMART warnings — **prevent failure, don’t react to it**.

#### Immediate Actions on Warning

1. Clear correctable errors
2. Back up all data
3. Replace the drive proactively

> 🔗 Related: [[Predictive Failure Analysis]], [[Backup Strategies]]

---

## Performance Metrics (IOPS)

### Understanding IOPS

**IOPS (Input/Output Operations Per Second)** measures storage performance.

| Drive Type | Approximate IOPS |
|-----------|------------------|
| HDD (7200 RPM) | ~200 |
| SATA SSD | ~100,000 |
| NVMe SSD | ~1,000,000+ |

> 📈 **Note**: IOPS is a broad benchmark — real-world performance depends on queue depth, block size, and usage pattern.

### When to Use IOPS

- Comparing storage solutions
- Diagnosing bottlenecks
- Planning server workloads

> 🔗 Related: [[Storage Performance Tuning]], [[NVMe vs SATA SSD]]

---

## Missing Drives: OS, BIOS, and Array Issues

### Drive Missing in OS but OS Boots

- Check BIOS/UEFI: Is the drive detected there?
- Likely causes:
  - Drive not assigned a drive letter
  - File system corruption
  - Driver issues

### Internal Drives Not Detected

- Faulty or disconnected SATA/M.2 cables
- Failed drive
- Incorrect power connection

### External Drives

- No power (check PSU or USB hub)
- Damaged cable
- Port malfunction

### Network Shares

- Configure **reconnect at sign-in**
- Use **login scripts** to map drives
- Ensure network availability and permissions

### RAID Array Missing? Consider the Controller

png

- A **failed RAID controller** can make the entire array disappear.
- Common in external enclosures or older server systems.
- Check boot messages for controller errors.

> 🔍 **Diagnostic Tip**: If multiple drives vanish simultaneously, suspect the **controller**, not the drives.

> 🔗 Related: [[Hardware vs Software RAID]], [[Controller Failure Diagnosis]]
