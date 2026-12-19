# 06 - Subnetting

## Basics
- Subnetting divides a big network into smaller networks (subnets).
- CIDR notation: 192.168.1.0/24 means 24 network bits and 8 host bits.
- Host bits = 32 - prefix
- Total addresses = 2^(host bits)
- Usable hosts = total - 2 (network address and broadcast address)

| CIDR | Subnet Mask | Total | Usable Hosts |
|------|-------------|-------|--------------|
| /24 | 255.255.255.0 | 256 | 254 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |

## Practical Results (actual terminal output)
**Practical 1: /24 calculation**
- Network: 192.168.1.0
- Broadcast: 192.168.1.255
- Usable hosts: 254

**Practical 2: /26 calculation**
- Network: 192.168.1.0
- Broadcast: 192.168.1.63
- Usable hosts: 62

**Practical 3: Split 192.168.10.0/24 into four /26 subnets**
- 192.168.10.0/26
- 192.168.10.64/26
- 192.168.10.128/26
- 192.168.10.192/26

**Practical 4: IP membership test**
- Checked whether 192.168.10.70 belongsto 192.168.10.64/26.
- Output: `True` (the IP belongs to that subnet).

Screenshots: to be added in `screenshots/`.

## AWS VPC Concept
- VPC: 10.0.0.0/16
- Public subnet: 10.0.1.0/24 (web servers, internet access)
- Private subnet: 10.0.2.0/24 (databases, no direct internet)
- AWS reserves 5 addresses in each subnet.

## Pending
The five practice problems from the course are not yet solved.
