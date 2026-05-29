---
tags: [study/comptia/a]
created: 2026-05-13
---
## Incorrect Input Source

The most common cause of no video output is a physical connection issue. Always verify both power and video cables are securely connected at both ends.

### Input Selection
Ensure the monitor's input source matches the connected cable:
- Common inputs: [[HDMI]], [[DVI]], [[VGA]], DisplayPort
- png
- Many modern monitors auto-detect active inputs, but older models require manual selection via on-screen display (OSD) controls.

### Troubleshooting Steps
- **Dim image**: Adjust brightness/contrast settings on monitor and OS.
- **No signal**: Swap the monitor with a known-good one, or connect the computer to another display.
- **No video after OS load**: Boot into Windows VGA mode by pressing <kbd>F8</kbd> during startup to use a generic low-resolution driver.

## LCD Projector Bulbs

High-intensity metal-halide bulbs operate at extreme temperatures (~1000°C), requiring robust thermal management.

### Thermal Management
- Integrated fans run continuously during operation and for several minutes after shutdown to cool the bulb.
- Overheating triggers automatic shutdown to prevent damage.

### Maintenance
- Bulb replacement is typically user-serviceable and modular.
- Clean air filters during replacement, especially for ceiling-mounted units, to maintain airflow and prevent overheating.

## Fuzzy Image

Occurs when display resolution does not match the monitor's [[native resolution]].

### Causes & Solutions
- **Mismatched resolution**: Set OS display settings to the monitor’s native resolution.
- **Scaling issues**: Use resolutions that are integer multiples of native resolution (e.g., 2560×1600 for a 1920×1200 native panel).
- png

## Burn In

Persistent ghosting of static images due to prolonged display of identical content.

### Prevention
- Enable **pixel shift** in monitor settings to slightly move the image and prevent static pixel usage.
- Common on all display types; LCDs refer to it as "image sticking."

### Remediation
- Display full-screen white or gray images for extended periods (e.g., overnight).
- png

## Dead Pixels

Permanently non-functional pixels appear as black dots (or stuck pixels showing constant color).

### Diagnosis & Action
- Clean screen first to rule out debris.
- Likely a manufacturing defect; not resolvable via troubleshooting.
- Check warranty policy for replacement thresholds.

png

## Flashing Screen

Intermittent video signal often caused by loose or faulty cabling.

### Troubleshooting
- Reseat video and power cables.
- Replace cables if damaged.
- Test with another monitor to isolate the issue.
- Verify display settings are within supported specifications.

## Incorrect Color Display

Abnormal color representation (e.g., excessive red/green/blue tint).

### Potential Causes
- Monitor settings: Adjust tint, color presets, or perform factory reset.
- Graphics driver: Check for color filter or tint settings.
- OS features: Disable night light or blue light filters if causing unwanted hue.

## Audio Issues

Monitors with built-in speakers may experience sound problems.

### Common Fixes
- Check volume controls on monitor and OS.
- Inspect audio cables or integrated audio-over-HDMI/DisplayPort connections.
- Verify correct audio input/source is selected in monitor OSD.

## Dim Image

Reduced screen brightness can stem from multiple sources.

### Causes
- **Settings**: Adjust brightness/contrast on monitor and OS.
- **Power settings**: Disable auto-dimming or battery-saving modes.
- **Hardware failure**: Backlight or inverter failure may require repair or replacement.

## Image Quality Issues

Artifacts such as flickering colors or distorted geometry.

### Diagnostic Steps
- Inspect cable pins (especially VGA) for damage.
- Match OS resolution and refresh rate to display specifications.
- Replace cables or adapters.
- Disable [[hardware acceleration]] in GPU settings if incompatible.

png

## Sizing Issues

### Overscan/Underscan
- Video output does not fill screen or extends beyond borders.
- Solution: Enable and configure scaling in display settings.

### UI Scaling
- Icons and interface elements too large/small.
- Adjust OS resolution and scaling percentage (e.g., 100%, 125%, 150%).

png

## Distorted Image

Persistent visual anomalies like lines or flashing blocks.

### Likely Causes
- Severe hardware failure (GPU, display panel).
- Faulty cable or adapter.

### Resolution Path
- Replace video cable or adapter.
- Perform clean installation of display driver.
- Replace monitor if issues persist.

png
