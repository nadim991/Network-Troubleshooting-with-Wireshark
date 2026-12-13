# Network Troubleshooting with Wireshark (NOC Lab)

A practical Network Operations Center (NOC) packet-analysis and root-cause troubleshooting lab built around real packet captures (`.pcapng`), Wireshark display filters, fault simulation, and structured incident notes.

## Objectives

- Capture and analyze **DNS queries and responses** (`A` records, transaction IDs, response codes such as `NOERROR` / `NXDOMAIN`, and timeouts).
- Identify and inspect the **TCP three-way handshake** (`SYN` → `SYN, ACK` → `ACK`), port behavior, and connection round-trip timing.
- Analyze **ICMP ping traffic** (`Echo Request` and `Echo Reply`, TTL behavior, and reachability).
- Detect **packet loss and TCP retransmissions** (`tcp.analysis.retransmission`, `tcp.analysis.dup_ack`, and connection timeouts/resets).
- Investigate **DNS failures and connectivity issues** to separate name-resolution problems from transport or reachability faults.

## Lab Environment

| Role | Environment / Tool | Purpose |
| :--- | :--- | :--- |
| **Host Workstation** | Laptop (Project workspace, `.md` notes, screenshots, Git) | Documentation, visual evidence organization, and repository management |
| **Packet Capture VM** | Kali Linux (VMware Workstation) with Wireshark | Live packet capture, fault generation, and `.pcapng` export |
| **Lab Targets / Network** | Virtualized lab hosts & external test endpoints | Generating baseline traffic, TCP handshakes, ICMP pings, and failure scenarios |

## Repository Structure

```text
wireshark-noc-troubleshooting/
├── README.md
├── captures/
│   ├── 01_baseline_dns_icmp_tcp.pcapng
│   ├── 02_packet_loss_retransmission.pcapng
│   └── 03_dns_failure_connectivity.pcapng
├── screenshots/
│   ├── 05_dns_query_response.png
│   ├── 06_tcp_3way_handshake.png
│   ├── 07_icmp_ping_traffic.png
│   ├── 08_packet_loss_retransmission.png
│   └── 09_dns_failure_investigation.png
└── notes/
    ├── 01-dns-tcp-icmp.md
    ├── 02-packet-loss-retransmission.md
    └── 03-dns-connectivity-failure.md

Core Wireshark Display Filters & Investigation Scenarios
1. Baseline Traffic: DNS, TCP 3-Way Handshake & ICMP
 * Capture File: captures/01_baseline_dns_icmp_tcp.pcapng
 * Key Filters:
   * DNS: dns
   * TCP Handshake / SYN: tcp.flags.syn==1 (or tcp.stream eq <id>)
   * ICMP: icmp
 * What to Verify: Matching DNS transaction IDs between query and response, complete SYN → SYN, ACK → ACK sequence, and paired ICMP Echo Request / Echo Reply packets.
 * Documentation: notes/01-dns-tcp-icmp.md
2. Packet Loss & TCP Retransmission
 * Capture File: captures/02_packet_loss_retransmission.pcapng
 * Key Filters:
   * tcp.analysis.retransmission
   * tcp.analysis.retransmission || tcp.analysis.dup_ack
 * What to Verify: Repeated segment sequence numbers, backoff intervals between retransmission attempts, and whether connections complete or fail/reset (RST).
 * Documentation: notes/02-packet-loss-retransmission.md
3. DNS Failure & Connectivity Investigation
 * Capture File: captures/03_dns_failure_connectivity.pcapng
 * Key Filter:
   * dns
 * What to Verify: Whether a query returns an error code such as NXDOMAIN (non-existent domain) or receives no response at all from an unreachable/non-responsive DNS resolver (DNS timeout).
 * Documentation: notes/03-dns-connectivity-failure.md
NOC Troubleshooting Workflow
 * Clarify the Symptom: Distinguish "cannot resolve domain name" from "cannot reach IP/port" or "intermittent/slow connection."
 * Capture Scoped Traffic: Start Wireshark on the active interface (ip -br a in Linux), reproduce the issue cleanly, stop capture, and save a .pcapng file.
 * Apply Targeted Display Filters: Isolate protocol or anomaly traffic instead of reading raw full captures line by line.
 * Correlate Layer & Timing Evidence: Check flags, sequence/acknowledgment numbers, DNS response codes, and packet timestamps.
 * Document & Escalate Clearly: Record the exact filter, packet evidence, probable root cause, and next tier/team escalation details.
Notes & Disclaimer
All packet captures and tests in this repository were generated in a controlled lab environment for educational and operational troubleshooting practice.

