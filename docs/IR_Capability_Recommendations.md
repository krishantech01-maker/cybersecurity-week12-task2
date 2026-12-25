# Recommendations for Improving Incident Response Capabilities

**Task:** Week 12 - Task 2 (Incident Response Simulation)  

---

## 1. Technical & Prevention Controls
* **Application Allowlisting & Software Governance:** Enforce **AppLocker / Windows Defender Application Control (WDAC)** so only digitally signed binaries from approved internal repositories can execute.
* **DNS & Web Proxy Filtering:** Configure secure web gateways to automatically block traffic to **Newly Registered Domains (NRDs < 30 days old)** and uncategorized external IPs.
* **Privilege Access Management (PAM):** Remove standing local administrator privileges from daily-use IT workstations and enforce Just-In-Time (JIT) elevation.

---

## 2. SOC Automation & Disaster Recovery Improvements
* **SOAR Automated Containment:** Implement Security Orchestration, Automation, and Response (SOAR) playbooks to automatically isolate endpoints and sinkhole C2 domains when high-confidence Threat Intelligence matches occur.
* **Quarterly Tabletop & DR Drills:** Conduct regular cross-team incident response simulations and test backup restoration SLAs every quarter to ensure fast disaster recovery under pressure.
