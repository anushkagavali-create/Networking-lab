# Networking-lab

## Objective
Notes and hands-on practicals from Phase 3 (Networking) of my Cloud Security / DevSecOps learning roadmap. This repository documents what I learned and tested, using real terminal outputs.

## Tools Used
- iPad with the a-Shell terminal (Apple Darwin/iOS, not a full Linux system)
- Commands: `ping`, `nslookup`, `dig`, `nc`, `curl`, Python (for subnet calculations)

## Files
| File | Description |
|------|-------------|
| [01-ip-addressing.md](01-ip-addressing.md) | IP addressing, private vs public IP, NAT, gateway |
| [02-dns-dhcp.md](02-dns-dhcp.md) | DNS flow, DNS records, DHCP (DORA) |
| [03-tcp-udp-ports.md](03-tcp-udp-ports.md) | TCP vs UDP, 3-way handshake, common ports |
| [04-http-https-firewall.md](04-http-https-firewall.md) | HTTP methods, status codes, TLS, firewall concepts |
| [05-osi-model.md](05-osi-model.md) | OSI layers, TCP/IP mapping, encapsulation |
| [06-subnetting.md](06-subnetting.md) | CIDR, subnet calculations, AWS VPC concept |
| [07-troubleshooting.md](07-troubleshooting.md) | 8-step troubleshooting method with real results |
| screenshots/ | Terminal output screenshots |

## Learning Summary
- Networking basics: IP, DNS, DHCP, TCP/UDP, ports
- Web protocols: HTTP/HTTPS, status codes, TLS
- OSI and TCP/IP models
- Subnetting and basic AWS VPC design
- Step-by-step network troubleshooting

## Platform Limitations
This lab was done on an iPad, so some Linux commands were not available in a-Shell (`ss`, `ufw`, `traceroute`, `route`, `netstat`). These are clearly marked as platform limitations in each file. Nothing here is claimed as completed unless it was actually run.
