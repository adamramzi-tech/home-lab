# Hybrid Enterprise Infrastructure Lab

A documentation-first infrastructure portfolio spanning Linux infrastructure, Windows enterprise infrastructure, PowerShell automation, and hybrid identity with Microsoft Entra ID, built, validated, and documented as a single evolving environment rather than a set of disconnected tutorials.

**What this demonstrates:** end-to-end systems administration across Linux and Windows, centralized identity with Active Directory extended into Microsoft Entra ID, cross-platform authentication, security monitoring, and repeatable, tested PowerShell automation, with every significant decision recorded as an architecture decision record and every deployment documented through a plan, validation, and lessons-learned lifecycle.

**Core stack:** Ubuntu Server, Docker, NGINX Proxy Manager, Prometheus, Grafana, Tailscale, Windows Server 2022, Active Directory, AD-integrated DNS, Group Policy, SSSD and Kerberos, Wazuh SIEM, PowerShell (RSAT, Pester, PSScriptAnalyzer), Microsoft Entra ID, Microsoft Entra Connect Sync, Exchange Online, Microsoft Graph PowerShell SDK.

---

## Environment

| System | Platform | Role |
|---|---|---|
| Windows 11 workstation | Windows 11, VMware Workstation Pro | Management endpoint and virtualization host for the three virtual machines below |
| Ubuntu Server (`192.168.1.226`) | Ubuntu Server 26.04 LTS, physical host | Docker host for Prometheus, Grafana, NGINX Proxy Manager, Portainer, and the Wazuh SIEM stack; domain member through SSSD and Kerberos |
| DC01 (`192.168.1.10`) | Windows Server 2022, virtual machine | Domain controller and AD-integrated DNS for `corp.home.arpa` |
| WIN11-CLIENT01 (`192.168.1.20`) | Windows 11 Enterprise, virtual machine | Domain-joined workstation; runs the PowerShell automation library and its daily scheduled health report |
| SYNC01 (`192.168.1.30`) | Windows Server 2022, virtual machine | Microsoft Entra Connect Sync, with password hash synchronization and seamless single sign-on |
| Microsoft Entra tenant | `brindeck.onmicrosoft.com`, primary domain `brindeck.com` | Cloud directory holding the organizational-unit-scoped synchronized population alongside cloud-only administrative accounts, and the Exchange Online mailboxes provisioned in Lab 04 |

Wazuh agents run on DC01, WIN11-CLIENT01, Ubuntu Server, and SYNC01, and remote administration runs over Tailscale. The detailed state of each system is kept in its track README, and the physical and logical layout is in [topology.md](docs/architecture/topology.md).

---

## Tracks

| Track | Status | Scope |
|---|---|---|
| [Linux Infrastructure](docs/linux-infrastructure/README.md) | Complete, 7 labs | Ubuntu Server, Docker, monitoring, reverse proxy, and remote administration |
| [Enterprise Infrastructure](docs/enterprise-infrastructure/README.md) | Complete, 7 labs | Virtualization, Windows Server, Active Directory, Group Policy, Linux and AD integration, and Wazuh SIEM |
| [Infrastructure Automation and Scripting](docs/automation-and-scripting/README.md) | Complete, 5 labs | A thirteen-script PowerShell library against the live domain, with unit tests, static analysis, and a scheduled health report |
| [Cloud and Hybrid Identity](docs/cloud-and-hybrid-identity/README.md) | In progress, Labs 01 through 04 of 6 complete | Entra ID tenant, Entra Connect Sync, user, group, and license administration, Exchange Online, access control, and device management |
| Network Infrastructure | Planned | Perimeter firewall, VLAN segmentation, inter-VLAN access control, and network-layer intrusion detection, per [ADR-014](docs/architecture/decisions/014-establish-long-term-infrastructure-expansion-roadmap.md) |

---

## Where to Start

Four labs that show the range of the environment:

