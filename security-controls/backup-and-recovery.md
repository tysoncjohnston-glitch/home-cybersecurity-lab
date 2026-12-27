# Backup and Recovery

## Implemented approach

Major upgrades use pre-change database and application backups, configuration snapshots and staged validation. A post-modernization recovery point includes the PostgreSQL logical database dump, global roles, Compose configuration, application data, custom templates and protected secret files. Archive readability and SHA-256 checksums were verified.

## Tested recovery

A temporary PostgreSQL 18.7 container without external network access restored the logical database into separate storage. Restoration stopped on errors; none occurred. Original and restored inventories matched: one application, four groups, four user records, 241 public tables and 809 migrations. The restored database occupied 29 MB. The temporary container was removed afterward.

Retired volumes were archived and verified before deletion. Historical images were removed, so old-image rollback may depend on registry availability.

## Independent backup validation (December 25, 2026)

Created an approximately 1.8 GB AES-256 encrypted, pre-patch recovery package containing a fresh logical database dump, all seven cold Docker volumes, pinned images, service configuration and restricted secrets. Verified internal archive checksums and readability. Two independent external drives received matching encrypted copies; one is removable and intended for offline storage. Successfully decrypted the entire removable-drive copy on Windows using GnuPG without writing plaintext output. Created additional verified service-specific rollback archives before redeploying Portainer and Authentik.

## Limitations and planned improvements

Local access-restricted staging and rollback archives include sensitive unencrypted material. Define retention and secure handling, maintain independent protected post-patch and post-firewall-hardening recovery copies (including the custom rules, loader and systemd service), and perform a full application recovery exercise using isolated infrastructure. The latest decryption test does not prove full end-to-end restoration, registration of credentials, or authentication/authorization workflows. Do not place irreplaceable data in this experimental environment until the recovery and security controls are validated.

See the [December 12 database restoration record](../maintenance/2026-12-12-infrastructure-modernization.md) and [December 25 backup validation record](../maintenance/2026-12-25-backup-and-security-patching.md).
