# Industrial Control Center

A self-hosted infrastructure management and monitoring platform
designed and deployed for a real industrial environment.

## Project Overview

The Industrial Control Center provides centralized, secure remote
access to industrial IT infrastructure, surveillance systems,
server monitoring, and network diagnostics.

The project focuses on infrastructure reliability, cybersecurity,
automation, operational visibility, and system administration.

## Application Preview

![Chatzis Control Center](screenshots/dashboard.png)

Production dashboard deployed for Chatzis industrial facilities.
Screenshot published with permission.

## Technical Documentation

- [System Architecture](docs/architecture.md)

## Core Features

- Linux server administration
- Secure remote access through private VPN networking
- Centralized web-based control panel (PWA)
- Continuous recording infrastructure for eight CCTV channels
- Automated recording retention policies
- Server and network monitoring
- Automated health checks and notifications
- Scheduled backups and integrity-check routines
- Service isolation and filesystem access controls
- Infrastructure troubleshooting and service recovery
- Technical documentation and recovery procedures

## Technology Stack

| Category | Technologies |
|---|---|
| Operating System | Ubuntu Server |
| Backend | Python |
| Frontend | HTML, CSS, JavaScript, PWA |
| Networking | Tailscale, SSH, HTTPS |
| Video Infrastructure | MediaMTX, RTSP, HLS, FFmpeg |
| Automation | Bash, systemd services and timers |
| Monitoring | Uptime Kuma, Netdata |
| Notifications | Discord |
| Backup | Restic |
| Storage | ext4, Linux filesystem ACLs |
| Version Control | Git, GitHub |

## Security

- Private VPN-based access
- Restricted service permissions
- Filesystem access controls
- Service isolation
- HTTPS communication
- Separation of application and recording services

## Reliability and Business Continuity

The infrastructure includes automated service monitoring,
recording health checks, storage capacity alerts, scheduled
backups, and documented recovery procedures.

Independent off-site backups and full disaster recovery
validation remain future improvements.

## Project Status

Deployed in a real industrial environment.

The platform is under continuous development and maintenance.
Remote desktop integration remains planned.

## Repository Purpose

This repository is a sanitized professional case study.

Production source code, credentials, private network addresses,
customer data, and surveillance recordings are intentionally
excluded for security and confidentiality.

## Author

Dimitrios Manos

IT Infrastructure | System Administration | Cybersecurity | Automation

