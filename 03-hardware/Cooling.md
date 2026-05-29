---
tags: [study/comptia/a]
created: 2026-05-08
---
All computers generate heat during operation, and as processing power increases—especially with high-performance CPUs and GPUs—the amount of heat produced rises significantly. Effective cooling is essential to maintain stable performance, prevent hardware damage, and extend component lifespan. The primary goal of a PC cooling system is to **pull cool air through the case**, allow it to absorb heat from critical components (such as the CPU, GPU, and chipset), and then **expel the warmed air outside**.

Obsidian note: This concept connects directly to [[Hardware and Thermal Management]], [[System Maintenance]], and [[Troubleshooting Overheating Issues]].

png

Proper airflow relies on:
- Strategic placement of intake and exhaust fans
- Clean internal components (free of dust)
- Unobstructed cable management
- Compatibility between case design and cooling hardware

Different systems use various methods for thermal regulation, including **air cooling**, **passive cooling**, and **liquid cooling**, each suited to specific use cases and performance requirements.

---

## Onboard Fans

Some components, particularly high-performance graphics cards, include **onboard fans** integrated directly into their design. These fans are mounted over the GPU's heatsink and actively pull air across it to dissipate heat.

png

While once reserved for high-end models, onboard GPU fans are now standard on most discrete graphics cards due to the thermal demands of modern gaming, rendering, and compute workloads.

> 🔗 Related: This ties into [[Graphics Card Architecture]] and [[Expansion Card Installation]].

---

## Fan Types and Specifications

Cooling fans come in standardized sizes to fit most PC cases and motherboards:

| Fan Size | Common Use Case | Notes |
|--------|------------------|-------|
| 80mm   | Older systems, small form factors | Less airflow, often noisier |
| 120mm  | Most desktops (case & CPU coolers) | Balanced performance and noise |
| 140mm+ | High-airflow cases, silent builds | Greater airflow, lower RPMs, quieter |

Fans operate at **variable speeds**, controlled via:
- Motherboard fan headers (PWM or DC mode)
- BIOS/UEFI settings
- Third-party software (e.g., SpeedFan, Argus Monitor)

They adjust speed based on temperature sensors, running faster under load and slowing when the system is idle.

Noise levels vary significantly between models—ball bearing fans tend to be quieter and longer-lasting than sleeve bearings.

> 🔗 See also: [[Motherboard Headers]], [[BIOS Fan Control]], [[Case Selection Criteria]]

---

## Fanless / Passive Cooling

Passive cooling systems rely on **heat dissipation without moving parts**, meaning no fans and thus **silent operation**.

Used in:
- Embedded systems
- Media centers
- Set-top boxes
- Thin clients
- Some industrial or server environments

These systems use **low-power components** (often ARM-based or energy-efficient x86 chips) paired with large heatsinks to spread and radiate heat naturally.

### Key Advantages:
- No noise
- No moving parts → higher reliability
- Lower power consumption

### Limitations:
- Limited to low-TDP components
- Requires excellent case ventilation
- Not suitable for high-performance computing

> 🔗 Related: [[ARM vs x86 Architecture]], [[Low-Power Computing Devices]], [[Server Room Environmental Controls]]

---

## Heatsinks

A **heatsink** is a passive component made of thermally conductive metal (typically aluminum or copper) designed to increase the surface area available for heat transfer.

png

It works by:
1. Making direct contact with a heat-generating component (CPU, GPU, chipset)
2. Absorbing thermal energy
3. Distributing heat across fins
4. Allowing airflow (natural or forced) to carry heat away

Heatsinks are critical in both active and passive cooling systems.

> ⚠️ Tip: Always ensure a **proper thermal interface** (paste or pad) exists between the component and the heatsink for optimal conductivity.

> 🔗 Connects to: [[Thermal Interface Materials]], [[CPU Installation]], [[Chipset Cooling]]

---

## Thermal Paste

**Thermal paste** (also known as thermal compound or grease) fills microscopic gaps between a component (like a CPU) and its heatsink, eliminating air pockets that inhibit heat transfer.

png

