# Home Cybersecurity Lab

Hands-on cybersecurity home lab focused on Linux administration, IAM, MFA, monitoring, Docker, and operational security.


## Current project milestone — December 2026

Completed a controlled infrastructure modernization: nine Authentik release transitions, PostgreSQL 16-to-18 migration, credential rotation, Docker least-privilege remediation and isolated database recovery testing. Approximately 18 GiB of root filesystem space was reclaimed. Five containers are active; the reverse proxy is retained inactive for future experiments.

[Read the maintenance report](maintenance/2026-12-12-infrastructure-modernization.md).

Next: network management remediation, persistent addressing, Docker firewall verification, SMART alerting, vulnerability assessment and independent backups.

# Documentation Structure

## Architecture

- [Lab Architecture](architecture/lab-architecture.md)


## Services

- [Portainer](services/portainer.md)
- [Uptime Kuma](services/uptime-kuma.md)
- [Authentik](services/authentik.md)
- [Nginx Proxy Manager](services/nginx-proxy-manager.md)
- [PostgreSQL](services/postgresql.md)


## Security Controls

- [MFA and IAM](security-controls/mfa-and-iam.md)
- [Monitoring](security-controls/monitoring.md)
- [Patch Management](security-controls/patch-management.md)
- [Remote Administration](security-controls/remote-administration.md)
- [Secrets Management](security-controls/secrets-management.md)
- [Least Privilege](security-controls/least-privilege.md)
- [Backup and Recovery](security-controls/backup-and-recovery.md)

## Maintenance History

- [December 12, 2026 — Infrastructure Modernization](maintenance/2026-12-12-infrastructure-modernization.md)


## Lessons Learned

- [Lessons Learned](lessons-learned.md)


# Architecture Diagram

See the [current architecture diagram](architecture/lab-architecture.md). The original deployment diagram is retained for historical reference.

![Original lab architecture](screenshots/lab-architecture.png)


# Current Technologies

- Ubuntu Server
- Docker
- Portainer
- Uptime Kuma
- Authentik
- Nginx Proxy Manager (inactive)
- PostgreSQL
- SMART monitoring
- SSH
- UFW Firewall


# Security Concepts Practiced

- MFA
- IAM
- OAuth/OIDC
- Authentication vs authorization
- Reverse proxy architecture
- Monitoring and visibility
- Patch management
- Containerized infrastructure
- Operational troubleshooting
- Service validation and recovery
- Administrative access control
- Credential rotation and protected file-based secrets
- Least privilege
- Backup restoration testing and dependency retirement


# Historical Deployment Screenshots

## Portainer OAuth Login

Demonstrates centralized authentication integration using Authentik OAuth/OIDC.

![Portainer OAuth Login](screenshots/portainer-oauth-login.png)


## Authentik MFA Prompt

Demonstrates MFA enforcement during the authentication workflow.

![Authentik MFA Prompt](screenshots/authentik-mfa-prompt.png)


## Portainer Dashboard

Demonstrates the operational Docker management environment and running infrastructure services.

![Portainer Dashboard](screenshots/portainer-dashboard.png)
