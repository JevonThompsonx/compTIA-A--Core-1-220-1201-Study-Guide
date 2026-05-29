---
tags: [study/comptia/a]
created: 2026-02-21
---
### DNS Domain Name System 

Translates domain names into ip addresses 

www.ProfessorMesser.com, www.google.com, www.cloudflare.com etc turns into an ip address which the computer can connect to directly 

#### Distributed Database 

- over a hierarchical structure 
- Many dns servers over entire entire 
- 13 root servers cluster (over 1000 actual servers )
- Hundreds of generic top-level  domains (gTLDs ) - .com, .org .net . etc 
- Over 276 Country Codes .us .uk etc 


png

## Dig 

The `dig` command can be used on linux/macos to search up the ip address that a domain name resolves to. The windows alternative with powershell is `Resolve-DnsName` and with command line is `nslookup`

```powershell
S C:\Users\Jevon> Resolve-DnsName cloud.jsquaredadventures.com

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
cloud.jsquaredadventures.com                   AAAA   271   Answer     2606:4700:3035::6815:3189
cloud.jsquaredadventures.com                   AAAA   271   Answer     2606:4700:3030::ac43:a381
cloud.jsquaredadventures.com                   A      271   Answer     104.21.49.137
cloud.jsquaredadventures.com                   A      271   Answer     172.67.163.129


PS C:\Users\Jevon> Resolve-DnsName jellyfin.jsquaredadventures.com

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
jellyfin.jsquaredadventures.com                AAAA   300   Answer     2606:4700:3030::ac43:a381
jellyfin.jsquaredadventures.com                AAAA   300   Answer     2606:4700:3035::6815:3189
jellyfin.jsquaredadventures.com                A      300   Answer     172.67.163.129
jellyfin.jsquaredadventures.com                A      300   Answer     104.21.49.137

PS C:\Users\Jevon> Resolve-DnsName jellyfin

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
jellyfin.tail958f87.ts.net                     A      600   Answer     100.70.231.28


PS C:\Users\Jevon> Resolve-DnsName pve

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
pve.tail958f87.ts.net                          A      600   Answer     100.109.80.105


PS C:\Users\Jevon> Resolve-DnsName pve3

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
pve3.tail958f87.ts.net                         A      600   Answer     100.104.219.124

PS C:\Users\Jevon> nslookup jellyfin.jsquaredadventures.com
Server:  magicdns.localhost-tailscale-daemon
Address:  100.100.100.100

Non-authoritative answer:
Name:    jellyfin.jsquaredadventures.com
Addresses:  2606:4700:3035::6815:3189
          2606:4700:3030::ac43:a381
          104.21.49.137
          172.67.163.129

PS C:\Users\Jevon> nslookup cloud.jsquaredadventures.com
Server:  magicdns.localhost-tailscale-daemon
Address:  100.100.100.100

Non-authoritative answer:
Name:    cloud.jsquaredadventures.com
Addresses:  2606:4700:3035::6815:3189
          2606:4700:3030::ac43:a381
          104.21.49.137
          172.67.163.129

```
