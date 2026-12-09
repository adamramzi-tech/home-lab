# Infrastructure Automation and Scripting Track

## Overview

This track operationalizes the Active Directory environment built in the enterprise infrastructure track by replacing manual administrative workflows with repeatable, documented PowerShell scripts.

The environment built across the Linux and enterprise infrastructure tracks is fully operational but entirely manually administered. Every user provisioning task, group membership change, GPO report, and health check currently requires direct tool interaction. This track builds the administrative automation layer that a production environment of this complexity would require.

Active Directory is the center of gravity. It governs authentication across Windows and Linux systems, controls group and OU membership, and is the authoritative identity source for the environment. Automating AD administration produces compounding operational value because every other system in the environment depends on AD for identity.

Docker, Linux, and Wazuh automation appear in this track where they reinforce the AD-centric story: the user lifecycle scripts confirm that AD provisioning produces the expected result on Linux (Lab 01), and health reporting includes Docker service state and Wazuh agent enrollment as supporting checks on the AD-dependent environment.

This track does not introduce new infrastructure. It deepens the operational value of infrastructure that already exists.

---

## Architectural Context

- [ADR-014: Establish Long-Term Infrastructure Expansion Roadmap](../architecture/decisions/014-establish-long-term-infrastructure-expansion-roadmap.md)
- [ADR-015: Establish Infrastructure Automation and Scripting Track](../architecture/decisions/015-establish-infrastructure-automation-and-scripting-track.md)

---

## Prerequisites

This track builds directly on the enterprise infrastructure track. The following must be operational before beginning:

- DC01 running Active Directory Domain Services and AD-integrated DNS
- WIN11-CLIENT01 domain-joined with Group Policy applied and validated
- Ubuntu Server joined to `corp.home.arpa` with SSSD and PAM-based access control operational
- Wazuh Manager, Indexer, and Dashboard running with agents enrolled on all three systems
- Docker infrastructure running on Ubuntu Server

---

## Primary Tooling

- PowerShell with the Active Directory module
- PowerShell with the Group Policy module
- Windows Task Scheduler for recurring automation
- Bash for cross-platform validation steps on Ubuntu Server where appropriate
- PSScriptAnalyzer and Pester for static analysis and unit testing of the script library, per [ADR-017](../architecture/decisions/017-adopt-powershell-static-analysis-and-unit-testing.md)

---

## Labs

| Lab | Focus Area |
|---|---|
| [01 - User Lifecycle Automation](01-user-lifecycle-automation.md) | User provisioning and offboarding scripts covering account creation, group assignment, disablement, and cleanup |
| [02 - Group and OU Administration](02-group-and-ou-administration.md) | Bulk group membership management, OU reporting, and account inventory automation |
| [03 - Static Analysis and Unit Testing](03-static-analysis-and-unit-testing.md) | PSScriptAnalyzer static analysis and Pester unit testing across the Lab 01 and Lab 02 script library, per [ADR-017](../architecture/decisions/017-adopt-powershell-static-analysis-and-unit-testing.md) |
| [04 - Group Policy Reporting and Audit](04-group-policy-reporting-and-audit.md) | GPO inventory, RSoP reporting, and policy compliance validation scripts |
| [05 - Scheduled Health Reporting](05-scheduled-health-reporting.md) | Recurring environment health report covering AD service state, Wazuh agent enrollment, and Docker service status |

---

## Script Library

Completed scripts are maintained in:

```text
infrastructure/automation-and-scripting/
```

Each script is documented with purpose, usage, parameters, expected output, and validation steps.

---

## Track Status

| Lab | Status |
|---|---|
| 01 - User Lifecycle Automation | Complete |
| 02 - Group and OU Administration | Complete |
| 03 - Static Analysis and Unit Testing | Complete |
| 04 - Group Policy Reporting and Audit | Complete |
| 05 - Scheduled Health Reporting | Complete |

All five labs are complete, and with them the track. Per [ADR-018](../architecture/decisions/018-retire-cross-platform-validation-lab.md), Scheduled Health Reporting was the track's fifth and final lab. The library it leaves behind is thirteen PowerShell scripts and thirteen Pester test files, swept together at the close of Lab 05 with a clean `Invoke-ScriptAnalyzer` pass and 172 of 172 Pester tests passing.

One change has been made to the library since. Lab 02 of the Cloud and Hybrid Identity track changed `New-LabUser.ps1` to derive the user principal name suffix from the target OU, so accounts created in a synchronized organizational unit receive the routable `@brindeck.com` suffix, and extended `New-LabUser.Tests.ps1` to cover both branches. The suite now stands at 174 tests with the analyzer sweep still clean. The revision is appended to [Lab 01](01-user-lifecycle-automation.md) rather than written into its original narrative.

