# SOC Analyst Simulation: MSSP Environment

Tier 1 SOC analyst work for simulated managed-security (MSSP) clients, done in my Maryville University coursework.

**Stack:** Wazuh (SIEM) · DFIR-IRIS (case management) · ANY.RUN (malware sandbox)

## What I did

- **Monitored and triaged alerts in Wazuh** for simulated client environments, separating true positives from noise and escalating confirmed incidents.
- **Opened and worked incident cases in DFIR-IRIS**, documenting the timeline, evidence, indicators of compromise (IOCs) and remediation steps.
- **Detonated suspicious files and URLs in the ANY.RUN sandbox** to confirm malicious behavior and pull out IOCs.

## How I triage an alert

1. **Read the alert:** rule, severity, affected host and user, time
2. **Add context:** is this normal for this host or user? What else came from the same source around the same time?
3. **Check the indicators:** reputation of the file hash, domain or IP; detonate files and links in ANY.RUN
4. **Decide:** true positive, false positive, or benign activity, and write down why
5. **Escalate or close:** open a DFIR-IRIS case with the evidence and recommended next steps, or close the alert with a clear note

## What a good case record contains

| Section | What goes in it |
|---|---|
| Summary | One or two sentences: what happened, to which client and asset, and how bad |
| Timeline | Timestamped events from first alert to containment |
| Evidence | Alert details, log excerpts, sandbox results |
| IOCs | Hashes, domains, IPs and file names, defanged (e.g. `example[.]com`) |
| Remediation | What the client should do next: isolate, block, reset credentials, patch |

## Takeaways

- Most alerts are noise, so writing down *why* something is benign matters as much as catching real incidents.
- A good case note lets someone who wasn't there understand the incident quickly and act on it.
- Sandbox results turn a suspicion into evidence and give you IOCs to hunt for elsewhere.
