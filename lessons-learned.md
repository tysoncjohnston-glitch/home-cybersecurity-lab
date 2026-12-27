# Lessons Learned

## Overview

Building this home cybersecurity lab provided hands-on experience with operational security concepts, Linux administration, identity and access management, monitoring, containerized infrastructure, and troubleshooting.

The project emphasized learning through implementation, testing, validation, and problem solving rather than only theoretical study.


# Technical Lessons Learned

## Linux Administration

Working with Ubuntu Server improved understanding of:
- Linux command line usage
- Package management
- Remote administration through SSH
- Service management
- System updates and maintenance


## Docker and Containerization

Deploying services through Docker provided experience with:
- Containerized applications
- Service deployment
- Container lifecycle management
- Persistent data concepts
- Operational troubleshooting
- Resource monitoring


## IAM and MFA

Implementing Authentik improved understanding of:
- Identity and Access Management (IAM)
- Multi-Factor Authentication (MFA)
- OAuth/OIDC authentication workflows
- Authentication vs authorization
- User provisioning
- Administrative access control


## Monitoring and Visibility

Deploying Uptime Kuma reinforced the operational importance of:
- Service monitoring
- Availability validation
- Health checks
- Infrastructure visibility
- Operational awareness
- Troubleshooting workflows


## Reverse Proxy Architecture

Working with Nginx Proxy Manager improved understanding of:
- Reverse proxy concepts
- Internal service routing
- Proxy trust relationships
- Centralized authentication architecture
- Service exposure management


# Operational Lessons Learned

## Troubleshooting Methodology

The lab environment reinforced the importance of:
- Isolating problems methodically
- Testing changes incrementally
- Validating assumptions
- Reviewing logs and service status
- Confirming successful remediation after changes


## Change Management

Implementing updates and integrations demonstrated:
- Importance of validating updates
- Risks associated with major version upgrades
- Operational value of controlled deployments
- Need for rollback awareness
- Service verification after changes


## Network Migration and Recovery

After migrating to Starlink, I validated server connectivity across wired and wireless interfaces, recovered administrative access, verified Docker service health, and confirmed application availability across the environment.

Rather than assuming a single root cause, troubleshooting was performed in layers:

1. Validate operating system access.
2. Verify network connectivity and routing.
3. Confirm Docker service health.
4. Verify container availability.
5. Test application functionality.
6. Validate authentication workflows.
7. Confirm name resolution and reverse proxy functionality.

### Key Lessons

- Infrastructure changes should be validated layer by layer.
- Service availability does not guarantee application accessibility.
- Network routing should be reviewed when multiple interfaces are active.
- Client-side name resolution can cause failures even when backend services are healthy.
- Maintaining alternate access methods can significantly reduce recovery time during troubleshooting.


## Security Mindset Development

The project reinforced several operational security principles:
- Centralized authentication improves administrative security
- MFA reduces credential compromise risk
- Monitoring improves operational visibility
- Access control requires ongoing management
- Security implementations must balance functionality and operational stability


# Professional Growth

The lab environment helped bridge the gap between academic cybersecurity concepts and practical operational implementation.

The project strengthened understanding of:
- Enterprise security concepts
- Operational cybersecurity workflows
- Infrastructure administration
- Technical troubleshooting
- Security focused decision making
- Documentation and technical communication


# Future Goals

Future planned improvements include:
- Expanded service integrations
- Additional MFA protected services
- Cloud infrastructure exposure
- Additional monitoring and logging solutions
- Expanded documentation and architecture diagrams
- Continued development of operational cybersecurity skills


## December 2026 modernization lessons

- Healthy containers do not guarantee OAuth availability; stale client endpoints and redirect URIs can break login.
- Major application releases and database versions have dependency and migration constraints; use controlled transitions and verify each one.
- A backup archive being readable is not the same as a successful restore. An isolated database restoration proved recoverability of the tested dump, but full application recovery and independent backups were still needed at that point.
- Moving credentials into restricted file-based mounts reduces accidental disclosure without creating an encrypted vault.
- Removing unnecessary Docker socket access reduces privilege exposure. An inactive stack can have valuable volumes even when no container references them; targeted cleanup avoids accidental deletion.
- Internal identities may appear in database counts but not administrative user lists; reconcile discrepancies with evidence.
- SMART health and service monitoring provide useful operational evidence, not guarantees against future failures.

See [the maintenance milestone](maintenance/2026-12-12-infrastructure-modernization.md) for measurements and remaining work.

## December 25, 2026 recovery and change-management lessons

- Matching encrypted-file checksums show transfer integrity; decrypting the complete archive independently demonstrates that recovery material and the passphrase can be used off-host. Neither is a substitute for a full application restore.
- Vendor advisories, local installed versions, scoped rollback points and sequential service verification support evidence-based patch prioritization.
- IAM validation must verify the expected account and role as well as successful MFA. Local break-glass access is a distinct control worth testing.
- A real DHCP address change after reboot demonstrated the benefit of decoupling application configuration from an individual IP lease. The root cause of the earlier hardware incident is still unknown.

See [maintenance record](maintenance/2026-12-25-backup-and-security-patching.md).

## December 26, 2026 firewall and control-validation lessons

- A default-deny host firewall did not by itself restrict Docker's IPv4 published ports. Inspect the forwarding/NAT path and the Docker firewall backend rather than assuming host-input rules govern container forwarding.
- Define access requirements before making changes; preserve a recovery path, restrict only the intended interfaces/sources/ports and validate both allowed and denied paths.
- A failed connection alone is insufficient to establish why it failed. A locally responding but unauthorized published-port probe, an isolated untrusted network and increasing DROP counters provided stronger evidence of actual enforcement.
- Persistence is a separate control objective. Verify exact rule contents and order after UFW reload, daemon restart and full reboot, then repeat connectivity and authentication tests.
- An unmanaged switch is not segmentation. LAN-scoped access, broad internal Docker traffic, untested external exposure and a potential startup enforcement gap remain limitations.

See the [firewall hardening and control-evidence report](maintenance/2026-12-26-docker-firewall-hardening.md).
