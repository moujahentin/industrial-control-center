# System Architecture

## Infrastructure Overview

Self-hosted Linux infrastructure deployed in a real industrial environment.

```mermaid
flowchart TD
    USER[Authorized Users]
    VPN[Private Tailscale Network]
    HTTPS[HTTPS Access]
    SERVER[Ubuntu Server]
    PWA[Control Center PWA]
    API[Python Backend API]
    DVR[Industrial CCTV DVR]
    MEDIA[MediaMTX]
    STORAGE[Recording Storage]
    BACKUP[Restic Backup]
    SYSTEMD[systemd Automation]
    NETDATA[Netdata]
    KUMA[External Uptime Kuma]
    ALERTS[Discord Notifications]

    USER --> VPN
    VPN --> HTTPS
    HTTPS --> SERVER
    SERVER --> PWA
    PWA --> API
    DVR -->|RTSP| MEDIA
    MEDIA -->|HLS| PWA
    MEDIA --> STORAGE
    API --> STORAGE
    SERVER --> SYSTEMD
    SERVER --> NETDATA
    SYSTEMD --> BACKUP
    SYSTEMD --> API
    KUMA -->|Health Checks| SERVER
    KUMA --> ALERTS
```

## Architecture Principles

- Private VPN-based access.
- Separation of application and recording services.
- Least-privilege service execution.
- Automated infrastructure health checks.
- Independent monitoring node.
- Documented recovery procedures.
- Scheduled backups and integrity-check routines.

## Known Limitations

- Backups reside on the same physical storage device.
- Independent off-site backups remain a future improvement.
- Full disaster recovery validation is pending.
- Remote desktop integration is planned.

## Confidentiality

Production addresses, credentials, hostnames and customer-specific
information are intentionally omitted.
