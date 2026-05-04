# Encoded Login Key — Cryptography — Easy

**Result: Partial — solved Q1-Q2, could not recover flag**

---

## Overview

C2 traffic capture, single packet payload provided as hex. Four questions: the hex pair that's the key, the math/logical operation, the format of the recovered bytes, and the flag.

---

## My Approach

The 26 leading `dd` bytes basically waved at me — when a stream has that much repetition, the most likely scenario is single-byte XOR where the plaintext starts with all zeros (or all the same byte). Tested it immediately.

```python
xored = bytes(b ^ 0xDD for b in bytes.fromhex(hexstr))
# Result: 26 zero bytes followed by 26 bytes of varied data
```

That gave me Q1 (`dd`) and Q2 (`XOR`) trivially. The trailing 26 bytes were `02 18 01 36 ab 5a 05 be 01 89 01 56 01 81 01 af 05 be 27 80 27 78 27 8f 01 bb`.

---

## Where I Got Stuck

Q3 wants a 3-letter format describing those bytes, and Q4 wants the flag.

I checked the obvious candidates. Not ASCII — bytes have non-printables. Not hex chars. Not base64. Tried UTF-16 BE/LE — got random Unicode codepoints like `Ș Ķ ꭚ ־ Ɖ Ŗ`. Some were dingbats (circled digits) which made me wonder if there was a steganographic angle.

Tried parsing as ASN.1 DER. The first byte `02` is the INTEGER tag, `18` is length 24 — and there were exactly 24 bytes after. So the structure parses as a valid DER INTEGER. But the leading 26 zeros don't fit ASN.1 cleanly. So either DER is right and the zeros are padding, or DER is wrong.

Never confirmed Q3 or recovered Q4. Best guess: format = `DER`.

---

## What I Learned

When the brute force is exhausted and the byte pattern still isn't a recognizable format, the answer is usually a domain-specific encoding (DER, BER, BIP-39, etc.) — and you need to either know it or grind through until something clicks. I'd go straight to ASN.1 parsers next time instead of manual inspection.
