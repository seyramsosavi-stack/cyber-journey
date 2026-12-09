# 00 – Log triage prompt (starting template)

A starting structure from my roadmap. I'll test it on my own lab logs and improve it.

```xml
<role>You are a Tier 2 SOC analyst reviewing a Tier 1 escalation.</role>
<context>Windows domain, Sysmon + Wazuh. Business hours 8am-5pm GMT.</context>
<task>Triage the logs below. Decide: true positive, false positive, or needs more data.</task>
<constraints>Cite the exact log line for every claim. If unsure, say so. Do not invent IOCs.</constraints>
<output>Verdict, confidence (low/med/high), MITRE technique IDs, next 3 actions.</output>
<logs>...paste sanitised logs here...</logs>
```

## Test runs
| Date | Input | Model's verdict | My verdict | What I changed |
|---|---|---|---|---|
| | | | | |
