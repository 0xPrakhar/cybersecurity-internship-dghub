# Week 12: SOC Final Capstone – Threat Detection & Incident Response

**Program:** Cybersecurity Internship Program | DG Interns Hub  
**Intern:** Prakhar Gupta  
**Submission Date:** 29/11/2026    

---

## 1. Project Overview & Objective

This repository contains documentation, configurations, detection rules, and incident artifacts for the **Week 12 SOC Final Capstone** at DG Interns Hub. Over a 4-week progression (Weeks 9–12), a full-scale Security Operations Center (SOC) lab environment was deployed, validated, and tested against a controlled multi-stage intrusion scenario.

The primary objective was to demonstrate the end-to-end operational lifecycle of a SOC analyst:
* Ingesting network-level telemetry via **Snort IDS** and host/system logs via **Wazuh SIEM**.
* Executing a controlled attack scenario mimicking real-world adversary tactics.
* Correlating disparate alerts across network and host layers into a single high-fidelity incident.
* Conducting root cause analysis, extracting Indicators of Compromise (IOCs), and executing an Incident Response (IR) plan.
* Formally documenting findings through a SOC Incident Ticket and performance metrics.

---

## 2. SOC Architecture & Lab Setup

The infrastructure operates entirely inside an isolated VirtualBox private host-only network (`192.168.56.0/24`).
+---------------------------------------------------+
          |               Kali Linux (Attacker VM)           |
          |                   192.168.56.101                  |
          +---------------------------------------------------+
                   |                                   |
       (Recon / Traffic Attack)             (Target Endpoint / Agent)
                   v                                   v
+------------------------------------+  +------------------------------------+
|       Ubuntu Server VM (IDS)       |  |          Wazuh Agent Node          |
|          Snort 2.9.7 (enp0s8)      |  |         Active Host Monitoring     |
|             192.168.56.105         |  |             192.168.56.10x         |
+------------------------------------+  +------------------------------------+
\                                   /
Network Alerts                       Host Logs
\                               /
v                             v
+---------------------------------------------------------------+
|                Wazuh All-In-One OVA Appliance                 |
|             Manager + Indexer + Dashboard (v4.14.9)           |
|                 Dashboard: https://192.168.56.106             |
+---------------------------------------------------------------+
|
v
[ SOC Analyst Investigation ]


### Components

| Node / Component | Operating System / Version | Assigned IP / Scope | Role in SOC Architecture |
| :--- | :--- | :--- | :--- |
| **Ubuntu-SOC** | Ubuntu Server 20.04 (Snort 2.9.7) | `192.168.56.105` | Network Intrusion Detection System (NIDS) running on interface `enp0s8`. |
| **Wazuh-Server** | Wazuh OVA v4.14.9 | `192.168.56.106` | Centralized SIEM: Manager daemon, OpenSearch Indexer, and Web Dashboard. |
| **Kali Endpoint** | Kali Linux (Debian-based) | `192.168.56.101` / `10x` | Dual-role: Monitored target endpoint running `wazuh-agent` and attack launchpad. |

---

## 3. Simulated Incident Scenario (Scenario D)

A structured, 3-stage intrusion sequence was conducted against the lab environment:

1. **Stage 1 – Network Reconnaissance:**
   * Active network sweep and port scan against `192.168.56.105` using `nmap` and `ping`.
   * Evaluated ICMP host discovery and TCP SYN stealth scanning against port 22/80.
2. **Stage 2 – Authentication & Privilege Escalation Attack:**
   * Repeated authentication failures targeting the `root` account (`su - root` failed x5).
   * Successful authentication switch (`su - kali`) immediately after failed attempts to establish initial interactive privilege.
3. **Stage 3 – Persistence & File Integrity Violation:**
   * Creation of unauthorized system-level file: `/etc/capstone-evil`.
   * Ingestion of malicious payload (`echo "payload" | sudo tee /etc/capstone-evil`).
   * Modification and integrity tampering detected via cryptographic checksum validation.

---

## 4. Detection Rules & Alert Correlation

### Detection Rules Triggered

* **Snort IDS (Network Layer):**
  * `SID: 1000001` – `alert icmp any any -> any any (msg:"ICMP PING Detected"; rev:1;)`
  * `SID: 1000002` – `alert tcp any any -> any 80 (msg:"HTTP Traffic Detected"; rev:1;)`
* **Wazuh SIEM (Host & Audit Layer):**
  * `Rule ID: 5710` – PAM: Authentication failure / password check failed.
  * `Rule ID: 5712` – SSHD / Local PAM brute-force attempt detected (multiple failures in short threshold).
  * `Rule ID: 5402 / 5501` – Successful `sudo` to ROOT / PAM session opened.
  * `Rule ID: 550 / 553` – File Integrity Monitoring (Syscheck): File added and MD5/SHA256 checksum changed on `/etc/capstone-evil`.

