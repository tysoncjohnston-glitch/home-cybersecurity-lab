# Patch Management

## Purpose

Patch management practices were implemented to improve system security, maintain software stability, and reduce exposure to known vulnerabilities.

The lab environment uses a combination of automatic operating system updates and manual container update validation.


# Implemented Update Strategy

Current update practices include:
- Ubuntu unattended security upgrades
- Manual Docker container update validation
- Service health validation after updates
- Version verification
- Controlled redeployment of containerized services

Containerized services are intentionally updated manually to support operational understanding and reduce the risk of unintended breaking changes.


# Security Concepts Practiced

- Patch management
- Vulnerability reduction
- Update validation
- Version pinning
- Service redeployment
- Operational change management
- Risk reduction through maintenance


# Key Lessons Learned

- Infrastructure updates should be validated rather than blindly automated
- Major version upgrades require additional review and testing
- Containerized applications are often redeployed rather than directly patched
- Operational verification is important after updates
- Controlled patching reduces the risk of unexpected outages

## December 2026 maintenance evidence

Verified unattended OS updates, applied available package upgrades and updated Docker Engine and containerd. Container images were pinned to observed versions. Nine Authentik release transitions preserved the migration sequence; PostgreSQL was migrated using logical dump and restore. Backups, health checks and functional validation preceded subsequent changes. Superseded images and unused volumes were retired selectively after backup verification. See [maintenance report](../maintenance/2026-12-12-infrastructure-modernization.md). Vulnerability scanning is planned, not completed.
