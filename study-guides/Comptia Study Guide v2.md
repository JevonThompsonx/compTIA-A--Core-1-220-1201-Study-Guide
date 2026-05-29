---
tags: [study/comptia/a]
created: 2026-04-13
---
# CompTIA A+ Study Guide v2

Here is a complete study guide for the CompTIA A+ certification (covering both the 1100 and the newer 1200 series). It is organized by exam objective, using real-world analogies to explain concepts to a beginner, with flags on the topics the sources identify as heavily tested.

---

# **Part 1: Core 1 Exam (220-1101 / 220-1201)**

**Theme: The Physical World (Hardware, Networking, and Connections)**

### **Domain 1.0: Mobile Devices (approx. 13-15%)**

_Focus: Laptops, smartphones, tablets, and how they connect._

**1.1 Laptop Hardware & Replacement**

- **The Concept:** Laptops are condensed desktop computers. Because they are portable, parts break more often, but they are harder to fix because everything is crammed together.
- **Real-World Analogy:** Think of a desktop computer like a **tool shed**—spacious, easy to walk into, and easy to swap out a lawnmower (component). A laptop is like a **Swiss Army Knife**. It has all the same tools (knife, file, scissors), but they are folded tightly together. To replace the "scissors" (keyboard or battery), you often have to unscrew the whole casing.
- **Key Components:**
    - **Battery:** The gas tank. Swells up when it fails.
    - **RAM (SODIMM):** Smaller memory sticks than desktops. Think of them as "miniature" countertops for the laptop to do its work on.
- **🚩 Commonly Tested:** Know that laptop antennas (Wi-Fi/Bluetooth) are almost always located inside the **screen bezel (display edge)**. If you replace a screen, you must reconnect these wires.

**1.2 Displays & Accessories**

- **The Concept:** How we see data and connect extra tools.
- **Real-World Analogy:**
    - **OLED Screen:** Like painting with colored light bulbs; each pixel makes its own light (great black levels).
    - **LCD Screen:** Like a stained-glass window; it needs a light source (backlight) behind it to be seen.
- **Flag:** Know the difference between a **Docking Station** (adds functionality like a graphics card and charges the laptop) vs. a **Port Replicator** (just gives you more USB ports).

**1.3 Mobile Connectivity & Syncing**

