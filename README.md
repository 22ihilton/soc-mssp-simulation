<!--
Draft. Anything in [brackets] is a guess or a blank for you to fill. Only use alert/case examples you're allowed to share,
and strip client names, internal IPs, usernames and hostnames. Delete this comment before pushing.
-->

# SOC Analyst Simulation: MSSP Environment

Tier 1 SOC work for simulated managed-security clients, done in Maryville University coursework ([semester, e.g. Fall 2025]).

**Stack:** Wazuh (SIEM) · DFIR-IRIS (case management) · ANY.RUN (malware sandbox)

## What I did

- **Monitored and triaged alerts in Wazuh** for [number] simulated client environments, separating true positives from noise and escalating confirmed incidents.
- **Opened and worked cases in DFIR-IRIS**: timeline, evidence, indicators of compromise (IOCs) and remediation steps.
- **Detonated suspicious files and URLs in ANY.RUN** to confirm malicious behavior and pull IOCs (hashes, domains, IPs, dropped files).

## My triage workflow

1. **Read the alert:** rule, severity, host, user, time
2. **Add context:** is this host or user normally doing this? Anything else from the same source in the last [24h]?
3. **Check indicators:** hash/domain/IP reputation; detonate in ANY.RUN if it's a file or link
4. **Decide:** true positive, false positive, or benign true positive, and write down why
5. **Escalate or close:** open a DFIR-IRIS case with evidence and recommended next steps, or close with a note

## Example cases (sanitized)

> Fill in 2 or 3. Recruiters care most about *how you reasoned*. Template:

### Case 1: [e.g. Suspicious PowerShell download on a workstation]
- **Alert:** [Wazuh rule / description]
- **Investigation:** [what you checked, in order]
- **Sandbox result:** [ANY.RUN verdict, key behavior: process tree, network calls]
- **IOCs:** [hash (SHA256), domain, IP, with sensitive ones defanged, e.g. `evil[.]com`]
- **Verdict:** [True positive / False positive] because [reason]
- **Action:** [escalated to Tier 2 / recommended isolating host / blocked domain]

### Case 2: [e.g. Brute-force SSH alerts that turned out to be a misconfigured script]
- ...

## What I learned

- [e.g. Most alerts are noise, so the write-up of *why* something is benign matters as much as catching real incidents.]
- [e.g. A good case note lets someone who wasn't there understand the incident in 2 minutes.]

## Screenshots

_[Optional: 1–2 cropped, redacted screenshots of a Wazuh dashboard or an IRIS case timeline in `/images`.]_
