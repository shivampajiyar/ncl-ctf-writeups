# Game Server C2 — Forensics — Medium

**Result: Solved | Points: 100/100 | Accuracy: 100%**

---

## Overview

NCL Cyber Command challenge. The brief was that liber8tion was hiding C2 comms inside game traffic, and we'd intercepted a pcap from one of their hackers. Given a single `game.pcap`, find what game it is, dig into the protocol, and pull the flag out of whatever they were saying.

---

## My Approach

First thing I did was open the pcap in Wireshark and look at frame 1. Saw `34658 → 25565 [SYN]`. Port 25565 is the default Minecraft Java Edition port — knew that one immediately. Q1 (server IP), Q2 (port), Q3 (game) were free.

Frame 4 had this 18-byte payload: `11 00 86 06 0a 31 30 2e 30 2e 32 2e 31 32 35 63 dd 02`. I knew Minecraft uses VarInts for length prefixes. So `11` = 17, the length. `00` = packet ID (Handshake). `86 06` is a VarInt: `6 | (6<<7) = 774`. The `0a` is a string length, followed by `10.0.2.125`, then `63 dd` = 25565, then `02` = next state (Login). That cleanly gave me Q4 (VarInt), Q5 (max 5 bytes), Q6 (774).

Frame 5 was the Login Start. Bytes started `18 00 06 6c 69 62 65 72 38 …` — string length 6, then ASCII `liber8`. Q7 done.

---

## The Solution

For Q8–Q11 I needed actual chat messages. Wireshark won't dissect chat fields for arbitrary protocol versions, so I dumped both TCP directions to binary files and wrote a quick VarInt-aware parser:

```python
def read_varint(buf, pos):
    val = 0; shift = 0
    while True:
        b = buf[pos]; pos += 1
        val |= (b & 0x7F) << shift
        if not (b & 0x80): return val, pos
        shift += 7
```

Searched the server-to-client stream for `SKY-` as a byte sequence. Got one hit. Packet ID was `0x3F` — clientbound Player Chat Message for protocol 774. Q9 confirmed.

Pulled all `0x3F` packets and extracted the message field from each:

| # | Sender | Message |
|---|--------|---------|
| 0 | liber8 | h3y |
| 1 | liber9 | y0 |
| 2 | liber8 | what's the flag |
| 3 | liber9 | [REDACTED-1] |
| 4 | liber9 | [REDACTED-2] |
| 5 | liber9 | [REDACTED-3] |
| 6 | liber8 | tks |

Second sender UUID belonged to `liber9` — Q8. Seven unique messages — Q10. Flag was liber9's three split messages concatenated — split deliberately so it wouldn't trigger naive keyword filters.

---

## What I Learned

A "custom protocol" challenge isn't custom if you've seen the game before — knowing port 25565 saved me an hour of dissecting framing from scratch.
