# Network Firewall

## Implemented controls (December 26, 2026)

The host uses two complementary access-control paths:

| Traffic path | Control | Current intent |
|---|---|---|
| Host input | UFW | Default deny; TCP 22 allowed only from local IPv4 and private IPv6 ULA subnets on the wired interface |
| Docker IPv4 forwarding | DOCKER-USER → HOMELAB-DOCKER | Allow only required published TCP ports from the approved local IPv4 subnet/interface; deny other new inbound DNAT and bridge-bound forwarding |
| Docker IPv6 published listeners | UFW host-input filtering | Block application ingress in the current IPv4-only bridge/userland-proxy configuration |
| PostgreSQL | No published host port | Internal database access only in the deployed architecture |
| Policy restoration | Dedicated systemd one-shot service | Reapply the saved custom IPv4 policy after Docker starts; preserve Docker-managed rules |

Approved IPv4 LAN application ports are Uptime Kuma 3001, Authentik 9000/9444 and Portainer 9443. Existing/related flows and internal Docker-origin traffic are preserved. Default-deny host policy alone is not sufficient to control Docker-forwarded IPv4 published traffic.

## Control evidence

- Verified root-restricted pre-change backups and SSH recovery plan.
- Restricted access without losing fresh LAN SSH or intended applications.
- A live unauthorized published-port probe was inaccessible from the LAN, with matching DROP counter increases.
- An isolated untrusted source/interface could not access any of six tested TCP ports before policy persistence and after reboot.
- Confirmed exact custom policy and rule order after UFW reload, Docker daemon restart and OS reboot.
- All 18 post-reboot LAN TCP results matched the intended policy. All five containers, six monitors, Authentik, Portainer local fallback and fresh OAuth/MFA with expected role passed validation.

See the [full assessment, evidence matrix and residual risk record](../maintenance/2026-12-26-docker-firewall-hardening.md).

## Limitations and review triggers

The policy is tied to the present subnet, wired interface, IPv4-only Docker bridges and iptables backend. The unmanaged Ethernet switch provides connectivity, not segmentation. LAN-based admission does not authenticate individual devices; internal Docker traffic is not comprehensively segmented. Continuous enforcement during daemon startup and loader failure, and real off-site reachability, have not been established. New network modes, subnets, IPv6 bridge configuration, published ports or access methods require reassessment. No public remote access has been implemented. These controls are a measured step toward least privilege, not complete Zero Trust or a full security audit.

## Reference

[Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/) · [Docker iptables integration](https://docs.docker.com/engine/network/firewall-iptables/)
