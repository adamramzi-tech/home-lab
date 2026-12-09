# Enterprise Infrastructure Track

## Overview

This track built the Windows side of the environment on VMware Workstation: a domain controller for `corp.home.arpa`, a domain-joined Windows 11 workstation, Group Policy, and the integration of Ubuntu Server into the same domain through SSSD and Kerberos. It closed with a Wazuh SIEM deployment collecting authentication events from both platforms. The domain it built is the identity source the automation track scripts against and the cloud and hybrid identity track synchronizes from.

The track focused on:

- virtualization
- Windows Server administration
- Active Directory
- Group Policy
- centralized authentication
- cross-platform identity integration
- security monitoring and SIEM deployment

---

## Architectural Context

- [ADR-010: Establish Enterprise Infrastructure Track](../architecture/decisions/010-establish-enterprise-infrastructure-track.md)
- [ADR-011: Adopt Hybrid Infrastructure Architecture](../architecture/decisions/011-adopt-hybrid-infrastructure-architecture.md)
- [ADR-013: Exclude Wazuh Dashboard from NGINX Proxy Manager](../architecture/decisions/013-exclude-wazuh-dashboard-from-nginx-proxy-manager.md)

---

## Labs

| Lab | Focus Area |
|---|---|
| [01 - Virtualization Lab](01-virtualization-lab.md) | VMware Workstation deployment, enterprise VM provisioning, snapshot management, and virtual networking |
| [02 - Windows Server Lab](02-windows-server-lab.md) | Windows Server baseline configuration, bridged networking, static IP assignment, RDP, RSAT, and pre-AD snapshots |
| [03 - Active Directory Lab](03-active-directory-lab.md) | Active Directory Domain Services deployment, AD-integrated DNS, OU structure, domain accounts, and enterprise identity architecture |
| [04 - Domain Client Lab](04-domain-client-lab.md) | Domain join, computer account placement, domain authentication, Kerberos validation, secure channel verification, Group Policy processing, and AD service discovery from the joined client |
| [05 - Group Policy Lab](05-group-policy-lab.md) | GPO design and deployment, OU-based computer and user policy targeting, security group filtering, gpresult and RSoP validation, and post-GPO snapshots |
| [06 - Linux and AD Integration Lab](06-linux-ad-integration-lab.md) | Cross-platform identity integration using realmd, SSSD, Kerberos, and centralized authentication; Linux-Admins group-based access control; SSH authentication and denial validation |
| [07 - Security and Monitoring Lab](07-security-monitoring-lab.md) | Wazuh SIEM deployment as a Docker Compose stack; agent enrollment on DC01, WIN11-CLIENT01, and Ubuntu Server; Windows Security and Linux authentication event collection validated |

---

## Retained Configuration

Configuration retained from these labs, and a record of the labs that produced none, is maintained in:

```text
infrastructure/enterprise-infrastructure/
```

---

## Current Environment

- VMware Workstation Pro (hosted on Windows 11 workstation)
- DC01: Windows Server 2022 Standard Evaluation, static IP `192.168.1.10`, Active Directory Domain Services deployed, AD-integrated DNS operational, RDP enabled
- WIN11-CLIENT01: Windows 11 Enterprise Evaluation, static IP `192.168.1.20`, RSAT installed, domain-joined enterprise workstation, computer account in `OU=Workstations`
- SYNC01: Windows Server 2022 Standard Evaluation, static IP `192.168.1.30`, domain-joined member server, computer account in `OU=Workstations`, hosting Microsoft Entra Connect Sync (Cloud and Hybrid Identity track, Lab 02)
- All three VMs on bridged networking with direct LAN presence
- Active Directory Domain Services deployed: domain `corp.home.arpa` operational, DC01 promoted to domain controller, AD-integrated DNS active, OU structure created, domain user and group accounts created, post-promotion snapshots taken
- WIN11-CLIENT01 joined to `corp.home.arpa`: computer account confirmed in `OU=Workstations`, domain authentication validated, Kerberos TGT confirmed, secure channel verified, Group Policy processing validated
- Group Policy deployed: three purpose-built GPOs created, linked, and validated; security group filtering operational on `Workstation-Security-Baseline` using `Lab-Workstations`; RSoP confirmed on WIN11-CLIENT01 and DC01
- Ubuntu Server joined to `corp.home.arpa`: SSSD and Kerberos configured, identity resolution operational, access restricted to `Linux-Admins` group, SSH authentication validated for permitted and denied users, AD-side computer account and group membership confirmed
- Wazuh SIEM deployed: Manager, Indexer, and Dashboard running as Docker Compose stack on Ubuntu Server; agents enrolled on DC01, WIN11-CLIENT01, Ubuntu Server, and SYNC01; Windows Security and Linux authentication event collection validated

The Windows 11 workstation serves as the primary management endpoint and virtualization host for enterprise labs.

---

## Track Status

| Lab | Status |
|---|---|
| [01 - Virtualization Lab](01-virtualization-lab.md) | Complete |
| [02 - Windows Server Lab](02-windows-server-lab.md) | Complete |
| [03 - Active Directory Lab](03-active-directory-lab.md) | Complete |
| [04 - Domain Client Lab](04-domain-client-lab.md) | Complete |
| [05 - Group Policy Lab](05-group-policy-lab.md) | Complete |
| [06 - Linux and AD Integration Lab](06-linux-ad-integration-lab.md) | Complete |
| [07 - Security and Monitoring Lab](07-security-monitoring-lab.md) | Complete |

All seven labs are complete.

Completed:

