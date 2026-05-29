---
tags: [study/comptia/a]
created: 2026-04-13
---
> **Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Laptop Hardware]] · [[Video Cables]] · [[Mobile Devices]]

# Display Types

## LCD (Liquid Crystal Display)

png

LCD technology works by shining a backlight through liquid crystals and a color filter to produce visible images on screen.

### LCD Advantages and Disadvantages

| Aspect | Detail |
|--------|--------|
| Weight | Lightweight compared to older CRT displays |
| Power Consumption | Relatively low power draw |
| Cost | Relatively inexpensive to manufacture |
| Black Levels | Cannot achieve true black -- backlight bleeds through the color filter |
| Backlight Dependency | Requires a separate backlight (older: CCFL fluorescent; newer: LED) |
| Backlight Repair | Backlight failure may require complete display replacement |

### LCD Panel Technologies

| Technology | Full Name | Response Time | Color Accuracy | Viewing Angles | Cost | Best For |
|------------|-----------|---------------|----------------|----------------|------|----------|
| TN | Twisted Nematic | Fast | Lower | Poor (color shift at angles) | Low | Gaming |
| IPS | In-Plane Switching | Moderate | Excellent | Wide | Higher | Photo/video editing, professional work |
| VA | Vertical Alignment | Slower than TN | Good (better than TN) | Better than TN | Mid-range | General use, media consumption |

## OLED (Organic Light Emitting Diode)

- Organic compounds emit light when receiving an electrical current
- No backlight required -- each pixel produces its own light
- Thinner and lighter than LCD, making it common in mobile devices (tablets, phones, smart watches)
- Highly accurate color reproduction with true blacks
- Higher cost than equivalent LCD panels

> **[Added]** OLED pixels can be turned off individually, achieving a true black with an infinite contrast ratio. Susceptible to burn-in on static images over time.

## Mini-LED

png

Mini-LED is a backlight technology that uses thousands of smaller individual LEDs compared to standard LED backlighting, enabling finer local dimming control.

- Local dimming zones allow the display to turn off specific backlight regions for deeper blacks
- Improved contrast ratio over standard LED-backlit LCDs
- Acts as a middle ground between traditional LED-backlit LCD and OLED

> **[Added]** Mini-LED is still an LCD technology -- it improves the backlight, not the panel itself. Contrast ratio is better than standard LED but typically not as high as OLED.

## Touchscreen

Combines display and input into a single interface, merging laptop and tablet functionality.

- Uses a **digitizer** layer to convert touch input into digital signals
- Physical keyboard is optional but still available
- Supports multiple input methods (finger, stylus, gestures)

### Digitizer

A digitizer converts physical touch or stylus input into coordinate data the OS can interpret.

- Supports stylus/pen input for precise graphical work
- Commonly found in laptops and tablets (e.g., Wacom-style digitizers)

> **[Added]** Resistive touchscreens respond to pressure; capacitive touchscreens detect electrical conductivity from skin contact. Most modern devices use capacitive technology.

## Backlight and Inverter

LCD displays require a backlight to illuminate the liquid crystals.

- **Inverter**: Converts DC power to AC power (required by older CCFL-backlit LCD panels)
- Modern LED-backlit displays do not require an inverter

### Backlight Troubleshooting

To test a failed backlight on a laptop:

1. Power on the laptop in a dark room
2. Shine a flashlight directly at the display surface
3. If you can see faint text/images with the flashlight, the **backlight has failed** (display panel is functional)
4. If nothing is visible at all, the **display panel itself** may be damaged and require full replacement

## Display Attributes

Display selection depends on use case: web browsing, photo/video editing, information display, mobile devices, gaming, etc. Evaluate each attribute based on the intended workload.

### Pixel Density (PPI)

Pixel density measures how many pixels fit within one inch of display, expressed as **Pixels Per Inch (PPI)**. Higher PPI yields sharper, more detailed images.

png

png

**Formula:** `PPI = Number of Horizontal Pixels / Display Width in Inches`

