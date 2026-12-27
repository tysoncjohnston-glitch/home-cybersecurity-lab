# December 26, 2026 — Docker-Aware Firewall Hardening and Validation

## Executive summary

Implemented and tested a scoped default-deny network access policy for the existing Ubuntu/Docker homelab. This session focused on firewall remediation, not new software or version upgrades. Local administration and application functionality were preserved. The custom Docker policy was verified after a UFW reload, Docker daemon restart and full system reboot. All post-reboot connectivity tests and application validations passed; a controlled simulated untrusted network was denied access to every tested port.

The host had been running for approximately 33 hours at the start of the session following the December 25 patching/reboot; it reached approximately 34 hours before the intentional reboot. SMART overall health passed, known firmware warnings recurred, and no failed systemd services were reported. This supports provisional stability, not a confirmed resolution of the earlier hardware incident.

## Baseline assessment and risk

- UFW was active with deny incoming/routed and allow outgoing defaults, but SSH was allowed from any source on IPv4 and IPv6.
- Docker Engine uses the iptables firewall backend; the installed iptables tooling uses the nf_tables compatibility layer. The FORWARD chain jumps to DOCKER-USER and DOCKER-FORWARD before the UFW forwarding chains. DOCKER-USER was initially empty.
- All three Docker bridge networks were IPv4-only. IPv4 published-port traffic was destination-NATed and accepted by Docker forwarding rules, before UFW's forwarding policy. The four application host ports also had IPv6 userland proxy listeners; IPv6 NAT showed no Docker mappings and LAN IPv6 attempts to the application ports were blocked. This is consistent with UFW's host-input restrictions for the observed IPv6 path.
- The three address-family/path tests before remediation showed that local IPv4, global IPv6 (GUA), and private IPv6 (ULA) SSH were reachable from the Windows administrative workstation. All four application ports were reachable by IPv4 only. PostgreSQL had no published port and was unreachable by all tested paths.
- The TP-Link TL-SG608 unmanaged eight-port Ethernet switch connects the Starlink router to the wired devices. Same-LAN traffic does not necessarily traverse the router's routing firewall; the switch is not a segmentation or identity-based security control.

There was no independent off-site ingress test; the baseline findings do not establish that any service was Internet-accessible.

## Control objectives

1. Permit SSH only on the wired interface from the current local IPv4 subnet and local private IPv6 ULA subnet.
2. Permit only required published application ports on the wired interface from the local IPv4 subnet. Keep IPv6 application ingress denied on the current deployment.
3. Keep PostgreSQL internal, preserve established/related traffic and internal Docker connectivity, and deny other new inbound forwarded Docker access.
4. Preserve expected application availability, administrative identity/role, MFA and local administrator fallback.
5. Verify automatic persistence through firewall reload, Docker restart and host reboot.

This is network-scope least privilege, not per-device authorization.

## Change and rollback procedure

Before changing rules, captured the UFW and Docker configuration, complete IPv4/IPv6 rule inventories, nftables inspection output and service configuration in a root-restricted local backup. Archive and SHA-256 checks passed. The nftables output noted that relevant tables are managed through iptables-nft; these tables were not directly modified with nft commands.

Added scoped SSH access rules before removing the unrestricted rules. Scheduled a short-lived automatic rollback to restore the previous SSH allow rule if local access was lost. Verified a fresh SSH connection, removed unrestricted access, tested all three address paths and canceled the rollback only after fresh local access was confirmed.

Created a dedicated IPv4 HOMELAB-DOCKER chain, attached at the beginning of DOCKER-USER. The policy:
- Returns established/related connections and traffic originating from the existing Docker bridge interfaces to Docker's normal processing.
- Returns new TCP DNAT traffic only for the required original host ports from the local IPv4 subnet on the wired interface. Original destination ports are evaluated because Docker DNAT has already occurred by this point.
- Drops other original-direction DNAT traffic and remaining inbound forwarded traffic to the Docker bridge interfaces. A final return preserves unrelated forwarding processing.
- Does not disable Docker's managed firewall or overwrite the built-in rules. A RETURN is not an unconditional ACCEPT; Docker's normal rules still govern the permitted path.

The tested policy is specific to the current bridge layout, interface and local subnet. UFW remains responsible for the host-input path, including blocked IPv6 application proxy connections. If Docker's firewall backend, network mode, IPv6 bridge configuration, local subnet or interface changes, the policy must be reassessed.

The emergency rollback was scoped to removing the jump to the custom chain (which restores previous Docker behavior and removes this protection); full raw firewall snapshots are evidence and recovery references, not files to blindly restore over live Docker-managed rules. No rollback was needed.

## Persistence implementation

Stored the validated 11-rule IPv4 policy in a root-restricted configuration file and installed a root-owned loader. The loader uses iptables-restore with noflush to replace only the custom policy chain, attach it if absent and check the custom jump. Validated the rules without committing them before installation. A dedicated enabled systemd one-shot service runs after Docker and UFW, is tied to Docker's lifecycle, and remains active/exited on successful completion; no permanent worker is required.

