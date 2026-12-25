# Post-Incident Report & Lessons Learned

**Incident ID:** INC-2026-1225  
**Date:** 25-12-2026  
**Author:** Krishan Kumar  
**Severity:** SEV-1 (Critical)  

---

## 1. Chronological Attack & Response Timeline (IST)

| Timestamp | Phase | Event Description |
| :--- | :--- | :--- |
| **09:05 AM** | Initial Access | Trojanized `NetSyncUpdater_v2.4.exe` installed on 3 internal IT/Dev endpoints. |
| **09:14 AM** | Persistence & C2 | Malware creates scheduled task and initiates HTTPS beacons to `198[.]51[.]100[.]91`. |
| **09:19 AM** | Staging | Attacker archives internal configuration files (`backup_cfg.7z`) in `C:\ProgramData\`. |
| **09:22 AM** | Detection | SIEM correlates large outbound archive staging + unknown external TLS destination. |
| **09:30 AM** | Scoping & Intel | SOC identifies all 3 infected hosts via EDR telemetry; VirusTotal confirms malicious hash. |
| **09:36 AM** | Containment | EDR isolates all 3 hosts; Firewall/DNS blocks `api-telemetry-sync[.]net` and `198[.]51[.]100[.]91`. |
| **10:05 AM** | Eradication | Malicious binaries and scheduled tasks purged; compromised admin credentials rotated. |
| **10:45 AM** | Recovery | Clean golden images deployed; data verified from immutable backups; 72h SIEM watch active. |

---

## 2. Extracted Indicators of Compromise (IoCs)
* **Malicious Binary:** `NetSyncUpdater_v2.4.exe` (`SHA-256: 4f8a9c2d1e7b6a5f0c3d8e9a1b2c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c`)
* **C2 Domain / IP:** `api-telemetry-sync[.]net` / `198[.]51[.]100[.]91` (`443/tcp`)
* **Persistence Mechanism:** Scheduled Task `MicrosoftEdgeUpdateCore` (`MITRE T1053.005`)

---

## 3. Lessons Learned
1. **What Worked Well:** Rapid SIEM correlation caught data staging within 3 minutes before any exfiltration occurred, and EDR network isolation contained all 3 endpoints simultaneously.
2. **Gaps Identified:**
   * **Unverified Third-Party Installers:** Engineers downloaded software directly from external vendor mirrors without hash verification or internal repository approval.
   * **Excessive Local Admin Rights:** IT workstations ran with standing local administrator privileges, allowing immediate scheduled-task persistence.
   * **Egress Traffic Visibility:** Outbound HTTPS traffic to newly registered domains was not automatically blocked by the web proxy.
