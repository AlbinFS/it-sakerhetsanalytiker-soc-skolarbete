# IT Security Analyst (SOC): Coursework Portfolio

This repository collects my coursework from the **IT Security Analyst** program (ITS25), a Swedish vocational program focused on Security Operations Center (SOC) work. Each folder contains a report and a README. *The reports are written in Swedish; this page summarizes them in English.*

**Focus areas:** detection and incident response, SIEM/EDR/NDR, SOAR automation, purple teaming with MITRE ATT&CK, forensics, and security in cloud, OT, network, web and identity environments.

---

## Highlights

### Detection & Response: running a small SOC
*Security Onion (Suricata, Zeek, pcap) · Wazuh · Shuffle (SOAR) · MITRE ATT&CK*

As a group, we operated as a SOC team and investigated a new incident every week: **STRRAT** (RAT with C2), **Lumma Stealer**, and **SQL injection** and **path traversal** against OWASP Juice Shop. We combined the network view (Security Onion) and the endpoint view (Wazuh) into a single XDR picture.

- Built SOAR playbooks in Shuffle: alert → severity gate → enrichment (IPinfo, AbuseIPDB) → case creation via API → notification (email/Discord) → **active response** (Wazuh contains the web service; about 75 seconds from a successful injection to containment).
- Found a **severity paradox**: a *successful* SQL injection (rule 31106, level 6) was rated lower than *failed* attempts (31103, level 7). I correlated alerts on behavior (target, attack category and time window) instead of source IP.
- The path traversal file leak raised no alert in Wazuh and was only found through **response sizes in Zeek**.
- Added AI as a "second opinion" for grey-zone alerts, with strict guardrails: the AI may only *escalate*, never downgrade or close an alert. Alert data is treated as untrusted input to protect against prompt injection. I also assessed GDPR and CLOUD Act implications.

**Key lesson:** no single sensor sees the whole attack, and neither severity levels nor HTTP 200 can be trusted blindly.

### Purple Team: testing our own defenses
*Atomic Red Team · Wazuh (SCA, FIM, custom rules) · auditd · CIS Benchmark · MITRE ATT&CK*

Assumed-breach test of my own Ubuntu server: an attacker enters as a service account and tries to get root, establish persistence and hide their tracks. I ran **12 ATT&CK techniques** and classified each outcome as *Blocked*, *Alerted*, *Logged* or *Invisible*.

- Wrote and validated **four custom Wazuh rules** (100300–100303): cleared bash history (T1070.003), timestomping (T1070.006), `/etc/ld.so.preload` hijacking (T1574.006) and file permission changes (T1222.002).
- Hardened the server against the CIS baseline (50 % at the start) with risk-based controls: `cron.allow` blocks T1053.003, `noexec` on `/tmp` blocks T1574.006.
- **Main finding:** root could disable the firewall and logging without a single alert (T1686), and process names obscured it (`ufw` shows up as `python3`). Persistence through systemd timers and `rc.local` was also silent.
- **Takeaway:** detect behavior, not tool names (Pyramid of Pain). I also documented the weaknesses of my own rules.
- Handled a real ethical issue in the lab: a credential ended up in cleartext in the logs. I reported it openly, rotated it and cleaned up.

### Log Management, Playbooks & Forensic Evidence Collection
*Wazuh · Docker · Nginx · SANS Incident Handling · NIS2 · GDPR*

A simulated incident against a fictional healthcare provider, investigated and documented from the defender's side:

- Internal report following all six phases of the **SANS Incident Handler's Handbook**, with a timeline, **hypothesis-driven Wazuh queries**, evidence hashed with SHA-256 (chain of custody) and a root cause analysis.
- The first alert was SSH brute force. Because the source was internal, it pointed to **lateral movement**, which I traced back to an SQL injection in the web application.
- *"A query with zero hits is also a result."* It showed where Wazuh was blind (POST bodies were not logged), and I confirmed the data leak manually in `access.log`.
- Regulatory reporting under the Swedish Cybersecurity Act (**NIS2**): 24 h, 72 h and one-month reports, plus a parallel GDPR notification.
- A playbook for internal lateral movement (SSH/RDP brute force).

