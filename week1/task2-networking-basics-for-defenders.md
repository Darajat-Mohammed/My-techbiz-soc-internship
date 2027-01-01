# Week 1, Task 2: Networking Basics for Defenders

**Series:** Inside a SOC Internship: From Zero to Analyst  
**Programme:** TechBiz Academy SOC Analyst Internship, Cohort B-505  
**Reference:** TBS-INT-2026-4616  
**Author:** Darajat Mohammed  
**Date:** 22nd December 2026  
**Companion article:** [Hashnode](https://darajat.hashnode.dev/what-a-soc-analyst-sees-in-every-packet-networking-for-defenders)

> **Series note:** This is the second entry in my internship series. Each report documents method, reasoning, and verified lab work so future readers and beginners can follow the same path. No flags or quiz answers are included where they would spoil a TryHackMe room.

---

## Objective

Understand computer networking from a SOC defender's perspective: how data flows across the OSI model, how devices identify and reach each other, how DNS resolves names to IP addresses, and how to distinguish normal traffic from suspicious activity.

Core pillars:

1. **OSI and TCP/IP Models:** mapping the seven layers, encapsulation, and the TCP three-way handshake.
2. **Ports and Protocols:** identifying the 10 most security-relevant ports and why defenders watch them.
3. **DNS Resolution:** following the full path from local cache to authoritative nameserver.
4. **Traffic Baseline:** comparing normal vs suspicious network behaviour in logs and packet flows.

---

## Scope and Ethics

All practical work was completed inside TryHackMe’s sandboxed rooms and simulated network labs. No external networks were scanned. Quiz answers and flags are omitted to preserve room value for other learners.

---

## Environment

- Platform: TryHackMe (browser-based labs)
- Rooms: **What is Networking?**, **Introductory Networking**, **DNS in Detail**
- Tools and commands: `ping`, `traceroute`, `whois`, `dig`, `nslookup`, `ip a`, `ipconfig`
- Practical target: Internal TryHackMe lab network and simulated `website.thm` DNS records

---

## Section 1: OSI 7 Layers and Encapsulation

### Concept

The **OSI (Open Systems Interconnection)** model is a seven-layer theoretical framework used to understand how data moves from an application on one host to an application on another. The **TCP/IP model** is the four-layer practical suite modern networking uses.

| OSI Layer | Function | Common Protocols / Devices |
|---|---|---|
| **7. Application** | Interface for user applications; handles network requests | HTTP, HTTPS, DNS, FTP, SMTP, SMB |
| **6. Presentation** | Translates data format; handles encryption and compression | SSL/TLS, JPEG, MP4, ASCII |
| **5. Session** | Establishes, manages, and synchronises sessions | NetBIOS, RPC, SIP |
| **4. Transport** | Splits data into segments or datagrams; flow and reliability | TCP, UDP |
| **3. Network** | Logical addressing (IP) and path selection (routing) | IPv4, IPv6, ICMP, IPsec, Routers |
| **2. Data Link** | Physical addressing (MAC), framing, error detection | Ethernet, ARP, Switches |
| **1. Physical** | Converts binary data to electrical or optical signals | Cables, Hubs, NICs |

### Encapsulation and the TCP Three-Way Handshake

As data moves down the OSI layers, each layer adds a header (and a trailer at Layer 2). The encapsulated unit changes name at each step:

- Layers 7 to 5: **Data**
- Layer 4: **Segment** (TCP) or **Datagram** (UDP)
- Layer 3: **Packet**
- Layer 2: **Frame**
- Layer 1: **Bits**

On the receiving side, de-encapsulation reverses the process.

For reliable TCP connections, a **three-way handshake** occurs before data is sent:

1. Client sends **SYN**
2. Server responds with **SYN/ACK**
3. Client sends **ACK**

Defenders watch for incomplete handshakes, floods of SYN packets (SYN flood), and unusual port connections during this phase.

### What I did

1. Completed **TryHackMe Introductory Networking (100%)**.
2. Studied the OSI and TCP/IP layer mappings, encapsulation/de-encapsulation, and TCP three-way handshake.
3. Mapped common protocols to their respective layers.

### What I learned

- The OSI model is a lens for troubleshooting and detection; the TCP/IP model is what actually runs in the real world.
- Encapsulation explains why a packet capture at one layer looks different from another.
- The three-way handshake is both how connections start and how defenders spot SYN floods or port scanners.

---

## Section 2: Device Identification and MAC Spoofing

### Concept

Devices on a network have two identifiers:

- **IP Address (Logical):** Can change depending on the network. Divided into four octets (IPv4) or 128-bit hexadecimal (IPv6).
- **MAC Address (Physical):** Twelve-character hexadecimal address burned into the network interface card (NIC) by the manufacturer (for example, `04:9E:44:99:A3:12`).

### Defensive Reality: MAC Spoofing

Even though MAC addresses are physically assigned, software can spoof them. In the hotel Wi-Fi lab:

- Alice had paid for Wi-Fi, so her traffic passed.
- Bob had not paid, so the router blocked his packets.
- Changing Bob’s MAC address to match Alice’s caused the router to allow his traffic through.

### What I did

1. Completed **TryHackMe What is Networking? (100%)**.
2. Studied private vs public IP addressing, IPv4 vs IPv6, MAC address structure, and MAC spoofing.
3. Tested connectivity using `ping -c 4 8.8.8.8` (4 packets transmitted, 4 received, 0% packet loss, average RTT 9.428 ms).

### What I learned

- Relying solely on MAC addresses for access control is insecure because MAC spoofing bypasses poorly designed filters.
- Private IPs identify local hosts; public IPs identify the network on the internet.
- A single log entry rarely tells the story; correlating IP, MAC, and authentication logs reveals spoofing.

---

## Section 3: 10 Common Ports and Protocols

| Port | Protocol | Transport | Defensive / SOC Significance |
|---|---|---|---|
| **22** | SSH | TCP | Secure remote admin; brute-force and lateral movement target |
| **80** | HTTP | TCP | Unencrypted web; plaintext credentials and web attacks |
| **443** | HTTPS | TCP | Encrypted web traffic; inspect TLS certificates and exfiltration |
| **53** | DNS | UDP/TCP | Name resolution; monitor for DNS tunneling and C2 callbacks |
| **445** | SMB | TCP | Windows file sharing; ransomware and lateral movement target |
| **3389** | RDP | TCP | Remote Desktop; brute-force and ransomware entry point |
| **21** | FTP | TCP | Unencrypted file transfer; cleartext credentials |
| **25** | SMTP | TCP | Email transfer; abused for spam, spoofing, phishing |
| **110** | POP3 | TCP | Legacy email retrieval; unencrypted versions leak credentials |
| **143** | IMAP | TCP | Modern email retrieval; monitor suspicious mailbox access |

### What I learned

- SOC analysts memorise not just what a port does, but what attacks target it.
- Unexpected open ports or spikes in failed connections to 22, 445, or 3389 are high-priority alerts.

---

## Section 4: DNS Resolution Flow and Record Types

### Concept

DNS translates human-readable domain names into IP addresses.

Domain hierarchy:

- **TLD:** `.com`, `.org`, `.co.uk`
- **Second-Level Domain:** `tryhackme` in `tryhackme.com`
- **Subdomain:** `admin` in `admin.tryhackme.com`

Common DNS record types:

- **A:** IPv4 address
- **AAAA:** IPv6 address
- **CNAME:** canonical name (points to another domain)
- **MX:** mail server address with priority
- **TXT:** free-text data (SPF, DMARC, verification tokens)

### Resolution Flow

1. **Local Hosts File and Cache:** Check local mapping and cached records first.
2. **Recursive DNS Server:** Usually provided by ISP; checks its own cache.
3. **Root Name Servers:** Directs the query to the correct TLD server.
4. **TLD Server:** Directs the query to the authoritative nameserver.
5. **Authoritative Nameserver:** Holds the actual DNS records and returns the answer.
6. **Caching:** Recursive server caches the result according to the record’s **TTL** (Time To Live, in seconds) and returns it to the client.

### Practical Work (DNS in Detail)

Completed **TryHackMe DNS in Detail (100%)**. Using `nslookup` in the lab:

- `nslookup --type=CNAME shop.website.thm` returned `shops.myshopify.com`.
- `nslookup --type=TXT website.thm` returned the TXT record token.
- `nslookup --type=MX website.thm` returned mail exchanger `30 alt4.aspmx.l.google.com` (priority 30).

### What I learned

- DNS logs are gold for defenders: unusual TXT lookups or long random subdomains often indicate DNS tunneling or malware C2.
- TTL controls caching duration; sudden TTL changes can indicate DNS poisoning or misconfiguration.

---

## Section 5: Normal vs Suspicious Traffic (Defender Perspective)

| Scenario | Normal Traffic | Suspicious Traffic (SOC Red Flag) |
|---|---|---|
| **DNS Traffic** | User queries internal DNS for `google.com` and receives normal A record | Workstation sends hundreds of TXT queries with long random subdomains to unknown IP (DNS tunneling/C2) |
| **Network Ports** | Employee connects via HTTPS (443) during business hours or RDP to known admin host | External IP scanning ports sequentially (22, 80, 443, 445, 3389) or RDP brute-force at 3:00 AM |
| **Protocol Use** | Normal SMB traffic between file server and domain-joined PCs | SMB (445) lateral movement between workstations to admin shares followed by large outbound transfers |

---

## Key Takeaways

| Concept | Operational Meaning |
|---|---|
| OSI 7 layers | Maps protocols, encapsulation, and troubleshooting layers |
| Encapsulation | Data/Segment/Packet/Frame/Bits changes at each layer |
| TCP 3-way handshake | SYN, SYN/ACK, ACK establishes connection |
| IP vs MAC | Logical vs physical identity; MAC can be spoofed |
| Common Ports | 22, 80, 443, 53, 445, 3389 are prime SOC monitoring targets |
| DNS Resolution | Cache → Recursive → Root → TLD → Authoritative → Cache (TTL) |
| Normal vs Suspicious | Baselines + anomalies drive detection |

---

## Lessons Learned

- Understanding network layers and protocols is non-negotiable for detecting attacks.
- Encapsulation and the TCP handshake explain how traffic looks at different layers in packet captures and logs.
- MAC spoofing proves why network access control cannot rely on physical addresses alone.
- DNS is both a critical service and a common attack vector; monitoring DNS logs catches C2 and tunneling.
- A defender without a baseline cannot spot anomalies. Knowing normal DNS, port, and SMB behaviour is half the battle.

---

## Evidence

- TryHackMe **What is Networking?** completed at 100%.
- TryHackMe **Introductory Networking** completed at 100%.
- TryHackMe **DNS in Detail** completed at 100%.
- Practical terminal outputs: `ping -c 4 8.8.8.8` (0% packet loss), `nslookup` CNAME/TXT/MX records, MAC spoofing lab.

---

## Next Steps

- Move to Week 1, Task 3: Lab Setup (VirtualBox + Kali Linux + Windows VM).
- Build the isolated `SOC-Lab` internal network to capture and inspect real traffic for upcoming log tasks.

---

*Part of the Inside a SOC Internship series. Companion article on Hashnode, [link](https://darajat.hashnode.dev/what-a-soc-analyst-sees-in-every-packet-networking-for-defenders)*

*Until then, keep exploring, keep experimenting, keep learning.*
