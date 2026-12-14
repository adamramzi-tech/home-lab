# Maintenance Log

This log records environment-wide maintenance and return-to-service work that falls outside any lab. Entries are dated and appended oldest first. Where maintenance changes configuration that a completed lab documents, the change is also appended as a dated section at the end of that lab document, following the repository's convention for revising a completed lab, and points back to the entry here.

---

## 2026-12-14: Infrastructure Reactivation

Times are Eastern (UTC-05:00) unless marked UTC.

### Background and initial environment state

The three virtual machines had been shut down since 2026-10-08, when Cloud Lab 04 closed, and no lab had run against the environment since. Before anything was started, at 12:15, the three virtual machines were read from their folders under `D:\VMware\Virtual Machines` on the Windows 11 host:

| VM | Suspend state file (`.vmss`) | Lock (`.lck`) | `.vmx` last written | State |
|---|---|---|---|---|
| DC01 | None | None | 2026-10-08 16:23:36 | Shut down |
| `SYNC01` | None | None | 2026-10-08 14:38:46 | Shut down |
| WIN11-CLIENT01 | None | None | 2026-10-08 16:23:17 | Shut down |

`SYNC01`'s VMware log later confirmed a guest shutdown at 18:38:45 UTC on 2026-10-08. Ubuntu Server, the physical host, was asleep: its journal recorded a suspend at 09:54:12 on 2026-11-10, and its current boot dated from 09:17 on 2026-10-29.

### Windows evaluation licensing

Each virtual machine was read with `slmgr /dlv` and `slmgr /xpr` before anything on it was changed. A virtual machine qualified for a rearm only if it was an evaluation that had expired or had fewer than 60 days left.

| VM | Edition | Evaluation | Found | Action taken | After |
|---|---|---|---|---|---|
| DC01 | Windows Server 2022 Standard Evaluation (ServerStandardEval) | Yes | Initial grace period, 10 days, ending 2026-12-24; 6 rearms | `slmgr /rearm` and restart, then `slmgr /ato` | Licensed, expiring 2027-06-12 13:30:06; 5 rearms |
| `SYNC01` | Windows Server 2022 Standard Evaluation (ServerStandardEval) | Yes | Licensed, 69 days, expiring 2027-02-21 11:21:56; 6 rearms | None, above the threshold | Unchanged |
| WIN11-CLIENT01 | Windows 11 Enterprise Evaluation (EnterpriseEval) | Yes | Expired, `Notification` (`0xC004FC07`); 1 rearm | `slmgr /rearm` and restart | Licensed, expiring 2027-03-14 14:35:45; 0 rearms |

WIN11-CLIENT01's expiry read 14:35:08 at 14:47 and 14:35:45 at 17:09; the later reading is recorded.

### Infrastructure health and service validation

**DC01.** At 13:18, before the rearm, and again at 13:27, after its restart, `NTDS`, `DNS`, `Netlogon`, `KDC`, and `ADWS` were Running; `Get-ADDomain` returned `Windows2016Domain` with `DC01.corp.home.arpa` as PDC emulator; `corp.home.arpa` resolved to `192.168.1.10`; and the `_ldap._tcp.dc._msdcs` SRV record returned `dc01.corp.home.arpa` on port 389. `w32tm` read stratum 4 from `time.cloudflare.com,0x8`. The forwarders included `1.1.1.1` and `8.8.8.8`, matching Enterprise Lab 03 and `enterprise-resource-plan.md`. The `WLMS` provider was present and had logged nothing. `dcdiag` is covered under Issues.

**`SYNC01`.** Time from `DC01.corp.home.arpa` at stratum 5, `Test-ComputerSecureChannel` True, `ADSync` Running, no `WLMS` events. Entra Connect is covered under Issues.