- VMware Workstation deployment
- enterprise VM provisioning (DC01, WIN11-CLIENT01)
- snapshot and rollback workflows
- virtual networking validation
- bridged networking transition for both VMs
- static IP assignment: DC01 (`192.168.1.10`), WIN11-CLIENT01 (`192.168.1.20`)
- DC01 hostname configuration
- Windows updates applied to both VMs: DC01 build 20348.5139, WIN11-CLIENT01 build 26200.8457
- RDP enabled on DC01 and validated from Windows 11 workstation
- RSAT installed on WIN11-CLIENT01 (Active Directory, DNS, Server Manager tools)
- Server Manager baseline familiarization
- Windows Defender Firewall and Defender Antivirus validated
- pre-AD snapshot created for DC01
- pre-domain snapshot created for WIN11-CLIENT01
- Active Directory Domain Services deployed on DC01
- DC01 promoted to domain controller for `corp.home.arpa`
- AD-integrated DNS operational; DC01 self-referencing for DNS
- NTP configured and syncing on DC01
- DNS forwarders configured to `1.1.1.1` and `8.8.8.8`
- OU structure created: IT, User Accounts, Workstations, Groups
- default containers redirected to new OUs
- domain accounts created: `labadmin` (Domain Admins, IT-Admins), `testuser01` (Domain-Users-Standard)
- security groups created: IT-Admins, Domain-Users-Standard, Lab-Workstations
- DC01 advertising as KDC, GC, and PDC Emulator confirmed
- Kerberos TGT validated for `labadmin`
- post-promotion snapshots created for DC01 and WIN11-CLIENT01
- WIN11-CLIENT01 joined to `corp.home.arpa`
- computer account confirmed in `OU=Workstations` via `redircmp` redirect
- domain authentication validated using `testuser01`
- Kerberos TGT confirmed for `testuser01@CORP.HOME.ARPA` via AES-256
- secure channel integrity verified via `nltest /sc_verify`
- DC01 discoverable from WIN11-CLIENT01 via `nltest /dsgetdc`
- Group Policy processing validated via `gpupdate /force` and `gpresult /r`
- AD DNS SRV record resolution confirmed from the joined client
- IPv6 disabled on WIN11-CLIENT01 to resolve competing DNS resolution path
- post-domain-join snapshots created for DC01 and WIN11-CLIENT01
- `Workstation-Security-Baseline` GPO created and linked to `OU=Workstations`; User Configuration disabled; inactivity limit, Windows Firewall domain profile, and audit policies configured
- `Standard-User-Environment` GPO created and linked to `OU=User Accounts`; Computer Configuration disabled; Control Panel, Run, display, and LAN restrictions configured
- `IT-Admin-Environment` GPO created and linked to `OU=IT`; Computer Configuration disabled; desktop wallpaper policy configured
- GPO application validated via `gpupdate /force` and `gpresult /r` in both `testuser01` and `labadmin` sessions
- functional restrictions confirmed for `testuser01`; wallpaper policy confirmed applied for `labadmin` via RSoP
- Windows Firewall domain profile confirmed active on WIN11-CLIENT01
- `WIN11-CLIENT01$` added to `Lab-Workstations`; security filtering on `Workstation-Security-Baseline` switched from `Authenticated Users` to `Lab-Workstations`; GPO confirmed still applied after `gpupdate /force`
- RSoP validated with no denied GPOs and security filtering reflected correctly
- post-GPO snapshots created: `DC01 - Group Policy Deployed`, `WIN11-CLIENT01 - Group Policy Applied`
- `Linux-Admins` security group created in `OU=Groups`; `labadmin` added as member
- Ubuntu Server hostname standardized to `ubuntu-server`; DNS corrected to use DC01 (`192.168.1.10`) via Netplan; Kerberos SRV records confirmed resolvable
- Ubuntu Server joined to `corp.home.arpa` using `realm join`; `UBUNTU-SERVER` computer account confirmed in `OU=Workstations`
- SSSD configured with `access_provider = simple` and `simple_allow_groups = Linux-Admins@corp.home.arpa`
- `pam-auth-update` run to enable `pam_mkhomedir` for automatic home directory creation
- AD user identity resolution confirmed via `id` and `getent` for both `labadmin` and `testuser01`
- Kerberos TGT acquired for `labadmin` via `kinit`; ticket confirmed via `klist`
- `labadmin` SSH session established with AD credentials; home directory created on first login; Kerberos ticket present in session
- `testuser01` SSH session denied at PAM authorization step; Kerberos authentication succeeded but authorization failed due to absent `Linux-Admins` membership
- AD-side validation confirmed from DC01: computer account, group membership, `labadmin` member status, and `testuser01` non-member status confirmed via PowerShell and ADUC
- post-integration snapshots created: `DC01 - Linux AD Integration Complete`, `WIN11-CLIENT01 - Linux AD Integration Validated`
- Wazuh single-node stack (Manager, Indexer, Dashboard) deployed as Docker Compose on Ubuntu Server at `v4.14.5`
- SSL certificates generated via `wazuh-certs-generator` container; dashboard host port remapped to `8443`
- stack health validated: all three containers confirmed running, indexer accepting connections, dashboard accessible and error-free
- DC01 enrolled as Wazuh Windows agent; WIN11-CLIENT01 enrolled as Wazuh Windows agent; Ubuntu Server enrolled as Wazuh Linux agent; all three confirmed Active in dashboard
- Windows Security event collection validated on DC01 and WIN11-CLIENT01 via intentional failed logon events
- Linux authentication event collection validated on Ubuntu Server via failed SSH attempt
- default Wazuh credentials documented; passwords changed after lab completion

Carrying forward:

- the Active Directory Recycle Bin, recommended by the Entra Connect installer during Lab 02 of the Cloud and Hybrid Identity track and left to this track because it is forest-wide and irreversible once enabled; Lab 03 of that track showed its cost when a recreated synchronized account arrived in the tenant as an unrelated new object under a new source anchor
