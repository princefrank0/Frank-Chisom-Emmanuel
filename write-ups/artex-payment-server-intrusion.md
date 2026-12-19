# ARTEX: an AI-driven intrusion on payment transaction-status servers

**Role:** Tier 3 lead investigator · **Tooling:** FortiSIEM, Trend Vision One · **Environment:** payment processing servers at a financial institution (client details withheld) · **Status:** investigation ongoing; this write-up covers only what is established and omits all indicators

## Summary

An attacker used ARTEX, an AI-driven attack tool, against a group of Windows servers that answer payment transaction-status queries. The SOC detected it and alerted the client within hours. The vendor's alert covered four servers. A full SIEM hunt found nine affected, with a tenth under review, and later found why the activity kept returning after the client deleted the attacker's files.

## How it unfolded

1. **Initial alert.** An EDR alert export showed ARTEX files on four servers. We advised containment immediately.
2. **Scope widened.** The EDR vendor then flagged another server directly. Rather than rely on vendor alerts, I ran a full hunt in the SIEM to find every affected server.
3. **Entry point.** ARTEX files were written through the payment application itself, on several servers within the same few minutes.
4. **Behaviour.** The scripts tried to copy registry password hives and search configuration files, tested payment interfaces with status queries, and restarted the transaction-status service. Each step used a newly generated script name, so name and hash searches always missed the next one.

## The reinfection

The client deleted the ARTEX files, and they came back. Evidence collected from one server showed why:

- **Five signed Microsoft program files had been replaced.** Four belonged to the endpoint management agent and one to the browser updater. All five had lost their valid digital signatures and had changed during the attack window.
- **The timing tied them to the spread.** The first three were replaced two to three minutes after six other servers' computer accounts logged on to that server.
- **The management agent and the browser updater launched the attacker's commands.** That explained why deleting files in the temp folder never stopped the activity.
- **Scheduled tasks** with ARTEX-style names were recreated by SYSTEM after cleanup.

The attacker ran as SYSTEM. On a host like that you cannot prove the last hidden piece is gone, so the recommendation was to isolate, preserve evidence, rebuild from a clean image and reset credentials before reconnecting, not to clean the servers in place.

## Detection

- **Command lines were missing.** Process events collected agentlessly carried no command lines, so two command-line rules were deactivated. PowerShell and endpoint-agent events did carry commands and were used instead.
- **New rules** covered ARTEX file names and commands, the test identities used against the payment application, 32-bit shells running reconnaissance, and the browser updater launching shells. The updater rule matched 108 of 108 known malicious events with no false positives in the test window.
- **File access auditing** was enabled on the temp folder so the next write would name the process responsible.

## Keeping verdicts honest

- **Attribution was left open.** The attacker worked only through the client's own systems and no external server was found, which points inward but proves nothing. Every summary, including the one for the managing director, said "not established". Naming a suspect without evidence can wrongly harm someone.
- **A suspected link to a separate IIS compromise** at the same client was tested, not assumed. There was no overlap in files, indicators, behaviour or entry point, and two specific searches were set to settle it.
- **A log search for ARTEX markers** flagged on another server was assessed as an investigator's search (read-only, interactive, matching our own reported markers), but was not closed until a named person confirmed it. No exception was added for the marker, because it would also hide real ARTEX activity.

## MITRE ATT&CK

| Tactic | Technique |
|---|---|
| Initial Access | T1190 Exploit Public-Facing Application |
| Execution | T1059.001 PowerShell, T1059.003 Windows Command Shell |
| Persistence | T1053.005 Scheduled Task, T1554 Compromise Host Software Binary |
| Defense Evasion | T1036.005 Match Legitimate Name or Location |
| Credential Access | T1003.002 Security Account Manager, T1552.001 Credentials in Files |
| Discovery | T1082 System Information Discovery |
| Impact | T1489 Service Stop |

## Detections produced

- [Browser updater launches a shell](../detection-rules/windows/win_proc_creation_edge_update_spawns_shell.yml)
- [Endpoint management agent binary modified](../detection-rules/windows/win_file_event_sccm_client_binary_modified.yml)
- [Scheduled task with an ARTEX-style name](../detection-rules/windows/win_security_scheduled_task_artex_name.yml)
- [32-bit shell running reconnaissance commands](../detection-rules/windows/win_proc_creation_wow64_shell_recon.yml)

## Lessons

- Vendor alerts show what the vendor saw. Scope comes from your own hunt.
- If deleted files keep coming back, look for what launches them, not where they land.
- AI-driven tooling rewrites itself at each step. Detect behaviour and lineage, not names and hashes.
- Attribution is a finding like any other. It needs evidence.