| Persistence test | Evidence | Result |
|---|---|---|
| Initial loader execution | Successful exit, exact policy present, correct chain order | Pass |
| UFW reload | Exact saved rule contents and forwarding order preserved; fresh SSH and six green monitors | Pass |
| Docker restart | New firewall service invocation ID, successful execution and exact policy; five containers restarted | Pass |
| Full reboot | Successful firewall service invocation in current boot journal; exact rules, correct forwarding order and all five containers running/healthy where configured | Pass |

The Docker restart caused observed one-minute Authentik and Portainer monitor interruptions, followed by recovery. A full reboot retained the observed IPv4 DHCP address and working local hostname resolution. No new classes of kernel errors were apparent in the provided boot logs.

## Access-control validation matrix

The matrix records fresh TCP connections from the local administrative workstation. **Open** means a TCP connection succeeded; **Blocked/unreachable** means it did not. The GUA column is a LAN-origin connection to the server's global IPv6 address, not a test originating on the Internet.

| Service | Host TCP port | Baseline IPv4 | Baseline IPv6 ULA | Baseline IPv6 GUA | Post-reboot IPv4 | Post-reboot IPv6 ULA | Post-reboot IPv6 GUA |
|---|---:|---|---|---|---|---|---|
| SSH | 22 | Open | Open | Open | Open | Open | Blocked/unreachable |
| Uptime Kuma | 3001 | Open | Blocked/unreachable | Blocked/unreachable | Open | Blocked/unreachable | Blocked/unreachable |
| PostgreSQL (not published) | 5432 | Blocked/unreachable | Blocked/unreachable | Blocked/unreachable | Blocked/unreachable | Blocked/unreachable | Blocked/unreachable |
| Authentik HTTP | 9000 | Open | Blocked/unreachable | Blocked/unreachable | Open | Blocked/unreachable | Blocked/unreachable |
| Portainer HTTPS | 9443 | Open | Blocked/unreachable | Blocked/unreachable | Open | Blocked/unreachable | Blocked/unreachable |
| Authentik HTTPS | 9444 | Open | Blocked/unreachable | Blocked/unreachable | Open | Blocked/unreachable | Blocked/unreachable |

All 18 post-reboot TCP results matched the intended access policy. Authenticating to Authentik, logging into Portainer locally, completing a fresh OAuth login with MFA, confirming the expected permissions and checking all six monitors passed.

## Negative access tests

A temporary harmless HTTP probe was published on an unapproved IPv4 port (13001). A local server request returned the expected test text, demonstrating that the service was available. The Windows LAN connection to the published port failed and the custom DNAT DROP counter rose by five packets (260 bytes). The probe was removed and absence verified.

Created an isolated Linux network namespace with a temporary veth pair and a documentation-range IPv4 source, routing only to the local test target. This simulated a source and ingress interface outside the approved LAN. No external target or public connection was used. Before persistence, all six tested TCP ports (22, 3001, 5432, 9000, 9443 and 9444) were inaccessible. The custom DNAT DROP rule increased from five to 17 packets.

Repeated the simulation after full reboot:
- Route to the test target verified.
- All six tested ports were inaccessible.
- Custom DNAT DROP counter increased from zero to 12 packets (720 bytes).
- Temporary network namespace and veth pair were cleaned up. Five expected containers remained; no failed systemd units were reported.

The controlled probe and counters establish that the custom rule actively discarded the tested forwarded traffic, stronger evidence than a failed connection by itself. SSH and PostgreSQL reachability results are distinct host/input or unpublished-port checks. The namespace test combined an untrusted source and interface; it did not isolate source-only behavior on the physical LAN. This is not an Internet exposure scan, exhaustive firewall audit or proof of protection against a compromised local device.

## Residual risks and follow-up

- The custom loader runs after Docker starts. Continuous fail-closed enforcement during startup and failure of the loader has not been demonstrated. Resolve or verify that risk before expanding access.
- Rules are subnet/interface/port based, not device-identity based. Internal Docker-origin traffic is broadly permitted; further container-to-container and administrative least privilege remain opportunities.
- IPv6 application ingress is denied in the observed IPv4-only Docker bridge configuration; re-evaluate if native IPv6 networking, another publishing path or networking mode is introduced. SSH ULA scope depends on the current private prefix.
- Off-site exposure remains unverified. Do not treat LAN GUA denial as a test of Internet ingress. No public port forwards, public tunnel or remote overlay was added.
- Schedule SMART self-tests and verify actual alert receipt next; investigate stale IPv6 DNS records; refresh the independent encrypted recovery point with the post-patch and post-firewall state and perform a full isolated application restoration exercise.
- Continue passive hardware stability observation and containerd packaged security update monitoring. Pursue key-only SSH, restricted private Tailscale access and trusted HTTPS after the remaining recovery and access prerequisites are met. Cryptographic inventory/agility, cloud learning and defensive security exercises remain future work. Personal/family backups remain out of scope.

No raw sensitive logs, public IP addresses, private address assignments, credentials, secret files or backup contents are included in this public record.

## References

- [Docker with iptables](https://docs.docker.com/engine/network/firewall-iptables/)
- [Docker packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Ubuntu UFW framework](https://manpages.ubuntu.com/manpages/resolute/man8/ufw-framework.8.html)
- [Systemd unit dependencies](https://www.freedesktop.org/software/systemd/man/259/systemd.unit.html)
- [TP-Link TL-SG608](https://www.tp-link.com/us/home-networking/8-port-switch/tl-sg608/)
