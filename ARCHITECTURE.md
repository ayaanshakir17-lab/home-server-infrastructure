# System Architecture

## Overview Diagram

```
┌────────────────────────────────────────────────────────────┐
│              Internet / Remote Access                       │
└────────────────────┬───────────────────────────────────────┘
                     │
                Tailscale VPN
                (Zero-trust network)
                     │
        ┌────────────┴────────────┐
        │                         │
   Local Network              Remote Access
   (192.168.xx.xxx)           (Tailscale IP)
        │                         │
   ┌────▼──────────────────────────▼────────┐
   │   Ubuntu 22.04 Server (16GB RAM)        │
   │   Spare Laptop                          │
   └────┬───────────────────────────────┬───┘
        │                               │
   ┌────▼──────────────────┐   ┌───────▼──────────────┐
   │  CasaOS Management    │   │  Data Storage        │
   │  Dashboard            │   │  ──────────────────  │
   └────┬──────────────────┘   │  /mnt/immich-data    │
        │                      │  /mnt/samba-shares   │
   ┌────▼──────────────────────────────┐  /mnt/backups   │
   │   Docker Containers               │                 │
   │  ─────────────────────────────    │  System configs │
   │   · Immich (photo management)     │  SSH, Samba     │
   │   · Samba (file sharing)          │                 │
   │   · Tailscale (VPN)               │  Logs           │
   │   · (others running via CasaOS)   │                 │
   └────┬───────────────────────────────┘  (Docker vols) │
        │                                                  │
   ┌────▼──────────────────────────────────────────────┐
   │      Docker Network Bridge                        │
   │    (service-to-service communication)             │
   └───────────────────────────────────────────────────┘
```

## Hardware & Environment

**Device:** Spare Ubuntu laptop  
**OS:** Ubuntu 22.04 LTS  
**RAM:** 16GB  
**Storage:** [Your drive size - customizable]  
**Network:** Ethernet connection (recommended)  
**Management Tool:** CasaOS (dashboard for Docker services)

## Services & Their Roles

### Immich (Self-Hosted Photo Management)
- **Type:** Docker container
- **Port:** 2283 (HTTP)
- **Data Location:** `/mnt/immich-data/` (mounted volume)
- **Purpose:** 
  - Self-hosted photo backup & sync
  - Replaces Google Photos, iCloud Photos
  - Accessible via web UI + mobile app
- **Integration Points:**
  - Stores images in persistent volume
  - Accessible locally on LAN
  - Accessible remotely via Tailscale
- **Dependencies:** Docker, network connectivity

### Samba (Network File Sharing / NAS)
- **Type:** Docker container (or native systemd service)
- **Port:** 445 (SMB/CIFS protocol)
- **Data Location:** `/mnt/samba-shares/` (mounted volume)
- **Purpose:**
  - Network file sharing (Windows/Mac/Linux compatible)
  - Acts as NAS for centralized file storage
  - User-based access control
- **Shares:**
  - `/photos` — Shared photo library
  - `/documents` — Documents folder
  - `/backups` — Backup storage location
- **Access Points:**
  - Windows: `\\192.168.xx.xxx\sharename`
  - Mac/Linux: `smb://192.168.xx.xxx/sharename`
  - Via Tailscale: `smb://[tailscale-ip]/sharename`

### Tailscale (Secure Remote VPN Access)
- **Type:** VPN client (can be Docker container or host daemon)
- **Purpose:**
  - Secure, zero-trust network access from anywhere
  - No port forwarding needed (NAT traversal)
  - End-to-end encrypted connections
- **Auth:** OAuth via Tailscale account
- **Tailscale IP:** Dynamic (obtain via `tailscale ip -4`)
- **Key Feature:** All remote access tunneled securely through Tailscale network

### CasaOS (Management Dashboard)
- **Type:** Web-based management interface
- **Purpose:**
  - Visual management of Docker containers
  - Install/update/remove services easily
  - System monitoring dashboard
  - Easy service deployment
