# Splunk Detection Lab — one-week build

**Why this project:** a Solutions Engineer's job is to demo Splunk and explain what it
shows a customer. The strongest possible artifact for that interview is a repo that *is*
a working Splunk demo, built on telemetry you generated yourself. This also lands
Phase 3 (Python defense: detections, Sigma rules) of the Purple Team Lab, so it isn't
throwaway work.

**Reuses what you already have:** the DNS tunnel client/server and DGA/tunnel detectors
from ENPM693, and the honeypot→Splunk ingestion pattern from SRM.

---

## Scope — finishable in ~5 evenings

### Day 1 — Stack up
- Splunk Free in Docker (`splunk/splunk:latest`, 500 MB/day, free indefinitely).
- Create index `detlab`, enable HEC, save the token.
- Commit `docker-compose.yml` + `README.md` skeleton.
- **Done when:** you can `curl` an event into HEC and find it in Search.

### Day 2 — Generate real telemetry
- Run your ENPM693 DNS tunnel client/server to produce genuine exfil traffic.
- Capture with `tshark` alongside normal browsing DNS as the benign baseline.
- Ship both into `index=detlab sourcetype=dns`.
- **Done when:** `index=detlab | stats count by query_type` returns both populations.

### Day 3 — Write the detections (the actual value)
Three SPL correlation searches, each with a comment block stating the hypothesis,
the false-positive profile, and the MITRE technique:
1. **DNS tunneling** — subdomain length + Shannon entropy + query volume per parent
   domain (T1071.004).
2. **DGA domains** — character-level entropy and consonant ratio, `lookup` against an
   Alexa/Tranco top-1M allowlist (T1568.002).
3. **Volumetric exfil** — bytes-out per host per hour vs a 7-day baseline (T1048).
- **Done when:** each fires on your attack data and stays quiet on the baseline.

### Day 4 — Package as a Splunk app
- `detlab_app/default/savedsearches.conf`, `macros.conf`, `props.conf`.
- One dashboard: detection volume over time, top offending domains, drill-down to raw
  events. Dashboard Studio if you want it to look modern.
- **Done when:** the app installs clean into a fresh container from the repo alone.

### Day 5 — Make it presentable
- README: architecture diagram, the three hypotheses in plain English, screenshots,
  a 60-second "how to run this yourself" section.
- Export detections to **Sigma** rules for portability (this is the detail that reads as
  senior — it says you think about detection independent of one vendor).
- GitHub Action that lints the `.conf` files.
- **Done when:** a stranger can clone it and have detections firing in ten minutes.

---

## Resume bullet — use only once the repo is real

```
Splunk Detection Lab — Detection-as-Code (github.com/<user>/splunk-detection-lab)
• Built a containerized Splunk environment ingesting self-generated DNS tunneling and
  DGA telemetry, and authored three correlation searches mapped to MITRE ATT&CK
  (T1071.004, T1568.002, T1048), each documented with its detection hypothesis and
  false-positive profile.
• Packaged detections, macros and dashboards as an installable Splunk app with a
  drill-down investigation view; exported rules to Sigma for cross-SIEM portability.
```

## Interview line it earns you
"I'll show you rather than tell you" — then screen-share the dashboard, trigger the
tunnel live, and walk the detection firing. That is the Solutions Engineer job
performed, in the interview.
