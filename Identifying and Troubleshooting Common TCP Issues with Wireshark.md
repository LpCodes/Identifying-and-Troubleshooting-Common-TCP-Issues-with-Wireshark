
# Wireshark TCP Troubleshooting Tutorial  
**Step-by-Step Guide: Spot, Understand & Fix Common TCP Problems**  

Wireshark is the #1 free tool for seeing what TCP is really doing on your network.  
This guide walks you through finding and solving the most common issues: failed connections, laggy/slow performance, packet drops, resets, hidden bottlenecks, and more.

---

## Table of Contents
1. [Quick-Reference Filter Cheat Sheet](#quick-reference-filter-cheat-sheet)
2. [Quick Setup & Pro UI Tips](#0-quick-setup--prepare-in-2-minutes)
3. [Connection Never Starts (Handshake Failure)](#1-connection-never-starts--handshake-failure-no-syn-ack)
4. [Packet Loss & Retransmissions](#2-packet-loss--retransmissions-lag-buffering-retries)
5. [Duplicate ACKs & Out-of-Order Packets](#3-duplicate-acks--out-of-order-packets)
6. [Zero Window & Window Full (Receiver Bottleneck)](#4-zero-window--window-full--receiver-bottleneck)
7. [TCP Reset (RST) Analysis](#5-tcp-reset-rst--sudden-connection-kill)
8. [Slow Performance & BDP Limits](#6-slow-performance-without-obvious-errors--bdp--window-limit)
9. [Connection Teardown (FIN Hangs & CLOSE_WAIT)](#7-connection-teardown-issues--fin-hangs--half-open-connections)
10. [Advanced Wireshark Caveats & Offloading](#8-advanced-wireshark-caveats--hardware-offload)
11. [CLI Quick Capture (`tcpdump` & `tshark`)](#9-cli-quick-capture--tshark--tcpdump)
12. [Additional Important TCP Filters](#10-additional-important-tcp-issues--filters)
13. [Essential Graphs & Troubleshooting Workflow](#11-essential-wireshark-graphs--views)

---

## Quick-Reference Filter Cheat Sheet

| Problem / Category | Wireshark Display Filter |
|---|---|
| **All TCP issues at once** | `tcp.analysis.flags` |
| **Retransmissions (All)** | `tcp.analysis.retransmission` |
| **Fast Retransmissions** | `tcp.analysis.fast_retransmission` |
| **Timeout Retransmissions** | `tcp.analysis.timeout_retransmission` |
| **Spurious Retransmissions** | `tcp.analysis.spurious_retransmission` |
| **Zero Window** | `tcp.analysis.zero_window` |
| **Window Full** | `tcp.analysis.window_full` |
| **TCP Resets** | `tcp.flags.reset == 1` |
| **Duplicate ACKs** | `tcp.analysis.duplicate_ack` |
| **Out-of-Order Packets** | `tcp.analysis.out_of_order` |
| **Keep-Alive Probes** | `tcp.analysis.keep_alive` |
| **Lost Segments** | `tcp.analysis.lost_segment` |
| **SYN Retransmissions (Handshake)** | `tcp.flags.syn == 1 && tcp.analysis.retransmission` |
| **TLS Alert / Encryption Errors** | `tls.alert_message` |

> **Tip**: All filters above are *display* filters — they work on live captures AND saved `.pcapng` files. They are not capture filters.

---

## 0. Quick Setup – Prepare in 2 Minutes

1. **Download & install the latest Wireshark**  
   → https://www.wireshark.org/download.html (4.4+ or 4.6+ recommended in 2026)

2. **Start a capture**  
   → Interface List → double-click your active interface (Wi-Fi / Ethernet) → click Start

3. **Reproduce the problem**  
   → open the slow website, start the file transfer that hangs, try the app that won't connect

4. **Stop & save**  
   → Click red square to stop → File → Save As → choose `.pcapng` format (better than `.pcap`)

5. **Enable powerful analysis features & customize columns**  
   - Go to **Edit → Preferences → Protocols → TCP**  
     - Tick both:
       - Analyze TCP sequence numbers
       - Relative sequence numbers
   - Go to **Edit → Preferences → Columns** and add:
     - **Delta Time**: Type `Custom`, Field `frame.time_delta`, Description `Delta Time`
     - **TCP Window Size**: Type `Custom`, Field `tcp.window_size`, Description `Win Size`

6. **Your #1 filter**  
   → In the filter bar type: `tcp.analysis.flags` → press Enter  
   → This instantly shows almost every problem Wireshark automatically detects (red/yellow icons)  

7. **Open the summary view**  
   → Analyze → Expert Information → expand red/yellow sections for prioritized issues

> ⚠️ **Capture position matters**: Captures taken at the client vs. the server will look different. That asymmetry is diagnostic information, not noise — it tells you which side of the connection is causing the problem. When in doubt, capture on both ends simultaneously.

> ⚠️ **Encrypted traffic (TLS/HTTPS)**: If payload looks garbled or unreadable, the connection is TLS-encrypted. To decrypt: Edit → Preferences → Protocols → TLS → add your RSA private key or pre-master secret log file (`SSLKEYLOGFILE`). Without keys, you can still analyze TCP behavior (retransmissions, resets, window issues) — just not application data.

---

## 1. Connection Never Starts – Handshake Failure (No SYN-ACK)

**Symptom**  
App shows "connecting..." forever → timeout error → nothing loads.

**Why it happens**  
Client sends SYN ("hello?"), server never answers with SYN-ACK ("hello back!").  
Common causes: server down/offline, firewall blocks port, wrong IP/port, routing broken, NAT issues.

**How to spot it**  
Repeated [SYN] packets from client + [TCP Retransmission] on the SYN.  
Filter: `tcp.flags.syn == 1 && tcp.analysis.retransmission`

**Packet Example**
```
No.   Time      Source            Destination       Protocol  Length  Info
1     0.000000  192.168.1.100     203.0.113.50      TCP       66      54321 → 443 [SYN] Seq=0 Win=64240 Len=0 MSS=1460
2     1.002345  192.168.1.100     203.0.113.50      TCP       66      [TCP Retransmission] 54321 → 443 [SYN] Seq=0 ...
3     3.004678  192.168.1.100     203.0.113.50      TCP       66      [TCP Retransmission] 54321 → 443 [SYN] Seq=0 ...
```
*Note the ~1s and ~2s gaps — the client is doubling its retry wait (exponential backoff). No SYN-ACK ever arrives.*

**How to fix**
- Ping the server IP → no reply = reachability problem
- On server run: `ss -ltn` or `netstat -an` → check if port is LISTEN
- Temporarily disable firewall or check rules (iptables, Windows Firewall, cloud security groups)
- Test from mobile hotspot → rules out local network
- Edge case: Server sends only [ACK] (challenge ACK – RFC 5961 blind reset protection) → client sends RST

---

## 2. Packet Loss – Retransmissions (Lag, Buffering, Retries)

**Symptom**  
Pages load slowly, videos buffer, file transfers pause/retry.

**Two types**
- **Timeout Retransmission** → long wait (RTO timer expires, typically 200ms–1s+)
- **Fast Retransmission** → quick resend after ~3 duplicate ACKs (usually faster recovery)

**Why**  
Packets dropped: weak Wi-Fi, congested link, bad cable/switch/NIC, ISP problems.

**How to spot**  
Filter: `tcp.analysis.retransmission || tcp.analysis.fast_retransmission`

To measure your retransmission rate:  
→ Statistics → Conversations → TCP tab → compare the **Bytes** column against retransmission counts  
→ >3–5% retransmissions = fix urgently; >1% on a production link warrants investigation

**Timeout Retransmission Example**
```
No.   Time      Source            Destination       Protocol  Length  Info
10    2.300000  Client            Server            TCP       1514    ... [PSH, ACK] Seq=1 Ack=1 Win=64240 Len=1460
11    4.800000  Client            Server            TCP       1514    [TCP Retransmission] ... Seq=1 ...
```
*2.5 second gap — the RTO timer fired. This is a timeout retransmission.*

**Fast Retransmission Example**
```
No.   Time      Source            Destination       Protocol  Length  Info
20    5.100000  Server            Client            TCP       60      ... [ACK] Seq=1 Ack=1461 ... (Dup #1)
21    5.100200  Server            Client            TCP       60      [TCP Dup ACK 20#2] ...
22    5.100500  Server            Client            TCP       60      [TCP Dup ACK 20#3] ...
23    5.101000  Client            Server            TCP       1514    [TCP Fast Retransmission] Seq=1461 ...
```
*3 duplicate ACKs in <1ms → fast retransmit triggered. Much faster than waiting for RTO.*

**How to fix**
- Wi-Fi → move closer, switch 2.4/5/6 GHz, use wired Ethernet
- Run `ping -t google.com` → >1% loss or jitter >50ms = issue
- Swap cables / ports / switches
- Update NIC drivers
- Tip: BBR congestion control recovers faster than Cubic on lossy paths  
  → Linux: `modprobe tcp_bbr && sysctl net.ipv4.tcp_congestion_control=bbr`  

---

## 3. Duplicate ACKs & Out-of-Order Packets

**Symptom**  
Receiver sends same ACK number multiple times → triggers fast retransmit.

**Why**  
Packets arrive out of order (multi-path routing, load balancers, ECMP, Wi-Fi roaming) or some are lost.

**How to spot**  
Filter: `tcp.analysis.duplicate_ack` or `tcp.analysis.out_of_order`

**Fix & Notes**
- Check network path for reordering (SD-WAN, multi-WAN routers, ECMP)
- SACK (Selective ACK) enabled → only missing segments retransmitted (check via SYN options)
- Edge: Spurious retransmission (original arrives late) → Wireshark flags separately with `tcp.analysis.spurious_retransmission`

---

## 4. Zero Window / Window Full – Receiver Bottleneck

**Symptom**  
Transfer stops completely → sender sends tiny probes occasionally → throughput collapses.

**Why**  
Receiver's TCP buffer is full → application not reading data fast enough (slow disk, busy CPU, small buffer size). **This is almost never a network problem — it is an endpoint problem.**

**How to spot**  
Filter: `tcp.analysis.zero_window || tcp.analysis.window_full || tcp.analysis.zero_window_probe`

**Fix**
- On receiving side: increase TCP receive buffer
  - Linux: `sysctl -w net.ipv4.tcp_rmem="4096 87380 16777216"`
  - Windows: `netsh int tcp set global autotuninglevel=normal`
- Optimize app: use asynchronous reads, larger application-level buffers

---

## 5. TCP Reset (RST) – Sudden Connection Kill

**Symptom**  
"Connection reset by peer", "broken pipe", app crashes or disconnects instantly.

**Why**  
Application error, port no longer open, firewall/security device terminates connection, half-open timeout, middlebox interference.

**How to spot**  
Filter: `tcp.flags.reset == 1`

**Key diagnostic question: who sent the RST?**
- RST from **server IP** → server rejected connection (port closed, app crashed, backlog full)
- RST from **client IP** → client aborted (app closed socket, OS cleanup)
- RST from a **third IP** (mid-stream) → middlebox (firewall, IPS, DPI, load balancer) terminating connection

---

## 6. Slow Performance Without Obvious Errors – BDP / Window Limit

**Symptom**  
No retransmissions, no resets, but throughput far below link speed (e.g., 5 Mbps on a gigabit line).

**Why**  
TCP unacknowledged data in flight is limited by the window size. On high-latency links, small windows leave the pipe empty.

**Formula**: `BDP = Bandwidth (bits/s) × RTT (seconds)`  
Example: 1 Gbps link with 100ms RTT = 12.5 MB must be in flight to saturate the link. If window is only 64 KB, you get ~5 Mbps.

**Fix**
- Ensure Window Scaling is negotiated during handshake (check SYN/SYN-ACK options)
- Increase send/receive buffers and enable BBR congestion control

---

## 7. Connection Teardown Issues – FIN Hangs & Half-Open Connections

**Symptom**  
Connection appears closed to app but sockets linger in `FIN_WAIT` or `CLOSE_WAIT` state.

**Why**  
Normal TCP close requires a four-way FIN handshake. If one side never sends or acknowledges a FIN, the connection stays half-open.

**How to spot**  
Filter: `tcp.flags.fin == 1`  
Linux: `ss -tan | grep -E 'FIN_WAIT|CLOSE_WAIT'`  
Windows: `netstat -an | findstr "FIN_WAIT\|CLOSE_WAIT"`

---

## 8. Advanced Wireshark Caveats & Hardware Offload

When inspecting captures, beware of these common gotchas:

1. **TCP Checksum Errors (`[TCP Checksum Incorrect]`)**  
   - **Why you see it**: Modern network interface cards (NICs) use **Large Send Offload (LSO)**, **Large Receive Offload (LRO)**, and **Checksum Offload**. The OS hands raw uncalculated packets to the NIC, which calculates checksums in hardware *after* Wireshark captures them on the outbound path (or before checksums are computed on inbound).
   - **How to verify**: If you capture on loopback or outbound local interface, checksum errors are almost always false positives due to offloading. To test, disable offload temporarily (`ethtool -K eth0 tx off rx off` on Linux) or check if packets are accepted by the remote end.

2. **TCP Segmentation Offload (TSO)**  
   - You may see packets larger than the MTU (e.g., 64,000 bytes) in a capture. This is normal NIC offloading; the physical network will slice them into standard MTU frames (1500 bytes) downstream.

---

## 9. CLI Quick Capture (`tshark` & `tcpdump`)

When troubleshooting remote servers via SSH where Wireshark GUI isn't available:

### Linux (`tcpdump`)
- **Capture HTTP/HTTPS traffic on port 443 to a file**:
  ```bash
  sudo tcpdump -i eth0 -nn -s0 -w capture.pcapng port 443
  ```
- **Capture with packet count and timestamp**:
  ```bash
  sudo tcpdump -i any -nn -tttt "tcp[tcpflags] & (tcp-rst) != 0"
  ```
  *(Captures all TCP RST packets instantly)*

### CLI Wireshark Analysis (`tshark`)
- **Find top talkers / retransmissions in a saved pcap without GUI**:
  ```bash
  tshark -r capture.pcapng -Y "tcp.analysis.retransmission" -T fields -e ip.src -e ip.dst -e tcp.stream
  ```

---

## 10. Additional Important TCP Issues & Filters

- **Keep-Alive / Probes**: `tcp.analysis.keep_alive`
- **Previous segment not captured**: `tcp.analysis.lost_segment` (⚠️ Fires at start of mid-stream captures — normal artifact).
- **Port reused too soon**: `tcp.analysis.port_reused`
- **TCP Completeness**: `tcp.completeness` (Bitmask showing full lifecycle: handshake + data + close).
- **Spurious Retransmissions**: `tcp.analysis.spurious_retransmission` (Packet arrived late; aggressive RTO timer fired unnecessarily).

---

## 11. Essential Wireshark Graphs & Views

Statistics → TCP Stream Graphs (right-click packet in stream):

| Graph | What to look for |
|---|---|
| **Time-Sequence (Stevens)** | Slope = throughput. Steep/steady = healthy. Flat = stall. |
| **Time-Sequence (tcptrace)** | Adds receiver window line. Shrinking window = bottleneck. |
| **Round Trip Time** | Spikes = delay/jitter. Climbing RTT = congestion. |

---

*If you have suggestions, improvements, or additional examples to contribute, please open an issue or pull request.*
