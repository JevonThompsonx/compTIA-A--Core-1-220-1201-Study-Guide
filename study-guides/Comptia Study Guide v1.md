---
tags: [study/comptia/a]
created: 2026-04-13
---
# CompTIA A+ Study Guide v1

---

### **Introduction: The "Trifecta" Foundation**

Think of the A+ certification as your "driver’s license" for the IT world. It proves you know how the car works (Hardware), how to drive it on the road (Networking/OS), and what to do when it breaks down (Troubleshooting).

You must pass **two** exams to get certified. You cannot mix and match versions (e.g., you cannot take the old 1101 and the new 1202).

---

### **Part 1: Core 1 (220-1201)**

**Focus:** The physical world. Touching hardware, plugging in cables, and making devices talk to each other.

#### **Domain 1.0: Mobile Devices (15%)**

**The Concept:** Computers are shrinking. You need to know how to fix a laptop, tablet, or phone without breaking the fragile parts.

- **Laptop Hardware:**
    - **Analogy:** Think of a laptop like a compact car. It has all the same parts as a big truck (Desktop), but everything is smaller, proprietary, and harder to reach.
    - **Key Components:** You must know how to replace batteries, keyboards, and internal storage (SSD/HDD).
    - **Displays:** Understand the difference between **OLED** (lights up individual pixels, deep blacks) and **LCD** (uses a backlight). If a screen is dim, it’s often the **inverter** (converts power) or the backlight itself.
- **Mobile Connectivity:**
    - **Synchronization:** This is ensuring your phone and laptop have the same contacts and emails. It’s like having a shared digital notebook. Know the difference between **Exchange** (corporate email/contacts) and **iCloud/Google Workspace**.
    - **High Exam Alert 🚩:** Know the difference between a **Port Replicator** (just passes signals through) and a **Docking Station** (adds new functionality like extra video cards or networking).

#### **Domain 2.0: Networking (20-23%)**

**The Concept:** How computers send mail to each other.

- **TCP vs. UDP:**
    - **Analogy:**
        - **TCP (Transmission Control Protocol):** Like sending a **Certified Letter**. You get a receipt (acknowledgment) that it arrived. It’s reliable but slower (e.g., Emails, Web Browsing).
        - **UDP (User Datagram Protocol):** Like sending a **Postcard**. You mail it and hope it gets there. It’s fast but unreliable. Used for things that happen live where a lost packet doesn't matter (e.g., Streaming video, VoIP).
- **Common Ports (The "Addresses"):**
    - **Analogy:** An IP address is the building address; the **Port** is the specific apartment number where a service lives.
    - **High Exam Alert 🚩:** You **must** memorize these numbers:
        - **21 (FTP):** File Transfer.
        - **22 (SSH):** Secure remote control (Linux).
        - **23 (Telnet):** Insecure remote control (Avoid this!).
        - **25 (SMTP):** Sending email.
        - **53 (DNS):** Phonebook for the internet (turns names into IPs).
        - **80 (HTTP):** Unsecured websites.
        - **443 (HTTPS):** Secured websites (Lock icon).
        - **3389 (RDP):** Remote Desktop (Windows).
- **Networking Hardware:**
    - **Switch:** Connects devices in _one_ building (like a power strip for data).
    - **Router:** Connects _different_ networks (like the post office sorting mail between cities).

#### **Domain 3.0: Hardware (25%)**

**The Concept:** The anatomy of the computer.

- **RAM (Random Access Memory):**
    - **Analogy:** This is your **desk workspace**. The bigger the desk (more RAM), the more papers (apps) you can work on at once without putting them away. When you turn the power off, the desk is cleared (Volatile).
- **Storage (HDD/SSD):**
    - **Analogy:** This is the **filing cabinet**. It’s slower to get files out of here than off your desk, but it keeps them safe when you go home (Non-Volatile).
    - **NVMe vs. SATA:** NVMe is the sports car of storage; SATA is the sedan.
- **RAID (Redundant Array of Independent Disks):**
    - **High Exam Alert 🚩:** Know these levels:
        - **RAID 0 (Striping):** Fast, but if one drive fails, you lose everything. (Zero redundancy).
        - **RAID 1 (Mirroring):** Safe. Two drives have the exact same data. (Expensive).
        - **RAID 5:** Speed + Safety. Needs at least 3 drives. If one fails, you can rebuild the data using "parity" (math).
        - **RAID 10:** A stripe of mirrors. The best of both worlds, but requires at least 4 drives.

#### **Domain 4.0: Virtualization & Cloud (11%)**

**The Concept:** Using software to pretend to be hardware.

