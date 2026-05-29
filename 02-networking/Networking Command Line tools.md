---
tags: [study/networking]
created: 2026-05-19
---
# Checking valid connection

## Multiplatform

### Ping
Used to check if a connection to the internet is working

#### syntax
`ping www.website.com` eg: `www.archlinux.com`

more info: 
[[Networking - Module 6 - Troubleshooting#Ping]]
### Windows

#### pathping
Windows equivalent of pathping
##### syntax
`pathping www.website.com` eg: `www.ubuntu.com`

more info: 
[[Networking - Module 6 - Troubleshooting#Windows]]
# Checking port connectivity 
Checking if a connection to a given site's port is possible

## Mac/linux
### netcat

#### syntax
`nc www.website.com 80` eg: ` nc www.coursera.com 80`
#### arguments
##### **verbose**
Used to give a human readable output

####### **syntax**
`nc -v www.website.com 80` eg: `nc -v www.google.com 80`

##### Zero input/output
Checks the connection to the port w/o any input from the user

##### syntax
`nc -z www.website.com 80` eg: `nc -z www.pinterest.com 80`

##### **combined**
Most likely use of this command that gives a verbose output without any expected interruption from the user
`nc -v -z www.website.com`

more info:
[[Networking - Module 6 - Troubleshooting#**netcat** - mac/linux]]
## Windows

### Test-NetConnection

Windows equivalent that gives more readable info
png
 # Distance in hops check
more info: 
more info: 
[[Networking - Module 6 - Troubleshooting#**Test-NetConnection** - Windows]]
## Linux
### Traceroute 
Displays information about the routers used to get to destination domain/ip address
### Syntax
`traceroute www.website.com` eg: `www.startpage.com`

more info: 
[[Networking - Module 6 - Troubleshooting#Traceroute]]
## DNS lookup/resolver tool

## Multi platform
### **nslookup**
Command that does a DNS lookup and provides info in the console
- available on all OSs
**Syntax**
`nslookup domain.name` ex: `nslookup www.duckduckgo.com`
#### **interactive mode**
Used to perform multiple lookups in a row
**syntax**
`nslookup` no argument provided

more info: 
[[Networking - Module 6 - Troubleshooting#nslookup]]

# Display current network config
A command used to show the currently connected to network's configuration 
## Windows

### ipconfig
#### Basic use
`ipconfig` 
This will display details such as:
- IPv4 and IPv6 addresses
- Subnet mask
- Default gateway
- DNS servers
- Network adapter information
#### Advanced use
`ipconfig /all`
For a more detailed result

## Linux

### IP 
The command used w/ arguments to display network info on mac/linux
#### Use
`ip a`
## MAC

### Networksetup
`networksetup -listallhardwareports`
