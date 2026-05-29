---
tags: [study/networking]
created: 2026-05-19
---
#devNotes/courseraNotes/networking/Module6

```dataviewjs
// Get the current file
const file = dv.current().file;

// Get all headers in the file
const headers = app.metadataCache.getFileCache(file).headings;

if (headers && headers.length > 0) {
    // Create a list of links to each header
    dv.list(headers.map(header => `[[${file.name}#${header.heading}]]`));
} else {
    dv.span("No headers found in this file.");
}
```


This module delves into troubleshooting, an important skill in keeping a network up and running

## Error Detecting
The ability for a protocol or program to determine that something went wrong

ex: checksum -> *cyclical redundancy checks(CRC)*
## Error Recovery 
The ability for a protocol or program to attempt to fix something that is wrong

ex: the transport layer re-requesting data after a CRC fails

# Verifying internet connection

## ICMP - Internet Control Message Protocol

Used by a router or remote host to communicate why a transmission has failed back to the origin of the transmission 

### ICMP Packet 
png

#### Type 
Specifies what type of message is being delivered 
- 8 bits long
- eg: "destination unreachable" or "time exceeded"
#### Code 
Gives an error code for a more specific reason than the given type
- 8 bits long
eg: 
**Destination unreachable**:
	- "destination network unreachable"
	- "destination port unreachable"
#### Checksum 
A checksum value that can be used for cyclical redundancy checks (calculates if there was data loss or alteration since sending from the host/server)

#### Rest of header
Optionally used by some of the types n codes to send more data 
- 32 bits long

#### Payload of ICMP packet
Exists entirely so that recipient of message knows which of their transmissions caused the error that's being reported 
- Contains 
	- entire IP header 
	- first 8 bytes of the data payload section of the offending(one that caused the error) packet 

### Ping

A sort of ICMP echo request (echo meaning prints out to terminal) that checks if the given destination can be reached and is able to communicate back to the user

Unlike ICMP in it's raw form which is not really meant to be human readable, PING can be used by a human to error check networks 
- some version exists on every OS 

#### Use

Format: 
```bash
ping domainName/ip address
```
example: 
```bash
[^1]ping www.google.com
```

- Can be executed from a fresh install of most OS 
- Executed w/ a valid ip address or domain name
- generally returns the address sending the response and how long it took to get back 
- on mac/linux, the command runs until exited 
	- control + c
- on windows, 4 echo requests are sent 
- flags can be added to specifically request ping follow certain rules like an amount of requests to send

[^1]: 
	ex response: 
	```bash
		64 bytes from wv-in-f147.1e100.net (2607:f8b0:4004:c1b::93): icmp_seq=1 ttl=107 time=101 ms
		64 bytes from wv-in-f147.1e100.net (2607:f8b0:4004:c1b::93): icmp_seq=2 ttl=107 time=127 ms
		64 bytes from wv-in-f147.1e100.net (2607:f8b0:4004:c1b::93): icmp_seq=3 ttl=107 time=150 ms
		64 bytes from wv-in-f147.1e100.net (2607:f8b0:4004:c1b::93): icmp_seq=4 ttl=107 time=82.0 ms
		64 bytes from wv-in-f147.1e100.net (2607:f8b0:4004:c1b::93): icmp_seq=5 ttl=107 time=200 ms
		```
		

# Traceroute
A utility to discover the path between two nodes and gives info about each hop along the way 
[^2]png

[^2]: A example of what a path from a server to your computer may look like

## How it works 
- Works by checking the ttl field as a packet gets from server to you 
png
Since the ttl package is discarded when the ICMP TTL is exceeded, *Traceroute* works by setting the TTL field from 1 starting at the router closest to your computer up to the server that you're requesting from to get a response message about how far each router hop to the server is 
- Each router along the way to the server, will send back a *TTL time exceeded* response package which will contain information about the distance from your computer to the router 
- for each hop, traceroute will send 3 identical packets
- Sends a udp requests to achieve this
	- sends on a very high port number on *mac/linux*
- is **tracert** on mac instead of **traceroute**
### Example 

#### **Request**: 
```bash
traceroute www.google.com
```

#### **Response**: 
Example of a response
```bash
1  192.168.1.1  10 ms  5 ms  4 ms
2  10.0.0.1     15 ms  12 ms 10 ms
3  ***           ***    ***   ***
4  203.0.113.1  20 ms  18 ms 19 ms
```

If there are any reasons why the ip address might not be displayed a 
`***` will be returned instead 
Reasons include: 
- firewall that blocks the traceroute requests
- server down 
- network congestion
- rate limiting - "accept no more requests like this after _ amount of requests"
- private ip addresses 

## Similar tools to traceroute
### Linux/macOS
Mtr
- continuously runs and updates itself accordingly
Ex: 
```bash
Host                                Loss%   Snt   Last   Avg  Best  Wrst StDev
1. 192.168.1.1                       0.0%    10    1.2   1.5   1.1   2.0   0.3
2. 10.0.0.1                          0.0%    10    5.0   5.2   4.8   6.0   0.4
3. 203.0.113.1                       0.0%    10   12.0  12.5  11.8  14.0   0.7
4. 198.51.100.1                     10.0%    10   20.0  21.0  19.0  25.0   2.0
5. 203.0.113.45                      0.0%    10   30.0  31.0  29.0  35.0   2.5
6. 192.0.2.1                        20.0%    10   40.0  42.0  38.0  50.0   4.0
7. 198.51.100.10                     0.0%    10   50.0  51.0  49.0  55.0   2.0
8. 203.0.113.100                     0.0%    10   60.0  61.0  59.0  65.0   2.0
9. example.com                       0.0%    10   70.0  71.0  69.0  75.0   2.0
```
### Windows
pathping
- runs for about 50 seconds and then displays final data at once

These tools function as a long running version of traceroute so you can better see how things change over time

## Testing port Connectivity

For testing if everything is working at the transport layer: 

### **netcat** - mac/linux
- ran through the command *nc*
	- has 2 mandatory arguments: *host* and *port* 
	- ex: `nc google.com 80`
- sends application layer data to a listening service on selected port 
	- flags
		- -z = zero input output mode
		- -v = verbose 
			- sends out human readable output on terminal
#### egs: 

##### nc w/ verbose
```bash
➜  ~ nc -v www.bing.com 80
Warning: Inverse name lookup failed for `150.171.28.10'
Warning: Inverse name lookup failed for `150.171.27.10'
www.bing.com [150.171.28.10] 80 (http) open
hi
HTTP/1.1 400 Bad Request
Content-Type: text/html; charset=us-ascii
Date: Fri, 07 Feb 2025 00:36:16 GMT
Connection: close
Content-Length: 326

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN""http://www.w3.org/TR/html4/strict.dtd">
<HTML><HEAD><TITLE>Bad Request</TITLE>
<META HTTP-EQUIV="Content-Type" Content="text/html; charset=us-ascii"></HEAD>
<BODY><h2>Bad Request - Invalid Verb</h2>
<hr><p>HTTP Error 400. The request verb is invalid.</p>
</BODY></HTML>
➜  ~
```

#### nc w/ verbose and zero i/o

```bash
➜  ~ nc -v -z www.bing.com 80
Warning: Inverse name lookup failed for `150.171.27.10'
Warning: Inverse name lookup failed for `150.171.28.10'
www.bing.com [150.171.27.10] 80 (http) open
➜  ~ nc -v -z www.duckduckgo.com 80
Warning: Inverse name lookup failed for `52.250.42.157'
www.duckduckgo.com [52.250.42.157] 80 (http) open
➜  ~
```
### **Test-NetConnection** - Windows
png

- Displays more data than nc 
#### Adding port 
`Test-NetConnection - port /insertporthere/`

Will allow you to test a specific port 

# Digging into DNS

## Name Resolution Tools

### nslookup 

Name resolution command line lookup tool
- all 3 OS
#### How to 

##### **syntax**
```bash
nslookup domain.name
```

##### **example**

**command**
```bash
nslookup www.duckduckgo.com
```
**result**
```text
Server:		9.9.9.9
Address:	9.9.9.9#53

Non-authoritative answer:
www.duckduckgo.com	canonical name = duckduckgo.com.
Name:	duckduckgo.com
Address: 191.235.123.80
```

#### Interactive mode
An interactive version of nslookup. Allows you to make a lot of requests in a row
##### How to 
`nslookup`

##### arguments
once in the interactive mode, arguments can be set to specify certain things

###### server
Sets the DNS server to use in this lookup

**syntax**
`server dns# ` eg `server 8.8.8.8`

###### type
changes the type of response you'll get

**syntax**
`set type=typeHere` eg: `set type=Mx`
A records are the default type 
###### debug
A debug mode that displays the full responses for debugging
- contains A LOT of data 
**syntax**
`set debug`

## Public DNS Servers

### Background info: 
An ISP almost always gives access to a *recursive name server* as part of it's service so you're by default using the DNS server they provide

Businesses also have their own DNS servers to manage their internal network 
png

### Public DNS Server
Name server specifically set up for anyone to use, for free

#### Popular options

##### LEVEL3 
A very popular option in the history of system administrators. 

##### Google
**server #**
`8.8.8.8` n `8.8.4.4`

**server #**
`4.2.2.1-4.2.2.6`

DNS servers are available through [[Networking Glossary#Anycast|Anycast]]

## Security 

Hijacking a DNS request to redirect a user to a malicious website is a security risk. Always research the company beforehand 

## DNS Registration and Expiration 

## Registrar

Since a DNS name needs to be global, a registrar is the company responsible for assigning individual domain names to orgs and individuals

### Registration Process
Since there are many companies to register from , anyone can register for a domain name and the process is simple
1. Create an account w/ a registrar
2. Use their WEBUI to search for selected domain name
	1. Check if it's available
3. Agree to pay a given price for the length of registration 
	1. domain names can be transferred across registrars and parties
		1. Registrars will generally provide a unique string as a key to prove it's yours to be used in transfer
	2. Once the domain's registration length ends, the domain is up for graps

**Network Solutions INC** 
- notable company for registrations that weren't country specific


## Host Files

The precursor the DNS, Host files as a link to file that included the domain name as well as the IP address of a website.

**eg**
```host file
1.2.3.4 web server
```

### Use
The host file is evaluated by the networking stack of the OS, meaning anywhere you might refer to a networking address could pull from host files 
 eg 
 - browsers 
 - in command line for a `ping`/`nc `
## Loopback address
A loopback address is used in host files as a way for the device with that file to refer back to itself. In practice this makes it so that the host file is first checked whenever a dns name resolution occurs 

## The actual address
`127.0.0.1` is often used as the address for a machine to reference itself
### Use in testing
The loopback address practice can be used to test local running sites or apps
```host file
127.0.0.1   localhost
127.0.0.1   mylocalwebsite.com
```

### Use in blocking access to certain sites
The loopback address can also be used to block malicious sites by redirecting the traffic elsewhere
```host
127.0.0.1   unwantedwebsite.com
```

In practice, a list of unwanted websites could be provided, all looping back to the current device

**Bonus**
This can also be used to redirect to a warning page of some sort saying that a unauthorized site was attempted

# The Cloud


## What is the cloud

### Cloud Computing
A technological approach where computing resources are provisioned in a shareable way so lots of users get what they need, when they need it

or 

A way of using computers and storing data over the internet instead of on your own physical device or servers. Can be thought of as renting computing power and storage from a company that owns huge data centers rather than using your own

#### Virtualization 
A single physical machine, called a host machine, could run many individual virtual instances, called guests


##### Hypervisor
A piece of software that runs and manages virtual machines, while also offering these guest a virtual operating platform that's indistinguishable from actual hardware 
png


With virtualization, a cluster of machines can come together and pool resources while also managing hypervisors, making it possible to get more than enough computer power for the individual instances

Companies that offer this service bring the value of
- Load balancing the servers for you 
- making your data accessible from anywhere
- generally having backup for if anything happens on their side
	- which u wouldn't need to worry abt since it's automatic 
- Ease of setup 
- Immediate access 

### Types of Cloud Services

#### Public Clouds

Cloud services hosted by a company and provided to the public
#### Private Clouds

Cloud services hosted by a company for it's own use 

#### Hybrid Cloud

A combination of a company's private data being on a private cloud w/ severs dedicated to a public cloud for less internally sensitive data ( aka it's available to the public)

## Everything as a service
or **x as a service**
or **Infrastructure as a service**

With the rise of cloud computing, x as a service is the term for companies providing a service through their cloud servers so that other companies or individuals can use the service w/o having to set up their own

### Software as a service
Licensing software for others to use while keeping the software centrally hosted and managed 
**eg**
- email 

## Cloud Storage

Storing data using a company's computers as resources has become a popular solution w/ the rise of cloud computing. 

### Pro
By using a company's cloud service for storage you get
- No setup needed
- No hardware maintenance needed ( on ur end)
- Protection against data lost by handing over that responsibility 
- Data readily available
- Scales

### Cons
- Trusting the company w/ ur data or accepting that you can't trust them 
- 

# IPv6

## Addressing and Sub netting

Since the [IANA](https://en.wikipedia.org/wiki/IANA), would run out of [IPv4](https://techterms.com/definition/ipv4) addresses with the internet's growth, [IPv6](https://techterms.com/definition/IPv6), were created to provide enough IP addresses for the growing internet 

### 4 vs 6
The biggest diff is the amount of bits reserved for an address

#### **IPv4**
32 bits = 4.2 billion individual addresses 

#### **IPv6**
128 bits = 2^128 individual addresses 

A number so large that every atom on earth could get an ip address

**Total number of possible address visualized:** 
png
- IPv6 addresses are usually written out as 8 groups of 16 bits each 
**Ex of IPv6 address**
png

##### IPv6 addresses grouped
IPV6 addresses are grouped in a way to categorize them

eg
png
The IPv6 addresses beginning w/ `2001` are reserved ip addresses 

For
- books
- courses
- education 
- documentation 

###### Multicast
A way of addressing groups of hosts all at once

Any address that starts w/ `FF00::` is used for [multicast](https://techterms.com/definition/multicast)

###### Link-Level Unicast
Allows for local network segment communications and are configured based upon a host's [Mac Address](https://techterms.com/definition/macaddress)


Any address starting w/ `FE80::` is used for link level [unicast](https://techterms.com/definition/unicast)

A link Local address is used by IPv6 host to receive it's network configuration, similar to [DHCP](https://techterms.com/definition/DHCP) works 

###### Link Local Network Config
1. Host MAC address is run through algorithm to turn it from 48-bit into a unique 64 bit number
2. Inserted into addresses host id 

#### IPv6 network vs host id
Since the IPv6 address space is so big, the splitting of network id vs host id is pretty easy to identify.
The first 64 bits of the id is the [Network ID](https://techterms.com/definition/networkid) and the second group of 64 bits are the [Host ID](https://techterms.com/definition/hostid)
- IPV6 address can also use [Subnet masks](https://techterms.com/definition/subnetmasks) the same way ipv4 addresses can 
- 

##### Rules for shortening IPv6 addresses
- Leading zeroes can be removed from a group 
- Any number of consecutive groups composed of just zeros can be replaced w/ colons 
	- can only happen once

**eg**

from 
png
to 
png
to
png

###### Loopback address in IPv6 form
png


## Headers

png

The IPv6 headers were improved over the IPv4 headers

### Version Field
A 4-bit field that defines what version of IP is in use

### Traffic class Field
a 8 bit field that defines the type of traffic contained within the IP datagram, and allows for diff classes of traffic to receive diff priorities 

### Flow Label 
20 bit field used in conjunction w/ traffic class field for routers to make decisions about the quality of service level for a specific diagram 
or 
Identifies packets belonging to the same flow for special handling.

### Payload Length	
16 bits	
Length of the payload (data) after the header, in bytes.

### Next Header	
8 bits	
Identifies the type of the next header (e.g., TCP, UDP, or an extension header).

Since IPV6 headers were made to be more optimized, rather than have a optional field, the `Next Header` field serves as a flag for if there are any optional flags added. Next header fields are chained w/ optional tags to make chaining next headers and optional flags back to back as much as needed

### Hop Limit	
8 bits
Similar to TTL in IPv4. Limits the number of hops before the packet is dropped.

### Source Address	1
28 bits
IPv6 address of the sender.

### Destination Address
128 bits	
IPv6 address of the receiver.


## IPv6 and IPv4 working together

Since there are still devices using IPv4 that need to work w/ the current IPv6, IPv6 has a built in system for mapping their addresses as IPv4 to be compatible

### How
Any IPv6 address that begins with 80 zeroes and 16 ones is understood as being mapped to a IPv4 address space

The remaining 32 bits represent the IPv4 address is represented 

#### IPv6 tunnels 

A IPv6 tunnel encapsulates IPv6 packets IPv4 packets, allowing them to traverse IPv4 networks. The IPv6 packet is treated as payload data by the IPv4 network. 

##### IPv4 Tunnel endpoints
There are tunnel endpoints on either end of a connection to take incoming traffic and encapsulate it into IPv4 datagrams 

<img src="https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/VckEg20PQtmJBINtDxLZTw_fb016d3838e24b7fa6e81995b12658f1_google_Tunneling_diagram.png?expiry=1739232000000&amp;hmac=br7B2CYDzmvnfznx4IcYxk8n0UBdyHgau86wZNYygBI" alt="A server on an IPv6 network encapsulates an IPv6 datagram within an IPv4 datagram and delivers it across an IPv4 network"/>

##### IPv6 Tunnel Brokers
Companies that provide IPv6 tunnel endpoints so businesses don't need to introduce additional equipment 



## Interview prep - Networking 





# [[Networking Glossary]]
