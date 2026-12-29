# Homelab Infrastructure

This repo documents my homelab: the services I run, how they are set up, and what I learn along the way. I built it to get hands-on experience with system administration, networking, virtualization, and security.

## What I'm Running

| Area | Tools |
| --- | --- |
| Virtualization | Proxmox VE |
| Servers | Windows Server with an Active Directory domain controller, Ubuntu Server |
| Containers | Docker and Docker Compose, managed with Dockhand |
| Monitoring | Beszel for server metrics, Uptime Kuma for uptime, Dozzle for container logs |
| Security | Wazuh |
| Network | Pi-hole for DNS filtering, NetBox for network documentation |
| Remote access | Tailscale, RustDesk |
| Backups | Borg and rclone to Backblaze B2, used for Nextcloud |
| Other services | Homepage dashboard, SearXNG private search, Jellyfin |

## Setup

Everything runs on Proxmox, with separate VMs for Windows Server, Linux services, and security tools. The Ubuntu VM runs most of the Docker containers.

Wazuh has its own VM so it can be managed, troubleshot, and backed up separately.

## Documentation

- [Wazuh setup](docs/wazuh.md): VM specs, installation, troubleshooting, and progress

I'll add notes on the other parts of the lab as I write them up.

## What I'm Working On

- Adding Windows and Linux agents to Wazuh and testing its alerts
- Separating the network with VLANs, a managed switch, and firewall rules
- Centralized logging
- Automating setup with Ansible
