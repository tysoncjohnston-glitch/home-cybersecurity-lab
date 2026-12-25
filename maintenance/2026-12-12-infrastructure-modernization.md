# Infrastructure Modernization and Security Hardening

**Maintenance milestone:** December 12, 2026  
**Status:** Application modernization completed; network remediation pending.

## Objective and change strategy

This maintenance cycle focused on controlled patching, major-version upgrades, IAM troubleshooting, credential protection, least privilege, dependency retirement and recovery validation. Changes were performed incrementally with backups and functional checks. This is a learning environment, not a production system containing irreplaceable family data.

## Software inventory

| Component | Before | After |
| --- | --- | --- |
| Ubuntu Server | 26.04.1 LTS | Available package updates applied |
| Docker Engine | 29.10.1 | 29.10.2 |
| containerd | 2.4.2 | 2.4.3 |
| Docker Compose | 5.8.1 | Verified installed |
| Portainer CE | 2.39.2 | 2.45.5 |
| Uptime Kuma | 1.23.17 | 2.5.13 |
| Nginx Proxy Manager | 2.14.0 | 2.17.1 (inactive) |
| Authentik | 2025.2.4 | 2026.11.0 |
| PostgreSQL | 16.13 | 18.7 |
| Redis | Authentik dependency | Removed |

Versions are observed at the time of maintenance, not claims about future release availability. Ubuntu unattended upgrades were verified; Docker packages and images were updated separately. Explicit image tags replaced floating tags.

## Authentik and database modernization

Nine successive release transitions were completed:

```text
2025.2.4 -> 2025.4.4 -> 2025.6.4 -> 2025.8.6
-> 2025.10.4 -> 2025.12.6 -> 2026.2.7
-> 2026.5.10 -> 2026.8.7 -> 2026.11.0
```

Database and application data backups were taken before major transitions. Redis was removed when no longer required, and persistent media was migrated to the current data layout. PostgreSQL 16 was migrated to 18 using logical dump and restore into a new volume, rather than reusing an incompatible physical data directory. Inventory counts were compared before cutover.

## IAM troubleshooting and credential protection

A previous router replacement changed the server's local address. Stale OAuth endpoints and redirect URI caused Portainer login failures despite healthy containers. Correcting both sides restored federated login. A new TOTP device was enrolled and tested, with the previous authenticator retained as backup. Local Portainer administrative access was preserved.

The database password and weak application secret were rotated independently using cryptographically generated values. PostgreSQL's SCRAM-SHA-256 verifier was confirmed. Credentials were moved from configuration values to restricted host files mounted read-only through Compose secrets. This reduces exposure in configured container environments; it is not an encrypted vault and does not protect against privileged host or Docker access.

The Authentik worker's Docker socket mount was removed after confirming no externally managed outposts were needed. The embedded outpost remains; Portainer retains its required Docker API access.

## Monitoring and reverse proxy lifecycle

Uptime Kuma completed its major database migration. Monitor addresses were updated following the network migration. Six monitoring targets were retained: Authentik, internet connectivity, Portainer, router, Ubuntu Server and Uptime Kuma.

The initial Uptime Kuma reverse proxy experiment was deliberately selected because native identity integration was unavailable for the required workflow at that time, unlike Portainer's OAuth integration. Obsolete proxy mappings and the associated Authentik application/provider were removed. Nginx Proxy Manager was upgraded and retained inactive with its image and data volumes.

## Recovery validation

A comprehensive post-modernization recovery point included a database dump, global roles, Compose configuration, application data, templates and protected credential files. SHA-256 checksums and archive readability passed.

The database was restored into a temporary PostgreSQL 18.7 container with no external network and independent storage. The restore completed without errors, with matching selected inventories:

| Validation | Original | Restored |
| --- | ---: | ---: |
| Applications | 1 | 1 |
| Groups | 4 | 4 |
| Users including internal accounts | 4 | 4 |
| Public tables | 241 | 241 |
| Django migration records | 809 | 809 |

Restored database size: 29 MB. The temporary container was removed. This validates logical database recovery and selected counts, not a complete application disaster recovery exercise. Local backups share the physical disk with the live services.

## Hardware monitoring and retirement

SMART monitoring was enabled, and the extended drive self-test completed without error. The captured assessment showed no reallocated, pending or uncorrectable sectors. Scheduled self-tests and actionable notifications remain outstanding.

Retired PostgreSQL, Redis and media volumes were archived, checksummed and individually removed after verifying they were unused. Superseded images and an old test container were removed. Broad pruning was avoided to protect inactive proxy resources.

| Metric | Before cleanup | After cleanup |
| --- | ---: | ---: |
| Root filesystem used | 34 GiB | 16 GiB |
| Available | 60 GiB | 78 GiB |
| Utilization | 36% | 17% |
| Unique images | 20 | 5 |
| Containers | 6 | 5 |
| Volumes | 10 | 7 |

Approximately 18 GiB reclaimed (rounded filesystem measurements). Historical rollback images are no longer local; recovery of older deployments may depend on registry availability and appropriate historical credentials.

## Final operational baseline

Five containers remained active. Authentik server, worker and Uptime Kuma reported healthy; PostgreSQL and Portainer were running. Nginx Proxy Manager remained inactive. Approximately 13 GiB of RAM was available; combined container memory was approximately 807 MiB at the measured point. PostgreSQL reported 22 of 100 connections. No warnings or errors matched the final ten-minute Authentik log filter. Secret permissions and restart policies were checked. Four database user records were reconciled with three visible accounts and an internal anonymous identity.

## Remaining risks and next work

- Resolve conflicting network management and persistent addressing.
- Validate host and Docker firewall behavior for IPv4 and IPv6; published container ports require separate consideration from UFW.
- Configure SMART test scheduling and notifications.
- Deploy vulnerability scanning and document remediation.
- Perform a full reboot and service persistence validation.
- Establish independent protected backup storage and test full application recovery for lab systems.

**Scope update (December 25, 2026):** The earlier proposed family photo backup deployment and associated segregated storage planning were retired from the project backlog.

This maintenance record intentionally excludes credentials, raw logs, private addresses and personal identifiers.