Two items carry forward against this track from that same lab rather than being closed by it, and they are not the same weight. `Get-LabWazuhAgentStatus.ps1`'s default `-AgentName` list, `DC01`, `WIN11-CLIENT01`, and `UBUNTU-SERVER`, was written in [Lab 05](05-scheduled-health-reporting.md) before `SYNC01` existed, so the scheduled health report has never asked about that host at all and has been returning `Healthy` over the gap rather than because the host was checked and found fine. Called directly with `SYNC01` added to the list, the check returns `active`, so the enrollment itself is sound and what needs correcting is the default. That is the same shape of defect [Linux Lab 06](../linux-infrastructure/06-monitoring-stack-lab.md) was revised for, a green result covering something never actually watched, and it is the one of the two with live consequences. Second, and minor by comparison, `Get-LabDockerServiceStatus.ps1`'s own documentation describes authenticating with the Portainer `admin` account, but the account that actually authenticates is a personal, non-`admin`-named one; nothing depends on the mismatch, so it is a documentation correction rather than a live gap.

A third item, of the same documentation-only shape as the second, sits beside it. `Get-LabWazuhAgentStatus.ps1`'s comment-based help says it authenticates with the Manager API's `wazuh-wui` account, and both its own credential prompt and `Invoke-LabHealthReport.ps1`'s ask for `wazuh-wui`, but the scheduled path authenticates as `labhealthcheck-wazuh`, the `agents_readonly` account [Lab 05](05-scheduled-health-reporting.md) Step Six-A provisioned. Nothing depends on that mismatch either. It does bear on correcting the first item: `Invoke-LabHealthReport.ps1` calls `Get-LabWazuhAgentStatus` without `-AgentName` and has no parameter to pass a list through, so the scheduled report can only start checking `SYNC01` through a change to the default list or a new orchestrator parameter.

---

## Completed Work

