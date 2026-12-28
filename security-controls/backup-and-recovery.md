# Backup and Recovery

## Implemented approach

Major upgrades use pre-change database and application backups, configuration snapshots and staged validation. A post-modernization recovery point includes the PostgreSQL logical database dump, global roles, Compose configuration, application data, custom templates and protected secret files. Archive readability and SHA-256 checksums were verified.

## Tested recovery

A temporary PostgreSQL 18.7 container without external network access restored the logical database into separate storage. Restoration stopped on errors; none occurred. Original and restored inventories matched: one application, four groups, four user records, 241 public tables and 809 migrations. The restored database occupied 29 MB. The temporary container was removed afterward.

Retired volumes were archived and verified before deletion. Historical images were removed, so old-image rollback may depend on registry availability.

## Independent backup validation (December 25, 2026)

Created an approximately 1.8 GB AES-256 encrypted, pre-patch recovery package containing a fresh logical database dump, all seven cold Docker volumes, pinned images, service configuration and restricted secrets. Verified internal archive checksums and readability. Two independent external drives received matching encrypted copies; one is removable and intended for offline storage. Successfully decrypted the entire removable-drive copy on Windows using GnuPG without writing plaintext output. Created additional verified service-specific rollback archives before redeploying Portainer and Authentik.

## December 27–28 recovery validation

Verified an independent encrypted post-change recovery point. Restored a separate application environment using the external recovery copy. Physical and logical PostgreSQL restoration passed with matching row counts across 241 tables. Recovered application login, MFA, federated login and expected account/role, local administrator fallback and the monitoring configuration passed. Temporary resources were removed and production functionality confirmed. See the [maintenance summary](../maintenance/2026-12-27-28-monitoring-and-recovery-validation.md).

## Limitations and planned improvements

Continue periodic encrypted backup and restore validation, secure handling and retention review, and endpoint protection review. Isolated application recovery on the existing host does not prove replacement-hardware recovery or recovered Docker environment management. Row counts do not demonstrate field-by-field equality. Do not place irreplaceable data in this experimental environment; personal/family backups remain out of scope.

See the [December 12 database restoration record](../maintenance/2026-12-12-infrastructure-modernization.md) and [December 25 backup validation record](../maintenance/2026-12-25-backup-and-security-patching.md).
