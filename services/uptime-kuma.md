# Uptime Kuma

## Purpose

Uptime Kuma is used for monitoring infrastructure availability, service uptime, and operational visibility across the lab environment.

The platform performs automated health checks against internal services and network resources.


# Monitoring Functions

Current monitoring includes:
- Authentik
- Google connectivity
- Portainer
- Router
- Ubuntu Server
- Uptime Kuma

Monitoring intervals and retry behavior were configured to provide visibility into outages and service interruptions.


# Security and Infrastructure Concepts

The deployment provided hands-on experience with:
- Service monitoring
- Availability management
- HTTP/HTTPS monitoring
- Reverse proxy awareness
- Trust proxy configuration
- Operational visibility
- Alerting concepts


# Key Lessons Learned

- Difference between HTTP and HTTPS monitoring behavior
- Impact of self-signed certificates on monitoring
- Importance of proxy trust settings behind reverse proxies
- Service validation after updates and reboots
- Operational importance of monitoring and visibility

## December 2026 update

Upgraded 1.23.17 to 2.5.13, allowing the database migration to complete. Updated stale monitor addresses and verified all six targets. The previous reverse proxy experiment was chosen because the required native identity integration was unavailable at the time; it is no longer active.

## Hostname migration (December 14, 2026)

Migrated Authentik, Portainer and Ubuntu Server targets from literal server IPv4 addresses to the router-provided LAN hostname. Retained the internal Docker DNS target for Uptime Kuma's self-monitor after a hostname-based check failed. Router and internet targets unchanged. All six monitors validated. See [network remediation report](../maintenance/2026-12-14-network-remediation.md).

## December 27–28 validation

Email notification delivery, including controlled DOWN/UP tests, was verified. The isolated recovery exercise restored the existing login and six saved monitors. Production monitoring functionality was verified following recovery cleanup. Co-hosted monitoring remains unable to independently report a complete host outage. See the [maintenance summary](../maintenance/2026-12-27-28-monitoring-and-recovery-validation.md).