| Display | Horizontal Pixels | Width (inches) | PPI |
|---------|-------------------|----------------|-----|
| 27" 4K monitor | 3,840 | ~24 | ~160 PPI |
| 65" 4K television | 3,840 | ~57 | ~67 PPI |

> **[Added]** The diagonal measurement is the advertised screen size. Use horizontal or vertical dimensions for PPI calculations. "Retina" displays (Apple term) typically exceed ~220 PPI on mobile and ~110 PPI on desktop.

### Refresh Rate

The refresh rate is the number of times per second the display redraws the entire image, measured in **Hertz (Hz)**.

| Content Type | Typical Frame Rate |
|--------------|--------------------|
| Film/cinema | 24 fps |
| Television broadcast | 30 fps |
| Video games | 60 fps and above |

- **V-Sync** synchronizes the GPU frame output with the display refresh rate to prevent screen tearing
- Higher refresh rates benefit fast-moving content (gaming, sports, video production)
- GPU must support the target refresh rate
- Cable/interface must also support the resolution + refresh rate combination:
  - **HDMI 2.1**: supports 4K at 144 Hz
  - **DisplayPort 2.1**: supports dual 4K at 144 Hz

### Screen Resolution

png

Resolution defines the total number of pixels displayed as **Horizontal x Vertical** (e.g., 1920 x 1080). More pixels produce sharper, more detailed images.

| Resolution Name | Pixels (H x V) | Aspect Ratio |
|-----------------|-----------------|--------------|
| HD (720p) | 1280 x 720 | 16:9 |
| Full HD (1080p) | 1920 x 1080 | 16:9 |
| QHD (1440p) | 2560 x 1440 | 16:9 |
| 4K (UHD) | 3840 x 2160 | 16:9 |

png

> **[Added]** The 16:9 aspect ratio is the most common for modern displays. Ultrawide monitors use 21:9 or 32:9. The A+ exam expects you to recognize standard resolution names and their pixel counts.

### Color Gamut

Color gamut defines the range of colors a display can reproduce. The human eye perceives a wider range than any display can show.

- Critical for professionals working in photo editing, video production, 3D modeling, and print design

png

| Standard | Full Name | Use Case |
|----------|-----------|----------|
| sRGB | Standard Red Green Blue | Web content, general computing |
| Adobe RGB | Adobe RGB (1998) | Print and photo editing |
| Rec. 709 | ITU-R BT.709 | HDTV broadcast standard |
| DCI-P3 | Digital Cinema Initiatives P3 | Digital cinema, HDR content |

#### Color Coverage

Manufacturers list color coverage as a percentage of a given standard in display specifications.

png

- Compare coverage percentages across standards when evaluating displays
- OLED displays typically provide the widest color gamut coverage (best in class)

## CompTIA Exam Anchors

- **LCD panel types**: TN (fast, poor angles), IPS (best color, expensive), VA (middle ground)
- **OLED**: No backlight, organic compounds emit light, true black, burn-in risk
- **Mini-LED**: Improved backlight with local dimming zones, still LCD-based
- **Backlight troubleshooting**: Flashlight test -- if faint image visible, backlight failed; if no image, panel failed
- **Inverter**: Converts DC to AC for CCFL backlights (not needed for LED backlights)
- **Digitizer**: Converts touch/stylus input to digital coordinates
- **PPI formula**: Pixels / Inches = Pixels Per Inch
- **Refresh rate**: Measured in Hz; V-Sync matches GPU fps to display Hz
- **Resolution**: Horizontal x Vertical pixel count; 1080p, 1440p, 4K are key exam values
- **Color gamut**: sRGB (web), Adobe RGB (print), DCI-P3 (cinema/HDR)
- **HDMI 2.1**: 4K @ 144 Hz; **DisplayPort 2.1**: Dual 4K @ 144 Hz

> **TL;DR:** LCD uses a backlight + liquid crystals (TN/IPS/VA panels); OLED uses self-emitting organic pixels (true black, no backlight). Display quality depends on resolution, PPI, refresh rate, and color gamut. Backlight failures are diagnosed with a flashlight test. Know panel types, resolution names, and interface bandwidth limits for the A+ exam.
