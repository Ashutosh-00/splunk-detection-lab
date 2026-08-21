# Splunk Detection Lab — Detection-as-Code

A containerized Splunk environment that ingests self-generated attack telemetry and fires
correlation searches mapped to MITRE ATT&CK. Detection engineering you can clone and run.

> **Status: planned, build starting.** Repo created 2026-08-18. The full build is specified in
> [`PLAN.md`](PLAN.md) (a finishable ~5-evening scope). This README is honest about what exists
> today: the plan and the design. Detections are not claimed until they fire in the committed app.

---

## What it will be

A Splunk Free instance in Docker ingesting two populations of DNS telemetry — genuine
tunneling/exfil traffic from my ENPM693 DNS-tunnel tooling, plus a benign browsing baseline —
with three correlation searches, each documented with its **detection hypothesis**, its
**false-positive profile**, and its **MITRE technique**:

1. DNS tunneling — subdomain length + Shannon entropy + query volume (T1071.004)
2. DGA domains — character entropy + consonant ratio vs a top-1M allowlist (T1568.002)
3. Volumetric exfil — bytes-out per host vs a 7-day baseline (T1048)

Packaged as an installable Splunk app (savedsearches/macros/props + a drill-down dashboard),
with detections exported to **Sigma** for cross-SIEM portability.

## Why this repo exists

Detection engineering is the skill that's hardest to show without a job that already involves
it. This repo is the artifact: self-generated telemetry, detections written as code, honest
about false positives. It reuses my DNS-tunnel work and the honeypot→Splunk ingestion pattern
from prior research.

See [`PLAN.md`](PLAN.md) for the day-by-day build and the "done when" gate for each step.

## Related work

- [`aws-offensive-security`](../aws-offensive-security) — cloud pentest portfolio
- [`ad-attack-detection`](../ad-attack-detection) — AD attacks paired with detections
- [`decode-ai-security`](../decode-ai-security) — GenAI threat model

---

Ashutosh Paikaray · M.Eng Cybersecurity Engineering, University of Maryland
