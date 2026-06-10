# Lab Report — Day 1: Wireshark Network Traffic Analysis

**Analyst:** Anilsai Sompalli  
**Date:** <!-- Fill in your date -->  
**Lab Duration:** <!-- Fill in time spent -->  
**Environment:** <!-- e.g., Windows 11, Home Network -->  
**Wireshark Version:** <!-- e.g., 4.2.x -->  

---

## Executive Summary

<!-- Write 2–3 sentences after completing the lab. Example below — replace with your own words. -->

> Captured and analyzed live network traffic using Wireshark to observe DNS resolution, TCP connection establishment, and HTTP request structure. Successfully identified the DNS query for neverssl.com, the three-way TCP handshake packets, and plaintext HTTP GET request content. This lab demonstrates foundational packet analysis skills that underpin every tool listed on my resume.

---

## Lab Objective

1. Capture live network traffic on a personal machine using Wireshark
2. Identify and document a complete DNS resolution sequence
3. Capture and explain a TCP three-way handshake
4. Identify an HTTP GET request and read its plaintext content
5. Practice Wireshark display filters that mirror SIEM query logic

---

## Environment Setup

| Component | Details |
|---|---|
| Operating System | <!-- e.g., Windows 11 Home 23H2 --> |
| Wireshark Version | <!-- e.g., 4.2.3 --> |
| Network Interface | <!-- e.g., Wi-Fi (Intel Wireless-AC 9560) --> |
| Capture Duration | <!-- e.g., 45 seconds --> |
| Total Packets Captured | <!-- e.g., 2,847 --> |
| Test Destination | http://neverssl.com |

---

## Step-by-Step Execution

### Step 1 — Install and Launch Wireshark

