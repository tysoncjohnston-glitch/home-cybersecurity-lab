# Nginx Proxy Manager

## Purpose

Nginx Proxy Manager was deployed to provide reverse proxy functionality and simplified access to internal services within the lab environment.

It enables centralized routing of requests to internal applications while supporting future authentication and security integrations.


# Historical Usage and Current Status

The original reverse proxy exercise used Uptime Kuma because it lacked the native identity integration needed at the time, unlike Portainer. Internal hostname routing and centralized authentication were explored.

In December 2026, Nginx Proxy Manager was upgraded from 2.14.0 to 2.17.1. Obsolete mappings and the corresponding Authentik proxy integration were removed. The stack is inactive, with its image and data volumes retained for future learning.

# Security and Infrastructure Concepts

The deployment provided hands-on experience with:
- Reverse proxy architecture
- Internal service routing
- HTTP forwarding
- Application exposure management
- Proxy trust relationships
- Infrastructure segmentation concepts


# Key Lessons Learned

- How reverse proxies route traffic to internal services
- Relationship between reverse proxies and authentication workflows
- Importance of trusted proxy configuration
- Troubleshooting proxy-related service failures
- Operational role of reverse proxies in centralized authentication architectures