### Correlation Insight
Neither detection tool provides full context when operating in isolation:
* **Snort alone** identifies port probing and ICMP reconnaissance, but cannot determine if credentials were breached or if binaries were modified on target hosts.
* **Wazuh alone** detects brute force attempts and `/etc` file modifications, but misses pre-attack network scanning and early reconnaissance phases.
* **Unified Correlation:** By matching the actor's source IP (`192.168.56.101`) across both network and host log layers within a unified chronological window, distinct low-severity events were classified as a single **HIGH-severity True Positive** incident.

---

## 5. Incident Ticket: DG-SOC-2026-001

* **Incident Title:** Multi-Stage Intrusion (Reconnaissance, Brute-Force Authentication, File Manipulation)
* **Incident Classification:** True Positive
* **Severity Rating:** HIGH
* **Assigned Lead:** Prakhar Gupta (L1 SOC Analyst)
* **Affected Asset:** `kali-server` (Agent ID: 001, `192.168.56.10x`)
* **Attacking Source IP:** `192.168.56.101`
* **Target Accounts:** `root`, `kali`

### Incident Timeline

Timestamp	Sensor Source	Event Triggered	Technical Finding
25 Sep 15:59:08	Snort NIDS	TCP Port Scan (Nmap)	Reconnaissance targeting network services.
25 Sep 15:59:12	Snort NIDS	ICMP Ping Detected (SID: 1000001)	Host reachability verification.
25 Sep 16:05:08	Wazuh SIEM	PAM Auth Failure (Rule ID: 5710)	Target account password guessing (root).
25 Sep 16:05:15	Wazuh SIEM	Brute Force Pattern (Rule ID: 5712)	Rapid consecutive failed attempts.
25 Sep 16:01:00	Wazuh SIEM	PAM Login Success (Rule ID: 5402)	Privilege escalation achieved.
25 Sep 16:19:18	Wazuh FIM	File Added (Rule ID: 553)	Rogue file creation: /etc/capstone-evil.
25 Sep 16:25:23	Wazuh FIM	Integrity Changed (Rule ID: 550)	File modification and payload write.
25 Sep 16:49:34	SOC Analyst	Ticket Creation & Correlation	Triaged, correlated, and response activated.
---

## 6. Indicators of Compromise (IOCs)

| Artifact Category | Value / Path | Context / Action Required |
| :--- | :--- | :--- |
| **Source IP Address** | `192.168.56.101` | Attacking host; perimeter firewall block. |
| **User Account** | `root` / `kali` | Targeted account; audit access logs and rotate credentials. |
| **System File Path** | `/etc/capstone-evil` | Unauthorized drops; isolate, hash, and delete. |
| **Detection SIDs** | `1000001`, `1000002` | Network rule signatures for active monitoring. |
| **SIEM Rule IDs** | `5710`, `5712`, `550`, `553` | Alert correlation threshold indicators. |

---

## 7. Incident Response Plan (NIST SP 800-61 Lifecycle)

1. **Preparation:** Maintained 24/7 logging via Snort IDS and Wazuh Agent, established baselines for `/etc` directory structures, and verified alert forwarding rules.
2. **Identification:** Detected alert clustering on Wazuh (Rule `5712` + `553`), cross-referenced against Snort packet logs, confirmed single-source adversary (`192.168.56.101`).
3. **Containment:** Blocked IP `192.168.56.101` via local `iptables`, revoked active shell sessions on the target host, and disconnected the network interface to prevent lateral movement.
4. **Eradication:** Terminated unauthorized processes, permanently purged `/etc/capstone-evil`, audited `/etc/passwd` and `/etc/sudoers` for backdoor entries, and forced password resets.
5. **Recovery:** Restored altered directories from trusted read-only system snapshots, reconnected network interface under strict filtering rules, and applied enhanced FIM monitoring.
6. **Lessons Learned:** Hardened endpoint configuration: enforced rate-limiting (`Fail2ban`), disabled direct root logins via SSH/PAM, mandated key-based multi-factor authentication (MFA), and tuned IDS rules to decrease noise.

---

## 8. SOC Metrics Dashboard Summary

* **Total Events Ingested:** 79+ telemetry records
* **True Positive Rate:** 100% on simulated multi-stage attack path
* **False Positive Reduction:** Tuned custom Snort local rules to isolate valid traffic from ICMP sweeps
* **Key Attack Vector:** Port 22 / PAM Authentication Brute-Force

---

## 9. References & Standards
* [Wazuh SIEM Documentation](https://documentation.wazuh.com)
* [Snort IDS Community Rules & Manual](https://www.snort.org)
* [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://csrc.nist.gov)
* [MITRE ATT&CK Framework for Enterprise](https://attack.mitre.org)
