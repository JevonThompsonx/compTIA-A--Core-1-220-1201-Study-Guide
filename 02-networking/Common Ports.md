---
tags: [study/comptia/a]
created: 2026-02-21
---
## Use cases
- firewall config 


## Common ports 
Needed to know for certs 
- know the number
- understand it's usecase
	- Useful for firewall configuration - to allow certain ports 
- 

### FTP Ports 20/21
#### TCP/20 

Used for FTP (File transfer protocol)
- Used for active data transfer port 
#### TCP/21

##### FTP (File transfer protocol)
- used as the control/admin port
- Requires authentication unless set otherwise
	- some systems use generic or anonymous login 
- Can also list, add, delete files 

### Secure Shell 22

- **Encrypted** communication using tcp/22 
- Looks and acts the same as telnet

### Telnet tcp/23

Telecommunication Network 

An older version of ssh 
- mostly identical 
- no encryption 
- most orgs do or should block 

### SMTP - Simple Mail Transfer Protocol TCP/25
- Server to server email transfer 
- tcp/25
- sometimes local devices have this configured to be able to communicate with mail servers 

#### Receiving email 

Other protocols are used 
- imap, pop3

### POP3/IMAP 
- receive emails from an email server 
- auth and mail transfer 

#### POP3 - Post Office Protocol V3 TCP/110
- TCP/110 
- Basic mail transfer func
- older 

#### IMAP4 0 Internet Message Access Protocol v4 TCP/143
- management of email inbox from multiple clients as well as basic mail transfer func
	- eg: apple mail
	- sync settings across different email clients 

### DNS Domain Name System UDP/53

Converts names to IP address 
- www.professormessor.com = 162.159.246.164
- critical resource 
	- multiple dns servers are used in production environments for redundancy 

### DHCP Dynamic Host Configuration Protocol UDP/67, UDP/68 

Automates configuring ip address, subnet mask and other options 
- requires a dhcp server 
	- integrated into router mostly 
- Dynamic/pooled ip addresses are available and the ip addresses are leased by the dhcp server
	- the pool of ip addresses available can be assigned
	- leased addresses can be tied to certain MAC addresses 
		- this means if the lease ends, the same machine will get the ip address
			- useful for printers and other devices that you need to have a static ip address 

### HTTP and HTTPs 

Hypertext transfer protocol 
- browser communication 
	- also used by other apps but mostly used in browser 

HTTP - TCP/80
- Web server communication **w/o encryption**
- non encrypted 

HTTPS
- TCP/80 
- Web server communication with **encryption**


### SMB Server Message Block 

- File transfer protocol used by microsoft windows 
	- also used in file sharing and other processes between windows devices 
	- also called CIFS (Common Internet File System)
- older windows devices used netbios protocol inside of tcp/ip 
	- udp/137 NetBios name service (nbname)
		- similar to dns 
	- tcp/139 - Netbios session service (nbsession)
		- sets up sessions for transferring data 
- Direct over tcp/445 (Netbios-less) communication 
	- direct smb communication over tcp without the netbios transport 

### LDAP/LDAPs 

LDAP is general used for: Central database containing info about users, central services etc
- tcp/389
- store and retrieve info in a network directory 
- commonly used in Microsoft active directory 
- ldap can be used to provide auth and find info across the network 


png


### RDP - Remote Desktop Protocol - tcp/3389

- share desktop from a remote location over tcp/3389
- mainly used for windows devices 
- can connect to an entire desktop or just an app 
- clients for mac, linux, iphone, android, unix etc
