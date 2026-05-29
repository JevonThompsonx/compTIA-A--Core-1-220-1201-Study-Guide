---
tags: [study/comptia/a]
created: 2026-05-19
---
# DNS Lookup Command Examples

**Hub:** [[CompTIA/Comptia A+ Study hub]] | **Related:** [[DNS Configuration]] | [[Network Tools]] | [[WhoIs Example]]

DNS lookup commands resolve domain names to IP addresses. Each OS has its own tool.

| OS | Command | Notes |
|---|---|---|
| Windows (PowerShell) | `Resolve-DnsName` | Returns A, AAAA, CNAME records with TTL |
| Windows (CMD) | `nslookup` | Standard cross-platform tool |
| Linux/macOS | `dig` | Most detailed output with query metadata |

## Windows PowerShell — Resolve-DnsName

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

## Linux Debian — dig

```bash 
└─$ dig cloudflare.com

;; <<>> DiG 9.20.15-2-Debian <<>> cloudflare.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 59078
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;cloudflare.com.                        IN      A

;; ANSWER SECTION:
cloudflare.com.         97      IN      A       104.16.132.229
cloudflare.com.         97      IN      A       104.16.133.229

;; Query time: 151 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Sun Feb 08 14:52:31 PST 2026
;; MSG SIZE  rcvd: 75

└─$ dig google.com

; <<>> DiG 9.20.15-2-Debian <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 43746
;; flags: qr rd ra; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             44      IN      A       108.177.96.102
google.com.             44      IN      A       108.177.96.113
google.com.             44      IN      A       108.177.96.138
google.com.             44      IN      A       108.177.96.139
google.com.             44      IN      A       108.177.96.100
google.com.             44      IN      A       108.177.96.101

;; Query time: 151 msec
;; SERVER: 10.255.255.254#53(10.255.255.254) (UDP)
;; WHEN: Sun Feb 08 14:57:45 PST 2026
;; MSG SIZE  rcvd: 135


┌──(jevonx㉿jwin11)-[~]
└─$
```