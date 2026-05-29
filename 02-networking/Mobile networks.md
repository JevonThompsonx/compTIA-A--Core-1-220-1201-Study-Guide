---
tags: [study/comptia/a]
created: 2026-04-13
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Wireless Network Technologies]] | [[Wireless Network Standards]] | [[Mobile Devices]] | [[Internet Connection Types]]

# Mobile Networks

## Cellular Networks

 - Mobile phones get the name "cell" phone from their cellular network connection
 - Cellular Networks separate land into cells w/ antennas covering a *cell* with certain frequencies
	 - png
		 - picture of cell zones
 - Provides both voice and data connection
	 - data can be powered off manually
	 - airplane mode disables all connections type

> **[Added]** Airplane mode disables all wireless radios (cellular, WiFi, Bluetooth, GPS). On most devices, WiFi and Bluetooth can be individually re-enabled while airplane mode is still active.

### Cellular Generation Comparison

| Generation | Introduced | Max Download Speed | Key Features |
|---|---|---|---|
| 3G | 1998 | ~7.2 Mbit/s (HSPA) | GPS, video streaming, video conferencing |
| 4G LTE | ~2009 | 150 Mbit/s | Based on GSM/EDGE; mobile broadband |
| 4G LTE-A | ~2013 | 300 Mbit/s | Carrier aggregation; improved LTE |
| 5G | 2020 | Up to 10 Gbit/s | IoT support, low latency, massive bandwidth |

## 3g Tech

Introduced in good ole 1998

- Upgraded data connectivity
	- allowing more data transfer
- **Bandwidth** increase from previous cellular network
	- amount of data that can be transferred
	- measured per second generally
		- eg 25 Mbit/s
	- Increase allowed
		- gps
		- tv
		- video on demand
		- video conferences

> **[Added]** 3G networks use HSPA (High Speed Packet Access) to reach peak theoretical download speeds of ~7.2 Mbit/s. Devices use a PRL (Preferred Roaming List) to determine which cell towers and frequencies to connect to, especially when roaming.

## 4G

Long Term Evolution (LTE)

- Based on GSM (Global System for Mobile Communications) and EDGE (Enhanced Data Rates for GSM Evolution)
- Standard download rates of 150 Mbit/s
	- png

### 4G LTE-Advanced

- Supports download rates of 300 Mbit/s

> **[Added]** LTE-Advanced uses carrier aggregation, combining multiple frequency bands to achieve higher throughput. It is sometimes marketed as "LTE+" or "4G+".

## 5G

Introduced in 2020, greatly increasing bandwidth

- Eventually up to 10 Gigabits per second
- Slower speeds from 100-900 Mbit/s

#### IoT

Internet of Things devices became more powerful w/ the intro of 5G
- faster monitoring and notification
- larger data transfer
- additional cloud processing

> **[Added]** 5G operates across three spectrum bands: low-band (wide coverage, slower), mid-band (balanced), and high-band/mmWave (very fast, short range). Low latency (~1 ms) makes 5G suitable for real-time IoT, autonomous vehicles, and remote surgery applications.

## Hotspot / Tethering

> **[Added]** Mobile devices can share their cellular data connection with other devices:
> - **Mobile hotspot** -- the phone creates a WiFi network that other devices join.
> - **Tethering** -- sharing data via USB cable or Bluetooth to a single device.
> - Carriers may charge extra or throttle hotspot data separately from on-device data.
> - CompTIA expects you to know the difference between hotspot (WiFi-based, multiple clients) and tethering (direct, usually single client).

## WiFi

Much higher speeds as advancement continues

- Limited range compared to cellular
- WiFi Calling
	- Requires support from carrier
	- Routes voice calls over a WiFi network instead of a cellular tower
	- Useful when cellular signal is weak or unavailable (e.g., inside buildings, basements)
	- Uses VoIP (Voice over IP) technology under the hood
	- Most modern smartphones support WiFi calling natively in settings
	- Calls seamlessly hand off between WiFi and cellular when moving out of WiFi range

> **[Added]** WiFi calling is especially important for the exam: it allows voice calls without cellular coverage as long as a WiFi connection with internet access is available. Emergency (911) calls over WiFi may not provide accurate location data compared to cellular E911.

## CompTIA Exam Anchors

Key facts for the CompTIA A+ exam on mobile networks:

- **Cellular generations**: Know the progression 3G -> 4G LTE -> 4G LTE-A -> 5G, and approximate speeds for each.
- **PRL (Preferred Roaming List)**: Used by CDMA devices to select the best cell tower; updated by the carrier OTA (over the air).
- **GSM vs. CDMA**: GSM uses SIM cards and is the global standard; CDMA is carrier-locked (Verizon, Sprint legacy). LTE unified both under one standard.
- **Hotspot vs. Tethering**: Hotspot = WiFi-based sharing to multiple devices; Tethering = direct connection (USB/Bluetooth) to one device.
- **Airplane mode**: Disables all wireless radios; WiFi and Bluetooth can be re-enabled individually.
- **WiFi calling**: Uses VoIP over WiFi when cellular is unavailable; requires carrier support.
- **5G bands**: Low-band (coverage), mid-band (balance), mmWave/high-band (speed, short range).
- **IoT and 5G**: 5G low latency and high device density support massive IoT deployments.

> **TL;DR:** Mobile networks evolved from 3G (data basics) through 4G LTE (mobile broadband) to 5G (massive speed and IoT). For the exam, know each generation's approximate speed, the difference between hotspot and tethering, how WiFi calling works, what airplane mode disables, and the role of PRL in cellular connectivity.
