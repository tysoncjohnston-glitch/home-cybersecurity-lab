# Portainer

## Purpose

Portainer is used as the centralized management interface for Docker containers and containerized services within the lab environment.

It provides visibility into:
- Running containers
- Container health and status
- Resource usage
- Networking
- Volumes
- Container logs
- Stack deployments


# Security Integration

Portainer was integrated with Authentik using OAuth/OIDC to centralize authentication and enforce MFA for administrative access.

Implemented security features include:
- OAuth/OIDC authentication through Authentik
- MFA enforcement through Authentik
- Automatic user provisioning
- Strict redirect URI configuration
- Retention of local admin credentials as break-glass access


# Operational Concepts Practiced

- Container administration
- Centralized authentication
- MFA integration
- OAuth/OIDC implementation
- Role and permission management
- Service monitoring
- Operational troubleshooting
- Administrative access control


# Key Lessons Learned

- Difference between authentication and authorization
- Importance of redirect URI security in OAuth
- User provisioning requirements during OAuth integration
- Maintaining emergency local administrative access
- Validating successful service integration through testing and troubleshooting

## December 2026 update

Upgraded CE 2.39.2 to 2.45.5 with configuration backup and database migration validation. OAuth endpoint and redirect URI corrections restored federated login after a network address change. Local administrative access retained. Portainer remains the only container with the host Docker socket mounted; this is privileged access required for its management role.

## Hostname migration (December 14, 2026)

Migrated all five OAuth URLs to hostname-based equivalents. Tested backend network connectivity and discovery using an ephemeral diagnostic container, then validated OAuth login, logout, MFA and local administrative fallback. Obsolete IP redirect removed and login retested. Trusted HTTPS remains pending. See [network remediation report](../maintenance/2026-12-14-network-remediation.md).

## December 25, 2026 security update

Upgraded CE 2.45.5 to 2.45.6 LTS after independent backup verification and creation of a fresh cold data-volume rollback archive. The previous version was affected by [GHSA-m982-c8x6-76rv](https://github.com/portainer/portainer/security/advisories/GHSA-m982-c8x6-76rv), involving external account mapping; exploitation was not established. Database migration succeeded. Existing configuration, local administrator, OAuth/MFA, expected account and role, stacks and monitoring were validated. Hostname-based login also survived a DHCP address change. Optional Portainer encryption configuration and agent-specific secrets remain future hardening considerations; no standalone agents are deployed. See [maintenance record](../maintenance/2026-12-25-backup-and-security-patching.md).
