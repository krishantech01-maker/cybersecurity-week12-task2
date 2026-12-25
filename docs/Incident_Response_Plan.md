# Incident Response Plan (IRP) — Simulated Cyber Attack

**Incident ID:** INC-2026-1225  
**Date:** 25-12-2026  
**Lead Responder:** Krishan Kumar  
**Framework:** NIST SP 800-61 Rev. 2  

---

## 1. Incident Overview & Roles
* **Scenario:** A trojanized third-party vendor utility update (`NetSyncUpdater_v2.4.exe`) deployed on IT administrative workstations initiated encrypted C2 communications and attempted database staging for exfiltration.
* **CSIRT Assignments:**
  * **Incident Commander:** Coordinates containment approvals, SLA tracking, and executive communications.
  * **SOC & SIEM Analyst:** Correlates authentication, DNS, and proxy logs to determine the exact blast radius.
  * **Malware & Threat Intel Specialist:** Enriches file hashes/C2 IPs via VirusTotal/OTX and isolates persistence artifacts.
  * **Systems & Disaster Recovery Lead:** Executes clean image restoration and validates immutable backup integrity.

---

## 2. Phase-by-Phase Execution Steps

### Phase 1: Preparation
* Verified offline immutable backup snapshots, EDR agent connectivity across all subnets, and out-of-band communication channels.

### Phase 2: Detection & Analysis
* **SIEM Alert Triage:** Investigated high-severity SIEM alert triggered by anomalous outbound HTTPS traffic to a newly registered domain (`api-telemetry-sync[.]net`) from `IT-ADMIN-02` (`10.30.10.18`).
* **Scope Identification:** Queried EDR file-execution logs across the enterprise and identified **3 affected workstations** (`IT-ADMIN-02`, `IT-ADMIN-05`, `DEV-BUILD-01`) that executed `NetSyncUpdater_v2.4.exe`.
* **Threat Intelligence Enrichment:** Checked the binary SHA-256 hash on VirusTotal and AlienVault OTX, confirming a known backdoor implant (`MITRE T1195.002` — Compromise Software Supply Chain).

### Phase 3: Containment
* **Host Isolation:** Immediately placed all 3 compromised hosts into **EDR Network Containment** to sever C2 access and halt lateral movement.
* **Perimeter Blocking:** Added `api-telemetry-sync[.]net` and C2 IP `198[.]51[.]100[.]91` to firewall and DNS sinkhole blocklists.
* **Identity Hardening:** Disabled service and admin accounts active on the 3 endpoints and revoked all active Kerberos/OAuth tokens.

### Phase 4: Eradication & Disaster Recovery
* **Eradication:** Purged `NetSyncUpdater_v2.4.exe`, removed rogue scheduled task `MicrosoftEdgeUpdateCore`, and quarantined the installer package from internal software repositories.
* **Disaster Recovery:** Re-imaged the 3 affected endpoints from verified golden images, restored clean project files from immutable backups, reset all privileged credentials, and placed the hosts under **72-hour intensive SIEM monitoring**.
