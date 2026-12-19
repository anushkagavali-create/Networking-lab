05 - OSI Model and TCP/IP Model

OSI Model (7 Layers)
| Layer | Name | Data Unit | Examples |
|-------|------|-----------|----------|
| 7 | Application | Data | HTTP, HTTPS, DNS, FTP |
| 6 | Presentation | Data | TLS/SSL, encryption, compression |
| 5 | Session | Data | Session management |
| 4 | Transport | Segment | TCP, UDP, ports |
| 3 | Network | Packet | IP, ICMP, routers |
| 2 | Data Link | Frame | MAC, Ethernet, switches |
| 1 | Physical | Bits | Cables, radio signals |

Router works at Layer 3. Switch works at Layer 2.

TCP/IP Model Mapping
| TCP/IP Layer | OSI Layers | Examples |
|--------------|------------|----------|
| Application | 7, 6, 5 | HTTP, DNS, SSH |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IP, ICMP |
| Network Access | 2, 1 | Ethernet, Wi-Fi |

Encapsulation
Each layer adds its own header as data moves down:

DATA -> Segment (TCP header) -> Packet (IP header) -> Frame (MAC header + trailer) -> Bits

The receiver removes the headers layer by layergoing up.

Troubleshooting by Layer
| Symptom | Likely Layer |
|---------|--------------|
| Cable unplugged, Wi-Fi off | 1 - Physical |
| Two devices on the same switch cannot talk | 2 - Data Link |
| Wrong IP, no route, cannot ping | 3 - Network |
| Port blocked or service not listening | 4 - Transport |
| Website shows 404 or 500 | 7 - Application |

Status
Theory and layer mapping completed. This file contains notes only (no terminal practical).
