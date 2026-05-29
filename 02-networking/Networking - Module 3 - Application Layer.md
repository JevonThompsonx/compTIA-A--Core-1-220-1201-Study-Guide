---
Created: 2025-01-20T23:15
tags:
  - Bits-and-Bytes-of-Computer-Networking
Description: Application layer
---
#devNotes/courseraNotes/networking/Module3/ApplicationLayer


- [[#Layer overview|Layer overview]]
	- [[#Layer overview#Physical Layer|Physical Layer]]
	- [[#Layer overview#Data Link layer|Data Link layer]]
	- [[#Layer overview#Network Layer|Network Layer]]
	- [[#Layer overview#Transport|Transport]]
- [[#Application Layer|Application Layer]]
	- [[#Application Layer#Browsers|Browsers]]
		- [[#Browsers#Most pop servers|Most pop servers]]
		- [[#Browsers#Web traffic|Web traffic]]
- [[#OSI Model|OSI Model]]
		- [[#Browsers#Session Layer|Session Layer]]
	- [[#OSI Model#Presentation Layer|Presentation Layer]]
	- [[#OSI Model#Differences|Differences]]
		- [[#Differences#OSI Model|OSI Model]]
		- [[#Differences#TCP model|TCP model]]
- [[#Layers in Unison|Layers in Unison]]

  
# Layer overview
## Physical Layer
The raw bits (0s and 1s) transferred across the physically connected parts of devices
- Wires
- Ethernet cable
## Data Link layer
The data transfer between physically connected devices
Uses MAC addresses to distinguish devices
- Using a switch to transfer data across connected devices
## Network Layer
The routing and addressing of devices connected across the internet
- IP addresses to identify devices connected to the internet
    - MAC addresses are used to specify individual device
    - IP address is used to specify connected network
## Transport
The data transfer between devices connected to the internet
- TCP for reliable data trasnfer
    - reliable since there are so many acknowledgements sent to verify data
    - useful for data transfer that needs to be verified as sent
- UDP for speedy & less reliable transfer
    - faster and less reliable since acknowledgements aren’t supported
    - useful for video transfer
# Application Layer
png
Allows applications to communicate in a way they understand
  
There are many different protocols in the network layer
- While there are too many to name individually, there are standards among protocol types on the application layer that can help to understand them as a whole
## Browsers
Browsers will need to “speak” the same language in protocols so that data can remain consistent across browsers in their communication to servers
- Chrome
- Firefox
- Vivaldi
- Safari
  
### Most pop servers
Servers need to “speak” the same language in protocols as browsers to communicate to these browsers
- Microsoft ISS
- Apache
- nginx
  
### Web traffic
The application layer protocol for web traffic is **http**
  
# OSI Model
A 7 layer theoretical model that is often used in an academic setting and certification spaces.
png
- **APPLICATION**: Provides network services to users (e.g., HTTP, FTP)
- **PRESENTATION**: Formats, encrypts, and compresses data
- **SESSION**: Establishes and maintains communication sessions
- **TRANSPORT**: Manages end-to-end communication (e.g., TCP, UDP)
- **NETWORK**: Routes data using logical addressing (e.g., IP)
- **DATA LINK**: Handles error detection and MAC addressing (e.g., Ethernet)
- **PHYSICAL**: Deals with raw bit transmission via physical media
  
### Session Layer
Manages and controls the connection between two devices or applications
  
Part of the operating system(OS) that takes the application layer data that's been unencapsulated from all the layers below it and hands it off to the next layer in the OSI model, the presentation layer.
Responsibilities:
- Establishes, maintains, and terminates sessions (i.e., ongoing communications)
- Handles session synchronization (e.g., managing checkpoints so a session can resume from where it left off if interrupted)
- Bridges the application layer and the transport layer by ensuring orderly communication
  
## Presentation Layer
Responsible for making sure the unencapsulated application layer data is able to be understood by the application
  
- Data Formatting
    - Converts data into a standard format that applications on both ends can understand
- Encryption
    - Secures data by encoding it for transmission
- Compression
    - Reduces data size to optimize transmission speed
## Differences
### OSI Model
A theorized model for network communication
- Clear separation of concerns between layers.
- Designed for understanding and troubleshooting networks.
- Includes Presentation and Session layers for data formatting and session control.
- 2 additional layers between transport & application
png
### TCP model
A protocol focused model
- Protocols (e.g., TCP, IP) are widely used and standardized.
- Simpler, with fewer layers, making it more practical.
- Designed for implementation rather than theoretical use.
  
# Layers in Unison