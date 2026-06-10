# Day 1 — SOC Operations & Network Traffic Analysis

**Module:** 01 — SOC & SIEM Log Analysis  
**Topic:** Network Fundamentals, TCP/IP, Wireshark Packet Analysis  
**Date Completed:** <!-- Add your date here -->  
**Duration:** ~90 minutes  

---

## Objective

Understand how a Security Operations Center (SOC) functions and how network traffic flows at the packet level. This is the foundational knowledge behind every tool on my resume — Splunk, Suricata, Zeek, CrowdStrike, and all SIEM platforms operate on network logs and packet data. An analyst who cannot read a packet cannot credibly investigate an alert.

---

## Resume Connection

This lab directly supports the following resume bullets:

| Resume Bullet | Connection |
|---|---|
| *Minimized alert noise in Splunk SIEM by restructuring correlation rules* | SIEM alerts are built on log data sourced from network traffic. Understanding that traffic is step one. |
| *Interrupted malware callbacks by tuning Suricata IDS signatures* | Suricata inspects packets. This lab shows what those packets look like before a signature fires. |
| *Identified anomalous DNS activity through Zeek analytics* | Zeek parses raw packet captures into structured logs. This lab demonstrates the underlying DNS packets Zeek analyzes. |
| *Shortened incident triage by automating log parsing in Python* | Log parsing begins with understanding what fields a packet contains — IP, port, protocol, timestamp. |
| *Reduced SOC queue backlog by drafting structured incident playbooks* | Playbooks follow the same triage path this lab teaches: identify source, destination, protocol, behavior. |

---

## Tools Used

| Tool | Purpose | Cost |
|---|---|---|
| Wireshark | Packet capture and analysis | Free — wireshark.org |
| neverssl.com | HTTP test site (unencrypted traffic for easy analysis) | Free web resource |
| Local network interface | Capture surface | Your own machine |

---

## Lab Environment

- **OS:** Windows 10/11, macOS, or Linux (Wireshark runs on all three)
- **Network:** Any active internet connection
- **Credentials required:** None
- **Legal:** Capturing traffic on your own machine and network is fully legal and safe

---

## Key Concepts Covered

### SOC Tier Structure
```
Tier 1 — Alert Triage
  └── Receives SIEM alerts, investigates context, filters false positives
  
Tier 2 — Threat Analysis
  └── Deep investigation, threat hunting, escalated incidents
  
Tier 3 — Incident Response & Forensics
  └── Containment, eradication, recovery, root cause analysis
```

### TCP/IP 5-Tuple
Every network connection is identified by five values. These appear in every SIEM alert and every log line:
```
Source IP       →  Where the traffic came from
Destination IP  →  Where it's going
Source Port     →  Application port on the sender
Destination Port→  Application port on the receiver
Protocol        →  TCP, UDP, ICMP, etc.
```

### TCP Three-Way Handshake
```
Client  ──── SYN ────►  Server     (I want to connect)
Client  ◄─ SYN-ACK ──   Server     (OK, connecting)
Client  ──── ACK ────►  Server     (Connection established)
```

### DNS Resolution Flow
```
Browser needs: neverssl.com
  1. Check local cache → not found
  2. Ask DNS resolver (your ISP or 8.8.8.8)
  3. Resolver queries root → TLD → authoritative nameserver
  4. Returns IP address
  5. Browser connects to that IP
```

---

## Lab Steps

See [`lab-report.md`](./lab-report.md) for the full step-by-step lab execution and findings.

---

## Files in This Folder

```
day1-network-fundamentals/
├── README.md                    ← This file — project overview
├── lab-report.md                ← Detailed findings from the Wireshark lab
├── commands.md                  ← All Wireshark filters and display filters used
├── screenshots/
│   ├── 01-dns-filter.png        ← DNS query capture (add yours here)
│   ├── 02-tcp-handshake.png     ← SYN/SYN-ACK/ACK capture
│   └── 03-http-get.png          ← HTTP GET request in plaintext
└── sample-logs/
    └── sample-dns-queries.txt   ← Sample DNS log for reference
```

---

## Interview Explanation

> **Q: Walk me through what a SOC analyst does when an alert fires.**

When an alert fires in the SIEM, a Tier 1 analyst starts by examining the context — source IP, destination IP, the user account involved, time of day, and which detection rule triggered. We check whether the IP is internal or external, pull up the user's activity history, and cross-reference the indicator against threat intelligence feeds.

If the traffic pattern looks suspicious — unusual port, geo anomaly, known bad IP — we escalate to Tier 2 for deeper investigation. If it matches a known false positive pattern, we document it and tune the rule to reduce future noise.

At Cognizant, I spent time restructuring Splunk correlation rules specifically to reduce that Tier 1 noise — we cut false positives by 42% in the first quarter, which meant analysts could focus their time on alerts that actually represented real threats.

---

## STAR Answer

**Situation:** When I joined the SOC at Cognizant, the team was dealing with significant alert fatigue. Analysts were spending a large portion of each shift triaging alerts that turned out to be false positives, which delayed investigation of real incidents.

**Task:** My responsibility was to improve the quality of alerts flowing into the SOC — specifically to reduce false positives without causing analysts to miss genuine threats.

**Action:** I audited the highest-volume correlation rules in Splunk, identified which rules had the worst signal-to-noise ratios, and added field-based conditions, threshold logic, and whitelist exclusions tailored to our environment. I also standardized the alert naming convention to improve routing and triage speed.

**Result:** False positives dropped by 42% within the first quarter. SOC queue backlog decreased, and analyst throughput on real incidents improved measurably. The team used the time savings to begin proactive threat hunting, which had not been feasible before.

---

## Lessons Learned

1. Every tool in cybersecurity — SIEM, IDS, EDR — is ultimately processing network packets or logs derived from them. Understanding the packet level is non-negotiable.
2. The TCP 3-way handshake is referenced in nearly every network security concept: connection tracking, stateful firewall rules, SYN flood attacks, and TCP session hijacking all depend on this.
3. DNS traffic is almost never encrypted on internal networks. This is why Zeek DNS analytics is so effective for detecting exfiltration — the data is readable.
4. Wireshark filters are a transferable skill — the display filter syntax is similar to how Splunk SPL and Zeek log queries work conceptually.

---

## Commit Message

```
Add Day 1: SOC operations and Wireshark network analysis lab
```
