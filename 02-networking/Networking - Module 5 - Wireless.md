---
Created: 2025-02-01T16:47
tags:
  - Bits-and-Bytes-of-Computer-Networking
Description: Wireless
---
#devNotes/courseraNotes/networking/Module5/Wireless

- [[#Basics|Basics]]
- [[#Broadband|Broadband]]
	- [[#Broadband#T-carrier technologies|T-carrier technologies]]
- [[#T1|T1]]
		- [[#T-carrier technologies#Increasing T1 speeds - T3|Increasing T1 speeds - T3]]
	- [[#T1#Use today|Use today]]
- [[#DSL - Digital Subscriber Lines|DSL - Digital Subscriber Lines]]
	- [[#DSL - Digital Subscriber Lines#DSLAM - Digital Subscriber Line Access Multiplexers|DSLAM - Digital Subscriber Line Access Multiplexers]]
		- [[#DSLAM - Digital Subscriber Line Access Multiplexers#ADSL - Asymmetric Digital Subscriber Lines|ADSL - Asymmetric Digital Subscriber Lines]]
		- [[#DSLAM - Digital Subscriber Line Access Multiplexers#SDLS - Symmetric digital subscriber Lines|SDLS - Symmetric digital subscriber Lines]]
- [[#Cable Broadband|Cable Broadband]]
	- [[#Cable Broadband#Shared Bandwidth|Shared Bandwidth]]
		- [[#Shared Bandwidth#Cable Modem|Cable Modem]]
		- [[#Shared Bandwidth#CMTS - Cable Modem Termination System|CMTS - Cable Modem Termination System]]
- [[#Cable Broadband vs DSL|Cable Broadband vs DSL]]
	- [[#Cable Broadband vs DSL#Cable broadband|Cable broadband]]
	- [[#Cable Broadband vs DSL#DSL|DSL]]
- [[#Fiber Connection|Fiber Connection]]
	- [[#Fiber Connection#FTTX (Fiber to the X)|FTTX (Fiber to the X)]]
	- [[#Fiber Connection#Optical Network Terminator (ONT)|Optical Network Terminator (ONT)]]
- [[#Point to Point Protocol (PPP)|Point to Point Protocol (PPP)]]
	- [[#Point to Point Protocol (PPP)#Features|Features]]
	- [[#Point to Point Protocol (PPP)#Options for PPP|Options for PPP]]
		- [[#Options for PPP#Multilink|Multilink]]
		- [[#Options for PPP#Compression|Compression]]
		- [[#Options for PPP#Authentication|Authentication]]
		- [[#Options for PPP#Error Detection|Error Detection]]
	- [[#Point to Point Protocol (PPP)#How it works|How it works]]
	- [[#Point to Point Protocol (PPP)#Sub Protocols|Sub Protocols]]
		- [[#Sub Protocols#Network Control Protocol (NCP)|Network Control Protocol (NCP)]]
		- [[#Sub Protocols#Link Control Protocol (LCP)|Link Control Protocol (LCP)]]
	- [[#Point to Point Protocol (PPP)#Components|Components]]
	- [[#Point to Point Protocol (PPP)#PPP Frame|PPP Frame]]
- [[#Point to Point Protocol over Ethernet (PPPoE)|Point to Point Protocol over Ethernet (PPPoE)]]
- [[#Wide Area network|Wide Area network]]
- [[#Wireless Networking|Wireless Networking]]
	- [[#Wireless Networking#Intro|Intro]]
	- [[#Wireless Networking#802.11 Frame|802.11 Frame]]
		- [[#802.11 Frame#Wireless Access Point|Wireless Access Point]]
	- [[#Wireless Networking#WiFi 6|WiFi 6]]
		- [[#WiFi 6#Benefits|Benefits]]
	- [[#Wireless Networking#Functionality|Functionality]]
	- [[#Wireless Networking#Wifi 6E|Wifi 6E]]
- [[#Alphabet Soup: Wifi Standards|Alphabet Soup: Wifi Standards]]
	- [[#Alphabet Soup: Wifi Standards#2.4Ghz and 5Ghz|2.4Ghz and 5Ghz]]
		- [[#2.4Ghz and 5Ghz#2.4Ghz|2.4Ghz]]
			- [[#2.4Ghz#Pros|Pros]]
			- [[#2.4Ghz#Cons|Cons]]
		- [[#2.4Ghz and 5Ghz#5Ghz|5Ghz]]
			- [[#5Ghz#Pros|Pros]]
			- [[#5Ghz#Cons|Cons]]
	- [[#Alphabet Soup: Wifi Standards#IEEE 802.11 Standards|IEEE 802.11 Standards]]
- [[#IoT DataTransfer Potocols|IoT DataTransfer Potocols]]


  
# Basics
  
1. Early computer networks relied on primitive technologies to connect devices within close physical proximity. These networks were limited but laid groundwork for advanced systems.
2. Dial-up connections used Public Switched Telephone Network (PSTN/POTS) to transmit data over phone lines. Modems converted digital data to analog signals and vice versa.
3. Early modems had low baud rates: 110 bits/second (1950s), 300 bits/second (1970s), and 14.4 kilobits/second (1990s). By late 1990s, 56K modems became standard.
4. Usenet, developed at Duke University in late 1970s, was an early dial-up network for exchanging messages and data. It remains in use today for forums and file sharing.
5. Dial-up was the primary internet connectivity method for decades, especially in 1990s, before broadband technologies like DSL, cable, and fiber optics. It's now rare but still used in some rural areas.
  
# Broadband
Any connectivity that isn’t dial up internet
- Almost always faster than the fastest dial up connections
- Connections that are always on
    - does not need to be established w/ each use
- Brought about significant growth on the internet
## T-carrier technologies
Originally invented by AT&T in order to transmit multiple phone calls over a single link
  
# T1
- Before T-carrier tech, all phone calls would be made across a single twisted pair copper wire
- The tech created by AT&T allowed for 24 diff calls over a single twisted pair copper wire
The same tech was used later for data transfer, using each of the 24 diff phone channels were used to transmit data at 64 kilobits per second - single T1 line could transfer 1.544 megabits per second
  
### Increasing T1 speeds - T3
Later, multiple T1 connections were combined to make a faster connected in T3 which is 28 T1 connections combined into one
1.544Mbps x 28 = 44.736 Mbps
  
## Use today
T connections are still in use today but have been replaced by faster tech like fiber
  
  
# DSL - Digital Subscriber Lines
Family of Technology that provides a connection over copper wires
- Allows for simultaneous phone and internet connection since they’re diff frequencies
    - eliminates need for new infrastructure
- Always on tech requires ==no dial up== to start
## DSLAM - Digital Subscriber Line Access Multiplexers
Modems for DSL w/ connections that are long running
  
### ADSL - Asymmetric Digital Subscriber Lines
Diff speeds for incoming and outgoing traffic
- General faster downloads and slower uploads
    - home users generally don’t require fast uploads as clients
### SDLS - Symmetric digital subscriber Lines
Same as ADSL w/ the same upload and download speed
- Most have a upper cap of 1.544 Megabits a second
  
1. HDSL - High-bit-rate Digital Subscriber Lines
    - DSL lines above 1.544 megabits a second
  
# Cable Broadband
High speed internet connection brought by the same coaxial cables as television
  
## Shared Bandwidth
Bandwidth is split across users in the same neighborhood
- There may be slowdowns when the area is congested
### Cable Modem
Device that sits at the edge of a consumer’s network and connects it to the cable modem termination system (CMTS)
- Converts data from coaxial cable into a format internet devices can use
### CMTS - Cable Modem Termination System
Connects diff cable connections to ISP’s core network
# Cable Broadband vs DSL
## Cable broadband
Uses Television coaxial cables
vs
## DSL
Uses phone twisted copper cables
  
# Fiber Connection
Connection go burr because of light rather than electrical signals
  
## FTTX (Fiber to the X)
1. **FTTH (Fiber to the Home)**: Fiber extends directly to the home.
    1. potentially each individual homes in a neighborhood
2. **FTTB (Fiber to the Building/Basement/Buissness)**: Fiber extends to a building (e.g., an apartment complex or office), with the final connection to individual units using copper or Ethernet.
3. **FTTC (Fiber to the Curb/Cabinet)**: Fiber extends to a street cabinet, with the final connection to homes or businesses using copper or coaxial cables.
4. **FTTN (Fiber to the Node/Neighborhood)**: Fiber extends to a neighborhood node, with the final connection using existing copper or coaxial infrastructure.
  
## Optical Network Terminator (ONT)
Converts data from protocols the fiber network can understand, to those that traditional twisted-pair copper networks can understand
  
  
# Point to Point Protocol (PPP)
Byte oriented protocol broadly used for high-traffic data transmissions. Functions at data link layer, which transmits data between two devices on the same network.
  
## Features
1. Can carry multiple network layer protocols on the same connection
    - ipv4, ipv6 , ipx
2. Direct connection between devices
3. Error detection
4. Authentication - PPP supports authentication protocols like PAP (Password Authentication Protocol) and CHAP (Challenge Handshake Authentication Protocol) to verify the identity of the connecting devices.
5. Link configuration - PPP includes mechanisms for negotiating and configuring link parameters, such as IP addresses and compression options.
## Options for PPP
### Multilink
Provides a method for spreading traffic across multiple distinct PPP connections
### Compression
Increases throughput by reducing the amount of data in the frame
### Authentication
Occurs when devices exchange authentication messages using
1. **Password Authentication Protocol (PAP)**
    
    Password authentication option that is hard to obtain plantext from if passwords are compromised
    
2. **Challenge Handshake Authentication Protocol (CHAP)**
    
    Three-way handshake auth that periodically confirms the identity of clients
    
### Error Detection
Frame Check Sequence(FCS) and looped link detection
1. **Frame Check Sequence (FCS)**
    1. Number included in the frame calculated over the Address, Control, Protocol, Information, and padding fields used to determine if there has been any data loss during transmission
2. **Looped Link Detection**
    1. Detects looped links using magic numbers. Magic number is generated randomly at each end of the connection, so when a looped message is received, the device checks the magic number against its own. If the line is looped, the number will match the sender’s magic number, and the frame is discarded
  
## How it works
1. **Link Establishment:**
    1. PPP uses the Link Control Protocol (LCP) to establish, configure, and test the data link connection.
    2. LCP negotiates parameters like maximum frame size, authentication method, and compression.
2. **Authentication:**
    1. If authentication is required, PPP uses protocols like PAP or CHAP to verify the identity of the connecting devices.
3. **Network Layer Protocol Configuration:**
    1. After the link is established, PPP uses the Network Control Protocol (NCP) to configure the network layer protocols (e.g., IPCP for IPv4, IPv6CP for IPv6).
4. **Data Transmission:**
    1. Once the link is configured, data packets are encapsulated in PPP frames and transmitted over the link.
5. **Link Termination:**
    1. When the connection is no longer needed, PPP terminates the link using LCP.
  
## Sub Protocols
Two sub protocols for PPP when the network decides what physical path the information will take. Protocols use the config options you set for the endpoints
### Network Control Protocol (NCP)
Used to negotiate optional config params and facilities for the network layer. There is an NCP for each higher layer protocol used by the PPP
### Link Control Protocol (LCP)
Initiates and terminates connections automatically for host. Automatically configs the interfaces at each end like magic numbers and selecting for optional authentication
  
## Components
1. **Link Control Protocol (LCP):**
    
    Handles the establishment, configuration, and testing of the data link connection.
    
    Negotiates parameters like maximum frame size, authentication method, and compression.
    
2. **Authentication Protocols:**
    
    PAP (Password Authentication Protocol): Transmits the username and password in plaintext (less secure).
    
    CHAP (Challenge Handshake Authentication Protocol): Uses a three-way handshake and hashed passwords for secure authentication.
    
3. **Network Control Protocol (NCP):**
    
    Configures and manages network layer protocols (e.g., IPCP for IPv4, IPv6CP for IPv6).
    
  
## PPP Frame
Data is sent using PPP in a frame
png
- **Flag** is a single byte and lets the receiver know this is the beginning of the frame. Depending on the encapsulation, there may or may not be a start flag or an end flag.
- **Address** is a single byte, and it contains the broadcast address.
- **Control** is a single byte required for various purposes but also allows a connectionless data link.
- **Protocol** varies from one to three bytes which identify the network protocol of the datagram.
- **Data** is where the information you need to transmit is stored and has a limit of 1500 bytes per frame.
- **Frame check sequence (FCS)** is 2 or 4 bytes and is used to verify data is intact upon receipt at the endpoint.
  
# Point to Point Protocol over Ethernet (PPPoE)
A way of encapsulating PPP frames inside an ethernet frame
- has all the same features as PPP
    - except the auth is done only using PAP (Password auth protocol) which means no CHAP - Challenge Handshake Auth Protocol)
- PPP is point to point so it can only go to it’s intended destination but with PPPoE,every node connects to another requiring an extra step called the discovery stage
    - **Discovery Stage -** Establishes a session ID to identify the hardware address to make sure data is routed to the right place
  
# Wide Area network
[[Wide Area Network]]
  
# Wireless Networking
  
## Intro
- Most common Wireless standards are defined by the IEEE 802.11 standards (or the “802.11 family”)
- Wireless comm devices communicate using radio waves
- 802.11 standards generally use the same basic protocol, but might use diff **frequency bands**
    - **Frequency bands** - certain section of the radio spectrum that’s bee agreed upon to be used for certain comm
        - Ex: North America uses 88 and 108 Mhz for FM radio transmission. The frequency band is called the FM Broadcast band
        - Wifi networks most comm operate on 2.5 Ghz and 5Ghz bands
        - Most common are 802.11B, 802.11A, 802.11G, 802.11N and 802.11AC.
- 802.11 protocols can be thought of defining how we operate at the ==physical== AND ==data link layers==
  
## 802.11 Frame
png
1. **Frame Control -** 16 bit long field that contains a number of subfields that are used to describe how the frame should be processed
    
    Includes:
    
    - What version of 802.11 was used
    
2. **Duraction/ID -** Specifies how long the total frame is, so the receiver knows how lon git should expect to have to listen to this transmission
3. **Address 1 -** MAC address of device receiving the frame
4. **Address 2 -** MAC address of the device sending the frame
5. **Address 3 -** MAC address of the receiving Access Point(AP) - like a router
6. **Sequence Control -**
    1. **Fragment Number:** Identifies the fragment of a frame (used for fragmentation).
    2. **Sequence Number:** Helps in reassembling frames and detecting duplicates.
7. **Address 4 - Transmitter Address -** The MAC address of the device that has transitted the frame
8. **Data Payload -** Has all the data from further up the stack
9. **FCS -** Contains Checksum used to check data authenticity
  
### Wireless Access Point
A device that bridges the wireless and wired portions of a network
or
A device that connects other devices to a network
- Devices on a wireless network will usually associate with the network physically closest to it
- Allows devices to send and receive the correct traffic

## WiFi 6 

- Official name: IEEE 802.11ax
- upgrade from wifi 5 
	- Designed to be faster and more reliable, especially w/ more traffic

### Benefits
Faster and more efficient for networks w/ larger number of connected devices
- **Higher Data Rates**: Band splitting and increased client group sizes allow for greater amounts of data downloaded or uploaded
	- from 3.5 Gbps (wifi 5) to 9.6 Gbps (wifi6) 
- **Increased band size:** Band utilization increased from 80mHz to 160mHz
	- faster connection from router to devices 
- **Better Performance:** i/o streams doubled from 4 by 4 to 8 by 8, allowing more clients to be grouped
- **Power efficiency**

## Functionality 
- **Channel Sharing***
- **Target Wake Time(TWT):** Allowing battery powered devices to sleep when not in use 
- **Multi-user MIMO(Multiple Input, Multiple Output):** Allows more data to be sent simultaneously. Increased capacity and efficiency in high bandwidth apps like voice calls or video streams
- 160 MHz channel utilization gives more space for transmitting data and increases bandwidth capability.
- **1024 Quadrature amplitude modulation combines** two signals into a single channel, so more data is encoded.
- **Orthogonal Frequency Division Multiple Access (OFDMA)** allows for bandwidth splitting, which is assigned dynamically by the access point to separate devices. 
- **Transmit beamforming** is a technique that sends signals that allow for more efficient higher data rates by targeting each connected device.
## Wifi 6E
All of the features of Wi-Fi 6 but adds a third 6 GHz band. Wi-Fi 6E has more channels to use to broadcast, including 14 more 80MHz channels and seven more 160MHz channels. The additional channels allow networks with Wi-Fi 6E for better performance even when streaming high-definition video or using virtual reality devices. 

# Alphabet Soup: Wifi Standards

## 2.4Ghz and 5Ghz
Wifi uses 2.4Ghz and 5Ghz microwave radio frequency band ranges for sending and receiving data

### 2.4Ghz

#### Pros
- Longest signal range from 150 feet indoors to 300 feet outdoors 
- Can pass through walls and other solid objects

#### Cons

- Long range means increased chance of interference and interception for cyber attacks
- Includes limited channels
	- from 11 to 14
- Can experience congestion and interference w/ other WiFi networks and wireless tech 
- Microwave ovens also work in 2.4 Ghz which can cause interference 
- Max data rate under certain conditions: 600 Mbps
### 5Ghz

#### Pros
- More channels than 2.4 Ghz 
- Fewer interference issues and congestion 
- Up to 2Gbps data speeds 
#### Cons
- Limited to 50 Feet indoors and 100 feet outdoors
- Doesn't penetrate walls and solids as well as 2.4Ghz 

## IEEE 802.11 Standards 

- Wifi standards created in 1997 by Institute of Electrical and Electronics Engineers as 802.11 for WiFi
- Standards that will be continuously updated until something replaces WiFi
	- Each new amendment is appended by 2 letters
		- eg 802.11n or 802.11ax, 
	- Versions may be different at the OSI physical layer including differences in:
		- signal ranges 
		- modulation techniques
		- transmission bit rates
		- frequency bands
		- channels	<img src="https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/97pk1UN0RZ26ZNVDdEWdLg_51241eff8903438f9370f8f3cce74ef1_Alphabet-Soup-table.png?expiry=1738886400000&amp;hmac=PF-pYzbz0fngrFk--5Tv4XKocygdcX48zkxL6McWOsk" alt="Table displaying the frequencies, max data rates, and max signal ranges for each 802.11 update."/>
	### [[IEEE 802.11 Major update list]]
- Standards are used for wireless devices
	- IoI, smartphones, tablets, laptops, etc.. 

# IoT DataTransfer Potocols

## Data protocol models used w/ IoT Devices

### Request/Response Model :

Often used in systems that require server and client request/responses for data
### Publish/Subscribe Model:
Framework for message exchange between publishers (servers) and subscribers (clients) that are routed through a broker. Subscribers can ign up to a *channel* to receive notices of released messages

## IoT data protocols at application layer 
IoT devices can collect data around their physical location (eg: temperature), equipment data (eg: maintenance status), and metered data (eg: electricity usage). 
Data protocols are needed to transfer and format the data used by apps that interface w/ humans or automated systems. 
IoT devices can be configured to use various data transfer and formatting protocols at the OSI app/software layer of communication 

Most IoT devices have 1+ of the following: 
- **HyperText Transfer Protocol / Secure (HTTP/HTTPs)**: 
	- Most widely used information transfer protocol across WWW. 
	- Define how info is formatted and transmitted. 
	- Uses ASCII formatting, header has a size of 8 bytes and is designed for transmitting documents 
	- Use either *Transmission Control Protocol (TCP)* or *User Datagram Protocol (UDP)* for sending info across the net
	- Uses req/res model 
		- when a website is req from a server using a browser, the data is returned as a formatted HTTP/HTTPS response  
	- Use ports 80 or 8080
	- data security provided on HTTPS version 
- **Machine-to-Machine(M2M) Communication Protocols**: 
	A set of direct communication methods for low-power devices, machines, and systems. 
		3 Primary groups in M2M comms:
		-  **Representation State Transfer (REST):** Architectural style for communication amongst web accessible systems
		- **Service-Oriented Architectures(SOA):** An Architecture for data exchanges in industrial automation systems. 
		- **Message Oriented Protocols:** Protocol for asynchronous data transfer 
- **Message Queue Telemtry Transport (MQTT):** An IoT data-centric interaction protocol for M2M that uses a publish-subscribe model. 
	- *Supports Quality of Service (QoS)*, uses *TCP* for sending info, and uses *Secure Sockets Layer* and *Transport Layer Security(TLS)* for security 
	- uses binary format and 2 byte header sizes for efficient messaging 
- **Constrained Application Protocol (CoAP):** 
	A web transfer protocol for IoT constrained nodes and networks designed for M2M apps. 
	- Used for IoT apps like building automation and smart energy management 
	- Similar to HTTP:
		both based on REST model and place resources on a server that is accessible to clients via a URL 
- **Advanced Message Queuing Protocol (AMQP):** 
		Open Standard for messaging among apps in diff orgs and /or platforms. 
			- Removes vendor lock-in for app communication. 
			- Also offers reliability and security 
- **Extensible Messaging and Presence Protocol (XMPP):**
		A decentralized, open standard for chat, messaging, video and voice calls, collab tools, and more 
	- Extensible, flexible, and diverse
- **Data Distribution Service (DDS):**
		API Standard and middleware protocol from the Object Management Group
	- Uses publish-subscribe comm model
	- data-centric
	- low latency connectivity 
	- helps IoT device share data efficiently 
	- reliable,scalable, and provides control of QoS params, including bandwidth and resource limits
# Wireless Network Configuration 

## Ad-hoc networks 
Nodes speak directly to each other
- **No supporting network infrastructure/ No router**
	- Devices communicate w/ each other directly and help pass on messages as needed 
- not very common 
- Used by some smartphones to send photos, videos or contact info (although not a traditional ex, *airdrop* is an ex of this)
- **Devices can leave or join the network at any time** (since it's direct communication)

## WLANs
One or more *APs(Access Points)* act as a bridge between wired and wireless networks 
- The AP contains a link to the internet 
## Mesh networks 
Combination of Ad-hoc and WLANs
- Let's you deploy APs w/o running cables to each
	- useful for increasing performance and range of a WLAN 

## Wireless Channels

Individual, smaller sections of the overall frequency band used by a wireless network 
- Helps to avoid **collisions**
	- Any instance where one computer might interrupt another's connection

Having diff channels makes it so that signals are less likely to overlap which would be a problem since overlaps cause a massive slowdown

## Wireless Security 

Wireless security is important because unlike wired devices, the WiFi signals are being broadcast w/ the potential of being intercepted by someone nearby 

### Wired Equivalent Privacy (WEP)

Encryption technology that provides a very low level of privacy 
- Considered a weak encryption algorithm 
	- wouldn't take much for a *hacker* to intercept on it's own 

Generally the number of bits in an encryption key corresponds to how secure it is. More bits = longer time to crack 

*WEP* uses 40 bits for it's encryption keys which would only take a few minutes for a modern computer to crack 

### Wi-Fi Protected Access (WPA)

Wi-Fi encryption that uses a 128-bit key making it a lot more diff to crack than *WEP*
- Has mostly replaced *WEP* 

#### WPA2 
Uses 256-bit key, updating the original WPA 


#### WPA3
- Simplified wireless security
- stronger auth 
- powerful encryption 
- stable business continuity 
- enhanced security methods
- replacement for legacy protocols

##### WPA3 Personal 
Intended for individual users and personal/home Wi-Fi networks. 
- Addresses common cyber security weaknesses that affect consumers' wireless devices 
	- **Natural Password Select:** Gives user the ability to set passwords they can remember
	- **Increased Ease of use:** Users don't need to change anything abt how they connect to Wi-Fi to benefit from increased security (from wpa2->wpa3)
	- **Forward secrecy:** If a pw is stolen WPA3 can continue to protect transmitted data
	- **Simultaneous Authentication of Equals (SAE):** Imporoved upon WPA-Personal *Pre-Shared Key (PSK)* handshake protocol 
		- uses PSK to generate *Pairwise Master Key (PMK)*
			- PMK uses password-based auth and is shared between AP n wireless device 
#### WPA3-Enterprise 
Intended for business networks and multiple users. Addresses WPA2- Enterprise weaknesses that cyber criminals exploited. Stacks WPA3-Personal improvements

**Galois/Counter Mode Protocol (GCMP-256):**  replaces the WPA2 128-bit AES-Counter Mode Protocol (CCMP) Cipher Block Chaining Message Authentication Code (CBC-MAC). GCMP provides data integrity and confidentiality. The GCMP-256-bit encryption strength takes significantly more computing power for cybercriminals to crack than 128-bit encryption. ==The average person would not have access to that level of computing power.== GCMP-256-bit encryption provides a stronger security protocol and makes it harder for cybercriminals to perform Meddler-in-the-Middle attacks. 

**Opportunistic Wireless Encryption (OWE):** OWE improves upon the WPA2 wireless encryption standard of 802.1x Open Authentication and Extensible Authentication Protocol (EAP). In WPA2, EAP required additional support to help it encrypt and authenticate login credentials. In the ==WPA3 protocol, OWE replaces EAP with a solution that encrypts and authenticates all wireless traffic==. It also r==eplaces Wi-Fi passwords by assigning a unique key to each device that has permission to access the network==. This technology repairs a weakness Wi-Fi users experience in open networks, which are often found in r==estaurants, coffee shops, hotels, airports, malls, and more.== 

**Wi-Fi Device Provisioning Protocol (DPP):** DPP improves upon the WPA2 Wi-Fi Protected Setup (WPS) encryption technology between wireless devices and routers. ==WPA3’s DPP uses QR codes or NFC tags to grant passwordless Wi-Fi access to wireless devices.==

**384-bit Hashed Message Authentication Mode (HMAC) with Secure Hash Algorithm (SHA):** ==HMAC creates hash code from a secret key.== This hash code is sent with each message passed between a Wi-Fi access point and a user’s device. The hash code from the origin of the message is compared to the hash code from the receiver of the message to determine if the hash codes match. ==A discrepancy between the two hashes would indicate that the message was compromised or corrupted during transmission.==   

**Elliptic Curve Diffie-Hellman Exchange (ECDHE) and Elliptic Curve Digital Signature Algorithm (ECDSA):** In WPA3, key management and authentication use the ECDHE protocol and ECDSA encryption for faster performance. The protocol is supported by most browsers. This key management technology replaces the WPA2 4-way handshake.
### MAC Filtering
An additional layer of protection is *MAC Filtering* which configures only specific MAC addresses to connect to the *Access Point(AP)*

# Cellular Networking
Very similar to WiFi
- uses radio waves 
- reserves certain freq bands


 **Difference to WiFi** 
- Travels much farther - kilometers or miles

**Setup:**
Built around the concept of cells: each cell is assigned specific freq band. Neighboring cells set up to not overlap 
- Cell towers can be thought of as Access Points w/ a lot of range 
	- like a super router 

# Mobile Device Networks 

## **IEEE 802.15.4:**
Inexpensive, low-power wireless access tech used for IoT devices that use battery power 
- Uses 2.4Ghz or lower radio band freq 
- Uses 128-bit encryption
## **Wireless Mesh Networks:**
Uses less power than other wireless network options. Decentralized network of connected WAPs (wireless access points) / node. 
- Considered *self healing* since it can retry if a node fails w/ that failed node excluded 
- Full mesh network: Every node can communicate with all of the other nodes in the network. 
- Partial mesh network: Nodes can only communicate with nearby nodes.
## **Bluetooth**

Widely used Wireless Network that operates at 2.45Ghz and facilitates up to 3 Mbps connection 
- Range up to 100 feet 
- good for short distance wireless connection 
	- often used to collect small amounts of data from nearby IoT devices
## **Near-Field Communication (NFC):** 

Short range, low data, wireless communication protocol that operates at 13.56 Mhz radio freq 
- Requires physical chip to be in IoT device
	- eg : credit cards, debit cards, ID badges
- Often w/ tap to pay transaction 
	- physical chip on device to pay 
	- receiver device to read chip 
- Works within 2 inches 
	- some chips have up to 8inch range 
- Since criminals can carry a portable scanner, protected NFC/RFID sleeves should be used 
## **Long Range Wide Area Network (LoRaWan):** LoRaWan is an open source networking protocol designed to connect battery powered, wireless IoT devices to the Internet for widely dispersed networks.