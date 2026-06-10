# Wireshark Commands & Display Filters — Day 1

**Lab:** Network Traffic Analysis — DNS, TCP Handshake, HTTP  
**Tool:** Wireshark (latest stable)  
**Reference:** All filters tested on live captures  

---

## Quick Reference Card

| Goal | Filter |
|---|---|
| Show only DNS traffic | `dns` |
| Show only HTTP traffic | `http` |
| Show TCP SYN packets (connection starts) | `tcp.flags.syn==1 && tcp.flags.ack==0` |
| Show TCP SYN-ACK (server response) | `tcp.flags.syn==1 && tcp.flags.ack==1` |
| Show TCP FIN (connection close) | `tcp.flags.fin==1` |
| Show TCP RST (connection reset) | `tcp.flags.reset==1` |
| Filter by specific IP | `ip.addr == 192.168.1.1` |
| Filter traffic TO a specific IP | `ip.dst == 192.168.1.1` |
| Filter traffic FROM a specific IP | `ip.src == 192.168.1.1` |
| Filter by port number | `tcp.port == 80` |
| Show all traffic except ARP | `not arp` |
| Show ICMP (ping traffic) | `icmp` |
| Show TLS/HTTPS traffic | `tls` |

---

## Lab Filters — Step by Step

### 1. DNS Analysis

```
dns
```
Shows all DNS queries and responses. Look for:
- Query type: `A` (IPv4), `AAAA` (IPv6), `MX` (mail), `TXT` (text), `CNAME` (alias)
- Query name: the hostname being resolved
- Response: the returned IP address

```
dns.qry.name == "neverssl.com"
```
Filters to only DNS packets related to a specific domain. Replace `neverssl.com` with any domain you're investigating.

```
dns.flags.response == 1
```
Shows only DNS responses (not queries). Useful when you want to see what IP addresses were returned.

```
dns.qry.type == 1
```
Shows only A record lookups (IPv4 address queries). Most common type in normal browsing traffic.

---

### 2. TCP Handshake Filters

```
tcp.flags.syn==1 && tcp.flags.ack==0
```
Shows SYN-only packets — the first packet in every new TCP connection. In a brute force attack, you would see hundreds of these from the same source IP.

```
tcp.flags.syn==1 && tcp.flags.ack==1
```
Shows SYN-ACK packets — the server's response confirming it accepts the connection.

```
tcp.flags.syn==1
```
Shows ALL SYN packets (both SYN and SYN-ACK). Useful for identifying all connection attempts.

```
tcp.stream eq 0
```
Follow a specific TCP conversation (stream 0 is the first stream). Change the number to follow a different session. Right-click a packet → Follow → TCP Stream does this automatically.

---

### 3. HTTP Analysis

```
http
```
Shows all HTTP traffic. Works only on port 80 (unencrypted). HTTPS traffic requires decryption keys.

```
http.request
```
Shows only HTTP requests (GET, POST, PUT, DELETE). Hides server responses.

```
http.response
```
Shows only HTTP responses (200 OK, 404 Not Found, 302 Redirect, etc.).

```
http.request.method == "GET"
```
Filters to GET requests only. Useful when investigating data downloads.

```
http.request.method == "POST"
```
Filters to POST requests. POST requests carry data — credentials, form submissions, file uploads. High-value for investigations.

```
http.host == "neverssl.com"
```
Filters HTTP traffic to a specific host. Useful for tracking all requests to a suspicious domain.

---

### 4. IP and Port Filters

```
ip.addr == 8.8.8.8
```
Shows all traffic to or from a specific IP. Replace with any IP you're investigating.

```
ip.src == 192.168.1.100 && ip.dst == 8.8.8.8
```
Shows traffic from a specific internal host to a specific external IP. Useful for confirming a connection.

```
tcp.dstport == 443
```
Shows all HTTPS connection attempts. The handshake is visible but the payload is encrypted.

```
tcp.dstport == 22
```
Shows SSH connection attempts. Unexpected SSH traffic from a workstation is worth investigating.

```
tcp.dstport == 3389
```
Shows RDP (Remote Desktop Protocol) traffic. Internal-to-internal RDP during off-hours is a lateral movement indicator.

---

### 5. Security-Focused Filters

These are filters you would use in a real SOC investigation:

```
tcp.flags.syn==1 && tcp.flags.ack==0 && ip.src == 10.0.0.50
```
Detects a SYN flood or port scan from a specific internal host. High volume of SYN packets with no SYN-ACK completion = suspicious.

```
dns.qry.name contains "."
```
All DNS queries. Filtering on abnormally long subdomain strings can detect DNS tunneling (exfiltration via DNS).

```
frame.len > 1400 && dns
```
DNS packets larger than normal. Standard DNS queries are small. Large DNS packets could indicate DNS tunneling or data exfiltration.

```
tcp.port == 4444 || tcp.port == 1337 || tcp.port == 9001
```
Common Metasploit and C2 framework ports. Finding internal traffic on these ports is a high-priority alert.

```
http.request.uri contains "cmd=" || http.request.uri contains "exec="
```
HTTP requests with command execution parameters — potential web shell or command injection activity.

```
icmp && ip.src == 192.168.1.100
```
ICMP (ping) traffic from a specific host. Attackers use ICMP for host discovery during reconnaissance.

---

### 6. Statistics and Summary Views

These are Wireshark menu actions (not filter bar commands):

```
Statistics → Protocol Hierarchy
```
Shows a breakdown of all protocols in the capture by percentage. Quickly identifies unusual protocol usage.

```
Statistics → Conversations
```
Shows all unique IP conversations — source IP, destination IP, packet count, bytes transferred. Useful for identifying the most active connections.

```
Statistics → Endpoints
```
Shows all unique IP addresses seen in the capture with total bytes sent/received.

```
Statistics → DNS
```
Shows a summary of all DNS queries and response codes. Useful for spotting failed lookups or unusual query types.

---

### 7. Capture Filters (Applied BEFORE Capture Starts)

These go in the Capture Filter bar, not the Display Filter bar. They limit what Wireshark captures.

```
port 53
```
Capture only DNS traffic.

```
host 8.8.8.8
```
Capture only traffic to/from Google's DNS server.

```
not port 443
```
Capture everything except HTTPS. Useful for focusing on unencrypted traffic.

```
port 80 or port 443
```
Capture only web traffic (HTTP and HTTPS).

---

## Export Commands

### Export packets to a file for analysis or sharing
`File → Export Specified Packets → Save as .pcap`

### Export packet as plain text for documentation
Right-click a packet → `Copy → All Visible Items`

### Export a specific stream as raw data
Right-click a packet → `Follow → TCP Stream → Save As`

---

## SIEM Equivalent Commands

These Wireshark filters have direct equivalents in Splunk SPL:

| Wireshark Filter | Splunk SPL Equivalent |
|---|---|
| `ip.src == 10.0.0.50` | `index=network sourcetype=firewall src_ip="10.0.0.50"` |
| `tcp.dstport == 443` | `index=network dest_port=443` |
| `dns.qry.name == "evil.com"` | `index=dns query="evil.com"` |
| `http.request.method == "POST"` | `index=web_logs method=POST` |
| `tcp.flags.syn==1 && tcp.flags.ack==0` | `index=network tcp_flag=SYN NOT tcp_flag=ACK` |

Understanding Wireshark filters makes learning Splunk SPL much faster — both are asking the same questions about network traffic.

---

## Commit Message

```
Add Wireshark filter reference for Day 1 network analysis lab
```
