# NCL Spring 2026 — CTF Writeups

**Shivam Pajiyar** | [LinkedIn](https://linkedin.com/in/shivampajiyar) | [GitHub](https://github.com/shivampajiyar)

---

## Results

| Game | Rank | Total Players/Teams | Percentile | Score | Accuracy |
|------|------|---------------------|------------|-------|----------|
| Team | 38 | 341 teams | Top 11% | 2830 / 3000 | 94.7% |
| Individual | 80 | 466 players | Top 17% | 2480 / 3000 | 84.6% |

---

## Team Game — Score Breakdown

| Category | Score | Accuracy |
|----------|-------|----------|
| Cryptography | 360 / 360 | 100% |
| Password Cracking | 355 / 355 | 100% |
| Network Traffic Analysis | 300 / 300 | 100% |
| Log Analysis | 300 / 300 | 95.2% |
| Scanning & Reconnaissance | 300 / 300 | 100% |
| Enumeration & Exploitation | 300 / 300 | 100% |
| Web Application Exploitation | 300 / 300 | 94.4% |
| Open Source Intelligence | 295 / 385 | 94.9% |
| Forensics | 220 / 300 | 66.7% |
| **Total** | **2830 / 3000** | **94.7%** |

---

## Individual Game — Score Breakdown

| Category | Score | Accuracy |
|----------|-------|----------|
| Network Traffic Analysis | 300 / 300 | 100% |
| Scanning & Reconnaissance | 300 / 300 | 94.7% |
| Web Application Exploitation | 300 / 300 | 82.6% |
| Enumeration & Exploitation | 300 / 300 | 68.2% |
| Open Source Intelligence | 385 / 385 | 39.4% |
| Log Analysis | 220 / 300 | 50% |
| Cryptography | 290 / 360 | 48.8% |
| Password Cracking | 170 / 355 | 60% |
| Forensics | 115 / 300 | 54.5% |
| **Total** | **2480 / 3000** | **53.6%** |

---

## Writeups

### Team Game

| Challenge | Category | Difficulty | Result |
|-----------|----------|------------|--------|
| [WitSec](./team-game/network-traffic-analysis/witsec.md) | Network Traffic | Medium | ✅ Solved |

### Individual Game — Forensics

| Challenge | Category | Difficulty | Result |
|-----------|----------|------------|--------|
| [Game Server C2](./individual-game/forensics/game-server-c2.md) | Forensics | Medium | ✅ Solved |
| [Registry Forensics — C2 Decryption](./individual-game/forensics/registry-forensics-c2.md) | Forensics | Medium | ✅ Solved |
| [Wardriving Forensics](./individual-game/forensics/wardriving-forensics.md) | Forensics / Network | Medium | ✅ Solved |
| [FileFix — StealC Threat Intel](./individual-game/forensics/filefix-threat-intel.md) | Threat Intelligence | Medium | ✅ Solved |
| [Liber8tion Registry C2](./individual-game/forensics/liber8tion-registry-c2.md) | Forensics | Medium | ⚠️ Partial |

### Individual Game — Cryptography

| Challenge | Category | Difficulty | Result |
|-----------|----------|------------|--------|
| [Encoded Message](./individual-game/cryptography/01-encoded-message.md) | Cryptography | Medium | ✅ Solved |
| [RTTY Telegram](./individual-game/cryptography/02-rtty-telegram.md) | Cryptography | Hard | ✅ Solved |
| [RSA Signing Oracle](./individual-game/cryptography/03-rsa-signing-oracle.md) | Cryptography | Hard | ✅ Solved |
| [Encoded Login Key](./individual-game/cryptography/encoded-login-key.md) | Cryptography | Easy | ⚠️ Partial |

### Individual Game — Network Traffic

| Challenge | Category | Difficulty | Result |
|-----------|----------|------------|--------|
| [Network Analyst Practice](./individual-game/network-traffic-analysis/network-analyst-practice.md) | Network Traffic | Medium | ✅ Solved |
| [DNS + Network Forensics](./individual-game/network-traffic-analysis/05-network-and-encoding.md) | Network Traffic | Medium | ✅ Solved |

### Individual Game — Web Exploitation

| Challenge | Category | Difficulty | Result |
|-----------|----------|------------|--------|
| [Lottery PRNG](./individual-game/web-exploitation/04-lottery-prng.md) | Web / Cryptography | Hard | ✅ Solved |
| [Pairs Memory Game](./individual-game/web-exploitation/pairs-memory-game.md) | Web Exploitation | Easy | ⚠️ Partial |

> Flags are redacted per NCL competition policy.

---

## Tools Used

- **Wireshark** — packet analysis, protocol dissection, HTTP object export
- **Python** (scapy, dpkt, hashlib, pycryptodome, xml.etree) — scripting, reassembly, custom parsers, decryption
- **Kismet / kismetdb** — wardriving capture analysis
- **Triage / ANY.RUN** — malware sandbox detonation
- **Burp Suite** — web application testing, request interception
- **Hashcat / John the Ripper** — password cracking
- **Nmap** — scanning and enumeration
- **Metasploit** — exploitation

---

## About NCL

The National Cyber League (NCL) is a skill-based cybersecurity competition for students. Challenges cover OSINT, cryptography, password cracking, log analysis, network forensics, web exploitation, and more. Rankings are verified by Cyber Skyline.

---

*GIAC Certified Incident Handler (GCIH) | GIAC Security Essentials (GSEC, 97%) | GIAC Advisory Board Member*