- **[Hybrid Identity with Entra Connect](docs/cloud-and-hybrid-identity/02-hybrid-identity-with-entra-connect.md)**: organizational-unit-scoped synchronization, password hash synchronization, and seamless single sign-on. The synchronization scheduler was found disabled since installation and corrected, and a deliberately induced user principal name collision was diagnosed from the tenant's provisioning error record while the synchronization client reported a clean export.
- **[Microsoft 365 Administration Workflows](docs/cloud-and-hybrid-identity/04-microsoft-365-administration-workflows.md)**: mailbox provisioning, a shared mailbox under all three delegation models, a mail flow rule traced end to end, and a departing user's mailbox converted to shared. A revoked Send As permission was still honored for up to fourteen minutes after PowerShell stopped reporting it.
- **[Scheduled Health Reporting](docs/automation-and-scripting/05-scheduled-health-reporting.md)**: a three-state health report across Active Directory, Wazuh, and Docker, run unattended by Task Scheduler. A live `Unhealthy` result was traced to a real two-month-old monitoring outage, which was remediated and followed by a `Healthy` run.
- **[Linux and AD Integration](docs/enterprise-infrastructure/06-linux-ad-integration-lab.md)**: Ubuntu Server joined to Active Directory through realmd, SSSD, and Kerberos, with SSH access controlled by AD group membership and validated for both a permitted and a denied user.

---

## Current Status

The Linux Infrastructure, Enterprise Infrastructure, and Infrastructure Automation and Scripting tracks are complete. The automation track left a thirteen-script PowerShell library with 174 Pester unit tests, a clean PSScriptAnalyzer sweep, and a Task Scheduler job reporting the environment's health daily.

Cloud and Hybrid Identity is the current track, established by [ADR-019](docs/architecture/decisions/019-establish-cloud-and-hybrid-identity-track.md). Labs 01 through 04 are complete: the tenant and custom domain, directory synchronization with Entra Connect Sync, Entra ID user, group, and license administration, and Exchange Online administration workflows. Both Microsoft 365 trials lapsed during Lab 04, leaving the tenant at Microsoft Entra ID Free. Lab 05, access control and device management, is planned and opens with that licensing decision.

Each track README records its lab status and the items it carries forward.

---

## Architecture and Standards

Architecture documentation lives separately from the lab walkthroughs, so implementation detail, operational standards, and long-term design reasoning stay organized as the environment grows:

- [Infrastructure topology](docs/architecture/topology.md)
- [Naming and scope standards](docs/architecture/naming-and-scope-standards.md)
- [Recovery and rollback planning](docs/architecture/recovery-and-rollback.md)
- [Enterprise resource plan](docs/architecture/enterprise-resource-plan.md)
- [Architecture decision records](docs/architecture/decisions/)
- [Maintenance log](docs/maintenance-log.md)

---

## Documentation Workflow

This repository follows a documentation-first operational workflow.

Each deployment follows this sequence:

1. plan and research the deployment
2. deploy or modify services and configurations
3. validate functionality and troubleshoot issues
4. capture screenshots and relevant command output
5. document procedures, architecture decisions, and lessons learned
6. commit updates incrementally through Git and GitHub

---

## Lab Index

<details>
<summary>All lab documents by track</summary>

**Linux Infrastructure**

- [01 - Hardware Build](docs/linux-infrastructure/01-hardware-build.md)
- [02 - Ubuntu Server Installation](docs/linux-infrastructure/02-ubuntu-server-install.md)
- [03 - Remote Access and SSH](docs/linux-infrastructure/03-remote-access-and-ssh.md)
- [04 - Docker Setup](docs/linux-infrastructure/04-docker-setup.md)
- [05 - Docker Networking Lab](docs/linux-infrastructure/05-docker-networking-lab.md)
- [06 - Monitoring Stack Lab](docs/linux-infrastructure/06-monitoring-stack-lab.md)
- [07 - Reverse Proxy Lab](docs/linux-infrastructure/07-reverse-proxy-lab.md)

