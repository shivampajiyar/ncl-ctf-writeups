# Registry Forensics — Forensics — Medium

**Result: Solved | Points: 100/100**

---

## Overview

Got handed a `software.zip` containing a SOFTWARE registry hive. Seven questions total, escalating from basic host identification to recovering the decrypted FQDN of a C2 server whose host was stored encrypted in the registry.

---

## My Approach

The first five questions were standard hive forensics — hostname, user account, identifying malware-planted keys, and finding the encrypted C2 value. Hostname came from the usual ComputerName key, user from the ProfileList SID lookup (`S-1-5-21-1668749190-1876245344-1689158351-1001`, RID 1001 = first interactively created account = `Intern1`).

The interesting part was the malware staging. Under `SOFTWARE\Microsoft\SQMClient` I found four values that didn't belong on a normal SQM telemetry key:

```
ConfigPath  = C:\Users\Public\svchost.exe
CacheMap    = \Classes\Installer
SessionMap  = \WBEM
Token       = (32 base64 chars → 24 raw bytes)
```

Following `CacheMap` to `SOFTWARE\Classes\Installer` I found a `REG_SZ` value named `Upload` containing `z52WCARnmTq/urIdoGXYQxjscCyMZf0SpOzoNj9edVTiCw==`. That's the encrypted C2. `Classes\Installer` normally only has `Products`/`Patches`/`Features`/`Components`/`UpgradeCodes` subkeys — a direct REG_SZ value sitting there is anomalous.

Q1–Q5 locked in. Q6 (encryption method) and Q7 (decrypted FQDN) is where I burned hours.

---

## The Solution

Base64 decoded → 34 bytes. Shannon entropy ~4.97. I threw everything at it: XOR keylen 1–16, RC4 with every string in the hive, AES-128/256 in ECB/CBC/CTR/CFB/OFB/GCM with all obvious key candidates, 3DES, ChaCha20, ChaCha20-Poly1305, base64 alphabet shifts. Nothing.

I almost gave up and wrote it off as "needs the binary at `C:\Users\Public\svchost.exe`." But I only had `software.zip` — the answer had to be in the hive.

Going back to my notes I noticed I'd chased `CacheMap = \Classes\Installer` and just... never followed `SessionMap = \WBEM`. Stopped one pointer short. The legit WMI key is `SOFTWARE\Microsoft\Wbem`, not a top-level `\WBEM`, so I'd dismissed it as garbage. But `\WBEM` was a relative-path hint — the malware was pointing me to where in the legit Wbem tree to look.

Sure enough, under `SOFTWARE\Microsoft\Wbem` there was a non-standard `SessionId` REG_BINARY value, exactly 12 bytes — nonce-sized. Wbem normally has `BUILD`, `Installation Directory`, `MOF Self-Install Directory`. Never a `SessionId`. Planted there to blend in.

That's when the 34-byte ciphertext made sense: 18 bytes plaintext + 16 byte Poly1305 tag. Every pure-cipher attempt had failed structurally before it ever had a chance.

Decoded `Token` (32 bytes) as the ChaCha20 key, `SessionId` (12 bytes) as the nonce, ran ChaCha20-Poly1305 on the 18+16 ciphertext+tag:

```
havocC2.liber8tion
```

`havocC2` for the [Havoc C2 framework](https://havocframework.com/), `liber8tion` as the lab domain.

---

## What I Learned

When something looks like a dead-end dangling pointer, walk it anyway — split-key designs deliberately spread material across keys that look unrelated. And ciphertext lengths that don't fit your cipher are telling you the cipher is wrong, not that the data is corrupt.
