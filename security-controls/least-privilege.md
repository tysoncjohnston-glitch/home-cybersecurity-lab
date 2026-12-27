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

The December 26 firewall milestone added LAN-scoped SSH and required IPv4 published-port access, with unauthorized ports and simulated untrusted ingress denied. Policy persistence, application operation and expected account/role were verified after reboot. See [network firewall controls](network-firewall.md). Internal Docker traffic remains broadly permitted and the local subnet is not device-specific authorization; off-site exposure and continuous startup-time enforcement are not verified. These controls reduce specific privileges; they do not constitute a full security audit or complete Zero Trust architecture.
