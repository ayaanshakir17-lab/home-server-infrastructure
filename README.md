# Home Server Infrastructure

A self-hosted infrastructure project running on Ubuntu 22.04 LTS, showcasing core sysadmin and DevOps practices: containerization, networking, security, and automation. Built and maintained on a spare laptop as both functional personal infrastructure and a portfolio demonstration.

## Overview

This is a real, operational home server built and maintained on Ubuntu 22.04 LTS with 16GBs of RAM. It serves as both a functional personal infrastructure and a portfolio demonstration of Linux system administration, Docker, and infrastructure-as-code principles.

**Status:** Active & Maintained  
**Last Updated:** June 2026

### What Runs Here

- **Immich** — Self-hosted photo management & backup
- **Samba** — Network file sharing (NAS functionality)
- **Tailscale** — Secure remote access via VPN
- **CasaOS** — Home server management dashboard
- **Docker** — Containerization & service isolation

### Stack

| Component | Purpose |
|-----------|---------|
| **OS** | Ubuntu 22.04 LTS |
| **Hardware** | Dell Inspiron 3585, 16GB RAM, AMD Ryzen 3 2200U with Radeon Vega Mobile Gfx |
| **Container Runtime** | Docker + Docker Compose |
| **Networking** | Tailscale VPN, Samba SMB, SSH |
| **Management** | CasaOS (dashboard) |
| **Security** | SSH hardening, ufw firewall, key-based auth |
| **Automation** | Bash scripts for health checks & backups |

## Quick Start

### Prerequisites
- Ubuntu 22.04 LTS
- Docker & Docker Compose installed
- SSH access enabled
- Tailscale account (for remote access)

### Initial Setup

```bash
# Clone the repo
git clone https://github.com/ayaanshakir17-lab/home-server-infrastructure.git
cd home-server-infrastructure

# Copy environment template
cp docker/.env.example docker/.env

# Edit with your settings
nano docker/.env

# Start services
docker-compose -f docker/docker-compose.yml up -d

# Verify services are running
docker ps

# Run health check
./scripts/health-check.sh
```

**For detailed setup instructions, see [SETUP.md](./SETUP.md)**

## Documentation

- **[ARCHITECTURE.md](./ARCHITECTURE.md)** — System design, network topology, service interactions
- **[SETUP.md](./SETUP.md)** — Step-by-step deployment & configuration guide
- **[TROUBLESHOOTING.md](./TROUBLESHOOTING.md)** — Common issues, solutions, & lessons learned
- **[docs/SECURITY.md](./docs/SECURITY.md)** — Security hardening & best practices
- **[docs/BACKUP_STRATEGY.md](./docs/BACKUP_STRATEGY.md)** — Data protection & recovery procedures
- **[scripts/README.md](./scripts/README.md)** — Automation scripts documentation

## Configuration

### Environment Variables

All sensitive configuration is templated. Never commit secrets:

```bash
# Copy and edit the template
cp docker/.env.example docker/.env
nano docker/.env
```

**Required variables in `.env`:**
```env
IMMICH_API_URL=http://immich:3001
IMMICH_PORT=2283
IMMICH_DB_PASSWORD=your_secure_password

SAMBA_SHARES_PATH=/mnt/samba-shares
SAMBA_USER=shareuser
SAMBA_PASSWORD=your_secure_password

TAILSCALE_AUTH_KEY=tskey-xxxxx
```

### Config Templates

Copy example configs (never commit actual configs):
```bash
cp configs/samba/smb.conf.example configs/samba/smb.conf
cp configs/ssh/sshd_config.example configs/ssh/sshd_config
```

Then edit with your values.

## Project Structure

```
home-server-infrastructure/
├── README.md              ← Overview (you are here)
├── ARCHITECTURE.md        ← System design & topology
├── SETUP.md              ← Deployment guide
├── TROUBLESHOOTING.md    ← Issues, solutions & lessons
├── LICENSE               ← MIT
│
├── docs/
│   ├── SECURITY.md       ← Hardening & security practices
│   ├── BACKUP_STRATEGY.md ← Data protection
│   └── MAINTENANCE.md    ← Regular upkeep tasks
│
├── scripts/
│   ├── backup.sh         ← Automated backups
│   ├── health-check.sh   ← Service health monitoring
│   └── README.md         ← Scripts documentation
│
├── docker/
│   ├── docker-compose.yml ← Main compose config
│   ├── .env.example      ← Environment template
│   └── README.md         ← Docker notes
│
├── configs/
│   ├── samba/
│   │   ├── smb.conf.example
│   │   └── README.md
│   ├── ssh/
│   │   ├── sshd_config.example
│   │   └── README.md
│   └── tailscale/
│       └── README.md
│
└── .gitignore            ← Don't commit secrets
```

