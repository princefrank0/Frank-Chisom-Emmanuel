# Phantom admin accounts: two account-creation alerts that weren't what they looked like

**Role:** Tier 3 investigator · **Tooling:** FortiSIEM, PowerShell, Windows event logs · **Environment:** Windows Server estates at two banks (client details withheld)

Both cases started with an alert that looked like an attacker creating a local admin account. Neither was, and in both the useful work was proving what the alert did *not* show.

## Case 1: a command stuck for eight months

**Alert.** The SIEM flagged `cmd.exe` running `net user admin <password> /add` repeatedly on a Windows Server 2012 R2 host.

**What the evidence showed:**
- Two `cmd.exe` processes had been **hung since December 2025**, more than eight months earlier. Their `net1.exe` children never finished.
- That explained why there was **no Event 4720** (account created) and no `admin` account on the server. The command was attempted, never completed, and kept being reported.
- Both processes were children of the `svchost.exe -k netsvcs` instance that hosts Task Scheduler and WMI.
- **WMI persistence was ruled out:** only the default event filter existed, with no consumers or bindings.
- **The endpoint agent was ruled out as the launcher.** It ran on a separate branch under `services.exe`, which corrected an assumption made early in the case.
- No task file or TaskCache entry remained, which suggests a scheduled task that was deleted after it ran.

**Next step handed over:** check whether the Task Scheduler operational log still reached back to December 2025, since that log would name the task. The client was told plainly that the account was never created, but that whoever scheduled the command had administrative access eight months earlier.

## Case 2: an account created 4,000 times a day

**Alert.** A decommissioned local admin account was being **created and deleted about 4,000 times a day** across roughly 40 domain-joined servers, on every server in the same second.

**First hypothesis: Group Policy Preferences.** Event 4098 at the same second named the Default Domain Policy, and the pattern fitted a GP refresh. I worked through it in order:
1. Searched every GPO's `Groups.xml` in SYSVOL for the account name
2. Read the local Group Policy history cache on an affected server
3. Read the Default Domain Policy's preference file in full. It only disabled the built-in accounts, and an expired item explained the 4098 noise
4. Resolved an unreadable GPO, which turned out not to apply to the server

**The test that ended it.** Forcing a Group Policy refresh did **not** produce a new create-and-delete pair. That ruled Group Policy out, and I stopped the team spending more time on it.

**What the SAM showed:**
- The built-in Administrator (RID 500) had been renamed, a sound hardening step.
- The phantom account was created at **RID 66644**, while the highest RID in the SAM was 503. Every creation uses a new RID, so this server alone had seen about **66,000 creations**.
- At one creation per cycle, that fitted a roughly 30-minute schedule running for 18 to 24 months, which matched when the account was decommissioned. Whatever was set up to "retire" the account was the thing recreating it.

**Next step handed over:** enable process creation auditing (4688) with command lines on one server and wait one cycle. The next creation would name the binary responsible.

## MITRE ATT&CK (what was being ruled out)

| Technique | Finding |
|---|---|
| T1136.001 Create Account: Local Account | Case 1 attempted but never completed; case 2 automated, not an attacker pattern |
| T1053.005 Scheduled Task | Likely launcher in case 1 |
| T1546.003 WMI Event Subscription | Ruled out in case 1 |
| T1484.001 Group Policy Modification | Ruled out in case 2 by reproduction test |

## Detection produced

- [Local account created by net.exe under Task Scheduler](../detection-rules/windows/win_proc_creation_net_user_add_from_scheduler.yml)

## Lessons

- An alert on a command is not proof of its outcome. Check for the event the command would have produced.
- Reproduce a hypothesis before investing more time in it. One `gpupdate /force` saved days.
- Identifiers are evidence. A RID number dated an automation two years old.
- Hand over the one check that will close the case, not a list of ten.
