# WitSec — Network Traffic Analysis — Medium

**Result: Solved | Points: 100/100 | Accuracy: 100%**

---

## Overview

NCL had us looking at `witsec.pcap` — story was suspicious HTTP traffic captured near a high-value asset at a cafe. Five questions: identify the transport protocol, the upload method/URI, count the endpoints, figure out the per-chunk integrity check, and extract the flag.

---

## My Approach

Opened in Wireshark first — that's always step zero. Frame 1 was `49164 → 8080 [SYN]`, all TCP, all loopback. Q1 (TCP) and Q2 (`POST /upload`, visible right in the Info column) were free.

Then I went straight to **Statistics → HTTP → Requests** because that's the fastest way to count distinct URIs. Five came up: `/upload` (1000 requests), `/health`, `/status`, `/api/check`, `/`. Q3 done.

For Q4 I clicked into a POST body and stared at the bytes pane. First 4 bytes incremented across uploads — that's a chunk index. Next 4 looked like a hash. I didn't bother guessing — wrote a tiny Python loop that tested MD5/SHA1/SHA256/CRC32 each truncated to 4 bytes against the data portion of chunk 0. SHA256[:4] matched on the first try.

```python
hashlib.sha256(data).digest()[:4] == claimed_checksum  # True
```

---

## The Solution

For Q5 I needed to reassemble all 1000 chunks back into whatever file they were carrying. **File → Export Objects → HTTP → Save All** dumped everything to a folder, then I wrote a script to strip the 8-byte header and concatenate by chunk index.

First attempt was a corrupt PNG — only ~501 chunks validated. That confused me for a bit. The issue turned out to be that the client was reusing source ports across new connections, and my naive per-flow reassembly was merging data from two different TCP sessions. Fix: split sessions at every SYN packet so each new SYN starts a fresh "session" key.

```python
if syn_only(packet):
    session_id[key] += 1
```

That gave me all 1000 chunks. Sorted by index, concatenated, saved as `flag.png`. `file flag.png` confirmed valid PNG, 8930×4696 (huge).

Opened it in Preview. Took a second to see — the actual image was a Hide-the-Pain-Harold meme collage with vertical text labels stamped on the side panels. Zoomed in and the labels read the flag.

---

## What I Learned

TCP source-port reuse will silently corrupt your reassembly if you key flows by 5-tuple alone — split on SYNs, always.
