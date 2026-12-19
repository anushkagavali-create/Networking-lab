# 01 - IP Addressing

## Notes
- IPv4 address = 32 bits, written as 4 octets (e.g. 192.168.1.10).
- Private ranges: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.
- Public IP: unique on the internet. Private IP: used inside a local network.
- NAT: lets many private devices share one public IP.
- Default gateway: the router's IP, used for traffic leaving the local network.
- 127.0.0.1 (localhost): the device itself, used for local testing.

## Practical Proof
Done on iPad using the a-Shell terminal:
- IP address check
- Loopback test: `ping 127.0.0.1`
- Private IP identification

## Platform Limitation
Full verification of the default gateway, MAC address and subnet mask was not possible in a-Shell on iPad (not a full Linux system).
