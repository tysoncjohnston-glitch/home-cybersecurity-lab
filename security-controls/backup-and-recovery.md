# Backup and Recovery

## Implemented approach

Major upgrades use pre-change database and application backups, configuration snapshots and staged validation. A post-modernization recovery point includes the PostgreSQL logical database dump, global roles, Compose configuration, application data, custom templates and protected secret files. Archive readability and SHA-256 checksums were verified.

## Tested recovery

A temporary PostgreSQL 18.7 container without external network access restored the logical database into separate storage. Restoration stopped on errors; none occurred. Original and restored inventories matched: one application, four groups, four user records, 241 public tables and 809 migrations. The restored database occupied 29 MB. The temporary container was removed afterward.

Retired volumes were archived and verified before deletion. Historical images were removed, so old-image rollback may depend on registry availability.

## Limitations and planned improvements

Backups currently reside on the same physical drive as active services. They are access-restricted but include unencrypted sensitive material. The database restoration test did not exercise restoration of the entire identity application, credentials, or all authentication workflows from backup.

Before storing irreplaceable data, establish independent protected backups, retention and recovery procedures, and perform full application recovery testing.

See [maintenance record](../maintenance/2026-12-12-infrastructure-modernization.md).
