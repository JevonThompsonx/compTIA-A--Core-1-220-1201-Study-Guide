---
tags: [study/comptia/a]
created: 2026-04-13
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Mobile Devices]] | [[Display Types]] | [[Storage Devices]] | [[Overview of Memory]]

# Laptop Hardware

## Laptop vs PC

- How difficult a laptop is to repair and troubleshoot on the hardware level depends on the intent and configuration of the laptop's hardware
	- Different manufacturers might encourage repair and modification by making the system very modular
	- Some manufacturers might not want the repair to be done by external parties so the system is designed to be more close-knit
	- Varies by manufacturer
	- PCs on the other hand follow a formula that doesn't vary as much

> **[Added]** The table below summarizes typical replaceability difficulty for common laptop components.

| Component | Typical Difficulty | Notes |
|---|---|---|
| Battery | Easy to Hard | Varies by manufacturer; some are user-replaceable, others require disassembly |
| Keyboard | Easy to Moderate | Ribbon cable to motherboard; one-piece replacement |
| RAM (SO-DIMM) | Easy | Pop-out/push-in; some laptops have soldered RAM |
| Storage (2.5" SSD/HDD) | Easy | SATA data + power connectors |
| Storage (M.2 NVMe) | Easy | Single M.2 slot, one screw |
| Wi-Fi/Bluetooth Card | Moderate | Antenna cables must be disconnected/reconnected |
| Battery (sealed) | Hard | Manufacturer service required; may void warranty |

## Batteries 

Example of component modularity

- Varies by manufacturer
	- Some are a 5-minute swap (user-replaceable)
	- Some require significant disassembly (up to an hour)
	- Some cannot be swapped except by the manufacturer
		- Without voiding warranty at least
- Laptop batteries follow a specific model. Swapping means replacing with the same model/form factor  

## Keyboard

- One of the most swapped items on a laptop since it gets the most usage
- Generally easy to swap 
	- comes apart as one part attached to the mobo w/ a ribbon cable 

### Troubleshoot: 
- Attaching external keyboard can be used to test if the issue is w/ the laptop's keyboard or receiving keyboard inputs

### Keycap repair/replacement 

If troubleshooting shows an issue w/ a specific key rather than the entire keyboard or a group of numbers/letters, a keycap may need to be replaced rather than the entire keyboard. Keycap replacement is very delicate so manufacturer instructions should be followed 

## Laptop Memory 

SO-DIMM 
- Small Outline Dual In-Line Memory Module
- A type of RAM (Random Access Memory) w/ a circuit board to plug into mobo and attached RAM modules 
- Generally easy to replace 
- Some laptops have RAM soldered 

### Replacement
1. Open up laptop to RAM bay 
2. pop out old RAM
	1. using pins generally 
3. Slot in and push down new ram until click

## Laptop Storage

The long term memory of a computer. 

### Forms

Modern laptops are ssd/nvme ssd

- 2.5" disk
	- ssd
		- silent
		- no moving parts
			- nothing that breaks
		- fast access
	- hdd
	- 2 different interfaces, one for power and one for data
- SSD M.2 NVMe drives
	- Small form factor
	- 1 M.2 interface
		- no separate sata data or power cables 
	- easy to install and replace 

### Replacement

Generally easy to replace 

- 2.5" drive
	- unplug from sata data & power source
	- slot new device in sata data & power source
- m.2 drives
	- unscrew
	- unplug from single m.2 slot
	- slot in new m.2 card 
	- png

## Migrating from hdd to ssd 
- much faster
- much more reliable in terms of avoiding failure 

## Methods 
- install fresh os on new ssd
- Using imaging or cloning software to transfer exact data from one disk to another
	- some manufacturers have their own software 
		- sometimes locked down to only do transfer to another device from same manufacturer
	- Third party options exists 

### Transfer types 
- Create image file containing all the data from the original disk and store it on a separate disk to be used to set up the new drive
- Drive to Drive copy 

## Wireless & Bluetooth 

- Laptops can use ethernet or cards that plug in with pci/pcie to connect externally
	- some don't have any ethernet cables and depend entirely on WIFI card and Bluetooth card
	- png
	- There are pins on the card to connect to the laptop's antennas 
	- png
	- Some wifi cards include bluetooth connectivity
	- Sometimes the mobo includes built in bluetooth connectivity

### Replacement
1. open up laptop to find wifi/bluetooth card
2. disconnect antenna cables if there
3. pop out old card
4. slot in new card
5. connect antennas if needed
6. close bay 

### 802.11 Cards

Wi-Fi comes in different versions but 802.11 is the modern standard. There are different Wi-Fi generations within that standard.

| Generation | Standard | Common Name |
|---|---|---|
| 1st Gen | 802.11 | — |
| 2nd Gen | 802.11b | — |
| 3rd Gen | 802.11a | — |
| 4th Gen | 802.11g | — |
| Wi-Fi 4 | 802.11n | — |
| Wi-Fi 5 | 802.11ac | — |
| Wi-Fi 6 / 6E | 802.11ax | — |
| Wi-Fi 7 | 802.11be | — |
| Wi-Fi 8 | 802.11bn | — |

> **[Added]** For the CompTIA A+ exam, know that Wi-Fi 6 (802.11ax) introduced OFDMA and MU-MIMO improvements, and Wi-Fi 6E extended into the 6 GHz band.

png

### Wifi card antennas 
- Wifi main 
- Wifi aux
- Sometimes Bluetooth

- Often go from the base of the laptop to the screen to the top of the screen to have the best connection when opened
	- png

## Biometrics 

Using Biological data to sign into device

- Fingerprint scanner or camera
	- Example: Windows Hello facial recognition
	- Example: Windows fingerprint reader
- Requires both OS support and compatible hardware
	- Example: IR camera for facial recognition
	- Example: Fingerprint reader module
- Secure way of logging in 


## NFC 

Near Field Communication 

Short ranged(4 cm) connection between nfc compatible device and nfc compatible reader

Often used for:
- Payment
- Authentication 

## Webcam/Camera
- Video capture
	- Audio input via built-in microphone

## SIM Subscriber Identity Module 

A unique identifier for cellular devices 
- A tiny physical card
- Replace the SIM and the phone has a new number 


### Contains Info for User and Carrier
- sim id 
- phone number
- cellular network info
- storage space for contacts, messages etc 

### eSim - Embedded SIM 
- Cannot be physically removed
- Physical part of the device (embedded in the motherboard)
	- Can have the data changed according to carrier

## Bluetooth pairing 
- Connect bluetooth capable devices to each other
	- built in security 
		- using pin for access when setting up and enabling auto connects in the future 

### Pairing process

1. Enable on both devices
2. Make the devices discoverable by new devices
	1. varies per devices
3. check device initiating pair for a pop up of the other device
4. Select device to pair to and confirm w/ PIN
	1. pin should be same on both devices
		1. might be dynamic (changes every pair)
		2. might be static for the device

## GPS Global Positioning System 

- Created using U.S. Department of Defense
	- over 30 satellites in orbit
		- precise navigation using at least 4 satellites 
- Determines location based on timing differences 
	- longitude, latitude, altitude 

### Wifi or Cellular network for geotracking

Some devices can use Wi-Fi or cellular network to determine location if GPS is not available

---

## CompTIA Exam Anchors

Key facts for CompTIA A+ Core 1 (220-1101) objective 1.1 -- Laptop Hardware:

- **SO-DIMM** is the laptop RAM form factor; smaller than desktop DIMM
- **M.2 NVMe** drives use a single slot with no separate SATA data or power cables
- **2.5" drives** use SATA data + SATA power connectors
- Laptop batteries are model-specific; sealed batteries may require manufacturer service
- **Keyboard replacement** involves disconnecting a ribbon cable from the motherboard
- Wi-Fi cards often include Bluetooth; antenna wires typically route through the display hinge to the top of the lid
- **802.11ax** = Wi-Fi 6; **802.11ac** = Wi-Fi 5; **802.11n** = Wi-Fi 4
- **Biometrics** require both OS support and hardware (e.g., IR camera, fingerprint reader)
- **NFC** operates at approximately 4 cm range; used for payment and authentication
- **GPS** requires signals from at least 4 satellites for a precise fix
- **eSIM** is embedded in the motherboard and cannot be physically removed
- **Bluetooth pairing** uses a PIN for initial authentication and can enable automatic reconnection

> **TL;DR:** Laptop hardware replaceability varies by manufacturer. Key components for the A+ exam include SO-DIMM RAM, M.2/2.5" storage, Wi-Fi/Bluetooth combo cards with antenna routing, biometric authentication, NFC, and the distinction between physical SIM and eSIM. Know the 802.11 generation table and GPS satellite requirements.
