# December 25, 2026 — Independent Backup, Security Patching and Reboot Validation

## Executive summary

Resumed maintenance after the December 20 availability incident and December 21 provisional hardware recovery. The Dell booted and accepted SSH; all five containers were available, SMART overall health passed and no systemd units were failed. A recovery package was created and independently decrypted before applying priority patches.

Portainer CE 2.45.5 was upgraded to 2.45.6 LTS to address the critical OAuth/LDAP identity-mapping advisory. Ubuntu security updates were applied and a controlled reboot activated kernel 7.0.0-56-generic. Authentik server and worker were then upgraded from 2026.11.0 to 2026.11.1. Each change was staged and validated separately. The hardware fault remains unresolved; the plan is to leave the host powered on for passive stability observation.

## Backup and recovery controls

- Captured a fresh Authentik PostgreSQL custom-format logical dump and global roles; verified the dump inventory using pg_restore.
- Saved version-pinned container images, including the exact pre-change Portainer image and the retained inactive reverse-proxy image.
- Captured container and volume configuration, host configuration, protected secret files and historical Authentik backups.
- Stopped applications and PostgreSQL before archiving all seven Docker volumes; restarted services afterward. Verified archive readability and internal SHA-256 checksums.
- Created a GnuPG AES-256 encrypted recovery package, approximately 1.8 GB. Copied it to two independent external drives attached to a Windows administrative workstation (one permanently connected and one removable intended for offline storage). Both encrypted copies matched the original SHA-256 checksum.
- Installed GnuPG on Windows and successfully decrypted the entire removable-drive copy with the passphrase, discarding plaintext output. This verified cross-device decryption rather than a full application restore.
- Created additional access-restricted, service-specific rollback archives immediately before Portainer and Authentik redeployment. Validated their SHA-256 checksums and archive readability. Retained both pre-update application images.

The tested December 12 isolated database restore remains valid evidence for that older dump. The new encrypted archive has not yet been restored into a complete isolated application environment. The independent copies are a pre-patch recovery point; updated post-patch recovery material, retention and secure handling of local plaintext staging archives remain follow-up work. No backup contents, credentials, passphrases or private configuration artifacts are committed to this public repository.

## Controlled security updates

| Component | Before | After / status |
|---|---|---|
| Portainer CE LTS | 2.45.5 | 2.45.6 |
| Ubuntu Server | 26.04.1 LTS | 26.04.1 LTS, security packages updated |
| Active Linux kernel | 7.0.0-48-generic | 7.0.0-56-generic |
| glibc (libc6) | 2.43-2ubuntu2.8 | 2.43-2ubuntu2.9 |
| curl / libcurl | 8.18.0-1ubuntu2.8 | 8.18.0-1ubuntu2.9 |
| Authentik server and worker | 2026.11.0 | 2026.11.1 |
| Docker Engine | 29.10.2 | Unchanged |
| containerd | 2.4.3 | Unchanged; packaged security fix pending |
| Docker Compose | 5.8.1 | Unchanged |
| PostgreSQL | 18.7 | Unchanged |
| Uptime Kuma | 2.5.13 | Unchanged |
| Nginx Proxy Manager | 2.17.1 | Inactive, retained |

### Portainer

