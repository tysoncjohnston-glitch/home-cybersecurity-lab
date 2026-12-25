# Authentik

## Purpose

Authentik serves as the centralized identity and access management platform for the lab environment.

It provides:
- User authentication
- MFA enforcement
- OAuth/OIDC identity provider functionality
- Centralized access control


# Implemented Features

Implemented functionality includes:
- TOTP MFA
- User and group management
- OAuth/OIDC provider configuration
- Application integration
- Federated authentication workflows

Authentik was integrated with Portainer to centralize authentication and enforce MFA protected administrative access.


# Security Concepts Practiced

- Identity and Access Management (IAM)
- MFA implementation
- OAuth/OIDC authentication
- Authentication vs authorization
- User provisioning
- Access control
- Centralized identity management
- Administrative security controls


# Key Lessons Learned

- MFA workflow implementation
- OAuth redirect URI security considerations
- Relationship between identity providers and service providers
- User provisioning requirements
- Importance of centralized authentication architecture
- Troubleshooting authentication and authorization failures

## December 2026 modernization

Upgraded from 2025.2.4 through nine sequential release transitions to 2026.11.0. Redis dependency removed; persistent data migrated; PostgreSQL moved to 18.7. Database password and application secret rotated and moved to protected file-based mounts. Worker Docker socket removed; embedded outpost retained. Portainer OAuth endpoints and redirect URI corrected following router migration. New TOTP device enrolled and tested with prior authenticator retained as backup. Final database inventory reconciled four records including the hidden anonymous identity. See [maintenance report](../maintenance/2026-12-12-infrastructure-modernization.md).

## Hostname migration (December 14, 2026)

Updated Base URL and Portainer application launch URL to the LAN hostname. Added a strict hostname-based redirect before retiring the old IP redirect; verified generated provider endpoints, TOTP MFA, application launch and federated login. Trusted HTTPS remains pending. See [network remediation report](../maintenance/2026-12-14-network-remediation.md).

## December 25, 2026 patch

Upgraded server and worker together from 2026.11.0 to 2026.11.1 after a fresh logical database dump and verified cold volume backup. Retained PostgreSQL 18.7, file-based secrets and embedded outpost. Version-history migration completed; no Django schema migrations were pending. Database inventory remained at four user records, four groups, one application and 809 migrations. Hostname-based OIDC endpoints, TOTP MFA, correct Portainer identity/role and local fallback were validated. See [maintenance record](../maintenance/2026-12-25-backup-and-security-patching.md).
