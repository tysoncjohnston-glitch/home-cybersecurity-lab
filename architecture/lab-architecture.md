# Lab Architecture

## Overview

This home cybersecurity lab was built to develop hands-on experience with Linux administration, containerized infrastructure, monitoring, identity and access management, MFA, reverse proxy architecture, and operational security concepts.

The environment is hosted on Ubuntu Server and uses Docker to deploy and manage services.


## Current architecture (December 2026)

```mermaid
flowchart TD
  R[Router - DHCP and local DNS] -.-> Host
  PC[Administrative client] -->|SSH via hostname| Host
  PC -->|Web access| P
  PC -->|Web access| A
  subgraph Host[Ubuntu Server]
    FW[UFW - Docker exposure review pending]
    SMART[SMART monitoring]
    subgraph Docker[Docker Engine]
      P[Portainer]
      A[Authentik server and embedded outpost]
      W[Authentik worker]
      DB[(PostgreSQL 18.7)]
      K[Uptime Kuma - six monitors]
      N[Nginx Proxy Manager - inactive]
      S[Restricted credential files]
      P -->|OAuth/OIDC| A
      A --> DB
      W --> DB
      S --> A
      S --> W
      S --> DB
      P -->|Privileged Docker socket| DockerAPI[Docker API]
    end
  end
```

Redis is retired. Authentik worker has no Docker socket mount. PostgreSQL has no published host port. The original architecture image remains a historical reference. This is a logical diagram, not a verified network segmentation or firewall policy.

# Core Infrastructure

## Host System

- Ubuntu Server
- SSH enabled for remote administration
- UFW firewall enabled
- Docker installed for containerized application management
- SMART monitoring enabled; extended drive self-test passed
- NetworkManager is the sole manager of physical interfaces; conflicting networkd configuration masked
- IPv4 DHCP and automatic IPv6 retained; temporary IPv6 addresses disabled on server
- Router-provided local DNS used for service access; stale AAAA records remain an unresolved limitation
- Docker firewall hardening and trusted HTTPS pending

See [network remediation report](../maintenance/2026-12-14-network-remediation.md). On December 25 a controlled reboot changed the IPv4 DHCP address; SSH, all six monitors and application/OAuth access continued to work via hostname without application reconfiguration. The active kernel is 7.0.0-56-generic, Portainer is 2.45.6 LTS and Authentik is 2026.11.1. See [validation report](../maintenance/2026-12-25-backup-and-security-patching.md).


# Containerized Services

## Portainer

Purpose:
- Docker container management
- Administrative visibility into running services
- Container lifecycle management

Security Features:
- Integrated with Authentik using OAuth/OIDC
- MFA protected through Authentik
- Local admin retained as break-glass access


## Uptime Kuma

Purpose:
- Infrastructure and service monitoring
- Health checks for internal services
- Visibility into uptime and availability

Monitoring Examples:
- Internet connectivity
- Internal services
- Authentik, Portainer, Ubuntu Server, router and Uptime Kuma itself


## Authentik

Purpose:
- Centralized identity and access management
- MFA enforcement
- OAuth/OIDC identity provider

Implemented Features:
- TOTP MFA
- OAuth integration with Portainer
- User and group management


## Nginx Proxy Manager

Purpose:
- Reverse proxy management
- Internal service routing
- Simplified access to internal applications

Historical usage:
- Reverse proxying Uptime Kuma to explore centralized authentication.
- Now inactive; image and persistent volumes retained.


# Security Concepts Practiced

- MFA
- OAuth/OIDC
- IAM
- Authentication vs authorization
- Reverse proxy architecture
- Containerized infrastructure
- Patch/update management
- Service monitoring
- Operational troubleshooting
- Break-glass administrative access


# Operational Goals

This lab is intended to provide practical operational cybersecurity experience through hands-on implementation, troubleshooting, monitoring, and administration of enterprise-relevant security concepts and infrastructure.
