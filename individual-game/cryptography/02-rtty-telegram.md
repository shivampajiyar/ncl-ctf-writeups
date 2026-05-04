# RTTY Telegram — Signals / Forensics — Hard

## Overview

Got a `.wav` file called `telegram.wav` and had to decode an RTTY (Radio Teletype) transmission buried in it. The challenge asked for the baud rate, encoding type, mark/space state, modulation type, and the flag hidden in the message content.

## My Approach

I opened the file in Python and ran a spectrogram to look at the frequency content. Two clear tones showed up — one around 1594 Hz and one around 1406 Hz with a 188 Hz shift between them. That's a textbook RTTY FSK setup. The mark frequency (logical 1) was 1594 Hz and space (logical 0) was 1406 Hz.

```python
import numpy as np
import wave

with wave.open('telegram.wav') as w:
    samples = np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(np.float32)
    sr = w.getframerate()
```

Baud rate was 45.45 — classic RTTY. I confirmed this by measuring the duration of individual bit pulses.

The hard part was actually decoding the ITA2 (Baudot) characters. My first decoder used falling-edge detection to find start bits, which worked but kept picking up false positives inside stop bits. The decoded message came out garbled with `1746!11` where the third cat name should have been — clearly wrong.

The fix was switching to a proper Goertzel-based decoder that evaluated mark/space power one bit at a time at the exact baud rate instead of chasing edges:

```python
def goertzel_power(signal, target_freq, sample_rate):
    N = len(signal)
    k = round(N * target_freq / sample_rate)
    w = 2 * np.pi * k / N
    coeff = 2 * np.cos(w)
    s1, s2 = 0.0, 0.0
    for x in signal:
        s = x + coeff * s1 - s2
        s2, s1 = s1, s
    return s2**2 + s1**2 - coeff * s1 * s2

spb = sr / 45.45  # samples per bit
for bit_idx in range(n_bits):
    seg = samples[int(bit_idx * spb):int((bit_idx + 1) * spb)]
    bit = 1 if goertzel_power(seg, 1594, sr) > goertzel_power(seg, 1406, sr) else 0
```

ITA2 decodes as: start bit (space/0), 5 data bits LSB first, 1.5 stop bits (mark/1). LTRS and FIGS shift characters switch between letter and figure modes.

## The Solution

The Goertzel decoder came out clean:

> *IN ACCORD WITH THE WISHES OF THE LIBERATION MOVEMENT, YOUR CAT SKY DASH KITT DASH UYQQ HAS BEEN LEFT THE SUM OF ONE MILLION DOLLARS*

The three cat names separated by "DASH" were **SKY**, **KITT**, and **UYQQ**. In FIGS mode UYQQ decodes as U=7, Y=6, Q=1, Q=1 → **7611**.

**Flag: `SKY-KITT-7611`**

**Q&A answers:**
- Baud rate: `45.45`
- Encoding: `Baudot` (ITA2)
- Mark state: `1`
- Modulation: `FSK`

## What I Learned

The difference between falling-edge detection and proper bit-rate sampling matters a lot with RTTY. The Goertzel algorithm is the right move — it measures actual tone energy at exact sample positions rather than guessing from transitions.
