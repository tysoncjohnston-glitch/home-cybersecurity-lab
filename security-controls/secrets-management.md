# Secrets Management

## Implemented controls

During December 2026 maintenance, the database password and weak Authentik secret key were independently rotated with cryptographically generated values. The database password verifier was confirmed as SCRAM-SHA-256. Authentication and service integration were tested after each change.

Credentials were moved from configuration values to restricted host files, mounted read-only through Docker Compose secrets. The parent directory is root-only, and credential file permissions allow only the required service identities. Configured container environments use file references rather than raw values.

## Validation and limitations

File permissions, read-only mounts and container configuration were inspected without printing credential values. Protected backups include current secrets for recovery. This is file-based access control, not encrypted secret storage. Host root and privileged Docker administrators may still access secrets; application processes may hold resolved values. Historical configuration backups may contain sensitive values.

Never commit credentials, secret archives, database dumps, tokens or raw logs to the public repository. Independent encrypted backup storage and full recovery validation remain outstanding.