### Key Features:
- High thermal conductivity
- Applied in a thin layer (pea-sized amount is typically sufficient)
- Must be reapplied periodically as it dries out over time
- Some formulations contain metal particles (e.g., silver), which can be electrically conductive—apply carefully!

### Best Practices:
- Clean old paste before reapplication
- Use non-conductive types for beginners
- Avoid excessive application

> 🔗 See: [[Heatsink Installation]], [[CPU Upgrades]], [[Maintenance Schedule]]

png

---

## Thermal Pads

**Thermal pads** are pre-formed, solid materials placed between components and heatsinks. They are commonly used on:
- RAM modules
- M.2 SSDs
- Voltage regulators (VRMs)
- Low-profile GPUs

png

### Comparison with Thermal Paste:
| Feature | Thermal Paste | Thermal Pad |
|--------|----------------|------------|
| Thermal Conductivity | Higher (8–13 W/m·K) | Lower (3–6 W/m·K) |
| Application | Requires precision | Peel-and-stick, easy |
| Reusability | Can be cleaned and reapplied | Usually not reusable |
| Mess | Possible if over-applied | None |
| Use Case | CPUs, GPUs | Small chips, memory, VRMs |

While less efficient than paste, pads offer convenience and are ideal where mess or electrical risk is a concern.

> 🔗 Related: [[SSD Heat Management]], [[Motherboard Components]], [[Component Replacement]]

---

## Liquid Cooling

**Liquid cooling** circulates coolant (usually water or a specialized fluid) through a closed loop to absorb and transfer heat away from components.

Used in:
- High-end gaming PCs
- Workstations (video editing, 3D rendering)
- Overclocked systems
- Dense server racks

### Components of a Liquid Cooling System:
1. **Water block** – attaches to CPU/GPU and absorbs heat
2. **Pump** – circulates coolant
3. **Radiator** – dissipates heat into the air via fans
4. **Tubing** – connects all parts in a sealed loop
5. **Reservoir** – holds excess coolant (in custom loops)

png
png

### Types:
- **All-in-One (AIO)**: Pre-filled, sealed units; easy to install
- **Custom Loop**: Fully customizable; higher performance but complex setup

> 🔗 Connects to: [[Overclocking]], [[Server Cooling Solutions]], [[Hardware Installation Safety]]

---

## Comparison Tables

### Air Cooling vs. Liquid Cooling
| Feature | Air Cooling | Liquid Cooling |
|--------|-------------|----------------|
| Cost | Lower | Higher |
| Noise | Moderate (fan-dependent) | Generally quieter |
| Efficiency | Good for most users | Superior for high loads |
| Maintenance | Minimal | Periodic checks (AIO); regular (custom) |
| Risk | Very low | Leak risk (rare but possible) |
| Space Requirements | Fits most cases | Needs radiator mounting space |

### Thermal Interface Materials Compared
| Material | Best For | Conductivity | Ease of Use | Longevity |
|--------|----------|--------------|-------------|-----------|
| Thermal Paste | CPUs, GPUs | ★★★★★ | ★★★☆☆ | ★★★☆☆ (dries out) |
| Thermal Pad | RAM, SSDs, VRMs | ★★★☆☆ | ★★★★★ | ★★★★☆ (degrades slowly) |

---

## AI-Generated Summary

Effective PC cooling is vital for system stability, performance, and longevity. Most systems rely on **airflow-driven cooling**, using intake and exhaust fans to move cool air over hot components like the CPU and GPU. **Heatsinks** increase surface area for heat dissipation, while **thermal paste** ensures maximum contact between the component and the heatsink. For silent operation, **fanless (passive) cooling** uses low-power components and large heatsinks but is limited in thermal capacity. **Thermal pads** offer a clean, reusable alternative for small components like SSDs and VRMs, though they are less efficient than paste. In high-performance systems, **liquid cooling** provides superior heat removal by circulating coolant through a water block, pump, radiator, and fans—ideal for overclocking and demanding workloads. Each method has trade-offs in cost, noise, complexity, and efficiency, making the right choice dependent on use case, budget, and environment.

> 🔗 This summary integrates knowledge from: [[Hardware]], [[Thermal Management]], [[System Optimization]], and [[CompTIA A+ 220-1101 Exam Objectives]].
