# Case 01: Baseline Traffic — DNS, TCP 3-Way Handshake & ICMP

- **Capture File:** `../captures/01_baseline_dns_icmp_tcp.pcapng`
- **Screenshots:** `../screenshots/05_dns_query_response.png`, `../screenshots/06_tcp_3way_handshake.png`, `../screenshots/07_icmp_ping_traffic.png`

## Commands Run
- `ping -c 4 8.8.8.8`
- `nslookup example.com`
- `curl -I http://example.com`

## Wireshark Filters Used
- DNS: `dns`
- TCP Handshake: `tcp.flags.syn==1` (then `Follow -> TCP Stream`)
- ICMP: `icmp`

## What I Found
- **DNS:** Query goes out and response comes back with matching Transaction ID and resolved IP address.
- **TCP 3-Way Handshake:** Client sends `SYN`, server replies `SYN, ACK`, client sends `ACK`, then HTTP traffic starts.
- **ICMP:** Ping request (`Type 8`) and reply (`Type 0`) pair up cleanly with TTL and timing visible.

## NOC Conclusion
Basic name resolution, TCP connection setup, and ping reachability are working normally.