---

## All courses

| Course | What I did | Tools and concepts |
|---|---|---|
| [Detection & Response](Detection%20%26%20Response) | Weekly incident investigations as a SOC team, SOAR automation, active response and a tool strategy (EDR vs NDR vs XDR) | Security Onion, Suricata, Zeek, Wazuh, Shuffle, MITRE ATT&CK |
| [Purple Team](Purple%20Team) | Assumed-breach testing with 12 ATT&CK techniques, custom detection rules, CIS hardening and a management report | Atomic Red Team, Wazuh, auditd, CIS Benchmark |
| [Log Management, Playbooks & Forensics](Logghantering%2C%20playbooks%20och%20forensisk%20bevisinsamling) | Incident investigation and reporting under SANS and NIS2, evidence handling and a playbook | Wazuh, SHA-256, SANS IR, NIS2, GDPR |
| [Network Security](N%C3%A4tverkss%C3%A4kerhet) | PCAP analysis of LLMNR/NBT-NS poisoning and NTLM credential theft, with Snort/Suricata rules | Wireshark, Suricata/Snort, T1557.001 |
| [Identity & Access Management](Identity%20%26%20Access%20Management%20%28IAM%29) | Analysis of six IAM incidents (offboarding, brute force, impossible travel, privilege abuse) and recommendations | RBAC, PAM/JIT, MFA, Conditional Access, SIEM, NIST 800-53/800-63B, ISO 27001 |
| [Cloud Security & Hybrid Environments](Molns%C3%A4kerhet%20och%20hybrida%20milj%C3%B6er) | Deployed an app to Azure with a DevSecOps pipeline and remediated Defender for Cloud findings | Azure App Service, Defender for Cloud, Managed Identity, Semgrep, Gitleaks |
| [OT, ICS & SCADA](OT%2C%20ICS%20%26%20SCADA) | Security study of a water treatment plant: Purdue model, threat modeling, ICS kill chain and risk matrix | Purdue model, Modbus, MITRE ATT&CK for ICS, defense in depth |
| [Web Security](Webbs%C3%A4kerhet) | Attacked and fixed a vulnerable Node.js app (SQLi, XSS, path traversal, client-side tampering) and rated the risks | OWASP Top 10, OWASP Risk Rating, CSP, prepared statements |
| [Network Communication & Configuration](N%C3%A4tverkskommunikation%20och%20konfiguration) | VyOS router with two LANs, DHCP, DNS, NAT and a zone-based default-deny firewall with logging | VyOS, Hyper-V, firewall zones, Telegraf |
| [Linux & Bash](Linux%20och%20Bash) | Hardened Ubuntu server (key-only SSH, UFW, groups and permissions) and Bash scripts for backups, user management and log reports | Bash, OpenSSH, UFW, cron, grep/awk/sed, ShellCheck |
| [Windows & PowerShell](Windows%20och%20Powershell) | Automated a lab environment: folder structure with ACLs, system reports and Hyper-V VM creation | PowerShell, Hyper-V, ACL |
| [Python Programming](Programmering%20Python) | GUI note-taking app with OOP and JSON persistence | Python, Tkinter, CustomTkinter |

---

## Skills summary

- **Detection & monitoring:** Wazuh (rules, FIM, SCA, active response, API), Security Onion (Suricata, Zeek, pcap), Wireshark, writing and tuning custom detection rules
- **Incident response:** SANS IR process, hypothesis-driven investigation, timelines, IOCs, evidence handling (chain of custody), playbooks
- **Automation:** SOAR (Shuffle), Python, Bash, PowerShell, REST APIs
- **Frameworks:** MITRE ATT&CK (Enterprise and ICS), CIS Benchmarks, OWASP, NIST, ISO 27001, Pyramid of Pain
- **Environments:** Linux, Windows, Azure, Docker, Hyper-V, OT/ICS
- **Regulation:** NIS2 (Swedish Cybersecurity Act), GDPR

All attacks were run only in isolated lab environments or against systems I or my group owned.
