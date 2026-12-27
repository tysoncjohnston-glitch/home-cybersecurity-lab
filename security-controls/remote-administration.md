# Remote Administration

## Purpose

Remote administration capabilities were implemented to securely manage the lab environment without requiring direct physical interaction with the server.

SSH was configured to support remote Linux administration and operational management.


# Implemented Controls

Current remote administration functionality includes:
- SSH remote access
- Password protected authentication
- Remote container administration
- Remote service troubleshooting
- Remote update management
- Remote monitoring validation

The environment was tested to confirm SSH accessibility after system reboot and service persistence validation. On December 26, unrestricted IPv4 and IPv6 SSH access rules were replaced with rules scoped to the wired interface, local IPv4 subnet and private IPv6 ULA subnet. A fresh LAN SSH login succeeded, and post-reboot LAN tests confirmed local IPv4/ULA access and denial via the global IPv6 address. A simulated untrusted source/interface could not connect. See [network firewall](network-firewall.md). Password-based SSH remains in use; key-only authentication is future work.


# Security Concepts Practiced

- Secure remote administration
- Linux administration
- SSH access management
- Operational troubleshooting
- Service persistence validation
- Remote infrastructure management
- Administrative access control


# Key Lessons Learned

- SSH enables secure remote Linux administration
- Remote administration improves operational flexibility
- Service persistence should be validated after reboot
- Administrative access should be controlled and monitored
- Secure remote access is a foundational operational security capability

## Future private off-site administration

Current SSH access is LAN-scoped by firewall rule; public exposure has not been independently tested. Hostname-based SSH survived the December 25 DHCP address change. Docker firewall validation was completed on December 26 for the current LAN policy, but uninterrupted startup enforcement and off-site reachability remain unverified. Evaluate a private overlay such as Tailscale after host stability, supported patching, verified independent post-change recovery, SSH hardening and remaining firewall/remote-access prerequisites. Start with only the authorized personal laptop and server, identity MFA, device approval, least-privilege access to SSH, and key-only SSH after confirming local recovery. Private administrative web access may be evaluated later; no public port forwarding or public application exposure via Tailscale Funnel is planned. This is a roadmap, not an implemented control.
