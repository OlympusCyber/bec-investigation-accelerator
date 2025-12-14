# BEC Investigation Checklist
### Microsoft 365 | Rapid Triage Reference



## 1. Initial Scoping
- ☐ Identify suspected user account(s)
- ☐ Define investigation time window
- ☐ Confirm audit logging availability and retention
- ☐ Preserve accounts (avoid deletion or overwriting data)



## 2. Data Collection (Invictus)
- ☐ Unified Audit Log exported-known impacted and all users in paralell
- ☐ Entra ID sign-in and audit logs collected
- ☐ Mailbox rules and forwarding settings exported
- ☐ OAuth apps and consent activity captured
- ☐ Message trace / mail flow data collected
- ☐ Collection parameters documented



## 3. Analysis (UAL Analyzer)
- ☐ Review anomalous sign-in activity
- ☐ Identify mailbox rule changes
- ☐ Check for forwarding or delegate access
- ☐ Analyze OAuth app and token activity
- ☐ Correlate events into a timeline
- ☐ Identify persistence mechanisms



## 4. Findings & Impact
- ☐ Confirm compromised accounts
- ☐ Identify attacker actions taken
- ☐ Assess data access or misuse risk
- ☐ Determine potential fraud exposure
- ☐ Confirm scope containment



## 5. Containment & Recovery (Informed by Findings)
- ☐ Reset credentials and revoke sessions
- ☐ Remove malicious rules or OAuth apps
- ☐ Validate logging and monitoring improvements
- ☐ Document findings and lessons learned
