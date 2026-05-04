# Encoded Message — Cryptography — Medium

## Overview

The challenge dropped a wall of base64-looking text and said a flag was hidden in it, with the note that it "should not be read from left to right." That last part immediately told me the string was reversed somehow, but I wasn't sure if the reversal happened before or after the base64 encoding.

## My Approach

First instinct was just to throw it at CyberChef. I pasted the string and hit "Magic" mode — it decoded the base64 just fine but the output was a bunch of garbage bytes with no flag. So reversing it first before decoding was clearly the move.

I reversed the whole string character by character and tried base64 decoding that. Still garbage. At that point I figured there was a third layer — probably XOR since the bytes were all in the high range (0x80+). A lot of CTF challenges do XOR after some encoding to scramble things.

Started scanning the decoded bytes with XOR 0xFF (full bit flip) first since that's the laziest option. That gave something vaguely readable — lowercase letters but with `7` appearing everywhere as what looked like a word separator. That told me the XOR key was close but not quite right.

I noticed `7` = 0x37, and a space is 0x20. The XOR key that maps `7` to space would be `0x37 XOR 0x20 = 0x17`. So I tried: base64 decode the original → reverse the bytes → XOR every byte with `0x97` (which is `0x80 XOR 0x17`).

```python
import base64

msg = "nbnk/uTu+/b59rfu9Pny4uby5fG3/+P+4Lfk5/vy/7fj4vW34/n24fL78uXl..."

decoded = base64.b64decode(msg)
reversed_bytes = bytes(reversed(decoded))
plaintext = bytes(b ^ 0x97 for b in reversed_bytes)
print(plaintext.decode())
```

## The Solution

That popped out clean English text:

> *In the middle of this otherwise ordinary paragraph lies a hidden message. Most of this text is just filler designed to look natural and readable. Careful analysis will reveal the flag: **SKY-KCEQ-7010**. The rest of the content is irrelevant but helps with frequency analysis.*

The "not left to right" hint meant the byte stream was reversed after encoding, and the XOR key was 0x97. Decoding chain: **base64 → reverse bytes → XOR 0x97 → plaintext**.

**Flag: `SKY-KCEQ-7010`**

## What I Learned

The `7`-as-space pattern was the real unlock here — if you look at what character appears where spaces should be, you can back-calculate the XOR key without brute forcing anything.