- **Access:** `http://localhost:21114` (on local network)
- **Role:** Management layer — doesn't run services itself, just provides UI

## Network Topology

### Access Matrix

| Service | Local Access | Remote Access | Protocol | Port |
|---------|--------------|---------------|----------|------|
| Immich | ✅ LAN IP:2283 | ✅ Tailscale IP:2283 | HTTP | 2283 |
| Samba | ✅ LAN IP:445 | ✅ Tailscale IP:445 | SMB/445 | 445 |
| SSH | ✅ LAN IP:22 | ✅ Tailscale IP:22 | SSH | 22 |
| CasaOS | ✅ localhost:21114 | ⚠️ Not exposed remotely | HTTP | 21114 |

### Data Flow Diagram

```
LOCAL NETWORK ACCESS:
┌──────────────────┐
│  Client on LAN   │
│ (192.168.0.x)    │
└────────┬─────────┘
         │
         └──────→ Immich (2283) ──→ /mnt/immich-data
         │
         └──────→ Samba (445) ────→ /mnt/samba-shares
         │
         └──────→ SSH (22) ────────→ System shell

REMOTE ACCESS (via Tailscale):
┌──────────────────┐
│  Remote Client   │
│  (Outside LAN)   │
└────────┬─────────┘
         │
         └──→ [Tailscale VPN] ──→ Server (Tailscale IP)
         │
         └──────→ Immich (2283) ──→ /mnt/immich-data
         │
         └──────→ Samba (445) ────→ /mnt/samba-shares
         │
         └──────→ SSH (22) ────────→ System shell

INTERNAL DOCKER NETWORK:
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Immich    │────→│   Samba     │────→│  Tailscale  │
│  Container  │     │  Container  │     │  Container  │
└─────────────┘     └─────────────┘     └─────────────┘
     │                    │                    │
     └────────────────────┴────────────────────┘
              Docker Bridge Network
                 (all inter-service
              communication happens here)
```

## Storage Architecture

### Directory Structure

```
Host Filesystem
│
├── /mnt/
│   ├── immich-data/                 (Immich container volume)
│   │   ├── upload/                  (Uploaded photos)
│   │   ├── library/                 (Organized library)
│   │   └── database/                (Metadata DB)
│   │
│   ├── samba-shares/                (Samba container volume)
│   │   ├── photos/                  (Shared photos)
│   │   ├── documents/               (Shared documents)
│   │   └── backups/                 (Backup destination)
│   │
│   └── docker-volumes/              (Other Docker data)
│       └── volumes/
│
├── /var/lib/docker/                 (Docker's own storage)
│   └── volumes/                     (Anonymous volumes)
│
├── /etc/
│   ├── samba/                       (Samba config - native)
│   │   └── smb.conf
│   │
│   └── ssh/                         (SSH config)
│       └── sshd_config
│
└── /home/[user]/
    └── Documents/
        └── home-server-infrastructure/  (This repo)
```

**Data Persistence:** All important data stored in `/mnt/` directories — these are:
- Regular filesystem (not Docker anonymous volumes)
- Easy to back up
- Survive container restarts
- Accessible directly from host

## Security Architecture

### SSH Hardening
- **Authentication:** Key-based only (no password logins)
- **Non-standard port:** Configured in `sshd_config`
- **Rate limiting:** `fail2ban` blocks repeated failed attempts
- **User isolation:** Restricted shell for file-sharing users
- **Config:** See `configs/ssh/sshd_config.example`

### Firewall (ufw)
```bash
# Samba only accessible on local LAN
ufw allow from 192.168.0.0/24 to any port 445

# Immich exposed for web access (change as needed)
ufw allow 2283/tcp

# SSH on standard port (or custom port in production)
ufw allow 22/tcp

# Block everything else
ufw default deny incoming
ufw default allow outgoing
```

### Container Security
- **Isolation:** Each service in isolated Docker container
- **User namespaces:** Containers run as non-root (where possible)
- **Read-only mounts:** Where applicable
- **Resource limits:** CPU/memory per container
- **Network isolation:** Services on internal Docker bridge by default