- `New-LabUser.ps1` authored and run from WIN11-CLIENT01: pre-flight duplicate check, AD account creation, OU placement, role group assignment, optional `Linux-Admins` membership, and four-point self-validation querying AD back after creation
- `Remove-LabUser.ps1` authored and run from WIN11-CLIENT01: pre-flight existence check, account disablement, removal of removable group memberships while preserving the primary group and account object, and three-point self-validation
- both scripts run end to end against a live test account (`jdoe`): provisioned with Linux access, SSH access confirmed via an authenticated session with a valid Kerberos ticket, offboarded, and SSH access confirmed denied afterward
- cross-platform identity chain (AD group membership → SSSD resolution → PAM authorization → SSH) validated in both directions against a real account
- SSSD cache behavior documented: a negative-cache entry for a never-resolved new account required a full `systemctl restart sssd` rather than `sss_cache -u`; post-offboarding cache updates were observed to apply per-attribute rather than atomically per-account
- [ADR-016](../architecture/decisions/016-run-automation-scripts-from-domain-joined-client.md) established WIN11-CLIENT01, not DC01, as the standing execution endpoint for all scripts in this track
- `Add-LabGroupMembers.ps1` authored and run from WIN11-CLIENT01: CSV-driven bulk group membership additions grouped by target group, per-member pre-validation before `Add-ADGroupMember` is called (confirmed via live diagnostic that the cmdlet validates its `-Members` array atomically), and a partial-success batch model proven with a real negative test (an invalid account excluded and reported while a valid account in the same batch still succeeded)
- `Get-LabOUReport.ps1` authored and run from WIN11-CLIENT01: per-OU user and computer census using `-SearchScope OneLevel`, correctly enumerating all 5 OUs in the domain including the built-in `Domain Controllers` OU, with console output and optional `-ExportPath` CSV export confirmed to match exactly
- `Get-LabAccountInventory.ps1` authored and run from WIN11-CLIENT01: full domain account inventory with resolved group memberships, reusing `Remove-LabUser.ps1`'s primary-group exclusion pattern, blank `LastLogonDate` values preserved rather than substituted, and console output and optional `-ExportPath` CSV export confirmed to match exactly
- every script's reported result independently cross-checked against a standalone AD query run outside of any script (`Get-ADGroupMember`, `Get-ADUser`/`Get-ADComputer`, `Get-ADPrincipalGroupMembership`), rather than relying solely on each script's own internal self-validation
- PSScriptAnalyzer and Pester 5.6.1 adopted per [ADR-017](../architecture/decisions/017-adopt-powershell-static-analysis-and-unit-testing.md): `PSAvoidUsingWriteHost` deliberately excluded via `PSScriptAnalyzerSettings.psd1` with a written justification, every other default rule active
- 49 Pester unit tests authored across all five scripts (22 for the Lab 01 scripts, 27 for the Lab 02 scripts), every Active Directory cmdlet mocked so the suite runs on WIN11-CLIENT01 without a live domain or credentials
- a full-library `Invoke-ScriptAnalyzer` scan (including the test files, not just the production scripts) surfaced a real `PSAvoidUsingConvertToSecureStringWithPlainText` finding in `New-LabUser.Tests.ps1`, resolved by switching to an empty `[System.Security.SecureString]::new()`; the library passes a clean, zero-finding scan and the combined 49-test suite still passes in full
- `Get-LabGPOInventory.ps1`, `Get-LabGPOLinkReport.ps1`, and `Get-LabRSoPReport.ps1` authored and run from WIN11-CLIENT01: read-only GPO inventory, per-OU link and inheritance reporting, and Resultant Set of Policy reporting, each cross-checked against native Group Policy cmdlets and `gpresult`
- `Get-GPResultantSetOfPolicy` in logging mode confirmed by diagnostic to require both an elevated session and a prior (not necessarily current) interactive logon by the target user on the client
- 21 further Pester tests authored alongside the Lab 04 scripts rather than retrofitted, bringing the suite to 70
- [ADR-018](../architecture/decisions/018-retire-cross-platform-validation-lab.md) retired the planned standalone cross-platform validation lab as redundant with Lab 01, making Scheduled Health Reporting the track's fifth and final lab
- `Get-LabADServiceHealth.ps1`, `Get-LabWazuhAgentStatus.ps1`, and `Get-LabDockerServiceStatus.ps1` authored and run from WIN11-CLIENT01: DC01's `NTDS`, `DNS`, `Netlogon`, `Kdc`, `W32Time`, and `ADWS` service state via `Get-Service -ComputerName`, Wazuh agent enrollment via the Wazuh Manager REST API, and Docker container state via the Portainer REST API, with no new remoting technology introduced to reach Ubuntu Server
- each check classified `Healthy`, `Unhealthy`, or `Unknown`, so an unreachable host or API is reported as neither a false all-clear nor a false incident; `Unknown` earned that place three separate times rather than once at design time, twice as a live-only misclassification a fully passing Pester suite had not caught and once as the reason a least-privileged run-as account was rejected
- `Invoke-LabHealthReport.ps1` authored as the orchestrator: worst-wins aggregation across the three checks, a console table for interactive runs, and a timestamped report file written on every run
- least-privileged API accounts pursued on both platforms: a `labhealthcheck-wazuh` account under the built-in `agents_readonly` role succeeded; Portainer Community Edition was found to have no equivalent, since it hides existing resources from non-admin users by design, so the admin account stayed as a named, accepted exposure
- both API credentials stored as DPAPI-protected `Export-CliXml` files outside the repository and loaded non-interactively by the scheduled run, with no plaintext credential in any script, argument, or configuration file
- `Register-LabHealthReportTask.ps1` authored, the only state-changing script in the health-reporting set and the track's first real `SupportsShouldProcess` implementation: registers the orchestrator as a daily 07:00 Task Scheduler job running as `labadmin` at `RunLevel Limited`, a documented compromise after a live probe proved a plain domain account cannot open the Service Control Manager on DC01
- the task observed firing unattended twice, once as a `StartWhenAvailable` catch-up after a real power outage and once as a genuine 07:00 time trigger with no one logged on, confirmed by `LastTaskResult 0` and operational-log event `107`
- a live `Unhealthy` report root-caused to a two-month-old monitoring-stack outage the report itself surfaced, remediated, and followed by a `Healthy` result from the next scheduled firing, demonstrating the classification discriminates a real fault from a clean environment
- the full combined library, all thirteen scripts and thirteen test files, swept together for the first time: a clean `Invoke-ScriptAnalyzer -Recurse` pass and 172 of 172 Pester tests, closing the track's final success criterion and the track itself

---

## Success Criteria

This track is considered complete when:

- a new user can be fully provisioned in AD, assigned to the correct groups and OU, by running a single script, with the resulting Linux SSH access demonstrated against Ubuntu Server (Lab 01)
- an existing user can be offboarded cleanly, disabled in AD, and removed from relevant groups by running a single script, with the resulting loss of Linux SSH access demonstrated against Ubuntu Server (Lab 01)
- GPO state and RSoP compliance can be reported on demand without manual intervention (Lab 04)
- a scheduled job produces a regular health report covering AD service state, Wazuh agent enrollment, and Docker service status (Lab 05)
- all scripts are documented to lab standard: purpose, usage, parameters, expected output, and validation steps
- the `infrastructure/automation-and-scripting/` directory contains a coherent operational script library that can be used without additional context
- the script library passes a documented PSScriptAnalyzer standard and carries Pester unit tests covering the decision logic of its scripts, per [ADR-017](../architecture/decisions/017-adopt-powershell-static-analysis-and-unit-testing.md) (Lab 03, extended by Labs 04 and 05)

Each of these was met and recorded in the lab it was closed by. The last of them, the scheduled health report, was closed in Lab 05 by a Task Scheduler job on WIN11-CLIENT01 observed firing unattended and producing a timestamped report without anyone logged on.
