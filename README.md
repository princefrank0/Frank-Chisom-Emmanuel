# Frank Chisom Emmanuel

**Tier 3 SOC Analyst & Technical Lead** | Detection Engineering · DFIR · SIEM Architecture · Threat Intelligence · Security Assessments

Nigeria-based security practitioner with over five years in security and ten in IT, currently at SHELT, a cybersecurity-as-a-service firm headquartered in Cyprus. I lead technical delivery for managed SOC operations and security assessments across enterprise and banking clients.

**Live site:** [princefrank0.github.io/Frank-Chisom-Emmanuel](https://princefrank0.github.io/Frank-Chisom-Emmanuel/) · [LinkedIn](https://www.linkedin.com/in/frank-chisom-emmanuel/) · [Email](mailto:emmanuel.frankchisom@gmail.com)

---

## In this repository

| Folder | Contents |
|---|---|
| [`detection-rules/`](detection-rules/) | 27 Sigma rules for Windows, Linux, web servers and database activity monitoring, mapped to MITRE ATT&CK and PCI DSS v4.0 |
| [`write-ups/`](write-ups/) | Seven sanitised investigation case studies, from IIS mass exploitation to a breach that turned out to be a third party's |
| [`dashboards/`](dashboards/) | CISO executive dashboard layout as a self-contained HTML page with demo data |
| [`tools/`](tools/) | Windows network troubleshooting toolkit (batch) |

---

## What I do

| Area | Focus |
|---|---|
| **Detection engineering** | Correlation rule design and tuning, log source onboarding, threat intel feed integration, compliance-mapped detections |
| **DFIR** | Endpoint and server investigations, root cause analysis, breach origin attribution, incident reporting |
| **SIEM architecture** | FortiSIEM deployment, DR, scaling, storage and ingestion troubleshooting; Wazuh; Microsoft Sentinel SOAR |
| **Threat intelligence & hunting** | Hypothesis-driven hunts, outbreak response, MITRE ATT&CK mapping, CTI analysis of ransomware and data-leak claims |
| **Security assessments** | Enterprise risk and maturity assessments, infrastructure security reviews, cloud and AI agent assessment scoping |
| **SOC leadership** | Tier role and workflow design, SLA and RACI documentation, analyst hiring and interviewing |

---

## Experience

**Tier 3 SOC Analyst and Technical Lead** · SHELT · Mar 2026 – present
Senior escalation point for managed SOC operations across banking and enterprise clients: advanced detection, forensic investigation, incident response, and technical lead on assessments and SIEM projects.

**Technical Support Specialist and Cybersecurity Project Engineer** · MAG Technologies Systems Limited · Oct 2023 – Mar 2026
Deployed and managed enterprise security platforms from proof of concept to post-implementation support:

- **Cymulate** — breach and attack simulation for continuous threat validation
- **Velotix** — AI-based data governance and access control
- **FlowSec** — DDoS protection and traffic mitigation
- **Validit AI** — AI-driven fraud prevention and verification
- **Wazuh** — SOC-as-a-service: SIEM and file integrity monitoring
- **Utimaco HSM** — HSM-as-a-service for cryptographic key management

Also led ransomware protection, API security, brand protection and OSINT initiatives; ran PCI DSS vulnerability scans and awareness training; maintained ISO 27001, NDPR and PCI DSS audit evidence; and introduced project tracking and escalation systems that cut incident resolution time by 30%.

**Cyber Security Officer / Senior IT Support Engineer** · Tros Technologies Limited · Nov 2021 – Sep 2023
Led NDPA and CBN Cybersecurity Framework compliance exercises, vulnerability assessments and incident investigations for clients across energy, finance and retail.

---

## Selected work

> Client names are withheld for confidentiality. Details are generalised.

### Incident response and forensics

- **NemesIIS outbreak response** — Led the SOC response to mass exploitation of an IIS remote code execution flaw: verified vendor intelligence, advised client CISOs, built IOC sets and detections, and confirmed compromised servers at two banks. A fleet hunt over 3,371 events from 23 servers found four more suspected servers that a shell-only search had missed. [Write-up](write-ups/nemesiis-iis-exploitation-response.md)
- **AI-driven intrusion on payment servers** — Scoped an ARTEX intrusion from four servers in the vendor alert to nine, and found why it kept returning: replaced signed Microsoft binaries relaunching the attacker's commands. [Write-up](write-ups/artex-payment-server-intrusion.md)
- **Cryptominer persistence (CrowdStrike Falcon)** — Mapped an XMRig infection to a rogue service loading a masquerading DLL, and wrote the eradication plan. [Write-up](write-ups/xmrig-cryptominer-investigation.md)
- **Web-content injection (Trend Micro)** — Corrected a misread alert and traced malicious traffic across every Chromium-based app to a host-level cause. [Write-up](write-ups/chromium-web-content-injection.md)
- **Phantom admin accounts** — Proved one "account creation" was a command hung for eight months and never completed, and ruled Group Policy out of another that recreated an account 4,000 times a day. [Write-up](write-ups/phantom-local-account-creation.md)
- **SIEM agent blamed for a slowdown** — Showed with a controlled comparison that the agent was not the cause of a production slowdown, and wrote the incident report. [Write-up](write-ups/siem-agent-performance-rca.md)
- **Third-party breach attribution** — Concluded a university's leaked data came from a third-party platform's breach, not the university. [Write-up](write-ups/third-party-breach-attribution.md)
- **Live Linux incident** — Investigated unauthorised `usermod` shell changes on a production server.

### SIEM engineering (FortiSIEM, banking sector)

- **Large-scale asset onboarding** — Onboarded over 3,000 Linux and Windows assets into FortiSIEM for banking clients, automating fleet-wide rollout with Group Policy (WMI/OMI discovery for Windows) and Ansible (rsyslog pipelines for Linux).
- **Disaster recovery implementation** — Delivered a FortiSIEM DR implementation under a tight deadline.
- **Platform troubleshooting (FortiSIEM 7.5)** — Root cause analysis of storage latency and event dropping; resolved Windows Server 2022 discovery failures (OMI over WMI, Kerberos PTR record issues); macOS agentless onboarding.
- **Database activity monitoring detections** — Built correlation rules for Imperva SecureSphere DAM CEF logs, mapped to PCI DSS requirements.
- **Threat intelligence integration** — Configured external feeds (C2 Tracker, MalwareBazaar, URLhaus) and tuned Linux detection rules to cut noise.
- **CISO dashboard design** — Designed executive-level dashboards for security posture reporting.
- **Tier 3 analyst tooling** — Built a React-based FortiSIEM assistant with a rule library, copy/download functions, and a screenshot-driven troubleshooting mode.

### Threat hunting and intelligence

- **Hypothesis-driven threat hunt** — Conducted a threat hunting engagement for a natural resources holding company, delivering a report with MITRE ATT&CK mappings.
- **Vulnerability-driven hunts** — Verified client advisories against primary sources and wrote hunt logic for exploited vCenter and ONLYOFFICE flaws.
- **Ransomware claim analysis** — Produced CTI assessments of threat actor breach claims against financial and utility sector organisations, with client advisories.

### Assessments and GRC

- **Enterprise risk and maturity assessment (bank)** — Remote assessment scoped against PCI DSS v4.0, NIST SP 800-53, NIST CSF 2.0 and NIST IR 8374, covering SOC maturity, a ransomware tabletop simulation and technical work packages. Built a self-contained HTML assessment console with 87 evidence-first checks, CMMI 1–5 scoring, framework mapping and a tabletop module using Atomic Red Team.
- **IT infrastructure security review (bank)** — Reviewed Check Point and Cisco Firepower firewalls, Microsoft Defender and Intune, wireless, and CMDB.
- **AI agent security assessment (bank)** — Technical lead for scoping the assessment of a Microsoft Copilot-based chatbot agent: access control, data exposure, prompt injection, agent permissions, integrations, logging, and hosting architecture.
- **Cloud posture assessment** — Scoped a two-tenant Entra ID / Azure / Microsoft 365 posture assessment against CIS benchmarks alongside a cloud penetration test.
- **Vulnerability scanner evaluation** — Comparative analysis of OpenVAS and Nessus Essentials.

### Security architecture

- **Blockchain project security rebuild** — Led the security infrastructure rebuild for a blockchain project: server hardening, AWS KMS signing keys, Safe multisig, and Microsoft Intune management across a mixed Windows/macOS fleet.

### SOC operations and enablement

- **Microsoft Sentinel SOAR simulation runbook** — Authored a validated 15-day programme covering 10 scenarios.
- **Tabletop exercise playbooks** — Documented exercises using Atomic Red Team, Metasploit and Nmap.
- **Service documentation** — Produced customer-facing SLA documentation, RACI matrix reviews, and SOC tier role and workflow mappings.
- **Hiring** — Designed scenario-based interview sets and interviewed candidates for Tier 1 SOC analyst roles.
- **Windows Network Troubleshooting Toolkit** — Batch-based diagnostics toolkit for Windows 10/11 endpoints.

---

## Tools and technologies

**SIEM / SOAR:** FortiSIEM, Wazuh, Microsoft Sentinel  
**EDR / Endpoint:** CrowdStrike Falcon, Trend Micro Apex One / Vision One, Microsoft Defender, Microsoft Intune  
**Network:** FortiGate (HA), Check Point, Cisco Firepower, Snort, Suricata, Wireshark  
**Breach and attack simulation:** Cymulate  
**Data security:** Imperva SecureSphere DAM, Velotix, Utimaco HSM  
**Fraud prevention / DDoS:** Validit AI, SumSub, FlowSec  
**Cloud / Identity:** Microsoft Entra ID, Azure, Microsoft 365, AWS KMS, Active Directory  
**Vulnerability / Offensive:** Nessus, OpenVAS, Atomic Red Team, Metasploit, Nmap, Burp Suite, Kali Linux  
**Automation:** Ansible, rsyslog, PowerShell, Batch, React  
**Frameworks:** MITRE ATT&CK, PCI DSS v4.0, NIST CSF 2.0, NIST SP 800-53, NIST IR 8374, ISO/IEC 27001, CIS Benchmarks, CMMI

---

## Certifications

- EC-Council Certified Security Analyst (ECSA) — 2026
- EC-Council Certified Incident Handler (ECIH) — *in progress*
- EC-Council Certified Ethical Hacker (CEH v13) — *in progress*
- ISC2 Certified in Cybersecurity (CC) — 2023
- ISO/IEC 27001 Information Security Associate — 2023
- Google Cybersecurity Certificate — 2023
- NITDA Cybersecurity Professional and Associate — 2023
- IBM Relational Database Administration — 2023
- Certified Cybersecurity Educator Professional (CCEP) — 2025

---

## Contact

Open to collaboration on detection engineering, DFIR and SOC maturity work.

- LinkedIn: [linkedin.com/in/frank-chisom-emmanuel](https://www.linkedin.com/in/frank-chisom-emmanuel/)
- Email: [emmanuel.frankchisom@gmail.com](mailto:emmanuel.frankchisom@gmail.com)
