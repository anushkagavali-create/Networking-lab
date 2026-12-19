02 - DNS and DHCP

DNS
DNS (Domain Name System) converts a name like google.com into an IP address. It normally uses port 53.

DNS resolution flow:
1.  The browser/OS checks its cache.
2.  If not found, the request goes to a recursive resolver (e.g. 8.8.8.8).
3.  The resolver asks a root server, then the TLD server (.com).
4.  The TLD server points to the domain's authoritative name server.
5.  The authoritative server returns the IP address, which is cached.

DNS Records
| Record | Purpose |
|--------|---------|
| A | Name to IPv4 address |
| AAAA | Name to IPv6 address |
| CNAME | Alias to another name |
| MX | Mail servers |
| NS | Name servers |
| TXT | Text info (email security, verification) |

TTL: how long a DNS answer is cached.

DHCP
DHCP automatically gives a device an IP address, subnet mask, gateway and DNS server.

DORA process:
1.  Discover: the client asks "is there a DHCP server?"
2.  Offer: the server offers an IP.
3.  Request: the client accepts the offer.
4.  Acknowledge: the server confirms and gives a lease time.

## Practical Proof
Commands completed on iPad (a-Shell):
- `nslookup google.com`
- `nslookup google.com 8.8.8.8`
- `dig google.com`
- DNS record checks: A, AAAA, MX, NS, TXT

Screenshots: to be added in `screenshots/`.

## Platform Limitations
- `/etc/resolv.conf` inspection: not verified in a-Shell.
- DHCP lease details: not available in a-Shell.
