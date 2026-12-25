# Home Cybersecurity Lab

Hands-on cybersecurity home lab focused on Linux administration, IAM, MFA, monitoring, Docker, and operational security.


## Current project milestone — December 2026

Completed a controlled infrastructure modernization: nine Authentik release transitions, PostgreSQL 16-to-18 migration, credential rotation, Docker least-privilege remediation and isolated database recovery testing. Approximately 18 GiB of root filesystem space was reclaimed. The baseline includes five running containers; the reverse proxy is retained inactive for future experiments.

[Read the maintenance report](maintenance/2026-12-12-infrastructure-modernization.md).

Network management conflict resolved and hostname-based service access validated. Duplicate routes and the networkd startup timeout were eliminated; all five containers and six monitors were verified. OAuth, MFA and local administrator fallback were tested after migration.

[Read the network remediation report](maintenance/2026-12-14-network-remediation.md).

A hardware availability incident interrupted the December 20 maintenance session. On December 21, controlled memory isolation and preboot diagnostic testing preceded a successful Ubuntu boot, SSH connection and startup of all five containers. Recovery is provisional; root cause and long-term stability are unresolved. The host is intended to remain powered off until the next maintenance window.

[Read the hardware incident and recovery report](maintenance/2026-12-21-hardware-incident-and-recovery.md).

Next: confirm host stability, obtain an independent recovery copy, apply the outstanding priority Portainer security patch and validate authentication. Docker firewall hardening, trusted HTTPS, SMART alerting and vulnerability assessment remain pending. Local DNS stale IPv6 record expiry remains to be verified.

**Scope update (December 25, 2026):** Personal and family device backup services are outside the lab's scope. Independent backups and recovery testing for lab systems remain required.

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

- [December 21, 2026 — Hardware Availability Incident and Provisional Recovery](maintenance/2026-12-21-hardware-incident-and-recovery.md)
- [December 14, 2026 — Network Remediation and Hostname Migration](maintenance/2026-12-14-network-remediation.md)
- [December 12, 2026 — Infrastructure Modernization](maintenance/2026-12-12-infrastructure-modernization.md)


## Lessons Learned

- [Lessons Learned](lessons-learned.md)


# Current Architecture

**December 2026 logical baseline — provisionally recovered; planned offline between maintenance windows**

```mermaid
flowchart TD
  R[Router - DHCP and local DNS] -.-> Host
  PC[Administrative client] -->|SSH via hostname| Host
  PC -->|Web access| P
  PC -->|Web access| A
  subgraph Host[Ubuntu Server]
    FW[UFW - Docker exposure review pending]
    SMART[SMART monitoring]
    subgraph Docker[Docker Engine]
      P[Portainer]
      A[Authentik server and embedded outpost]
      W[Authentik worker]
      DB[(PostgreSQL 18.7)]
      K[Uptime Kuma - six monitors]
      N[Nginx Proxy Manager - inactive]
      S[Restricted credential files]
      P -->|OAuth/OIDC| A
      A --> DB
      W --> DB
      S --> A
      S --> W
      S --> DB
      P -->|Privileged Docker socket| DockerAPI[Docker API]
    end
  end
```

Five containers in the deployment baseline; Redis retired; Nginx Proxy Manager retained inactive. The Authentik worker has no Docker socket mount. PostgreSQL has no published host port. Network manager remediation is complete; Docker firewall hardening remains outstanding; this is a logical architecture, not a validated network segmentation diagram.

[Architecture details](architecture/lab-architecture.md)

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
- Incident triage, hardware isolation and evidence-based risk treatment
- Administrative access control
- Credential rotation and protected file-based secrets
- Least privilege
- Backup restoration testing and dependency retirement


# Historical Deployment Evidence

[Original architecture and deployment screenshots](screenshots/README.md) — retained as a record of the initial build, separate from the current environment.