1. Downloaded Wireshark from [wireshark.org](https://www.wireshark.org)
2. Installed with default settings including Npcap (Windows) / libpcap (Linux/macOS)
3. Launched Wireshark as administrator (required for packet capture on Windows)
4. Selected active network interface from the start screen

**Screenshot:** `screenshots/00-interface-selection.png`

---

### Step 2 — Start Packet Capture

1. Double-clicked the active network interface (Wi-Fi or Ethernet)
2. Live packets began streaming in the capture window
3. Opened a browser and navigated to `http://neverssl.com`
4. Waited approximately 30 seconds, then pressed the red Stop button

**Observation:** <!-- What did you notice about the volume and types of traffic? -->

---

### Step 3 — DNS Query Analysis

**Filter applied:** `dns`

**Procedure:**
1. Typed `dns` in the Wireshark display filter bar and pressed Enter
2. Located the DNS query for `neverssl.com` (type A record)
3. Clicked on the packet to expand the DNS protocol details

**Findings:**

| Field | Value |
|---|---|
| Source IP | <!-- Your machine's IP, e.g., 192.168.1.x --> |
| Destination IP | <!-- DNS resolver, e.g., 8.8.8.8 or 192.168.1.1 --> |
| Source Port | <!-- Ephemeral port, e.g., 52341 --> |
| Destination Port | 53 (DNS standard port) |
| Protocol | UDP |
| Query Type | A record (IPv4 address lookup) |
| Query Name | neverssl.com |
| Response IP | <!-- The IP returned for neverssl.com --> |

**Analysis:** The DNS query travels over UDP port 53 to the configured resolver. The resolver returns an A record containing the IPv4 address of neverssl.com. This is the first step before any TCP connection can be made — the browser must resolve the hostname to an IP address.

**SOC relevance:** In a real investigation, abnormal DNS queries — unusual domain names, high query volume, long subdomain strings, or DNS requests to unauthorized resolvers — are Indicators of Compromise (IOCs). Zeek captures these exact fields and logs them for SIEM ingestion. My resume bullet about preventing a 47 GB exfiltration using Zeek DNS analytics involves analyzing exactly this kind of data.

**Screenshot:** `screenshots/01-dns-filter.png`

---

### Step 4 — TCP Three-Way Handshake

**Filter applied:** `tcp.flags.syn==1 && tcp.flags.ack==0`

**Procedure:**
1. Applied the SYN-only filter to find the first packet of the TCP handshake
2. Noted the source and destination IPs and ports
3. Removed the filter and located the SYN-ACK response (tcp.flags.syn==1 && tcp.flags.ack==1)
4. Located the final ACK completing the handshake

**Findings:**

| Packet | Direction | Flags | Source Port | Dest Port |
|---|---|---|---|---|
| SYN | Client → Server | SYN | <!-- ephemeral port --> | 80 |
| SYN-ACK | Server → Client | SYN, ACK | 80 | <!-- same ephemeral --> |
| ACK | Client → Server | ACK | <!-- same ephemeral --> | 80 |

**Sequence number observed:** <!-- e.g., ISN: 0x4f3a12b1 -->

**Analysis:** The three-way handshake establishes a stateful TCP connection before any application data is exchanged. The server at neverssl.com is listening on port 80 (HTTP). The client uses a random ephemeral port above 1024.

**SOC relevance:** Stateful firewall rules (including Palo Alto, which I used at Cognizant) use this handshake to track sessions. A SYN flood attack — one of the brute force patterns I blocked using Palo Alto firewall rule revisions — would show thousands of SYN packets with no corresponding SYN-ACK completions. This is visible in Wireshark and detectable via SIEM correlation rules.

**Screenshot:** `screenshots/02-tcp-handshake.png`

---

### Step 5 — HTTP GET Request

**Filter applied:** `http`

**Procedure:**
1. Applied the `http` display filter
2. Located the HTTP GET request to neverssl.com
3. Expanded the Hypertext Transfer Protocol layer to read request headers

**Findings:**

| Field | Value |
|---|---|
| Request Method | GET |
| Request URI | / |
| HTTP Version | HTTP/1.1 |
| Host Header | neverssl.com |
| User-Agent | <!-- e.g., Mozilla/5.0 ... --> |
| Connection | keep-alive |
| Response Code | <!-- e.g., 200 OK --> |
| Content-Type | text/html |

**Analysis:** The HTTP GET request is entirely in plaintext. Every header — including the host name, user-agent, and any cookies — is readable to anyone on the same network or with access to network logs. This is why HTTPS is critical for protecting data in transit.

**SOC relevance:** HTTP traffic on port 80 is far less common in modern corporate environments. An internal host making unencrypted HTTP requests to an external IP — especially with an unusual User-Agent string — is a detection-worthy event. In my Hexaware role, OWASP testing with Burp Suite involved intercepting HTTP and HTTPS traffic in exactly this way to identify security flaws.

**Screenshot:** `screenshots/03-http-get.png`

---

### Step 6 — Additional Investigation (Optional — Complete if Time Permits)

**Filter applied:** `ip.addr == [neverssl.com IP]`

Following the full conversation between my machine and the neverssl.com server by filtering on the destination IP reveals the complete session: DNS resolution → TCP handshake → HTTP request → HTTP response → TCP FIN (connection teardown).

**Findings:**

| Observation | Details |
|---|---|
| Total packets in conversation | <!-- count --> |
| Data transferred | <!-- approximate bytes --> |
| Connection teardown method | <!-- FIN-ACK or RST --> |

---

## Key Observations Summary

| # | Observation | Security Significance |
|---|---|---|
| 1 | DNS uses UDP port 53 | Monitoring DNS is low-cost, high-value. Zeek logs all DNS queries by default. |
| 2 | TCP handshake uses ephemeral ports | Firewall rules need to allow return traffic on ephemeral ports (stateful inspection). |
| 3 | HTTP is plaintext | Network-based DLP and IDS can read all HTTP content — HTTPS prevents this. |
| 4 | DNS resolver IP visible | Internal DNS exfiltration uses this channel — 47 GB data exfiltration I detected at Hexaware used DNS tunneling. |
| 5 | Every packet has a 5-tuple | Source IP, Dest IP, Source Port, Dest Port, Protocol — the foundation of every SIEM alert. |

---

## Wireshark Filters Reference

See [`commands.md`](./commands.md) for the complete filter reference used in this lab.

---

## Interview Takeaways

After completing this lab, I can now explain the following in an interview:

1. **"What is a TCP handshake?"** — A three-packet process (SYN → SYN-ACK → ACK) that establishes a reliable connection before application data flows. Firewalls use this to build session state tables.

2. **"How does DNS work?"** — A client sends a UDP query to port 53 asking for the IP address of a hostname. The resolver returns an A record. This happens before every new web connection. It is a prime channel for data exfiltration if not monitored.

3. **"Why do you monitor DNS in a SOC?"** — DNS is usually unencrypted, even internally. Attackers use DNS tunneling and domain generation algorithms (DGA) to exfiltrate data or communicate with C2 servers. Zeek's dns.log captures every query and response. At Hexaware, I detected a 47 GB exfiltration attempt by identifying anomalous DNS query patterns in Zeek logs.

4. **"What is the difference between HTTP and HTTPS?"** — HTTP is plaintext — every header and body is readable in Wireshark. HTTPS encrypts the payload using TLS, but the destination IP and SNI header are still visible. This matters for network-based IDS rule writing.

---

## Lessons Learned

<!-- Fill in after completing the lab -->
1. 
2. 
3. 

---

## Next Lab

**Day 2:** Deep dive into TCP/IP layers, DNS record types, and DHCP traffic analysis — building toward SIEM log source understanding.
