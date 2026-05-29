---
tags: [study/comptia/a]
created: 2026-05-08
---
## Safety First

Always **disconnect from a power source** before working on computer internals. Risk of electric shock or component damage is real.

- Systems must be fully powered off and discharged before handling internal components.
- Never connect yourself—or any part of your body—to building electrical systems, including ground wires.

---

## Power Supply Overview
The power supply unit (PSU) is one of the most critical components in a computer system, responsible for converting incoming **alternating current (AC)** from the wall outlet into usable **direct current (DC)** for internal components.

- Converts **120V AC (North America)** or **240V AC (Europe)** to **3.3V, 5V, and 12V DC**
- Outputs stable, regulated power required by motherboard, storage, and expansion cards
- Failure can lead to system instability, data loss, or hardware damage

png

---

## Electrical Fundamentals

Understanding basic electrical concepts is essential for troubleshooting and system design.

### Ampere (Amp)

Measures the **flow rate of electric charge** — analogous to water volume flowing through a hose.

- Higher amperage = more electrons passing a point per second
- Components draw current based on their power needs

> Example: A high-end GPU may draw 30A at 12V, while RAM uses only fractions of an amp.

### Voltage (Volt)

Represents **electrical pressure** that pushes current through a circuit — like water pressure in a hose.

- Standard wall outlets provide high voltage (120V/240V AC) for efficient transmission
- Components require lower voltages (3.3V–12V DC), which the PSU regulates

### Wattage (Power)

Real power consumption is measured in **watts (W)**, calculated as:

$$
\text{Watts} = \text{Volts} \times \text{Amps}
$$

| Voltage | Current | Power |
|--------|---------|-------|
| 120 V  | 0.5 A   | 60 W  |
| 12 V   | 10 A    | 120 W |
| 5 V    | 3 A     | 15 W  |

This calculation helps size PSUs appropriately.

---

## AC vs DC Power

### Alternating Current (AC)

- Current that **reverses direction periodically**
- Used for long-distance power transmission due to efficiency
- Wall outlets supply AC power:
  - **North America**: 110–120V at 60Hz
  - **Europe**: 220–240V at 50Hz

png

### Direct Current (DC)

- Current flows in **one direction only**, with constant voltage
- Required by all digital electronics, including CPUs, RAM, and SSDs
- PSU converts AC to multiple DC rails: **+3.3V, +5V, +12V, -12V, +5VSB**

---

## Dual Voltage Input Options

Some PSUs support manual switching between **115V and 230V** input voltages via a physical switch.

- Modern units often auto-detect input voltage
- Plugging a **115V-only** PSU into a **230V** outlet will likely destroy it
- Always verify input settings before connecting to a new power source

> ⚠️ **Best Practice**: Check the label on the PSU before deployment in international environments.

---

## Power Supply Outputs

Each voltage rail serves specific components:

| Voltage     | Purpose |
|------------|--------|
| **+12V**   | PCIe adapters, hard drive motors, cooling fans, CPU VRMs |
| **+5V**    | Legacy peripherals, some USB devices, older motherboard circuits |
| **+3.3V**  | M.2 slots, RAM, modern motherboard logic |
| **+5VSB**  | Standby power for wake-on-LAN, USB charging when off |
| **-12V**   | Legacy serial ports, some PCI cards, integrated LAN |
| **-5V**    | Obsolete; used for ISA cards (rarely found in modern systems) |

Always refer to the PSU label or manufacturer specs if unsure.

png

---

## Motherboard Power Connectors

### 24-Pin Main Power Connector

Primary power delivery to the motherboard.

- Supplies **+3.3V, +5V, ±12V**
- Backward compatible with 20-pin motherboards (via 20+4 pin design)
- Keyed to prevent incorrect insertion

png
png

---

## Redundant Power Supplies

Used in servers and mission-critical systems.

- Two or more PSUs share load (typically 50/50)
- If one fails, the other takes over automatically
- Often **hot-swappable**, allowing replacement without shutdown

> Common in data centers and enterprise environments where uptime is crucial.

---

## Modular vs Non-Modular Designs

### Fixed (Non-Modular)

- All cables permanently attached
- May result in excess cabling and poor airflow
- Lower cost

### Modular
png
- Cables can be added or removed as needed
- Improves cable management and airflow
- Typically higher quality and more expensive

### Hybrid

- Some essential cables fixed (e.g., 24-pin, CPU), others modular
- Balance of cost and flexibility


png

---

## Sizing a Power Supply

PSUs are rated by **maximum wattage output**.

- Higher wattage = higher cost and potential overkill
- Undersized PSUs risk instability under load

### How to Size

1. Add up power requirements of all components:
   - CPU: 65–125W+
   - GPU: 150–450W+
   - Drives, fans, peripherals: 10–50W
2. Apply the **50% headroom rule**:
   - If total draw is 400W, choose a **600W+** PSU
   - Allows for future upgrades and peak loads

> Example: Gaming PC with RTX 4070 (~200W) + i5 (~125W) → ~500W total → Recommend **750W PSU**

---

## Energy Efficiency Ratings

PSUs lose energy as heat during AC-to-DC conversion. Efficiency is rated by the **80 Plus certification** program.

| Rating      | Efficiency at 50% Load | Color Code |
|------------|------------------------|------------|
| 80 Plus    | 80%                    | White      |
| Bronze     | 82%                    | Bronze     |
| Silver     | 85%                    | Silver     |
| Gold       | 87%                    | Gold       |
| Platinum   | 90%                    | Platinum   |
| Titanium   | 94%+                   | Titanium   |

Higher efficiency means:
- Less heat generated
- Lower electricity bills
- Quieter operation (fans run slower)

png

> 💡 **Tip**: For always-on systems or high-performance builds, prioritize **Gold or higher** ratings.
