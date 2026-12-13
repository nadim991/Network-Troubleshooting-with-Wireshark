# Case 02: Packet Loss & TCP Retransmission

- **Capture File:** `../captures/02_packet_loss_retransmission.pcapng`
- **Screenshot:** `../screenshots/08_packet_loss_retransmission.png`

## Symptom
Connecting to an unresponsive/dropping target IP times out instead of connecting quickly.

## Command Run
- `curl --max-time 8 http://192.0.2.10`

## Wireshark Filters Used
- `tcp.analysis.retransmission`
- `tcp.analysis.retransmission || tcp.analysis.dup_ack`

## What I Found
- `SYN` packets are sent out without a timely `SYN, ACK` coming back.
- Wireshark shows `[TCP Retransmission]` with the same sequence number repeating after delays.

## Root Cause & NOC Action
- **Possible Cause:** Packets are being dropped along the path, blocked by a firewall, or the target is not responding.
- **NOC Action:** Check local interface/gateway first; if local network is fine, escalate to Network/Firewall team with target IP, port, timestamps, and `.pcapng` file.
-