**WIN11-CLIENT01.** Time from DC01, secure channel True. `gpresult` applied `Workstation-Security-Baseline` and `Default Domain Policy` to the computer and `IT-Admin-Environment` to `labadmin`. `Invoke-Pester -Path C:\Scripts` under Pester 5.6.1 returned 174 of 174 passed in 17.2 seconds. The `LabHealthReport` task last ran at 14:22:17 with result 0, a `StartWhenAvailable` catch-up after boot; the firings missed while the virtual machines were off were expected. Three pending updates (KB5143579, KB5135565, KB5137282) were installed by a servicing restart at 15:47:55, which followed a restart issued at 15:44:49.

**Ubuntu Server.** `resolvectl` showed `Current DNS Server: 192.168.1.10` and `192.168.1.10` as the only server in `eno2`'s list, so the resolver had not failed over and `systemd-resolved` was not restarted. The clock was synchronized. All eight long-running containers were up under `unless-stopped` or, for the three Wazuh containers, `always`; `frontend` and `backend`, the Linux Lab 05 teaching containers, were exited with restart policy `no`, as Automation Lab 05 recorded. Through NGINX Proxy Manager, `grafana.local` and `prometheus.local` returned 302 and `portainer.local` and `npm.local` returned 200; the Wazuh dashboard returned 302 on port 8443. SSSD and Kerberos are covered under Issues.

**Wazuh and the health report.** `Get-Help Invoke-LabHealthReport.ps1 -Full` listed only `WazuhCredential`, `PortainerCredential`, `SecretsDirectory`, and `ReportDirectory`, so the report's Wazuh check still covers only its three-host default, and `SYNC01` was checked with `Get-LabWazuhAgentStatus.ps1` naming all four agents. After the corrective action below, at 17:47:26, all four read `active`, and the interactive report at 17:46:34 read `Overall: Healthy` (`LabHealthReport-20261214-174634.html`).

### Issues encountered and corrective actions

**DC01's evaluation had not been activated, and a rearm alone renewed only the 10-day grace period.** DC01 read `Initial grace period` with 10 days and 6 rearms. It was rearmed at 13:23:00 and restarted, and at 13:27 read:

```text
License Status: Initial grace period
Time remaining: 14398 minute(s) (10 day(s))
Remaining Windows rearm count: 5
```

The rearm had restarted the grace period and consumed a rearm without starting an evaluation period. `slmgr /ato` at 13:33:02 activated the evaluation key already installed, with no product key installed and no edition change: `Product activated successfully`, `License Status: Licensed`, 180 days.

**`dcdiag` reported a failed test with exit code 0.** After the restart, `dcdiag /q` printed `DC01 failed test DFSREvent` and returned exit code 0. The event was DFS Replication 1202 at 13:25:08, "failed to contact domain controller to access configuration information," logged 27 seconds after the service started; 1206, "successfully contacted domain controller DC01.corp.home.arpa," followed at 13:30:08. The 12:19 boot logged 1206 with no error, and `SYSVOL Share` read State 4 (Normal). No action was taken.

**DC01's DNS held records from a previous IPv6 prefix.** At 13:18 the SRV answer returned DC01's host AAAA records on a different global /64 prefix from the one Ethernet0 held. At 13:21 the zone's `dc01` records carried the current prefix, re-registered dynamically between the two readings with no action taken. Both prefixes are public and are not recorded here.

**`SYNC01`'s Entra Connect certificate had expired, and the certificate was rotated.** At 13:39, `Get-ADSyncScheduler` failed with `AADSTS700027: ... The key used is expired`, naming a key valid from 2026-08-26 23:28:39 to 2026-11-24 23:28:39 UTC. The last synchronization cycle was 18:23:51 to 18:24:00 UTC on 2026-10-08, and none had run since boot. The Application log held no certificate expiry warning (1011) or error (1012) since 2026-08-26. The wizard's current configuration read:

| Field | Before | After |
|---|---|---|
| Application (client) ID | `6d177c14...` | `6d177c14...` |
| Application and certificate managed by | EntraConnectSync | EntraConnectSync |
| Automatic rotation enabled | True | True |
| Thumbprint | `229C3077...` | `AEC7B357...` |
| Valid | 2026-08-26 23:28:39 to 2026-11-24 23:28:39 GMT | 2026-12-14 19:03:57 to 2027-03-14 19:03:57 GMT |
| Provider | Microsoft Software Key Storage Provider | Microsoft Software Key Storage Provider |

