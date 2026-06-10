# Interview Explanation — Day 1: SOC Operations & Network Fundamentals

Use this file to practice answering these questions out loud. Read each question, close the file, and answer without looking.

---

## Recruiter-Level Questions

### Q1: What does a SOC analyst do day-to-day?

**Strong Answer:**
A SOC analyst is responsible for monitoring security alerts, investigating suspicious activity, and containing threats before they escalate. Day-to-day, a Tier 1 analyst spends most of their time triaging alerts from the SIEM — determining whether an alert represents a real threat or a false positive. They look at context: who triggered the alert, what device was involved, what the traffic looked like, and whether there's a pattern. If something looks real, they escalate to Tier 2 for deeper analysis. In my role at Cognizant, I worked across Tier 1 and Tier 2 functions, and one of my key contributions was reducing the volume of false positive alerts by 42% through Splunk correlation rule tuning — which freed the team to focus on genuine incidents.

---

### Q2: What is the difference between an IDS and an IPS?

**Strong Answer:**
An IDS — Intrusion Detection System — monitors traffic and generates alerts when it detects suspicious patterns, but it doesn't block anything on its own. It's a visibility tool. An IPS — Intrusion Prevention System — sits inline in the network and can actively drop or block malicious traffic in real time. Suricata, which I used at Cognizant, can operate in either mode. In our environment, it was configured in IPS mode for critical network segments, which allowed it to interrupt malware callback attempts across 119 endpoints before lateral movement could occur.

---

### Q3: How does a firewall differ from an IDS?

**Strong Answer:**
A firewall enforces access control rules based on IP addresses, ports, and protocols — it decides what traffic is allowed or denied at the network boundary. It doesn't inspect the content of the traffic deeply. An IDS inspects the actual content — the payload — and looks for malicious patterns, signatures, or behavioral anomalies. They're complementary: the firewall is the gate, the IDS is the surveillance camera watching who walks through. At Cognizant I worked with Palo Alto firewalls and Suricata IDS simultaneously — the firewall blocked inbound malicious VPN bursts at the perimeter while Suricata caught malware callbacks that originated internally.

---

## Technical Questions

### Q4: Explain the TCP three-way handshake. Why does it matter in security?

**Strong Answer:**
TCP uses a three-packet process to establish a reliable connection. The client sends a SYN packet. The server responds with SYN-ACK. The client completes with ACK. This creates a stateful session that both sides track.

From a security perspective, this matters for several reasons. Stateful firewalls use this handshake to build session tables — they know which connections were legitimately established and which are spoofed or unexpected. A SYN flood attack — a type of DDoS — overwhelms a server by sending millions of SYN packets without completing the handshake, exhausting the server's connection table. When I revised Palo Alto firewall rules at Cognizant to mitigate brute force VPN attacks, the firewall was monitoring TCP state to identify connection patterns that matched attack signatures.

---

### Q5: Why do security teams monitor DNS traffic?

**Strong Answer:**
DNS is one of the most valuable monitoring channels in a network because it's almost always unencrypted and it reveals intent. Every time a machine tries to connect to something new, it sends a DNS query first. Malware does this too — to resolve command-and-control server addresses, to communicate via DNS tunneling, or through DGA-generated domains.

At Hexaware, I identified a 47 GB data exfiltration attempt specifically by analyzing Zeek DNS logs. The attacker was encoding data into DNS query subdomains — the query strings were unusually long and base64-encoded, which is not normal browsing behavior. Because DNS is logged by default in Zeek and most SIEM platforms, this type of exfiltration is detectable even when the data itself would have been encrypted.

---

### Q6: What is the difference between UDP and TCP? When would you see each in a SOC?

**Strong Answer:**
TCP is reliable and connection-oriented — it uses the handshake, sequence numbers, and acknowledgments to guarantee delivery in order. UDP is connectionless and fast — it fires packets without confirmation, like a radio broadcast. TCP is used for things that need reliability: web browsing, file transfers, email, SSH. UDP is used for speed-sensitive traffic: DNS, VoIP, video streaming, NTP.

In a SOC context, unusual UDP traffic on uncommon ports is a common indicator of tunneling or C2 communication. DNS tunneling specifically uses UDP port 53. ICMP — ping — is its own protocol and is used for reconnaissance. A host that starts pinging dozens of internal IPs in sequence is almost certainly running a network scan.

---

## Scenario-Based Questions

### Q7: Scenario — You see 500 DNS NXDOMAIN responses from a single internal host in 60 seconds. What do you do?

**Strong Answer:**
That pattern is a strong indicator of either a DGA malware infection or an automated network scanner. NXDOMAIN means the queried domain doesn't exist — legitimate user behavior doesn't produce hundreds of those per minute.

My first step would be to pull the full list of queried domains and check if they match a DGA pattern — random-looking strings with no real words. I'd check the host's recent process activity in the EDR tool, look for recently installed software or scripts, and check if the host made any successful DNS resolutions to unusual domains around the same time. I'd isolate the host from the network for containment while the investigation continues, and escalate to Tier 2 with my initial findings. The incident playbook would be followed from that point forward.

---

### Q8: Scenario — A Tier 1 analyst escalates an alert showing an internal workstation making outbound connections on port 4444 to an external IP. What does that tell you?

**Strong Answer:**
Port 4444 is the default Meterpreter reverse shell port in Metasploit. Outbound connections from an internal workstation to an external IP on this port almost certainly indicate a compromised host with an active reverse shell — meaning the attacker has command-line access to that machine right now.

This is a Tier 2/Tier 3 escalation immediately. Actions: isolate the host, preserve memory for forensic analysis, capture the full network conversation in Wireshark or pull PCAP from the network tap, identify the external IP and check threat intelligence feeds, identify the initial compromise vector through EDR process tree analysis, and initiate the incident response playbook. Given the severity — active attacker access — this would involve notifying security leadership and potentially legal/compliance depending on what data the host had access to.

---

## Follow-Up Questions a Senior Interviewer May Ask

### Q9: You mentioned tuning Splunk correlation rules to reduce false positives by 42%. What specifically did you change in the rules?

**Strong Answer to prepare:**
I reviewed the rules with the highest alert volume over a 30-day period. The top false positive generators fell into three categories: rules that triggered on any failed login regardless of count, rules that flagged all PowerShell execution without context, and rules tied to network scanners our own IT team ran on a schedule.

For the login rules, I added a threshold — five failures within ten minutes from the same source — before an alert fires. For PowerShell, I added exclusions for known administrative accounts and signed scripts. For the internal scanner, I whitelisted the scanner's IP range. I then ran each modified rule against 30 days of historical data to verify the false positive rate dropped without removing any true positives from the test set.

---

### Q10: How would you explain a 5-tuple to a non-technical stakeholder like a manager?

**Strong Answer:**
I'd tell them: every piece of network traffic is like a letter. The 5-tuple is the five things on the envelope — who sent it (source IP), who it's addressed to (destination IP), which mailbox it came from (source port), which mailbox it's going to (destination port), and what delivery method was used (protocol — TCP or UDP). Security tools use these five pieces of information to decide whether traffic is expected and legitimate, or suspicious and worth investigating. When a SIEM alerts on a connection, those five fields are usually the first things an analyst checks.