## Key Learnings & Demonstrations

This project showcases:

### 1. Linux System Administration
- User & permission management
- Firewall configuration with `ufw`
- SSH hardening & key-based authentication
- `systemd` service management
- File sharing with Samba (SMB protocol)
- Network configuration & troubleshooting

### 2. Containerization & Docker
- Multi-container orchestration with Docker Compose
- Service isolation & inter-container networking
- Volume management for data persistence
- Environment-based configuration
- Container health monitoring
- CasaOS management integration

### 3. Networking & VPN
- Tailscale setup for zero-trust remote access
- Local network topology (LAN access)
- Port forwarding & firewall rules
- DNS & network diagnostics
- SMB/CIFS protocol for file sharing

### 4. Automation & Scripting
- Bash scripts for service health checks
- Automated backup routines
- Error handling & logging
- Cron job scheduling

### 5. Documentation & Troubleshooting
- Clear deployment procedures
- Issue tracking & resolution (lessons learned)
- Best practices for system maintainability
- Network troubleshooting methodology

### 6. Security Hardening
- SSH key-based authentication (no passwords)
- Firewall configuration & rule management
- Service isolation via Docker
- Regular monitoring via health checks
- Secrets management (environment variables, not in code)
- VPN for remote access security

## Security Notes

This server implements several hardening practices:

- ✅ **SSH:** Key-based authentication only, no password login
- ✅ **Firewall:** `ufw` rules limiting exposure
- ✅ **Services:** Isolated via Docker containers
- ✅ **Secrets:** Environment variables, never committed to repo
- ✅ **Monitoring:** Regular health checks via scripts
- ✅ **Remote Access:** Encrypted via Tailscale VPN

**For detailed security practices, see [docs/SECURITY.md](./docs/SECURITY.md)**

## Accessing Your Services

### Local Network Access (LAN)
```
Immich:    http://192.168.xx.xxx:2283
Samba:     smb://192.168.xx.xxx/sharename (from file manager)
SSH:       ssh user@192.168.xx.xxx
```

### Remote Access (via Tailscale VPN)
```
Immich:    http://[tailscale-ip]:2283
Samba:     smb://[tailscale-ip]/sharename
SSH:       ssh user@[tailscale-ip]
```

Get your Tailscale IP:
```bash
docker exec tailscale tailscale ip -4
```

## Future Enhancements

- [ ] Prometheus + Grafana monitoring stack
- [ ] Automated backups with verification
- [ ] Ansible playbooks for infrastructure-as-code
- [ ] Additional services (reverse proxy, VPN gateway)
- [ ] CI/CD pipeline for deployments
- [ ] Health alerts via email/Slack

## Common Tasks

### Check service status
```bash
docker ps
./scripts/health-check.sh
```

### View logs
```bash
docker-compose logs -f immich
docker-compose logs -f samba
journalctl -u docker -f
```

### Restart a service
```bash
docker-compose restart immich
```

### Back up data
```bash
./scripts/backup.sh
```

See [SETUP.md](./SETUP.md) and [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) for more.

## License

MIT License — See [LICENSE](./LICENSE) file for details.

## Contact & Portfolio

**Ayaan Shakir**
- **Email:** ayaanshakir17@hotmail.com
- **Phone:** +923045165356
- **Location:** Islamabad, Pakistan
- **LinkedIn:** https://www.linkedin.com/in/muhammad-ayaan-shakir-609927295/
- **GitHub:** github.com/ayaanshakir17-lab

---

**This project represents real-world sysadmin and DevOps practices.**  
**Built while pursuing LFCS certification and transitioning into Linux infrastructure roles.**

*Questions or suggestions? Feel free to reach out!*
