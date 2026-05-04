# DNS + Network Forensics — Network Traffic Analysis — Medium

## Overview

A pcap file with DNS traffic and TLS with provided key logs. Multiple sub-questions about the packet capture including protocol identification, IP addresses, server versions, and financial protocol details.

## My Approach

Opened the pcap in Python with Scapy and started pulling answers systematically.

**DNS challenge (capture.pcap):**

```python
from scapy.all import rdpcap, DNS, DNSQR, DNSRR

pkts = rdpcap('capture.pcap')
for p in pkts:
    if p.haslayer(DNS):
        if p[DNS].qd:
            print("Query:", p[DNS].qd.qname.decode())
        if p[DNS].an:
            print("Answer:", p[DNS].an.rdata)
```

Found `www.wikipedia.com` as the queried domain, 2 answer records, `ncreder-lb.wikimedia.org` as the response, `10.0.0.1` as the IP. UDP port 53. OUI from the MAC was `74:24:9f`. TTL was 64.

**Payment gateway (TLS with key log):**

Loaded the pcap with TLS decryption using the provided `tls_keys.log` and found nginx version in the server headers, a transaction ID `SKY-IDVS-8461`, gzip content encoding, and the BREACH vulnerability (compression + encryption = information leak).

**ISO 8583 financial protocol (transactions.pcap):**

ISO 8583 is the international standard for financial transaction messages — same format ATMs use. The standard was published in 1987. Parsed the packet data to find 4 unique PANs (Primary Account Numbers) and a STAN (System Trace Audit Number) of `918939`.

## What I Learned

TLS key log files from browsers let you decrypt TLS traffic in Wireshark retroactively. ISO 8583 isn't something you see often but the packet structure is pretty readable once you know the bitmap field format.

---

# Number Encoding — Cryptography — Easy/Medium

## Overview

A sequence of decimal numbers that encoded a secret message. The challenge said the numbers used "different number bases."

## My Approach

The number sequence was:
```
140 154 167 145 164 172 160 213 172 154 153 153 213 163 158 147...
```

`213` appeared constantly — almost certainly a space character (ASCII 32). If `213 = space`, then the offset is `213 - 32 = 181`.

```python
nums = [140, 154, 167, 145, 164, 172, 160, 213, ...]
result = ''.join(chr(n - 181) for n in nums)
```

That came out as readable text. The answer was the decoded message.

## What I Learned

When you see one number appearing way more than others in an encoding challenge, it's almost always a space. Back-calculate the offset from there.

---

# Base64 Decoding — Cryptography — Easy

## Overview

Two encoded strings, one straight base64 and one double encoded (hex then base64 twice).

## My Approach

**Q1:** `V2UgbXVzdCBjaGFuZ2Ugb3VyIHBhc3N3b3JkcyBldmVyeSBldmVyeSA3NyBkYXlz`

```bash
echo "V2UgbXVzdC..." | base64 -d
# We must change our passwords every every 77 days
```

**Q2:** `54335679494739775a584a6864476c76626942...`

```python
import binascii, base64
step1 = bytes.fromhex(hex_string)  # hex decode
step2 = base64.b64decode(step1)    # base64 decode
step3 = base64.b64decode(step2)    # base64 decode again
```

Double base64 wrapped in hex. The final answer was the operation launch time.

## What I Learned

When base64 doesn't give clean output, try one more layer. "Different number bases" in the challenge title was a hint that multiple encoding formats were stacked.
