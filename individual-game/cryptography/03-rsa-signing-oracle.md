# RSA Signing Oracle — Cryptography — Hard

## Overview

Had an encrypted flag file (a 617-digit integer) and access to a signing oracle at `nc services.cityinthe.cloud 9999`. The oracle would sign any message you sent it. The goal was to use the oracle to decrypt the flag.

## My Approach

Connected with nc and got the banner immediately:

```
n = 24185900854479483124139639947868654468404295463005690163597924325448300009045...
e = 65537
Enter message (hex):
```

So it's unpadded RSA with a 2048-bit key and standard public exponent. The oracle computes `m^d mod n` for any message you send it.

The math here is pretty clean once you see it. The flag was encrypted as:

```
c = flag^e mod n
```

RSA signing is literally just:

```
sign(m) = m^d mod n
```

So if I send the ciphertext `c` to the oracle, it computes:

```
sign(c) = c^d mod n = (flag^e)^d mod n = flag^(ed) mod n = flag
```

That's it. Signing the ciphertext IS decryption. No factoring needed, no anything fancy.

I wrote a plain Python socket script since pwntools wasn't available:

```python
import socket

CIPHERTEXT = 4397466382669079252834745579065690348029779098543146195116094941668027681917...

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(('services.cityinthe.cloud', 9999))

# Read banner
banner = b''
while b'>' not in banner:
    banner += s.recv(4096)

# Send ciphertext as hex
ct_hex = hex(CIPHERTEXT)[2:]
s.sendall((ct_hex + '\n').encode())

# Read response
resp = b''
s.settimeout(10)
try:
    while True:
        chunk = s.recv(4096)
        if not chunk: break
        resp += chunk
except socket.timeout:
    pass

print(resp.decode())
```

The response came back as a hex integer. Converted it to bytes:

```python
sig_hex = '534b592d424c43522d31343836'
print(bytes.fromhex(sig_hex).decode())
```

## The Solution

```
SKY-BLCR-1486
```

**Flag: `SKY-BLCR-1486`**

## What I Learned

Unpadded RSA has no security against a signing oracle because signing and decryption are the same operation. PKCS#1 padding exists specifically to prevent this — without it, one query to the oracle decrypts any ciphertext.