### Tailscale Security
- **Zero-trust model:** No port forwarding exposed to internet
- **OAuth authentication:** Login via Tailscale account
- **Encrypted tunnel:** All traffic encrypted end-to-end
- **No direct internet exposure:** Remote access only through Tailscale

## Performance Considerations

### CPU Usage
- **Immich:** Minimal (photo serving & syncing)
- **Samba:** Moderate (file I/O intensive)
- **Tailscale:** Minimal (VPN overhead)
- **CasaOS:** Minimal (just a dashboard)
- **Overall:** Single-core sufficient; multi-core helpful for concurrent users

### Memory Usage
- **Total:** 16GB RAM available
- **Docker overhead:** ~500MB
- **Per container:** Highly variable
  - Immich: 256-512MB
  - Samba: 64-128MB
  - Tailscale: 32-64MB
- **System:** Plenty of headroom for multiple services

### Disk I/O
- **Bottleneck:** Samba file sharing (SMB is I/O-heavy)
- **Optimization:** SSD > HDD
- **Monitoring:** Watch with `iotop -o`
- **Network:** Ethernet > WiFi for file sharing

### Storage Capacity
- **Immich:** ~1GB per 1000 photos (depends on resolution)
- **Samba:** Varies (plan for growth)
- **System:** 50GB minimum; 100GB+ recommended
- **Backups:** Plan for 1.5x total data size

## Network Topology Details

### Local Network (LAN)
```
Server IP: 192.168.xx.xxx
Subnet: 192.168.xx.0/24
Gateway: 192.168.xx.1 (your router)
DNS: [Router DNS or custom]
```

### Tailscale Network
```
Tailscale IP: [Auto-assigned by Tailscale]
Network: 100.64.0.0/10 (Tailscale's private range)
Auth: Tailscale OAuth account
Routing: Automatic (managed by Tailscale)
```

## Scalability Notes

### Current Capacity
- Suitable for 1-3 household users
- Samba: ~5 concurrent users comfortably
- Immich: Responsive with libraries up to 50,000 photos
- Tailscale: Zero performance impact

### Expansion Points
- Add more Docker containers (via CasaOS)
- Add more Samba shares
- Increase storage (external USB drive, NAS)
- Add Prometheus monitoring (future enhancement)
- Deploy Ansible for IaC

### When You'd Need More
- >10 concurrent users → upgrade to dedicated server
- >500,000 photos → consider Nextcloud + dedicated DB
- Complex workflows → add CI/CD, monitoring, logging
- Multi-site setup → add more Tailscale nodes

## Disaster Recovery

### Backup Strategy
- **Daily:** Incremental backups via `backup.sh`
- **Destination:** External USB drive (`/mnt/backups/`)
- **Data covered:** `/mnt/immich-data`, `/mnt/samba-shares`
- **Restore:** Manual restore from backup location
- **RTO:** Minutes (from external drive)
- **RPO:** Daily (last backup)

See [docs/BACKUP_STRATEGY.md](../docs/BACKUP_STRATEGY.md) for details.

### Failure Scenarios
| Failure | Impact | Recovery |
|---------|--------|----------|
| Service crash | Service down, data safe | Restart container (automatic) |
| Container exits | Service down | Restart container, check logs |
| Disk full | Services may fail | Clean up old data, add storage |
| Network down | Can't access remotely | Local access still works, wait for network |
| Hardware failure | All services down | Restore from backup to new hardware |

## Monitoring & Observability

### Current Monitoring
- Manual health checks via `./scripts/health-check.sh`
- Docker logs: `docker logs <container>`
- System logs: `journalctl`, `/var/log/`
- CasaOS dashboard (basic metrics)

### Future Enhancements
- Prometheus + Grafana for metrics & dashboards
- Alert system for service failures
- Automated health checks with notifications
- Centralized logging (ELK stack)

---

**Last Updated:** June 2026  
**Next Review:** When adding new services or expanding infrastructure
