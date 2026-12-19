# 03 - TCP, UDP and Ports

## TCP vs UDP
| | TCP | UDP |
|---|-----|-----|
| Connection | Connection-oriented (handshake first) | Connectionless |
| Reliability | Reliable, ordered, resends lost data | Not guaranteed |
| Speed | Slower | Faster |
| Used for | Web, email, SSH, file transfer | Video calls, streaming, gaming, DNS |

## TCP 3-Way Handshake
1. Client to Server: SYN ("I want to connect")
2. Server to Client: SYN-ACK ("OK, I am ready")
3. Client to Server: ACK ("Connected")

The connection is closed using FIN messages.

## Ports
A port (0 to 65535) identifies a service on a device. A socket is IP + port (e.g. 192.168.1.10:443).

| Port | Protocol | Service |
|------|----------|---------|
| 22 | TCP | SSH |
| 23 | TCP | Telnet (insecure) |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 67, 68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 3389 | TCP | RDP |

## Practical Proof
Done on iPad (a-Shell) using `nc`:
- `nc -zv google.com 80`: successful
- `nc -zv google.com 443`: successful
- `nc -zv google.com 22`: timed out (inconclusive result)

Screenshots: to be added in `screenshots/`.
