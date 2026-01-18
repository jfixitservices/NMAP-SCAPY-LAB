# Network Reconnaissance and Packet Analysis Lab

## Overview

This repository documents a hands-on ethical hacking and network security exercise conducted as part of an **Ethical Hacking course led by ParoCyber (NetAcad)**. The lab focuses on network reconnaissance, service enumeration, packet capture, packet crafting, and traffic analysis using industry-standard tools.

The objective of this exercise was to understand how information is discovered, analyzed, and interpreted at both the **network and packet level**, and how these techniques are used in real-world cybersecurity operations.

---

## Objectives

* Perform host discovery and port scanning
* Identify running services and service versions
* Conduct OS fingerprinting
* Use Nmap NSE scripts for basic service enumeration
* Capture and analyze network traffic
* Craft, send, and sniff packets programmatically
* Interpret packet data using protocol analysis tools

---

## Tools and Technologies

* **Nmap** – Network scanning and enumeration
* **tcpdump** – Packet capture
* **Wireshark** – Packet and protocol analysis
* **Scapy** – Packet crafting, sniffing, and manipulation
* **Linux (Kali/Ubuntu-based environment)**

---

## Environment Setup

* Attacker machine: Linux-based system with Nmap, Scapy, tcpdump, and Wireshark installed
* Target host: Internal lab host (IP address anonymized for ethical reasons)
* Network interface examples:

  * `eth0`
  * `br-internal`

Ensure you have root or sudo privileges to perform packet capture and active scanning.

---

## Commands and Scripts Used

### Network and System Information

```
ip route
cat /etc/resolv.conf
```

These commands were used to understand network routing and DNS configuration.

---

### Packet Capture

```
sudo tcpdump -i eth0 -s 0 -w jfix.pcap
```

Captures full packet data on the specified interface and saves it to a PCAP file for later analysis.

---

### Nmap Scanning and Enumeration

```
nmap -v
```

Performs a verbose scan to identify open ports.

```
nmap -p21 -sV -A -T4 10.6.6.23
```

Detects service versions, operating system details, and runs basic scripts on FTP (port 21).

```
nmap --script smb-enum-shares.nse -p445 10.6.6.23
```

Enumerates SMB shares to identify misconfigured or exposed file-sharing services.

---

### Packet Analysis

* **Wireshark** was used to open and analyze the captured `jfix.pcap` file
* Filters were applied to isolate protocols such as TCP and HTTP
* Packet contents were inspected to identify communication patterns and potential data exposure

---

### Scapy Packet Sniffing and Analysis

```
from scapy.all import *

sniff(iface="br-internal", filter="tcp", count=10)
```

Captures a limited number of TCP packets on the specified interface.

```
jfix = _
jfix.summary()
```

Displays a summary of captured packets, including protocol and source/destination information.

---

## Results and Observations

* Multiple open ports and running services were identified using Nmap
* Service version detection revealed potential attack surfaces
* SMB enumeration demonstrated how misconfigured services can expose sensitive resources
* Packet captures showed how data travels across the network at the protocol level
* Scapy provided insight into how packets can be crafted, intercepted, and analyzed programmatically

---

## Key Learnings

* Network reconnaissance reveals significant information before exploitation begins
* Packet-level visibility is critical for understanding attacks and defending systems
* Automated tools must be paired with human analysis to interpret results accurately
* These techniques are foundational to penetration testing, incident response, and digital forensics

---

## Ethical Notice

All activities documented in this repository were conducted in a **controlled lab environment** for educational purposes only. No unauthorized systems were scanned or attacked.

---

## Author

**Frey John Wisdom**
Ethical Hacking Student | IT & Data Manager | Cybersecurity Enthusiast

---

## License

This project is intended for **educational and demonstration purposes only**.