[GHSA-m982-c8x6-76rv](https://github.com/portainer/portainer/security/advisories/GHSA-m982-c8x6-76rv), published December 17, identifies a critical authentication-account mapping vulnerability affecting the previously deployed release. OAuth was in use; exploitation conditions and public exposure were not established. No compromise was demonstrated.

Verified local administrator access, pulled the exact patched tag, captured a fresh cold Portainer data archive, then replaced the container while preserving the data volume, Docker socket, bridge networking, restart policy and HTTPS port mapping. Database migration to 2.45.6 completed. Verified the local administrator, fresh OAuth login with TOTP MFA, correct account and administrative privileges, existing stacks, all five running containers and six green monitors. The original image and backups were retained.

### Ubuntu

Refreshed APT metadata and simulated the upgrade. The plan included 27 package upgrades (20 classified by APT as standard LTS security updates), eight kernel-related dependencies, zero removals and zero packages held back. Confirmed available disk space, installed the updates in a tmux session, checked package dependency integrity, verified kernel and initramfs files, and checked GRUB syntax. The two older kernels remained available for fallback.

A controlled reboot activated kernel 7.0.0-56-generic. The system reported a 48.083-second boot, no failed services, no pending reboot and SMART health passed. All five containers restarted. Existing firmware warnings recurred; no hardware root cause was established.

### Authentik

Pulled 2026.11.1, created a fresh logical PostgreSQL dump and cold volume archive, and captured Compose and secret files. Updated the two application image tags through the existing Portainer stack without changing PostgreSQL, volumes, file-based secrets or the embedded outpost.

Both application containers became healthy; PostgreSQL remained on 18.7 and accepted connections. Version-history migration completed; Django reported no pending migrations. The post-change database counts matched the documented baseline:

| Object | Count |
|---|---:|
| Users (including internal anonymous identity) | 4 |
| Groups | 4 |
| Applications | 1 |
| Django migrations | 809 |

Verified OIDC discovery endpoints, the administrative interface, user/group inventory, embedded outpost, local Portainer fallback, fresh federated login with MFA and expected account/role, and all six monitors.

## Network resilience observed

The controlled reboot resulted in a new DHCP-assigned IPv4 address. Router-provided local DNS resolved the established hostname to that new address. SSH, Uptime Kuma, Authentik, Portainer local login and fresh OAuth/MFA worked through hostname-based access without application reconfiguration. All six monitors were green after validation. The finding validates this observed address transition, not every future DNS or DHCP failure.

## Residual risks and next steps

- Hardware reliability remains provisional, despite successful boots and functional checks. Internal monitoring cannot independently report a complete host outage.
- Monitor Docker's supported Ubuntu repository for the containerd 2.4.4 security fix or a documented backport. Do not replace the packaged runtime with an untracked standalone installation.
- Review Docker-aware firewall behavior for published ports on IPv4 and IPv6. UFW logged blocked traffic during startup; the path and duration need further assessment. Public reachability has not been established.
- Verify stale IPv6 DNS record expiry, schedule SMART self-tests and test alert delivery.
- Retain and verify protected recovery material, and complete full isolated application recovery including login, MFA, OAuth and local fallback.
- Evaluate trusted HTTPS and cryptographic inventory/agility. OIDC currently uses HTTP on the local network; encrypted backups do not make application transport or stored credentials post-quantum compliant.
- Pilot private, least-privilege remote administration only after stability, patch, backup and firewall prerequisites are satisfied. Key-only SSH, device approval, MFA and private overlay access are future work, not implemented.
- Family device backups are explicitly outside lab scope. AWS expansion, vulnerability assessment and broader defensive exercises remain future learning work.

## Vendor references

- [Portainer critical authentication advisory](https://github.com/portainer/portainer/security/advisories/GHSA-m982-c8x6-76rv)
- [Portainer 2.45.6 LTS release](https://github.com/portainer/portainer/releases/tag/2.45.6)
- [Ubuntu USN-9895-1 — Linux kernel](https://ubuntu.com/security/notices/USN-9895-1)
- [Ubuntu USN-9923-1 — GNU C Library](https://ubuntu.com/security/notices/USN-9923-1)
- [Ubuntu USN-9886-1 — curl](https://ubuntu.com/security/notices/USN-9886-1)
- [Authentik 2026.11.1 release notes](https://docs.goauthentik.io/releases/2026.11/#fixed-in-2026111)
- [containerd 2.4.4 release](https://github.com/containerd/containerd/releases/tag/v2.4.4)

This record documents observed control evidence and outstanding limitations. It does not assert a complete disaster recovery test, a penetration test, complete firewall coverage or permanent hardware remediation.
