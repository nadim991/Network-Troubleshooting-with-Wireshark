# Case 03: DNS Failure & Connectivity Check

- **Capture File:** `../captures/03_dns_failure_connectivity.pcapng`
- **Screenshot:** `../screenshots/09_dns_failure_investigation.png`

## Symptom
User cannot reach a domain name; need to check if it is a DNS problem or a network reachability problem.

## Commands Run
- `nslookup this-domain-does-not-exist-98765.example`
- `nslookup example.com 192.0.2.53`

## Wireshark Filter Used
- `dns`

## What I Found
- **Non-existent domain:** DNS server replies with error (`NXDOMAIN` / no such name).
- **Unreachable DNS server (`192.0.2.53`):** DNS query goes out, but no response comes back (timeout).

## Root Cause & NOC Action
- **Error reply (`NXDOMAIN`):** DNS server replied, so UDP/53 path works; the domain name does not exist.
- **No reply (timeout):** DNS server may be down, unreachable, or port 53 may be blocked.
- **NOC Action:** Verify resolver setting/reachability, and escalate to DNS/Core team if a production DNS server stops answering.
-