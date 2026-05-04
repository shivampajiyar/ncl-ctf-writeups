# Wardriving Forensics — Forensics / Network — Medium

**Result: Solved | Points: 100/100**

---

## Overview

Kismet `.kismet` capture from an agent's drive through Raleigh on March 25, 2026. Seven questions about distance traveled, devices probing for sensitive SSIDs, identifying non-consumer hardware, and one trap question about Queclink GPS trackers among 23 deauth alerts.

---

## My Approach

Standard Kismet workflow — pulled GPS waypoints, probe requests, and the alerts table out of the SQLite database. Distance came out to 16.83 km using Kismet's own GPS snapshots (the cleanest authoritative source — raw 1-sec waypoints inflated to 17.26 km from GPS jitter).

For the device questions I filtered probe requests against the `NCDOL_EMP` SSID and got 15 personal devices. Cross-referencing with session duration (>5 min) plus active probing narrowed it to 2 devices:

- `C4:AD:34:20:C8:C9` — Routerboard.com / MikroTik, 402s session
- `20:32:33:09:E2:5C` — Shenzhen Bilian, 316s session

MikroTik is networking gear, not consumer — it was probing for `Verizon-791L-7734`, a Verizon Jetpack hotspot SSID. Bilian's OUI puts the other device in China.

---

## The Solution

The trap was Q7 — "MAC of a Queclink device, one of several falsely flagged among the 23 alerts."

My initial scan grouped 5 MACs by behavior: all locally-administered, all in a 79m bounding box, all 292s burst duration, all marked Unknown manufacturer. Looked like a telematics fingerprint.

But then I checked the OUIs. Locally-administered means the MAC is randomized — typical iPhone/Android probe behavior. Queclink can't have randomized MACs — they're a hardware vendor with registered IEEE blocks.

```bash
pip install manuf --break-system-packages
grep -i 'queclink' /usr/local/lib/python3.12/dist-packages/manuf/manuf
```

```
78:05:41        Queclink    Queclink Wireless Solutions Co., Ltd
D0:9F:D9:80:00:00/28    Queclink    Queclink Wireless Solutions Co., Ltd.
```

Two registered blocks: `78:05:41` (full MA-L) and `D0:9F:D9:8x` (MA-S, 4th byte 80–8F only). The behavioral-fingerprint guess was wrong — those 5 MACs were just randomized phones in the same area.

Re-grepped the alerts table for MACs starting with `78:05:41` or `D0:9F:D9:8` and got the actual Queclink device. The "falsely flagged" framing in the question was the tell — they wanted OUI verification, not pattern-matching.

For the Raleigh PD case (Q2), the bounding box was `35.7355,-78.6800 → 35.7994,-78.6390` between 16:11–16:44 UTC. Queried Raleigh's ArcGIS REST endpoint:

```
https://services.arcgis.com/v400IkDOw1ad7Yad/ArcGIS/rest/services/
Raleigh_Police_Incidents_NIBRS/FeatureServer/0/query
?where=reported_date='2026-03-25'
&geometry=-78.68,35.7355,-78.639,35.7994
&geometryType=esriGeometryEnvelope&inSR=4326&f=json
```

Filtered to the incident closest to the agent's nearest GPS point.

---

## What I Learned

Behavioral fingerprints are hypotheses, not answers. When a CTF says "falsely flagged," that's a hint to verify with hard data — in this case the IEEE OUI registry, not pattern-matching.
