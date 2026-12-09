# Linux Infrastructure Track

## Overview

This track built the environment's foundation: a physical Ubuntu Server host, administered remotely, running containerized services with web access published through a central reverse proxy. Every later track depends on it. Ubuntu Server joins `corp.home.arpa` in the enterprise infrastructure track, hosts the Wazuh SIEM stack, and is one of the systems the automation track's scheduled health report checks.

The track focused on:

- Ubuntu Server administration
- Docker-based infrastructure
- monitoring and observability
- container networking
- reverse proxy architecture
- remote administration
- infrastructure foundations

---

## Architectural Context

- [ADR-001: Repurpose Existing Consumer Hardware for Linux Infrastructure](../architecture/decisions/001-repurpose-existing-hardware-for-linux-infrastructure.md)
- [ADR-002: Standardize on Ubuntu Server LTS](../architecture/decisions/002-standardize-on-ubuntu-server-lts.md)
- [ADR-003: Adopt Remote-First Administration](../architecture/decisions/003-adopt-remote-first-administration.md)
- [ADR-004: Use Tailscale for Secure Remote Access](../architecture/decisions/004-use-tailscale-for-secure-remote-access.md)
- [ADR-005: Standardize on Containerized Service Deployment](../architecture/decisions/005-standardize-on-containerized-service-deployment.md)
- [ADR-006: Use Custom Docker Bridge Networking](../architecture/decisions/006-use-custom-docker-bridge-networking.md)
- [ADR-007: Deploy Centralized Monitoring Stack](../architecture/decisions/007-deploy-centralized-monitoring-stack.md)
- [ADR-008: Centralize Ingress with NGINX Proxy Manager](../architecture/decisions/008-centralize-ingress-with-nginx-proxy-manager.md)
- [ADR-009: Remove Direct LAN Exposure from Backend Services](../architecture/decisions/009-remove-direct-lan-exposure-from-backend-services.md)

---

## Labs

| Lab | Focus Area |
|---|---|
| [01 - Hardware Build](01-hardware-build.md) | Physical server preparation, hardware assembly, and BIOS configuration |
| [02 - Ubuntu Server Installation](02-ubuntu-server-install.md) | Ubuntu Server deployment and baseline system configuration |
| [03 - Remote Access and SSH](03-remote-access-and-ssh.md) | SSH, Tailscale VPN, and Wake-on-LAN configuration |
| [04 - Docker Setup](04-docker-setup.md) | Docker Engine and Portainer deployment |
| [05 - Docker Networking Lab](05-docker-networking-lab.md) | Docker bridge networking, container communication, and reverse proxy fundamentals |
| [06 - Monitoring Stack Lab](06-monitoring-stack-lab.md) | Prometheus, Node Exporter, and Grafana deployment with persistent storage |
| [07 - Reverse Proxy Lab](07-reverse-proxy-lab.md) | Centralized ingress architecture using NGINX Proxy Manager and cross-stack Docker networking |

---

## Retained Configuration

Compose files and service configuration retained from these labs are maintained in:

```text
infrastructure/linux-infrastructure/
```

---

## Current Environment

- Ubuntu Server 26.04 LTS
- Docker Engine and Docker Compose
- Portainer Community Edition
- NGINX Proxy Manager
- Prometheus
- Grafana
- Node Exporter
- SSH remote administration
- Tailscale mesh VPN
- Reverse proxy architecture
- Internal-only backend services
- Cross-stack Docker networking
- Wazuh SIEM stack (Manager, Indexer, Dashboard)

---

## Track Status

| Lab | Status |
|---|---|
| [01 - Hardware Build](01-hardware-build.md) | Complete |
| [02 - Ubuntu Server Installation](02-ubuntu-server-install.md) | Complete |
| [03 - Remote Access and SSH](03-remote-access-and-ssh.md) | Complete |
| [04 - Docker Setup](04-docker-setup.md) | Complete |
| [05 - Docker Networking Lab](05-docker-networking-lab.md) | Complete |
| [06 - Monitoring Stack Lab](06-monitoring-stack-lab.md) | Complete |
| [07 - Reverse Proxy Lab](07-reverse-proxy-lab.md) | Complete |

All seven labs are complete.

Completed:

- Physical server assembly and hardware validation
- BIOS firmware update and configuration
- Ubuntu Server deployment
- SSH remote administration setup
- Tailscale mesh VPN deployment
- Wake-on-LAN configuration
- Docker Engine installation and validation
- Portainer Community Edition deployment
- Docker networking lab
- Monitoring stack deployment
- Prometheus metrics collection and validation
- Grafana dashboard deployment
- Persistent storage configuration for stateful services
- Centralized reverse proxy deployment
- Hostname-based service routing
- Cross-stack Docker network federation
- Internal-only backend service architecture
- Service isolation and reduced direct LAN exposure

Carrying forward:

- Ubuntu Server's resolver can fail over from DC01 to the router. `resolvectl status` lists the router and a public IPv6 address alongside DC01 among `eno2`'s DNS server candidates, which Lab 02 of the Cloud and Hybrid Identity track recorded and left unresolved. Lab 04 of that track then found the router selected as the current server, failing Kerberos lookups for `corp.home.arpa` until `systemd-resolved` was restarted. The Netplan configuration names only DC01, so what remains is closing the path that adds the other candidates, which is Linux track configuration work