**Enterprise Infrastructure**

- [01 - Virtualization Lab](docs/enterprise-infrastructure/01-virtualization-lab.md)
- [02 - Windows Server Lab](docs/enterprise-infrastructure/02-windows-server-lab.md)
- [03 - Active Directory Lab](docs/enterprise-infrastructure/03-active-directory-lab.md)
- [04 - Domain Client Lab](docs/enterprise-infrastructure/04-domain-client-lab.md)
- [05 - Group Policy Lab](docs/enterprise-infrastructure/05-group-policy-lab.md)
- [06 - Linux and AD Integration Lab](docs/enterprise-infrastructure/06-linux-ad-integration-lab.md)
- [07 - Security and Monitoring Lab](docs/enterprise-infrastructure/07-security-monitoring-lab.md)

**Infrastructure Automation and Scripting**

- [01 - User Lifecycle Automation](docs/automation-and-scripting/01-user-lifecycle-automation.md)
- [02 - Group and OU Administration](docs/automation-and-scripting/02-group-and-ou-administration.md)
- [03 - Static Analysis and Unit Testing](docs/automation-and-scripting/03-static-analysis-and-unit-testing.md)
- [04 - Group Policy Reporting and Audit](docs/automation-and-scripting/04-group-policy-reporting-and-audit.md)
- [05 - Scheduled Health Reporting](docs/automation-and-scripting/05-scheduled-health-reporting.md)

**Cloud and Hybrid Identity**

- [01 - Tenant Foundation and Custom Domain](docs/cloud-and-hybrid-identity/01-tenant-foundation-and-custom-domain.md)
- [02 - Hybrid Identity with Entra Connect](docs/cloud-and-hybrid-identity/02-hybrid-identity-with-entra-connect.md)
- [03 - Entra ID User, Group, and License Administration](docs/cloud-and-hybrid-identity/03-entra-id-user-group-and-license-administration.md)
- [04 - Microsoft 365 Administration Workflows](docs/cloud-and-hybrid-identity/04-microsoft-365-administration-workflows.md)
- 05 - Access Control and Device Management *(planned)*
- 06 - Hybrid Identity Automation with Microsoft Graph PowerShell *(planned)*

</details>

---

## Repository Structure

```text
home-lab/
├── docs/
│   ├── linux-infrastructure/
│   ├── enterprise-infrastructure/
│   ├── automation-and-scripting/
│   ├── cloud-and-hybrid-identity/
│   ├── architecture/
│   └── templates/
│
├── images/
│   ├── linux-infrastructure/
│   ├── enterprise-infrastructure/
│   ├── automation-and-scripting/
│   └── cloud-and-hybrid-identity/
│
├── infrastructure/
│   ├── linux-infrastructure/
│   ├── enterprise-infrastructure/
│   ├── automation-and-scripting/
│   └── cloud-and-hybrid-identity/
│
└── README.md
```

Each track's `docs/` folder holds a README with the track's scope, labs, current environment, and status, followed by its numbered lab documents.

---

## Long-Term Direction

The long-term objective is to build practical real-world experience that reflects the operational complexity of modern IT environments where:

- Linux and Windows systems coexist
- identity is centralized and extended to the cloud
- infrastructure is observable and monitored centrally
- services are segmented through layered networking
- security is integrated throughout the environment
- administrative workflows are automated and repeatable
- operational changes are documented and validated incrementally

The track sequence is documented in [ADR-014](docs/architecture/decisions/014-establish-long-term-infrastructure-expansion-roadmap.md). Network Infrastructure follows Cloud and Hybrid Identity, adding a perimeter firewall, VLAN segmentation, inter-VLAN access control, network-layer intrusion detection integrated with the existing Wazuh deployment, and self-hosted VPN infrastructure.
