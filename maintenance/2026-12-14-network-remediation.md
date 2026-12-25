# Network Remediation and Hostname-Based Service Access

**Date:** December 14, 2026  
**Status:** Network manager conflict resolved; hostname migration validated. Firewall hardening pending.

## Problem and investigation

Following a router migration, both NetworkManager and systemd-networkd managed the physical interfaces. A Dracut-generated runtime network configuration caused duplicate IPv4 and IPv6 default routes. Networkd wait-online timed out while waiting for a disconnected wireless interface. Earlier DHCP address changes also broke application and monitoring references.

## Controlled remediation

- Captured network configuration, routes and service states in a restricted local backup with checksum verification.
- Persisted the wired NetworkManager connection with automatic addressing and explicit route metrics.
- Masked the conflicting Dracut-generated network file using an identically named configuration symlink to /dev/null under /etc/systemd/network.
- Disabled systemd-networkd-wait-online while retaining networkd and its other services. Docker networking was not modified.
- Rebooted and verified routing, DNS, SSH, container startup and application functionality.

| Measure | Before | After |
|---|---|---|
| IPv4 default routes | 2 | 1 |
| IPv6 default routes | 2 | 1 |
| Managers controlling physical interfaces | 2 | 1 |
| Networkd wait-online | Approximately 120-second timeout | Eliminated |
| Failed units | 1 | 0 |
| NetworkManager wait-online | — | 1.044 seconds |
| Total boot time | Not measured | 45.359 seconds |

Both IPv4 and IPv6 outbound connectivity passed with zero packet loss in three-packet tests. All five active containers restarted; all services with defined container health checks became healthy.

## Addressing and DNS decisions

The router does not expose a local DHCP reservation option in the observed interface. Retained automatic IPv4 addressing to avoid introducing an unmanaged static address conflict. The router's existing LAN DNS service resolved the server hostname from Windows, Ubuntu and diagnostic containers. Hostname access also worked from iOS. No additional DNS service or mDNS installation was required.

Disabled temporary IPv6 addresses on the server using the persistent NetworkManager profile after saving a second restricted network configuration backup. Automatic IPv6 configuration and non-temporary addressing were retained and validated after reboot. IPv6 prefixes may still change.

The router discovered the current non-temporary global IPv6 address, but continued returning two obsolete IPv6 records even after a router reboot. The user noted a possible 24-hour address retention period; whether this also governs local AAAA record expiry is unverified. Recheck directly against the router after at least 24 hours. No guarantee of permanent DHCP addressing or complete DNS consistency is claimed.

Windows curl tests using automatic protocol selection reached all three web services over IPv4 in approximately 217–276 ms total, consistent with connection fallback. Forced IPv6 application requests timed out; firewall logs confirmed blocked inbound TCP traffic. SSH and outbound IPv6 worked. This is a known limitation, not evidence of a universal client fallback guarantee.

## Application migration and validation

- Migrated Authentik, Portainer and Ubuntu Server monitoring targets to the local DNS hostname. Preserved Uptime Kuma's internal Docker self-monitor after a hostname-based self-monitor failed. External internet and router targets remained unchanged. All six monitors verified operational.
- Tested Authentik connectivity and discovery from a temporary container sharing Portainer's network namespace, using an existing local image. Expected HTTP 302 and 200 responses received.
- Added a strict hostname redirect URI before modifying the five Portainer OAuth URLs. Preserved the original redirect and local administrator session for rollback.
- Corrected missing port numbers during initial OAuth troubleshooting. Updated Authentik Base URL and application launch URL, including a reference remaining from the previous network.
- Verified all six generated provider endpoints reflect the hostname used to access Authentik.
- Validated fresh browser authentication, TOTP MFA, application launch, OAuth login and logout, local administrator fallback and all six monitors.
- Removed the obsolete IP-based redirect URI and successfully repeated OAuth login.
- A final targeted audit found no references to three previously used server IPv4 addresses in the inspected host/network files, Portainer Compose files or selected active container configuration fields. Relevant application settings were reviewed manually; this was not an exhaustive database audit.

## Security findings and next steps

Docker published IPv4 ports remained reachable despite UFW's default deny policy. IPv6 listeners used Docker's userland proxy; loopback application requests succeeded while UFW logged blocked inbound LAN requests. No firewall rules were changed during this milestone. Public internet exposure was not tested or established.

Next active task: inventory firewall rules and Docker backend, define LAN-only access requirements, prepare backups and rollback, implement consistent IPv4/IPv6 policy and validate after reboot. Retain internal database isolation, container communication and administrative recovery access.

Other outstanding work: verify DNS record expiry, trusted HTTPS, automated SMART tests and notifications, vulnerability assessment, and independent lab backups.

**Scope update (December 25, 2026):** Family device backup and associated storage preparation are no longer project tasks.

## Lessons learned

- Inspect actual network ownership rather than assuming a running service manages an interface.
- Separate DNS failures, firewall filtering and application authentication failures.
- Preserve Docker internal DNS for internal service checks.
- Stage OAuth changes with a strict redirect allowlist and break-glass access.
- Validate controls using actual connections and logs rather than assuming a default-deny firewall covers every packet path.
- Document unresolved limitations separately from verified outcomes.

Network identifiers, raw logs, credentials and backup contents are intentionally excluded from this public report.
