---
tags: [study/comptia/a]
created: 2026-05-17
---
This guide applies Zettelkasten principles to transform raw network troubleshooting notes into a structured, interconnected knowledge base within Obsidian. Each concept is atomic, clearly titled, and linked bidirectionally to enhance understanding and recall.



---

## No Network Connectivity

### Core Diagnostic Steps
When a device has no network access, follow the layered ping test to isolate the failure point.

| Test | Purpose | Expected Outcome |
|------|-------|------------------|
| Link Light | Physical layer check | Solid or blinking light indicates physical connectivity |
| `ping 127.0.0.1` | Protocol stack validation | Successful reply confirms TCP/IP stack is functional |
| `ping [Local IP]` | NIC and local link | Confirms adapter is enabled and cabled correctly |
| `ping [Default Gateway]` | Local network path | Verifies routing to external networks |
| `ping 8.8.8.8` | External connectivity | Success means DNS and Internet are reachable |

png

- A visible link light confirms Layer 1 (physical) connectivity between devices.
- If `ping 127.0.0.1` fails, the issue lies in the local TCP/IP configuration or driver.
- Use `ipconfig /all` (Windows) or `ifconfig` (Linux/macOS) to verify IP settings.
- [[Default Gateway]]
- [[IP Addressing]]
- [[Ping Command]]

---

## Intermittent Wireless Connectivity

### Common Causes and Fixes

#### Interference
- Other devices (e.g., microwaves, cordless phones) operate on 2.4 GHz.
- **Fix**: Switch to 5 GHz or use DFS channels if supported.

#### Signal Strength
- Weak signals degrade performance.
- **Fix**: Reposition the device or access point (AP), upgrade antennas, or add a range extender.

#### Incorrect Channel
- Overlapping channels cause congestion.
- **Fix**: Use Wi-Fi analyzer tools to select the least crowded channel.

#### Multipath Interference
- Signals bounce off surfaces, arriving at different times and causing distortion.
- **Fix**: Reposition AP for a direct line of sight; use beamforming-capable hardware.

#### Access Point Placement
- Poor placement leads to dead zones.
- **Fix**: Place AP centrally, elevated, and away from obstructions.

- [[Wireless Standards]]
- [[Wi-Fi Channels]]
- [[Access Point Configuration]]

---

## Slow Network Speeds

### Root Cause Analysis

| Factor | Diagnostic Method |
|--------|-------------------|
| Local Device | Speed test on multiple devices |
| Network Hops | `tracert` or `mtr` to identify latency spikes |
| Throughput Bottlenecks | Check switch port speeds, duplex settings |
| Packet Loss | Use `ping -t` with high packet count |
| ACLs/Firewalls | Review filtering rules on routers and firewalls |

- If only one device is slow, suspect hardware, drivers, or malware.
- If all devices are affected, investigate upstream bandwidth, ISP throttling, or network congestion.
- A packet capture using Wireshark can reveal retransmissions or errors.

- [[Bandwidth vs Latency]]
- [[Packet Capture]]
- [[Network Performance Monitoring]]

---

## Limited or No Connectivity

### Windows Network Alerts

- "Limited or no connectivity" indicates DHCP failure or physical layer issue.
- Check for an APIPA address (169.254.x.x), which means no DHCP response.
- If an IP is assigned:
  - Ping the default gateway.
  - Ping external IPs (e.g., 8.8.8.8).
  - Test DNS resolution with `nslookup google.com`.

- [[DHCP Ports]]
- [[APIPA]]
- [[DNS Troubleshooting]]

---

## Jitter

### Impact on Real-Time Applications

- Jitter is the variation in packet arrival time.
- Critical for VoIP and live video; high jitter causes choppy audio.

png
png

- Ideal jitter: < 30 ms
- Acceptable: up to 50 ms
- Above 50 ms: noticeable degradation

#### Mitigation
- Use Quality of Service (QoS) to prioritize real-time traffic.
- Reduce network congestion.
- Upgrade bandwidth.

