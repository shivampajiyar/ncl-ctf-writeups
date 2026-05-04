# Liber8tion Registry C2 — Forensics — Medium

**Result: Partial — identified anomalous registry value, could not decrypt C2 host**

---

## Overview

Given `software.zip` containing `software.xml` (121 MB Windows SOFTWARE registry hive exported as XML). Find the registry value containing the encrypted C2 host, identify the value type and encryption, recover the FQDN.

---

## My Approach

Standard registry-malware hunt. Loaded the file streaming with `xml.etree.ElementTree.iterparse` because 121 MB doesn't fit in memory comfortably. First pass enumerated top-level keys: 16 of them, all standard Microsoft / vendor stuff.

Second pass was a recent-modification scan — anything modified during the suspected attacker window. Most recent timestamps `2026-03-09T23:41:57Z` were all standard scheduled tasks (UpdateOrchestrator, Autochk\Proxy, Sysmain). Nothing custom-looking.

Then standard persistence locations: Run, RunOnce, Winlogon, Image File Execution Options, AppInit_DLLs, Active Setup. All clean. Keyword grep for `liber8`, `liber`, `c2`, `cobalt`, `meterpreter`, `beacon`, `implant` — zero direct hits.

---

## The Solution (Partial)

The closest I got was a strict-base64 + non-standard-path scan. One value stood out:

```
Path: HKLM\SOFTWARE\Classes\Installer
Name: Upload
Type: REG_SZ
Data: z52WCARnmTq/urIdoGXYQxjscCyMZf0SpOzoNj9edVTiCw==
```

`Classes\Installer` normally only contains sub-keys (Dependencies, Features, Products, UpgradeCodes) — never a direct value. A value named `Upload` here is anomalous. Decoded, it's 34 bytes of high-entropy binary.

Ran every reasonable decryption against it: single-byte XOR (all 256 keys), repeating-key XOR with `liber8tion`, `liberation`, `Upload`, `Installer`, `c2`, `beacon`, etc. RC4 with the same key list. AES doesn't fit (34 isn't 16-aligned). Nothing produced an FQDN.

My answers: value name = `Upload`, type = `REG_SZ`, encryption = probable RC4. Never recovered the plaintext FQDN.

---

## What I Learned

When you can find the encrypted blob but not the key, the missing context is usually elsewhere in the artifact — MachineGuid, ProductId, or a companion binary you should reverse-engineer for the embedded key. Next time I'd look for a companion PE before burning time on keyspace bruteforce.
