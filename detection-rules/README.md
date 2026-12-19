# Detection rules

Sigma versions of detections I designed or tuned in production SIEM work. The originals run in FortiSIEM; they are rewritten here in a vendor-neutral format with all client accounts, hosts and addresses replaced by placeholders (RFC 5737 addresses, `svc_*` account names).

Each rule came from a real investigation or tuning exercise. The description field records the reasoning, including what was deliberately *not* suppressed. All 27 rules parse and convert cleanly with pySigma.

## Windows

| Rule | ATT&CK | Level | Origin |
|---|---|---|---|
| [Svchost loads unsigned DLL from System32](windows/win_image_load_svchost_unsigned_system32_dll.yml) | T1543.003, T1036.005 | High | [Cryptominer investigation](../write-ups/xmrig-cryptominer-investigation.md) |
| [New svchost service group registered](windows/win_registry_svchost_group_added.yml) | T1543.003 | Medium | Cryptominer investigation |
| [Svchost executed from outside system directories](windows/win_proc_creation_svchost_outside_system_path.yml) | T1036.005 | High | Cryptominer investigation |
| [XMRig loader service installation (IOC)](windows/win_system_service_install_xmrig_loader_ioc.yml) | T1543.003, T1496 | Critical | Cryptominer investigation |
| [DNS query to cryptomining pool domain](windows/net_dns_cryptomining_pool_query.yml) | T1496 | High | Cryptominer investigation |
| [System proxy or PAC configuration modified](windows/win_registry_proxy_autoconfig_modified.yml) | T1090, T1557 | Medium | [Chromium injection investigation](../write-ups/chromium-web-content-injection.md) |
| [Root certificate installed by non-system process](windows/win_registry_root_certificate_installed.yml) | T1553.004 | High | Chromium injection investigation |
| [IIS worker process launches a shell or recon tool](windows/win_proc_creation_iis_worker_spawns_shell.yml) | T1505.003, T1059, T1033 | High | [NemesIIS response](../write-ups/nemesiis-iis-exploitation-response.md) |
| [IIS worker process launches the VB or C# compiler](windows/win_proc_creation_iis_worker_dotnet_compiler.yml) | T1190, T1127 | Medium | NemesIIS response: found four servers a shell-only hunt missed |
| [NemesIIS attacker command-line markers](windows/win_proc_creation_nemesiis_cmdline_markers.yml) | T1059 | Critical | NemesIIS response |
| [Certutil download or decode, or Defender stopped](windows/win_proc_creation_certutil_download_defender_stop.yml) | T1105, T1140, T1562.001 | High | NemesIIS response |
| [Browser updater launches a shell](windows/win_proc_creation_edge_update_spawns_shell.yml) | T1554, T1059 | High | [ARTEX intrusion](../write-ups/artex-payment-server-intrusion.md): 108 of 108 known events matched |
| [Endpoint management agent binary modified](windows/win_file_event_sccm_client_binary_modified.yml) | T1554, T1036.005 | High | ARTEX intrusion |
| [Scheduled task with an ARTEX-style name](windows/win_security_scheduled_task_artex_name.yml) | T1053.005 | Critical | ARTEX intrusion |
| [32-bit shell running reconnaissance commands](windows/win_proc_creation_wow64_shell_recon.yml) | T1082, T1033, T1016 | Medium | ARTEX intrusion |
| [Local account created by net.exe under Task Scheduler](windows/win_proc_creation_net_user_add_from_scheduler.yml) | T1136.001, T1053.005 | High | [Phantom admin accounts](../write-ups/phantom-local-account-creation.md) |
| [Endpoint security agent service stopped](windows/win_system_endpoint_agent_service_stopped.yml) | T1562.001 | High | Rule built on OSQuery service inventory, rewritten for SCM events |
| [Kerberos service ticket requested with RC4](windows/win_security_kerberos_rc4_service_ticket.yml) | T1558.003 | Medium | Rule tuning: exception on one service name, not the account or host |

## Linux

| Rule | ATT&CK | Level | Origin |
|---|---|---|---|
| [Account login shell changed](linux/lnx_auth_usermod_shell_change.yml) | T1098, T1531 | Medium | Live incident: `usermod` shell change on a production server |
| [Timestomping with touch](linux/lnx_proc_creation_touch_timestomp.yml) | T1070.006 | Medium | Rule tuning: lineage-based exclusions instead of a root exemption |
| [Kernel module loaded manually](linux/lnx_proc_creation_kernel_module_load.yml) | T1547.006 | High | Rule tuning: kept high-fidelity, no user or threshold suppression |
| [Syslog service stopped, disabled or masked](linux/lnx_proc_creation_syslog_service_disabled.yml) | T1562.004 | High | Rule tuning: substring match on "kill" fired on read-only commands; added the missing "mask" |
| [ONLYOFFICE web process spawns a shell](linux/lnx_proc_creation_onlyoffice_spawns_shell.yml) | T1190, T1505.003 | Critical | Vulnerability-driven hunt for an exploited ONLYOFFICE flaw |

## Web server

| Rule | ATT&CK | Level | Origin |
|---|---|---|---|
| [NemesIIS exploit request markers in web logs](web/web_iis_nemesiis_exploit_request.yml) | T1190 | High | [NemesIIS response](../write-ups/nemesiis-iis-exploitation-response.md) |

## Database (Imperva SecureSphere DAM, MSSQL)

Built from a baseline of roughly 220,000 audit events and 161 distinct query patterns, attributing each pattern to an account, source and application before writing any exclusion.

| Rule | ATT&CK | PCI DSS v4.0 | Level |
|---|---|---|---|
| [Extended stored procedure run by unapproved account](database/imperva_dam_extended_procedure_unapproved_account.yml) | T1505.001, T1082 | 10.2.1.2, 10.4.1.1 | High |
| [Data modification from unapproved source](database/imperva_dam_data_modification_unapproved_source.yml) | T1565.001 | 10.2.1.1, 10.2.1.2, 10.4.1.1, 7.2.6 | High |
| [Credential column read by unapproved account](database/imperva_dam_credential_column_read.yml) | T1213, T1555 | 10.2.1, 10.4.1.1 | High |

The DAM rules use a custom log source (`product: imperva`, `service: securesphere_dam`). The CEF-to-field mapping is in each rule's description.

## Tuning principles

1. **Tune on lineage, not on user.** Exempting root or SYSTEM removes the cases that matter.
2. **Baseline before excluding.** Every exclusion is tied to a named account, source and application seen in real data.
3. **Thresholds only for volume behaviours.** Archive creation can take a threshold. Kernel module loads cannot.
4. **Keep the raw event.** Parsed fields lose detail, such as bind variable values in database audit logs.
5. **Check the field exists before trusting the rule.** Agentless Windows process events may carry no command line, and some parsers leave the parent process empty. A command-line rule on that data never fires.
6. **Test imported rules in search first.** A converted rule with untranslated field names can match every event, or none.
