04 - HTTP, HTTPS and Firewall

HTTP Methods
| Method | Purpose |
|--------|---------|
| GET | Read data / fetch a page |
| POST | Send new data (forms, login) |
| PUT | Update / replace data |
| DELETE | Remove data |

HTTP Status Codes
| Code | Meaning |
|------|---------|
| 200 | OK (success) |
| 301 / 302 | Redirect (permanent / temporary) |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 / 503 | Bad Gateway / Service Unavailable |

2xx = success, 3xx = redirect, 4xx = client error, 5xx = server error.

HTTP vs HTTPS
HTTPS is HTTP protected by TLS. It adds:
•  Encryption: nobody in between can read the data.
•  Integrity: data cannot be changed secretly.
•  Authentication: the server proves its identity with a certificate issued by a trusted Certificate Authority (CA).

Firewall Concepts
•  Inbound: traffic coming into a machine. Outbound: traffic leaving it.
•  Stateful: remembers connections. Stateful: remembers connections. Stateless: checks every packet separately.
- Default-deny: block everything, allow only what is needed.

## Practical Proof
Done on iPad (a-Shell) using `curl`:
- `curl -I https://google.com` and `curl -I http://google.com`: both returned a 301 redirect.
- `curl -I https://example.com/nopage`: returned 404.
- `curl -Iv https://example.com`: TLSv1.3, certificate verified, HTTP 200.
- GET, POST, PUT and DELETE requests tested using httpbin: successful.

Screenshots: to be added in `screenshots/`.

## Platform Limitations
- `ufw`: command not found in a-Shell, so firewall rules could not be created.
- Browser padlock certificate issuer and expiry were not checked separately. Certificate details were seen in the `curl -Iv` output.
