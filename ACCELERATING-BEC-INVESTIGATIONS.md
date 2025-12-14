# Accelerating Business Email Compromise (BEC) Investigations
### Using the Invictus Microsoft Extractor Suite and Lethal Forensics UAL Analyzer

## Overview

Business Email Compromise (BEC) investigations are often slowed by fragmented data collection, inconsistent logging, and time-consuming manual analysis. This repository documents a **practical, repeatable workflow** for accelerating BEC investigations in Microsoft 365 environments.

The approach combines:
- **Invictus Microsoft Extractor Suite** for rapid, structured data collection
- **Lethal Forensics Unified Audit Log (UAL) Analyzer** for focused behavioral analysis

Used together, these tools help investigators move from raw logs to defensible findings more efficiently.



## Intended Audience

This guide is intended for:
- Incident responders and DFIR practitioners
- SOC and security operations teams
- Security engineers supporting Microsoft 365 tenants

It assumes basic familiarity with Microsoft 365 logging and incident response fundamentals.



## Tools

### Invictus Microsoft Extractor Suite

**Purpose:**  
Automates the collection of Microsoft 365 forensic artifacts relevant to BEC investigations.

**Common data collected:**
- Unified Audit Log (UAL)
- Entra ID (Azure AD) sign-in and audit logs
- Mailbox configuration (rules, forwarding, delegates)
- OAuth applications and consent activity
- Message trace and mail flow metadata

**Why it’s useful:**  
Manual collection via portals or ad-hoc scripts is slow and error-prone. Invictus provides consistent, repeatable exports that preserve event context for downstream analysis.



### Lethal Forensics Unified Audit Log (UAL) Analyzer

**Purpose:**  
Analyzes Unified Audit Log data to surface suspicious or malicious activity related to BEC.

**Common analysis outcomes:**
- Identification of anomalous or risky user actions
- Detection of mailbox manipulation and persistence
- Visibility into OAuth token and application activity
- Reconstruction of attacker timelines

**Why it’s useful:**  
Raw UAL data is high-volume and difficult to interpret. The analyzer highlights high-signal behaviors relevant to BEC investigations.



## Investigation Workflow

### 1. Scope the Investigation
Define:
- Suspected user accounts
- Time window of interest
- Known indicators (phishing emails, suspicious logins, fraud attempts)

Clear scoping reduces noise and accelerates analysis.



### 2. Collect Data (Invictus)
Use Invictus to:
- Export Unified Audit Log data
- Collect mailbox configuration and message trace data
- Retrieve identity and sign-in activity

**Best practices:**
- Collect broadly; filter during analysis
- Preserve timestamps and original context
- Document collection scope and timing



### 3. Analyze Activity (UAL Analyzer)
Use the Lethal Forensics UAL Analyzer to:
- Identify suspicious or abnormal actions
- Detect persistence mechanisms (rules, OAuth apps)
- Correlate actions across services
- Build a defensible activity timeline

Focus on **what actions occurred**, not just alerts.



### 4. Interpret Findings
Answer key questions:
- Which accounts were accessed or modified?
- What actions did the attacker take?
- Was persistence established?
- Is there evidence of data access or misuse?

These answers inform containment and recovery.