The wizard's Rotate application certificate task was run as `admin@brindeck.com`, with no other setting changed. Internet Explorer Enhanced Security Configuration blocked `https://aadcdn.msftauth.net` in the sign-in window, and that domain was added to the signed-in user's Trusted Sites, with Enhanced Security Configuration left on. "Start the synchronization process when configuration completes" was left unchecked. The wizard reported `Rotating application certificate completed successfully.` **This changed tenant-side state: Entra Connect added a new certificate credential to its application registration.** Events 906 and 1014 at 14:03:57 recorded that the Trusted Platform Module provider was "not ready for use" and that the certificate was created in the software key storage provider instead. No event reported a failure to remove the old credential.

The unchecked option left `SyncCycleEnabled` False, and `Set-ADSyncScheduler -SyncCycleEnabled $true` was run at 14:12. `NextSyncCycleStartTimeInUTC` stayed at 19:04:30 UTC, still in the past at 14:21 with no cycle run. `SYNC01`'s VMware log showed it had been suspended at 19:03:21 UTC and resumed at 19:03:41 UTC during the wizard's configuration, so the stale timer followed both a suspend and a disabled scheduler. The track's documented fix, a full restart of the virtual machine, was applied at about 14:23. A scheduler-started cycle ran at 19:23:48 UTC, and its exports to both connectors read `success`.

**`SYNC01` was suspended a second time.** The VMware log recorded a second suspend at 19:34:12 UTC, before the 19:53:47 UTC cycle. All three suspends recorded on 2026-12-14 and 2026-10-08 were `VMAutomation_SuspendImpl: SoftSuspend` requests, and no action on the host accounted for those of 2026-12-14. Both host drives had over 240 GB free. After `SYNC01` was resumed, `NextSyncCycleStartTimeInUTC` read 19:53:47 UTC at 20:51 UTC, and a second full restart was applied. A cycle ran at boot at 20:53:03 UTC, and scheduled cycles followed unforced at 21:24:03, 21:54:04, and 22:24:03 UTC.

**WIN11-CLIENT01's evaluation had expired.** It read `License Status: Notification`, reason `0xC004FC07`, with 1 rearm, and `WLMS` event 100 at 14:14:03 read "The license period for this installation of Windows has expired. The operating system will shutdown every hour." Older event 100 entries were dated 2026-05-30 and 2026-08-18. The rearm at 14:33:38, the last available, and a restart returned it to `Licensed` with 90 days and no `/ato`. `WLMS` logged event 100 again at 14:35:04, four seconds before the new period's 14:35:08 start; no shutdown occurred between 14:36 and 15:44, and no `WLMS` event was logged after 14:36.

**SSSD on Ubuntu Server had been failed since 2026-10-29.** `sssd.service` read `failed (Result: exit-code)` since 09:18:18 on 2026-10-29. SSSD's own log recorded:

```text
(2026-10-29  9:18:18): [sssd] [services_startup_timeout] (0x0020): Providers did not start in time!
(2026-10-29  9:18:18): [sssd] [monitor_quit] (0x3f7c0): Returned with: 1
```

The `corp.home.arpa` backend entered its main loop in the same second and was terminated. `sssd.conf` was mode `0640 root:sssd`, and `/etc/sssd/pki`, the target of a pre-start step that exited 1, did not exist. Nothing restarted the unit. `sudo systemctl start sssd` at 17:30:33 brought it to `active (running)`; `getent passwd` and `id` resolved `testuser01@corp.home.arpa` with its domain groups, and `kinit` issued `testuser01@CORP.HOME.ARPA` a ticket valid from 17:31:09 to 03:31:09 on 2026-12-15.