- **Virtual Machines (VMs):**
    - **Analogy:** Like having a picture-in-picture TV. You run a "fake" computer inside your real computer.
    - **Resource Requirements:** VMs are hungry. They eat up **RAM** and **CPU** cores. If a VM is slow, you probably need more RAM.
- **Cloud Models:**
    - **SaaS (Software as a Service):** You just use it. (e.g., Gmail, Dropbox). Analogy: Staying in a hotel.
    - **PaaS (Platform as a Service):** For developers. You write code, they handle the servers. Analogy: Renting a fully stocked kitchen to cook your meal.
    - **IaaS (Infrastructure as a Service):** You rent the raw servers and build everything. Analogy: Leasing an empty plot of land.

#### **Domain 5.0: Hardware & Network Troubleshooting (29%)**

**The Concept:** Being a detective. This is the most heavily weighted section.

- **High Exam Alert 🚩: The 6-Step Methodology:** You must memorize this order:
    1. **Identify the Problem:** Ask the user, "What changed?" Back up data.
    2. **Establish a Theory:** Question the obvious. (Is it plugged in?)
    3. **Test the Theory:** Confirm your guess.
    4. **Plan of Action:** How do I fix this without breaking something else?
    5. **Verify Functionality:** Did it work? Prevent it from happening again.
    6. **Document:** Write it down so the next tech knows.

---

### **Part 2: Core 2 (220-1202)**

**Focus:** The mind of the computer. Operating systems, security, and how to behave professionally.

#### **Domain 1.0: Operating Systems (31%)**

**The Concept:** Managing the environment the user lives in.

- **Windows Editions:**
    - **Home:** For your grandma. No fancy networking.
    - **Pro:** For business. Can join a "Domain" (corporate network) and use **BitLocker** (encryption).
    - **Enterprise:** For giant companies.
- **Command Line Tools (CLI):**
    - **Analogy:** Talking to the computer by typing instead of clicking.
    - **High Exam Alert 🚩:** Know these commands:
        - `ipconfig`: Shows your IP address.
        - `ping`: Hops on the network to see if a remote computer is awake.
        - `tracert`: Shows the path a packet takes to a destination.
        - `gpupdate`: Forces Windows to update security policies immediately.
        - `chkdsk`: Checks the hard drive for errors.

#### **Domain 2.0: Security (25%)**

**The Concept:** Keeping the bad guys out.

- **Social Engineering:**
    - **Phishing:** Sending a fake email to trick you.
    - **Spear Phishing:** Targeting _you_ specifically.
    - **Whaling:** Targeting the CEO or big boss.
    - **Tailgating:** Following someone through a secure door without a badge.
- **Logical Security:**
    - **MFA (Multi-Factor Authentication):** Using more than one method to login.
        - Something you **Know** (Password).
        - Something you **Have** (Phone/Token).
        - Something you **Are** (Fingerprint).
- **Wireless Security:**
    - **WPA3** is the newest and safest. **WEP** is old and easily broken—never use it.

#### **Domain 3.0: Software Troubleshooting (22%)**

**The Concept:** Fixing the brain when it gets sick.

- **Malware Removal:**
    - **High Exam Alert 🚩: The 7-Step Process:**
        1. **Identify** symptoms (sluggishness, pop-ups).
        2. **Quarantine** the system (unplug from the internet!).
        3. **Disable System Restore** (so the virus doesn't save itself).
        4. **Remediate** (Update antivirus and scan).
        5. **Schedule Scans** and updates.
        6. **Enable System Restore** (create a clean save point).
        7. **Educate** the user (Don't click that link again!).

#### **Domain 4.0: Operational Procedures (22%)**

**The Concept:** Acting like a pro.

- **Change Management:** You can't just fix a server on a whim. You need a plan, a rollback strategy (undo button), and approval.
- **Safety:**
    - **ESD (Electrostatic Discharge):** Static electricity kills computers. Use an antistatic wrist strap.
    - **Heavy Lifting:** Lift with your legs, not your back.
- **Regulated Data:**
    - **PII:** Personally Identifiable Information (Names, SSNs).
    - **PHI:** Protected Health Information (Medical records).
    - **GDPR:** European privacy laws.

### **Study Strategy Recommendations**

Based on successful candidates on Reddit:

1. **Video Learning:** Start with **Professor Messer** (highly accurate to objectives) or **Jason Dion** (good production value).
2. **Active Recall:** Use **Flashcards** (Anki or Quizlet) for Ports, WiFi speeds, and Cable standards.
3. **Practice Tests:** Use **CertMaster Practice** or **Dion's exams**. Don't just memorize answers; understand _why_ the wrong answers are wrong.
4. **Performance-Based Questions (PBQs):** These are simulations at the start of the exam. Save them for last so you don't burn all your time!.
