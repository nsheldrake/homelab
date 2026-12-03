# Troubleshooting and Lessons Learned

## Overview

Throughout the development of my home lab, I encountered various
hardware, networking, virtualization, and application deployment
issues. Troubleshooting these issues helped me develop practical
problem-solving skills and a stronger understanding of infrastructure
management and system administration.

## Troubleshooting Summary

| Problem | Investigation / Skills |
| --- | --- |
| Home Assistant installation failing | IPv6 connectivity and network diagnostics |
| Static IP connectivity issues | Netplan, IPv4 addressing and conflict investigation |
| Minecraft server deployment issues | Docker logs and container configuration |
| Pi-hole DNS configuration | DNS resolution testing using `nslookup` |
| Starlink CGNAT limitations | Alternative remote-access solutions using Tailscale |
| Proxmox hardware upgrades | RAM, storage and hardware troubleshooting |
| Tablet dashboard compatibility | YAML configuration and kiosk mode |

## Troubleshooting Approach

When investigating technical issues, I follow a structured approach:

1. Identify the problem and affected services.
2. Review system logs and configuration files.
3. Investigate potential causes using diagnostic tools.
4. Research potential solutions and relevant documentation.
5. Implement configuration changes.
6. Test functionality and verify the results.
7. Document findings for future reference.

## Tools and Commands

| Tool / Command | Purpose |
| --- | --- |
| `ping` | Test network connectivity and latency |
| `ip addr` | Inspect network interfaces and IP addresses |
| `ip route` | Inspect network routing configuration |
| `nslookup` | Verify DNS resolution |
| `netplan try` | Safely test network configuration changes |
| `netplan apply` | Apply network configuration changes |
| `docker compose logs` | Investigate container and application errors |
| `docker compose ps` | Inspect container status |
| `tailscale status` | Verify Tailscale device connectivity |
| Proxmox Web Interface | Monitor resources and manage virtual machines |

## Lessons Learned

- The importance of consistent IP addressing for self-hosted services.
- How DNS, network interfaces, and virtual network bridges interact.
- How to diagnose application issues using system and container logs.
- How to establish secure remote access behind carrier-grade NAT.
- The importance of proper hardware compatibility and resource allocation.
- How to adapt application configurations for different devices.
- The importance of testing configuration changes before implementing them permanently.
- The value of maintaining technical documentation for future troubleshooting.

## Conclusion

Building and maintaining this home lab has strengthened my ability
to independently investigate technical problems, research solutions,
and implement infrastructure improvements in a practical environment.

This document will continue to be updated as the home lab expands
and new technical challenges are encountered.