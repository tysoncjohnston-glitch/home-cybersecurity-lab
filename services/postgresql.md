# PostgreSQL

## Purpose

PostgreSQL provides Authentik's persistent identity database. It is internal to the application network and has no published host port.

## December 2026 modernization

Migrated PostgreSQL 16.13 to 18.7 using a logical dump and restore into a separate volume. The database's physical data directory was not reused across major versions. The old volume was preserved until recovery validation and then archived before retirement.

## Security and operational controls

- Explicit image version.
- Restricted file-based database credential and SCRAM-SHA-256 password verifier.
- Persistent dedicated volume.
- Database inventory and connection monitoring.
- Logical backups, global role export and isolated restoration testing.

The final restoration test matched 241 public tables, 809 migration records, four user records, four groups and one application. This is not a full application recovery test.

See [maintenance record](../maintenance/2026-12-12-infrastructure-modernization.md) and [backup and recovery](../security-controls/backup-and-recovery.md).