- [[VoIP]]
- [[Quality of Service (QoS)]]
- [[Real-Time Transport Protocol]]

---

## Poor VoIP Quality

### Key Requirements

- High bandwidth and low latency are essential.
- Latency > 150 ms degrades call quality.

#### Troubleshooting Steps
1. Run a speed test to confirm sufficient upload/download.
2. Inspect router for outdated firmware or hardware limitations.
3. Perform a packet capture to detect jitter, packet loss, or retransmissions.
4. Enable QoS to prioritize SIP and RTP traffic.

- [[Jitter]]
- [[Latency]]
- [[Packet Loss]]

---

## Port Flapping

### Definition and Diagnosis

- Port flapping occurs when a network interface repeatedly disconnects and reconnects.
- Indicated by a blinking link light.

#### Troubleshooting
- Test with a known-good cable.
- Swap to a different switch port.
  - If the problem follows the port → switch issue.
  - If it follows the device → NIC or cable issue.
- Check switch logs for errors (e.g., duplex mismatch, CRC errors).

- [[Ethernet Cable Standards]]
- [[Switch Port Configuration]]
- [[NIC Troubleshooting]]

---

## High Latency

### Understanding Delay

png

- Latency is the time between request and response.
- Normal latency: < 100 ms for most applications.
- High latency: > 150 ms, problematic for real-time apps.

#### Measurement Tools
- `ping` – basic round-trip time.
- `tracert` – identifies latency per hop.
- Performance monitors – track trends over time.

- [[Jitter]]
- [[Round-Trip Time]]
- [[Network Latency Causes]]

---

## External Interference

### Sources of Wireless Noise

| Type | Examples | Mitigation |
|------|---------|----------|
| Predictable | Microwaves, fluorescent lights | Avoid 2.4 GHz, use shielding |
| Unpredictable | Neighboring Wi-Fi, Bluetooth | Use 5 GHz, change channels |

#### Detection
- Use a spectrum analyzer or Wi-Fi scanner app.
- Monitor signal-to-noise ratio (SNR).

- [[Signal to Noise Ratio]]
- [[Wi-Fi Analyzer Tools]]
- [[Electromagnetic Interference]]

---

## Signal to Noise Ratio

### Definition and Importance

- **Signal**: Desired Wi-Fi transmission.
- **Noise**: Unwanted interference from other sources.
- **SNR**: Difference (in dB) between signal and noise levels.

png
png
png

#### Acceptable SNR Levels
| SNR (dB) | Quality |
|--------|--------|
| < 10 | Unusable |
| 10–15 | Poor |
| 15–25 | Fair |
| 25–40 | Good |
| > 40 | Excellent |

- A higher SNR means clearer signal and better performance.
- Improve SNR by reducing interference or increasing transmit power.

- [[External Interference]]
- [[Wireless Signal Strength]]
- [[Wi-Fi Performance Metrics]]

---

## Authentication Issue

### Common Scenarios

- Incorrect username/password.
- Expired credentials.
- Two-factor authentication (2FA) failure.
- Session timeout without user notification.

#### Diagnosis
- Check event logs for failed login attempts.
- Use packet capture to inspect authentication protocols (e.g., EAP, RADIUS).
- Test with known-good credentials on another device.

- [[802.1X Authentication]]
- [[RADIUS Server]]
- [[Multi-Factor Authentication]]

---

## Intermittent Internet Connectivity

### Scope Determination

- **Single device?** → Local issue.
- **Multiple devices?** → Network or ISP issue.

#### Tools
- Continuous ping: `ping 8.8.8.8 -t`
- Traceroute: `tracert google.com` to locate failure point.
- Speed tests over time to detect patterns.

#### ISP Coordination
- Contact ISP with evidence (logs, ping results).
- Reference Service Level Agreement (SLA) for uptime guarantees.

- [[ISP Troubleshooting]]
- [[Traceroute]]
- [[Service Level Agreement]]
