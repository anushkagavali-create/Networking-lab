# 07 - Troubleshooting

## 8-Step Troubleshooting Method (inside out)
| Step | Check | Command | If it fails |
|------|-------|---------|-------------|
| 1 | Local IP config | `ip a` / `ipconfig` | No IP or 169.254.x.x: DHCP, cable or Wi-Fi problem |
| 2 | Loopback | `ping 127.0.0.1` | Network software problem on the device |
| 3 | Default gateway | ping the gateway IP | Problem inside the LAN or Wi-Fi |
| 4 | Internet | `ping 8.8.8.8` | ISP or router problem |
| 5 | DNS | `nslookup google.com` | If step 4 works but this fails: DNS problem |
| 6 | Path | `traceroute google.com` | Shows where packets stop |
| 7 | Port / app | `nc -zv host 443`, `curl -v` | Firewall blocked or service not running |
| 8 | Server side | `ss -tulpn`, `ufw status` | Service not listening or port blocked |

## Practical Results (actual output, iPad a-Shell)

**Internet connectivity:** `ping -c 4 8.8.8.8`
- 4 packets transmitted, 3 received, 25% packet loss.
- Replies were received from 8.8.8.8, so internet connectivity works.
- Note: 25% packet loss was observed during this test. Packet loss should normally be 0%. Possible causes include a weak Wi-Fi signal or network congestion. The cause was not investigated further.

**DNS check:** `nslookup google.com`
- DNS resolution was successful and returned multiple IPv4 addresses.

**HTTP connectivity:** `curl -I https://google.com`
- Response: HTTP/1.1 301 Moved Permanently
- Location: https://www.google.com/
- The server responded and redirected to the www address.

Screenshots: to be added in `screenshots/`.

**Later re-run:** `ping -c 4 8.8.8.8` showed 50% packet loss (2 of 4 packets received) with high latency. This suggests the network connection was unstable during testing.



## Platform Limitations (iPad a-Shell)
These commands are not available in a-Shell, so those steps could not be verified:
- `route -n get default`: command not found
- `netstat -rn`: command not found
- `traceroute google.com`: command not found
- `ss -tulpn`: not available
- `ufw`: not available

## Summary
Steps 4, 5 and 7 (internet, DNS, HTTP) were verified with real output. Steps 1 to 3, 6 and 8 were not fully verified because of platform limitations 
