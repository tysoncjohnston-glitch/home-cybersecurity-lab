# Monitoring

## Purpose

Monitoring was implemented to improve operational visibility, validate service availability, and support troubleshooting across the lab environment.

The goal of monitoring is to identify outages, configuration problems, and service interruptions quickly.


# Implemented Monitoring

Monitoring currently includes six targets:
- Authentik
- Google connectivity
- Portainer
- Router
- Ubuntu Server
- Uptime Kuma

Uptime Kuma was configured to perform recurring health checks and validate service responsiveness.


# Security and Operational Concepts

The monitoring implementation provided hands-on experience with:
- Availability monitoring
- Service health validation
- HTTP/HTTPS monitoring
- Infrastructure visibility
- Operational troubleshooting
- Alerting concepts
- Service validation after updates and reboots


# Key Lessons Learned

- Monitoring is critical for operational visibility
- Self-signed certificates can affect monitoring behavior
- Proxy trust settings impact monitoring reliability
- Service validation should occur after configuration changes and updates
- Monitoring assists with troubleshooting and operational awareness

## December 2026 hardware and service monitoring

SMART monitoring was enabled and an extended disk self-test completed without error. Scheduled self-tests and actionable notifications remain outstanding. Uptime Kuma was upgraded and all six monitors validated after correcting stale addresses. Reverse proxy availability is not currently monitored as an active service.

## December 25, 2026 validation

All six monitors were green after the controlled reboot, DHCP address change and staged application patches. The server is being left powered on for passive stability observation. Because Uptime Kuma runs on the same host it monitors, it cannot independently alert during a complete host outage. Scheduled SMART tests and alert delivery remain pending.

## December 26, 2026 firewall validation

All six monitors remained green through UFW reload. During the controlled Docker restart, Authentik and Portainer each showed one minute of downtime at the configured one-minute check interval. All six monitors and application authentication passed subsequent validation after reboot. This is evidence of observed detection and restored service availability, not proof of independent notification delivery or complete uptime. Disk self-test scheduling and alert receipt are the next hands-on task.

## December 27–28 validation

Scheduled disk-health testing and actionable email alerts were configured and tested. The first automatic short self-test completed successfully; the first scheduled extended test remains to be observed. Uptime Kuma test delivery and both DOWN/UP notifications passed. Existing monitoring configuration and login were recovered in an isolated application exercise, and all six production monitors were confirmed green after cleanup. See the [maintenance summary](../maintenance/2026-12-27-28-monitoring-and-recovery-validation.md). Co-hosted monitoring remains a limitation.
