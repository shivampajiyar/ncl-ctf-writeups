# FileFix in the Wild — Threat Intelligence — Medium

**Result: Solved | Points: 15/15 on Q9**

---

## Overview

Multi-part threat intel challenge built around the Acronis writeup on a real FileFix campaign delivering StealC. Nine questions total, mostly TTP extraction mapped to MITRE ATT&CK. Q9 was the killer — 15 points, one shot only: what command does StealC run before deleting itself?

The example format they gave was `bash -c 'rm -rf /tmp/* && exit'` — which I should have read more carefully than I did.

---

## My Approach

Started by reading the Acronis article end to end. It's thorough — covers the loader, Go obfuscation, JPG steganography, StealC capabilities — but doesn't document the literal self-delete command string anywhere. Q9 wasn't going to come from the source article. I had to go hunt it.

First instinct: detonate. Went to Triage and pulled up StealC samples. This is where I burned a lot of time. The Triage UI shows two scores — the overview score (always 10/10 for confirmed StealC) and the per-detonation Behavioral tab score. I assumed I wanted 10/10 on the Behavioral tab. Wrong.

The 10/10 Behavioral runs were all loader/dropper variants where StealC got hollowed into another process and never existed as a standalone file on disk to self-delete. The runs that actually showed the `cmd.exe` self-delete in the process tree scored 7/10 on Behavioral, because the sandbox sees a clean exit. Took me 10+ reports to figure that out.

Once I locked onto the right kind of report (`260426-fb44yadx6z`, sample hash `141beb7dbf...`), I found the command in the process tree under PID 812:

```
"C:\Windows\system32\cmd.exe" /c timeout /t 5 & del /f /q "C:\Users\Admin\AppData\Local\Temp\x141beb...exe
```

No closing quote. I convinced myself this was a "known StealC quirk" — that the malware emits a malformed command string. I was wrong. It was Triage's UI truncating the display.

---

## The Solution

A teammate sent me an ANY.RUN run showing the same command but continuing past where Triage had cut off:

```
... & del "C:\ProgramData\*.dll" & exit
```

That's when it clicked. The Q9 example ending in `&& exit` wasn't decorative — the grader was telegraphing they wanted the full chain. I'd anchored on a truncated string for three iterations.

Went looking for the canonical, RE-derived form. Sekoia.io discovered StealC and published the original reverse-engineering analysis — their Part 2 blog has a section titled "Trace removal" mapped to T1070.004:

```
cmd.exe /c timeout /t 5 & del /f /q "$STEALERPATH" & del "C:\ProgramData\*.dll" & exit
```

Trend Micro's threat encyclopedia (TrojanSpy.Win32.STEALC.A) corroborates with identical structure:

```
"%System%\cmd.exe" /c timeout /t 5 & del /f /q "{Malware File Path}\{Malware File Name}" & del "%ProgramData%\*.dll" & exit
```

Five independent sources, identical structure, only placeholder conventions varying. Submitted the Sekoia form. Got the points.

---

## What I Learned

Sandbox UI truncation is a real trap — if a command string ends weirdly, verify against a RE writeup before trusting it. And when a CTF gives you an example format, read it as a hint about structure, not just syntax.
