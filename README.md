# Home Cybersecurity Lab

Hands-on cybersecurity home lab focused on Linux administration, IAM, MFA, monitoring, Docker, and operational security.


## Current project milestone — December 2026

Completed a controlled infrastructure modernization: nine Authentik release transitions, PostgreSQL 16-to-18 migration, credential rotation, Docker least-privilege remediation and isolated database recovery testing. Approximately 18 GiB of root filesystem space was reclaimed. The baseline includes five running containers; the reverse proxy is retained inactive for future experiments.

[Read the maintenance report](maintenance/2026-12-12-infrastructure-modernization.md).

Network management conflict resolved and hostname-based service access validated. Duplicate routes and the networkd startup timeout were eliminated; all five containers and six monitors were verified. OAuth, MFA and local administrator fallback were tested after migration.

[Read the network remediation report](maintenance/2026-12-14-network-remediation.md).

A hardware availability incident interrupted the December 20 maintenance session. On December 21, controlled memory isolation and preboot diagnostic testing preceded a successful Ubuntu boot, SSH connection and startup of all five containers. Recovery is provisional; root cause and long-term stability are unresolved. The host remained powered off between maintenance windows until the December 25 session.

[Read the hardware incident and recovery report](maintenance/2026-12-21-hardware-incident-and-recovery.md).

On December 25, created an AES-256 encrypted independent recovery package, verified two external copies by SHA-256 and successfully decrypted one on a separate Windows workstation. Applied the critical Portainer CE 2.45.6 LTS patch, Ubuntu security updates (kernel 7.0.0-56-generic), and Authentik 2026.11.1. Validated database migration, fresh OAuth/MFA with expected account and role, fallback login, all five containers and all six monitors. A DHCP address change during reboot was handled by hostname-based access without application reconfiguration.

[Read the backup and security patching report](maintenance/2026-12-25-backup-and-security-patching.md).

On December 26, implemented and validated Docker-aware network access controls. UFW now restricts SSH to the local IPv4 subnet and private IPv6 ULA subnet; a custom IPv4 policy in DOCKER-USER restricts published container ports to the approved LAN and required ports. The policy survived UFW reload, Docker restart and a full reboot. All 18 post-reboot LAN connectivity tests matched the intended policy, and a simulated untrusted network could not access any of the six tested ports. Firewall counters confirmed denied Docker traffic; all applications and authentication workflows passed validation.

[Read the firewall hardening and control-evidence report](maintenance/2026-12-26-docker-firewall-hardening.md).

On December 27–28, validated automated disk health testing and notification delivery, rechecked local name resolution and verified a new independent encrypted recovery point. In a controlled isolated application exercise, both PostgreSQL recovery methods passed, with matching row counts across 241 tables. Application sign-in, MFA, federated login and expected account/role, administrator fallback, isolation checks and production verification passed. This validates recovery within the tested scope; machine-loss recovery remains future work.

[Read the monitoring and recovery validation summary](maintenance/2026-12-27-28-monitoring-and-recovery-validation.md).

Next: continue hardware observation, verify the first scheduled extended disk test, review recovery-material handling and monitor supported security updates. SSH key-based authentication, private remote administration, trusted HTTPS and vulnerability assessment remain pending.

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
- [Network Firewall](security-controls/network-firewall.md)
- [Backup and Recovery](security-controls/backup-and-recovery.md)

## Maintenance History

- [December 27–28, 2026 — Monitoring and Recovery Validation](maintenance/2026-12-27-28-monitoring-and-recovery-validation.md)
- [December 26, 2026 — Docker-Aware Firewall Hardening and Validation](maintenance/2026-12-26-docker-firewall-hardening.md)
- [December 25, 2026 — Independent Backup, Security Patching and Reboot Validation](maintenance/2026-12-25-backup-and-security-patching.md)
- [December 21, 2026 — Hardware Availability Incident and Provisional Recovery](maintenance/2026-12-21-hardware-incident-and-recovery.md)
- [December 14, 2026 — Network Remediation and Hostname Migration](maintenance/2026-12-14-network-remediation.md)
- [December 12, 2026 — Infrastructure Modernization](maintenance/2026-12-12-infrastructure-modernization.md)


## Lessons Learned

- [Lessons Learned](lessons-learned.md)


# Current Architecture

**December 28, 2026 logical baseline — monitoring and application recovery validated within tested scope**

```mermaid
flowchart TD
  R[Starlink router - DHCP and local DNS] --- SW[TP-Link TL-SG608 - unmanaged switch]
  PC[Wired administrative client] --- SW
  SW -->|Local host input| FW
  SW -->|IPv4 published-port forwarding| DF
  subgraph Host[Ubuntu Server]
    FW[UFW - default deny inbound]
    SSH[SSH - LAN IPv4 and private IPv6]
    DF[DOCKER-USER - HOMELAB-DOCKER]
    L[systemd firewall loader]
    SMART[SMART health monitoring]
    FW -->|Restricted SSH| SSH
    L -.->|Restore custom policy| DF
    subgraph Docker[Docker Engine]
      P[Portainer]
      A[Authentik server and embedded outpost]
      W[Authentik worker]
      DB[(PostgreSQL 18.7 - no published port)]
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
    DF -->|9443| P
    DF -->|9000 and 9444| A
    DF -->|3001| K
  end
```

Five containers in the deployment baseline; Redis retired; Nginx Proxy Manager retained inactive. The Authentik worker has no Docker socket mount. PostgreSQL has no published host port. Network manager remediation and the scoped Docker firewall milestone are complete. The unmanaged TP-Link switch is between the Starlink router and wired devices; it does not enforce segmentation. UFW handles host input, while the IPv4 DOCKER-USER policy handles Docker-forwarded traffic. IPv6 application access is denied by UFW on the current IPv4-only Docker bridges. The diagram is logical, not a complete network segmentation or exposure audit.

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
- Docker-aware iptables filtering and systemd policy restoration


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
- Default-deny filtering, positive/negative control testing and persistence validation
- Independent encrypted backup verification, recovery testing and dependency retirement


# Historical Deployment Evidence

[Original architecture and deployment screenshots](screenshots/README.md) — retained as a record of the initial build, separate from the current environment.
