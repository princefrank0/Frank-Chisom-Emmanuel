# Write-ups

Sanitised case studies from investigations I led. Client names, hosts, users and internal addresses are removed. Public threat indicators are kept and defanged. Indicators from investigations still open are left out.

| Case | Focus | Tooling |
|---|---|---|
| [Persistent XMRig cryptominer](xmrig-cryptominer-investigation.md) | Mapping a ServiceDll implant that re-dropped a miner after every EDR kill | CrowdStrike Falcon |
| [Chromium web-content injection](chromium-web-content-injection.md) | Correcting a misread alert and using the process pattern to isolate a host-level cause | Trend Micro Apex One, Vision One |
| [NemesIIS outbreak response](nemesiis-iis-exploitation-response.md) | Advising CISOs, building detections, and confirming IIS compromises at two banks | FortiSIEM, Vision One, FortiGate IPS |
| [ARTEX intrusion on payment servers](artex-payment-server-intrusion.md) | Scoping an AI-driven intrusion and finding the replaced binaries that kept reinfecting it | FortiSIEM, Vision One |
| [Phantom admin accounts](phantom-local-account-creation.md) | Two account-creation alerts that weren't attackers, and how each was proved | FortiSIEM, PowerShell |
| [SIEM agent blamed for a slowdown](siem-agent-performance-rca.md) | A controlled comparison showing the agent wasn't the cause | FortiSIEM |
| [Third-party breach attribution](third-party-breach-attribution.md) | Tracing a university's leaked data to another organisation's breach | Breach intelligence |