**The Wazuh manager had stopped accepting agent connections.** At 17:33 all four agents read `disconnected`, and the interactive health report at 17:33:38 read `WazuhAgentStatus: Unhealthy` and `Overall: Unhealthy` (`LabHealthReport-20261214-173338.html`), correctly. Inside the manager container, `wazuh-remoted` was running and had last logged its start on 2026-10-29 at 13:20:38 UTC. Its 1514 listener held 129 connections waiting to be accepted, against 0 on 1515 and 55000; a direct connection to the container on 1514 timed out; and `wazuh-authd` was rejecting re-enrollment requests from DC01, `SYNC01`, and WIN11-CLIENT01 because their keys already existed. `docker restart single-node-wazuh.manager-1` restarted the container at 22:44:10 UTC with no configuration change. `wazuh-remoted` was listening on 1514 at 22:44:25 UTC with an empty queue, `agent_control -l` read all four agents `Active`, and the health report was rerun as above.

### Outstanding findings and deferred work

- **`SYNC01`'s evaluation expires 2027-02-21 11:21:56**, with 6 rearms. Owner: the next maintenance entry.
- **WIN11-CLIENT01's evaluation expires 2027-03-14 14:35:45 with no rearms left**, so a rearm cannot extend it again. Owner: the next maintenance entry.
- **DC01's evaluation expires 2027-06-12 13:30:06**, with 5 rearms. Owner: the next maintenance entry.
- **Entra Connect's certificate rotates only while the scheduler runs.** The managed certificate lasts 90 days, so `SYNC01` must be running through each rotation window or the certificate expires again. The current certificate reaches 70 percent of its life, day 63, on 2027-02-15 and expires on 2027-03-14 19:03:57 GMT. The warning date falls six days before `SYNC01`'s evaluation expires on 2027-02-21. Owner: the Cloud and Hybrid Identity track README.
- **Importing from Microsoft Entra ID fails on every cycle.** In each of the five cycles from 19:23:48 to 22:24:03 UTC, the `brindeck.onmicrosoft.com - AAD` connector's Delta Import ended `stopped-server-down`, with events 6803, 6110 ("the watermark was not saved"), and 109: "Error Code: 78. Error Description: An internal error has occurred. This operation will be retried during the next synchronization. If the issue persists for more than 24 hours, contact Technical Support." Exports to the tenant succeeded throughout. The 24-hour mark is 19:23 UTC on 2026-12-15. No full import was forced. Owner: the Cloud and Hybrid Identity track README, ahead of Lab 05, which depends on synchronization.
- **`SYNC01` was suspended by requests of unidentified origin** at 19:03:21 and 19:34:12 UTC. A suspend leaves the scheduler's timer stale and, across a rotation window, would stop the certificate from rotating. Owner: the next maintenance entry.
- **SSSD has no recovery after a failed start.** A startup timeout at boot left it down for 46 days. Owner: the Linux Infrastructure track.
- **The Wazuh manager's listener stopped accepting connections for a reason not established.** Owner: the Enterprise Infrastructure track.
- **The `LabHealthReport` trigger is fixed at UTC-05:00.** Its `StartBoundary` reads `2026-08-20T06:00:00-05:00`, which fired at 07:00 local during daylight time, as Automation Lab 05 documents, and fires at 06:00 local now. `Get-LabWazuhAgentStatus.ps1`'s default list still omits `SYNC01`. Owner: the Infrastructure Automation and Scripting track.
- **DC01's third DNS forwarder is on the previous IPv6 prefix and did not answer a query.** `topology.md` does not list forwarders. Owner: the Enterprise Infrastructure track.
- **The Linux track README's carry-forward entry no longer matches a reading.** It says `resolvectl` lists the router and a public IPv6 address alongside DC01; on 2026-12-14 the list held only `192.168.1.10`. Owner: the Linux Infrastructure track.

### Final environment state

Ready with exceptions. All four hosts were running and domain-joined, every Windows evaluation was licensed, AD DS, DNS, time, Kerberos, SSSD, Docker, the published services, and all four Wazuh agents were validated, and the health report read `Healthy`. The exception is directory synchronization: exports to the tenant succeed, but the Entra connector's import has failed on every cycle since the certificate rotation.
