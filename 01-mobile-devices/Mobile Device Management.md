---
tags: [study/comptia/a]
created: 2026-04-13
---
**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[Mobile Devices]] | [[Mobile Device Accessories]] | [[Mobile networks]]

# Mobile Device Management (MDM)

## MDM Overview

Manage devices owned by company or personal devices

- MDM allows central management of mobile devices
	- specialized functionality
		- set policies on apps, data, camera etc
			- allow apps
			- disallow apps
			- allow gps
			- etc
		- control device remotely
		- control the entire device or a "partition" of the device
			- partition control allow a separate "work profile"

> **[Added]** MDM solutions can also enforce encryption, remotely wipe lost devices, and push OS updates across all managed endpoints.

### Manage Access

- Force everyone to use screen locks and pins if needed

## Deployment Models

### BYOD

Bring your own device
Bring your own technology

- Employee owns device
	- must meet company requirements
- Difficult to secure
	- since it's both home and work device
	- policies on how data is protected
	- policies on what to do w/ data if device is sold or traded in

### COPE

Corporate owned, personally enabled
- company buys phone
- some corps allow use as personal device as well
- org keeps full control of device
- corp determines what happens to data if device is changed/lost

### CYOD

Choose your own device
- same as COPE but user choice from possible selection of devices

### Deployment Model Comparison

| Model | Full Name | Device Owner | Control Level | Key Characteristic |
|---|---|---|---|---|
| BYOD | Bring Your Own Device | Employee | Limited | Difficult to secure; requires data protection policies |
| COPE | Corporate Owned, Personally Enabled | Organization | Full | Company buys device; may allow personal use |
| CYOD | Choose Your Own Device | Organization | Full | Same as COPE but employee selects from approved list |

## MDM Policy Enforcement

Using a Mobile Device Management portal can be useful for setting up policies for a device in a central space and allowing all device downstream to pick up these changes automatically

### 2FA

Two-Factor Authentication
- corp can require certain forms of 2fa
	- biometrics
	- cell phone 2fa
	- email 2fa
	- etc
- Corp Apps
	- allow or restrict app install
	- prevent unauthorized app usage

> **[Added]** Some MDM platforms support geofencing, which restricts app access or device features based on physical location.

### MDM Device Sync

Many settings for sync are generally preconfigured
- messages

#### Email

Email provider end policy for company email

Varies per corp
- mdm allows central space for config of various email providers

#### Data sync

Data sync/backup policies

- adjust based on data rates and speeds if needed
- important for backup and recovery of data

##### Data type

Data type for sync can be specified

- Calendar
- Contacts
- etc
- Specify when to backup
	- eg using only wifi to avoid cellular cost
- A good idea to always verify data restrictions w/ wireless carrier
	- get in writing
- Enable or disable automatic app downloads
	- configure what size app downloads be done over wifi/cellular or in general

## Business App

Business apps can be added and synced
- sync can vary based on the sort of account
	- eg google & microsoft app settings can be specified differently
png

> **[Added]** SIM cloning duplicates a SIM card's identity, while a SIM card is physically embedded in the device. eSIM (embedded SIM) is built into modern devices and can be reprogrammed without swapping a physical card.

## CompTIA Exam Anchors

- MDM provides centralized control over mobile device policies, apps, and security settings
- BYOD means the employee owns the device; the organization has limited control
- COPE means the organization owns the device and retains full control; personal use may be allowed
- CYOD is like COPE but the employee selects from an approved device list
- MDM can enforce screen locks, PINs, 2FA requirements, app restrictions, and remote wipe
- Data sync settings include calendar, contacts, email, and app data; backups can be restricted to Wi-Fi only
- Always verify data restrictions with wireless carrier and get agreements in writing

> **TL;DR:** MDM is the centralized management of mobile devices through policies (security, apps, sync). Know the three deployment models: BYOD (employee-owned, limited control), COPE (company-owned, full control), and CYOD (company-owned, employee-chosen from approved list). MDM enforces 2FA, app restrictions, remote wipe, and data sync policies.
