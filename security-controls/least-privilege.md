# Least Privilege

## Docker access

The Authentik worker originally mounted the host Docker socket for managed outpost deployment. The lab uses only the embedded outpost, so the mount was unnecessary and was removed in December 2026.

Before removal, container mounts and outpost configuration were inventoried. After removal, the worker's socket absence, retained data and secret mounts, health, task execution and authentication functionality were checked.

Portainer retains the Docker socket because managing containers is its primary function. Docker API access can confer host-level privileges; this remains a privileged administrative service.

## Other controls and boundaries

- PostgreSQL is not published on a host port.
- Credentials are scoped to required services with read-only file mounts.
- A local break-glass administrator is retained independently of federated authentication.
- Obsolete proxy integrations were removed.

Network exposure and Docker firewall hardening remain outstanding. These controls reduce specific privileges; they do not constitute a full security audit.
