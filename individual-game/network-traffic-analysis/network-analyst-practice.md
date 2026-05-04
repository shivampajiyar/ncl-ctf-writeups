# Network Analyst Practice — Network Traffic Analysis — Medium

**Result: Solved | Points: 100/100 | Accuracy: 100%**

---

## Overview

10 pcap files, one per hour, ~70 MB total. Eight questions about identifying devices, services, and traffic patterns on a network — printer make, ethernet chip vendor, what's encrypted on port 1200, IPv6 RDNSS from RAs, NTP servers and stratums, and a sum of IP IDs for packets containing `.local`.

---

## My Approach

Merged all 10 with `mergecap`-style concatenation, then opened in Wireshark. First filter I always reach for on this kind of challenge is `mdns and frame contains "_scanner"` — Bonjour service-type advertisements are gold for device fingerprinting.

That single filter answered three questions at once. Source `10.0.125.96` (Q1), the mDNS TXT record literally said `usb_MFG=Brother` (Q2), and the Ethernet header showed `Src: HonHaiPrecis_33:9c:e8 (f8:da:0c:33:9c:e8)` — Wireshark auto-resolves OUI `F8:DA:0C` to Hon Hai Precision (Q3, also known as Foxconn).

For Q4, `tcp.port == 1200 and tcp.len > 0` showed every payload starting `17 03 03 …`. That's the TLS Application Data record header — answer was just `TLS`.

Q5 was the first real puzzle. Filter `icmpv6.type == 134` for Router Advertisements gave me 843 packets, and I saw two different RDNSS values across two RA variants. The challenge wanted singular. To pick the right one I counted where actual IPv6 DNS queries went — all 150 hit `fd16:4351:1aaf:8::1`, so that's the live one.

Q6 and Q7 were quick. `ntp.flags.mode == 4 and ntp.stratum == 3` returned 23 packets, all from `162.159.200.1` — that's Cloudflare time, the only stratum 3 source. Other public NTP IPs (66.59.198.178, 108.61.56.35, 141.11.234.198) were stratum 2.

---

## The Solution

Q8 was where it got annoying. Filter `ip and frame contains ".local"` returned 76 packets in Wireshark. My byte-match script said 104. **They didn't agree, and that meant something was wrong.**

Counted total packets in the original 10 pcaps vs my merged file: 397,589 vs 280,225. **My merge had silently dropped 117k packets.** scapy's `PcapWriter` was the culprit. Re-merged with dpkt instead, which preserves everything. Reopened in Wireshark — same filter now showed 104 matches, agreeing with the script.

```python
# Both methods now agree
sum(p['_source']['layers']['ip']['ip.id'] for p in exported_json) == 642122
```

Final answer: **642122**.

---

## What I Learned

Two tools should always agree on a count, and when they don't, suspect your merge before you suspect your filter.