- **The Concept:** Connecting phones to cars, headsets, and email.
- **Real-World Analogy (NFC):** **Near Field Communication** is like a secret handshake. You have to be extremely close (tapping a credit card to pay) for it to work.
- **Real-World Analogy (Bluetooth Pairing):** Like introducing two shy friends. You have to put one in "discovery mode" so the other one can "see" them, then they exchange a PIN (secret code) to trust each other.
- **🚩 High Priority (PBQ Risk):** You will likely be asked to configure corporate email on a phone. You must know these protocols:
    - **POP3:** Moves email from server to phone (like moving a letter from the PO Box to your house; it's gone from the box).
    - **IMAP:** Views email on the server (like reading the letter at the post office; it stays there so other devices can see it too).
    - **SMTP:** Sends email (The mailman taking letters away).

---

### **Domain 2.0: Networking (approx. 20-23%)**

_Focus: How computers talk to one another._

**2.1 Ports & Protocols**

- **The Concept:** Computers use numbers to know which application to send data to.
- **Real-World Analogy:** **IP Address = Apartment Building Address**. **Port Number = Apartment Unit Number**. If you send a letter to _123 Main St_ (IP Address), it gets to the building. But to get to the "Web Server" guy, you need to write "Apt 80" (Port 80) on the envelope.
- **🚩 Most Commonly Tested:** You **must** memorize these port numbers:
    - **21 (FTP):** File Transfer (Sending boxes).
    - **22 (SSH):** Secure encrypted remote control (Secret agent phone line).
    - **23 (Telnet):** Unsecured remote control (Shouting commands across a room).
    - **53 (DNS):** Phonebook service.
    - **80 (HTTP):** Unsecured Websites.
    - **443 (HTTPS):** Secured Websites (Padlock icon).
    - **3389 (RDP):** Remote Desktop (Windows).

**2.2 & 2.3 Wireless & Network Devices**

- **The Concept:** The hardware that moves data.
- **Real-World Analogy:**
    - **Router:** The Traffic Cop. It directs traffic between different neighborhoods (networks).
    - **Switch:** The Power Strip for data. Connects devices within the _same_ room.
    - **Firewall:** The Bouncer. Checks ID cards (packets) and throws out anyone not on the guest list.
- **Flag:** Know that **802.11** refers to Wi-Fi. **5GHz** Wi-Fi is faster but shorter range (can't go through walls well). **2.4GHz** is slower but travels through walls better.

**2.4 IP Addressing, DNS, & DHCP**

- **The Concept:** assigning names and numbers to computers.
- **Real-World Analogy (DNS):** The Internet's **Phonebook**. Computers don't know "Google.com." They ask the DNS server, "What is Google's number?" DNS replies: "8.8.8.8".
- **Real-World Analogy (DHCP):** The **Leasing Office**. When you move in (connect to Wi-Fi), the leasing manager (DHCP Server) gives you an apartment number (IP Address). You don't own it; you lease it. If you leave, they give it to someone else.
- **Flag:** If a computer cannot find the DHCP server, it assigns itself an **APIPA** address starting with **169.254.x.x**. If you see this number, the network is broken.

---

### **Domain 3.0: Hardware (approx. 25%)**

_Focus: The physical parts inside the box._

**3.1 & 3.2 Cables & Connectors**

- **The Concept:** The wires that connect things.
- **Real-World Analogy:**
    - **HDMI/DisplayPort:** Digital pipes for video and sound (like connecting a Blu-ray player to a TV).
    - **Ethernet (RJ-45):** The standard network cable. Think of it as a "digital phone cord."
    - **Fiber Optic:** Uses light instead of electricity. It's like sending morse code with a flashlight down a glass tube. Very fast, goes very far.

**3.4 & 3.5 Internal Components (RAM, Storage, CPU, Motherboard)**

- **The Kitchen Analogy:**
    - **CPU (Processor):** The **Chef**. The faster they chop (Clock Speed), the faster the meal is ready.
    - **RAM (Memory):** The **Countertop**. The more counter space you have, the more ingredients (apps) you can have out at once. If you run out of space, the chef slows down. When you turn the lights off (shutdown), the counter is wiped clean.
    - **Hard Drive/SSD (Storage):** The **Pantry**. Ingredients sit here safely even when the lights are off. SSDs (Solid State) are like a magical pantry that teleports food instantly; HDDs (Hard Drives) are old pantries where you have to walk and search for items (spinning disks).
- **Flag:** **RAID** (Redundant Array of Independent Disks).
    - **RAID 0:** Speed (Striping). If one drive fails, you lose everything.
    - **RAID 1:** Safety (Mirroring). Two drives, same data. If one fails, you're safe.
    - **RAID 5:** Speed + Safety (Parity). Needs 3+ drives.

**3.7 & 3.8 Printers**

- **Flag:** **Most Tested Process:** The **Laser Printer** steps. Memorize this acronym: **P.C.E.D.T.F.C.** (Please Come Every Day To Feed Cats).
    1. **P**rocessing (Printer thinks).
    2. **C**harging (Drum gets a negative charge).
    3. **E**xposing (Laser draws the image on the drum).
    4. **D**eveloping (Toner jumps to the laser image).
    5. **T**ransferring (Toner jumps from drum to paper).
    6. **F**using (Heat creates a permanent bond).
    7. **C**leaning (Scraper removes leftover toner).

---

### **Domain 4.0: Virtualization & Cloud (approx. 11%)**

_Focus: "Fake" computers and renting computers._

**4.1 Cloud Models**

- **The Concept:** Renting computing power instead of buying it.
- **Real-World Analogy:**
    - **SaaS (Software as a Service):** **Netflix**. You just log in and watch. You don't fix the camera or edit the movie. (e.g., Google Docs, Gmail).
    - **PaaS (Platform as a Service):** **YouTube Studio**. You bring the video (code), they provide the player and audience. Good for developers.
    - **IaaS (Infrastructure as a Service):** **Leasing a Plot of Land**. You rent the raw space (servers), but you have to build the house (install Windows) and maintain it.

---

### **Domain 5.0: Hardware & Network Troubleshooting (approx. 28-29%)**

_Focus: How to fix it when it breaks._

**5.1 The Troubleshooting Methodology**

- **The Concept:** A standard way to solve problems so you don't miss anything.
- **Flag:** You **must** memorize the 6 steps in order. A massive portion of the exam asks "What do you do _next_?".
    1. **Identify the Problem:** Ask the user questions. Back up the data.
    2. **Establish a Theory:** Question the obvious (Is it plugged in?).
    3. **Test the Theory:** Confirm the cause.
    4. **Establish a Plan of Action:** Plan the fix and implement it.
    5. **Verify Functionality:** Make sure it works and prevents recurrence.
    6. **Document Findings:** Write it down so the next person knows.

---

# **Part 2: Core 2 Exam (220-1102 / 220-1202)**

**Theme: The Logical World (Software, Security, and Procedures)**

### **Domain 1.0: Operating Systems (approx. 28-31%)**

_Focus: Windows, Linux, and macOS._

**1.2 & 1.3 Windows Tools**

- **The Concept:** Tools to manage the computer.
- **Real-World Analogy:**
    - **Task Manager:** The **Vital Signs Monitor**. Shows if the heart is beating too fast (CPU usage) or if the patient is confused (Program Not Responding).
    - **Disk Management:** The **Contractor**. Used to knock down walls (partitions) and build new rooms (format drives).
- **Flag:** **Command Line Interface (CLI)**. You must know these commands:
    - `ping`: "Are you there?" (Tests connectivity).
    - `ipconfig`: "Who am I?" (Shows your IP address).
    - `gpupdate`: "Follow the rules!" (Updates group policy settings immediately).

### **Domain 2.0: Security (approx. 25-28%)**

_Focus: Keeping bad guys out._

**2.1 Physical & Logical Security**

- **The Concept:** Locks and permissions.
- **Real-World Analogy:**
    - **Mantrap:** An airlock. You open one door, it closes, then you open the next. Stops people from tailgating (sneaking in behind you).
    - **Least Privilege:** Giving a valet driver the "Valet Key." They can drive the car, but they can't open the glove box or trunk. Give users _only_ the access they need, nothing more.

**2.3 & 2.4 Threats & Malware**

- **The Concept:** Digital germs and con artists.
- **Real-World Analogy:**
    - **Phishing:** A scam artist calling you pretending to be the IRS to get your money. (Email scams).
    - **Trojan Horse:** A gift box with a bomb inside. Looks like a free game, but contains a virus.
    - **Ransomware:** Kidnapping your files and demanding bitcoin to release them.
- **Flag:** **Malware Removal Process (7 Steps)**. Memorize this order:
    1. Identify symptoms.
    2. **Quarantine** the system (Disconnect from Wi-Fi/Internet immediately!).
    3. Disable System Restore (So the virus doesn't hide in a backup).
    4. Remediate (Update antivirus and scan).
    5. Schedule scans.
    6. Enable System Restore.
    7. Educate the user (Teach them not to click bad links).

### **Domain 3.0: Software Troubleshooting (approx. 22-23%)**

_Focus: Fixing Windows and Phones._

**3.4 Mobile App Issues**

- **Scenario:** An app keeps crashing or is slow.
- **The Fix:** Force stop the app. If that fails, restart the phone. If that fails, reinstall the app.
- **Flag:** **Security on Mobile.** If a user gets a lot of pop-ups or data usage spikes, they likely installed a malicious app (APK) via "Developer Mode" or "Jailbreaking".

**3.1 Windows Problems**

- **Scenario:** **BSOD (Blue Screen of Death)**.
- **The Fix:** This is usually a hardware driver issue or bad memory. reboot. If it persists, check "Event Viewer" for logs.

### **Domain 4.0: Operational Procedures (approx. 21-22%)**

_Focus: Acting like a professional._

**4.2 Change Management**

- **The Concept:** You can't just unplug a server to fix it; you might break business operations.
- **Real-World Analogy:** Planning a surgery. You don't just cut; you plan the scope, analyze the risk, get approval from the board, and have a back-out plan (rollback) if it goes wrong.

**4.3 Backup Procedures**

- **Flag:** **The 3-2-1 Rule**. This is the gold standard for data safety.
    - **3** copies of data.
    - **2** different types of media (Hard Drive + Cloud).
    - **1** copy off-site (In case the building burns down).

**4.4 Safety (ESD)**

- **The Concept:** Static electricity kills computers.
- **Real-World Analogy:** The shock you get touching a doorknob in socks. That tiny shock can fry a CPU instantly.
- **The Fix:** Wear an **Antistatic Wrist Strap** clipped to the metal case. Keep components in **Antistatic Bags**.

### **Summary of "Must-Pass" Strategies**

1. **Read the Exam Objectives:** Download the official PDF. If you can explain every bullet point, you will pass.
2. **PBQs (Performance-Based Questions):** Expect to configure a router, set up email on a phone, or fix a printer queue simulation. Practice these specifically.
3. **Acronyms:** CompTIA loves acronyms. Use flashcards for things like DHCP, DNS, RAID, SATA, and SSH.
