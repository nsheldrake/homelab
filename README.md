# Home Lab | Self-Hosted Infrastructure

## Overview

This project is a personal home lab designed to develop practical skills in infrastructure management, virtualization, Linux system administration, networking, containerization, and self-hosted services.

The environment is built around a dedicated Proxmox VE server that hosts multiple virtual machines and containers, providing services for network-wide DNS filtering, smart home automation, remote access, and game server hosting.

The home lab serves as an ongoing learning environment for experimenting with technologies commonly used in enterprise environments.

## Technologies

![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=for-the-badge&logo=pihole&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)

## Hardware

### Primary Server

| Component | Specification |
|---|---|
| Model | Dell OptiPlex 5060 SFF |
| Processor | Intel Core i7-8700 |
| CPU Cores / Threads | 6 Cores / 12 Threads |
| Memory | 32 GB DDR4 2400 MHz |
| Primary Storage | 256 GB SSD |
| Secondary Storage | 500 GB HDD |
| Hypervisor | Proxmox VE |

### Additional Equipment

| Device | Purpose |
|---|---|
| Starlink Router | Primary internet gateway |
| D-Link Router | Wireless bridge to server |
| Samsung Galaxy Tab A | Dedicated monitoring and smart home dashboard |

## Infrastructure Architecture

The server uses Proxmox VE as a bare-metal hypervisor to isolate workloads and independently manage compute, memory, storage, and networking resources.

The environment consists of Linux virtual machines, lightweight LXC containers, and Docker-based applications.

![Infrastructure Architecture](diagrams/network-topology.png)

## Virtual Machines and Containers

| Name | Environment | Purpose | Status |
|---|---|---|---|
| Pi-hole | LXC Container | DNS filtering and ad blocking | Operational |
| Home Assistant | Virtual Machine | Smart home automation and monitoring | Operational |
| Ubuntu Server | Virtual Machine | General-purpose application hosting | Deployed |
| Minecraft Server | Ubuntu VM / Docker | Dedicated modded game server | Operational |

## Self-Hosted Services

### Proxmox VE

- Installed and configured a bare-metal virtualization platform.
- Provisioned and managed virtual machines and LXC containers.
- Configured SSD and HDD storage resources.
- Allocated CPU, memory, and storage resources across isolated workloads.
- Configured virtual networking and Linux bridges.

### Pi-hole

- Deployed Pi-hole within a lightweight LXC container.
- Configured DNS-based advertisement and domain filtering.
- Assigned a static IP address for consistent DNS access.
- Verified DNS resolution using command-line networking utilities.

### Tailscale

- Configured secure remote access to the home lab.
- Installed Tailscale directly on the Proxmox host.
- Established remote connectivity without requiring traditional inbound port forwarding.
- Worked within the limitations of Starlink's carrier-grade NAT environment.

### Home Assistant

- Deployed Home Assistant OS as a dedicated virtual machine.
- Integrated smart lighting, weather, calendar, and Spotify services.
- Developed a customized dashboard using YAML configurations.
- Integrated Proxmox infrastructure monitoring, including CPU, memory, storage, and service availability.
- Repurposed a Samsung tablet as a dedicated kiosk-mode control and monitoring dashboard.

### Minecraft Server

- Deployed a dedicated modded Minecraft server within an Ubuntu virtual machine.
- Configured containerized server hosting using Docker Compose.
- Implemented persistent storage for server data and configuration files.
- Managed server resources, modifications, logs, and lifecycle operations.
- Troubleshot container deployment and server configuration issues.

## Networking and Security

The home lab operates on a private local network connected through a Starlink internet gateway.

Networking and security configurations include:

- Static IPv4 addressing for infrastructure services.
- Virtual network bridges for guest connectivity.
- DNS filtering through Pi-hole.
- Encrypted remote access through Tailscale.
- Workload isolation using virtual machines and containers.
- Repurposed networking hardware for server connectivity.

## Technical Skills Demonstrated

| Category | Skills |
|---|---|
| Virtualization | Proxmox VE, KVM, LXC |
| System Administration | Linux, Ubuntu Server, SSH, CLI |
| Containerization | Docker, Docker Compose, persistent volumes |
| Networking | IPv4, DNS, DHCP, static addressing, network bridges |
| Security | Encrypted remote access, CGNAT, workload isolation |
| Infrastructure Management | Resource allocation, service deployment, storage management |
| Monitoring | CPU, memory, storage, service availability |
| Configuration Management | YAML, Linux configuration files |
| Troubleshooting | Log analysis, connectivity testing, deployment debugging |

## Troubleshooting and Lessons Learned

Throughout the development of this environment, I have gained hands-on experience troubleshooting:

- Virtual machine network connectivity.
- Static IP address configuration.
- DNS resolution and service accessibility.
- Container deployment and application configuration.
- Storage and hardware configuration.
- Cross-device dashboard compatibility.

See [Troubleshooting and Lessons Learned](docs/troubleshooting.md)
for detailed documentation.

## Future Improvements

- [ ] Deploy Vaultwarden for self-hosted password management.
- [ ] Deploy Jellyfin for centralized media hosting.
- [ ] Deploy Immich for photo and video management.
- [ ] Configure OPNsense for advanced network management.
- [ ] Implement centralized infrastructure monitoring.
- [ ] Configure automated virtual machine and application backups.
- [ ] Expand storage capacity.

## Project Status

This home lab is an ongoing personal project that will continue to evolve as I explore additional technologies, improve infrastructure reliability, and develop more practical experience.
