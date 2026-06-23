# Setup & Deployment Guide

Complete step-by-step instructions to deploy and configure your home server infrastructure.

## Prerequisites Checklist

Before starting, verify you have:

- [ ] Ubuntu 22.04 LTS running on spare laptop
- [ ] 16GB RAM available
- [ ] ~100GB free disk space
- [ ] Ethernet connection to local network
- [ ] SSH access enabled on the server
- [ ] Internet connection for package downloads
- [ ] Admin/sudo access on the server

## Step 1: Update System & Install Docker

### 1.1 Update Package Manager

```bash
sudo apt update
sudo apt upgrade -y
```

This ensures you have the latest security patches and software.

### 1.2 Install Docker

```bash
# Download and run official Docker installation script
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Verify installation
docker --version
```

Expected output:
```
Docker version 24.x.x, build xxxxx
```

### 1.3 Install Docker Compose

Docker Compose is usually installed with Docker, but verify:

```bash
docker-compose --version
```

Expected output:
```
Docker Compose version 2.x.x, build xxxxx
```

### 1.4 Add Your User to Docker Group

This allows you to run `docker` commands without `sudo`:

```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Apply group membership immediately
newgrp docker

# Verify (should list docker group)
groups $USER
```

⚠️ **Security Note:** Users in the docker group can run containers with root privileges. Only add trusted users.

## Step 2: Clone the Repository

### 2.1 Choose Installation Location

```bash
# Navigate to your home directory
cd $HOME

# Or create a specific folder
mkdir -p /home/$USER/infrastructure
cd /home/$USER/infrastructure
```

### 2.2 Clone the Repo

```bash
git clone https://github.com/ayaanshakir17-lab/home-server-infrastructure.git
cd home-server-infrastructure
```

### 2.3 Verify Structure

```bash
# List contents
ls -la

# You should see:
# - README.md
# - ARCHITECTURE.md
# - SETUP.md (this file)
# - TROUBLESHOOTING.md
# - docker/
# - scripts/
# - configs/
# - .gitignore
```

## Step 3: Create Data Directories

All persistent data lives in `/mnt/` directories. Create them now:

```bash
# Create directories for each service
sudo mkdir -p /mnt/immich-data
sudo mkdir -p /mnt/samba-shares/{photos,documents,backups}
sudo mkdir -p /mnt/docker-volumes

# Set ownership to your user
sudo chown -R $USER:$USER /mnt/immich-data
sudo chown -R $USER:$USER /mnt/samba-shares

# Verify
ls -la /mnt/
```

Expected output:
```
drwxr-xr-x  ... immich-data
drwxr-xr-x  ... samba-shares
```

## Step 4: Configure Environment Variables

All service configuration happens in the `.env` file. **Never commit this file to Git.**

### 4.1 Copy the Template

```bash
# Navigate to docker directory
cd docker/

# Copy the template
cp .env.example .env

# Verify it exists
ls -la .env*
```

### 4.2 Edit Environment Variables

```bash
# Open in your text editor
nano .env
```

### 4.3 Set Required Variables

Edit the following variables (use strong passwords):

```env
# Immich Configuration
IMMICH_API_URL=http://immich:3001
IMMICH_PORT=2283
IMMICH_DB_PASSWORD=choose_a_strong_password_here

# Samba Configuration
SAMBA_SHARES_PATH=/mnt/samba-shares
SAMBA_USER=shareuser
SAMBA_PASSWORD=choose_a_strong_password_here

# Tailscale Configuration
TAILSCALE_AUTH_KEY=tskey-xxxxxxxxxxxxxx  # Get from https://login.tailscale.com/admin/settings/keys
```

### 4.4 Save and Verify

```bash
# Save: Ctrl+O, Enter, Ctrl+X (in nano)

# Verify (should not show any secrets)
cat .env | head -5
```

### 4.5 Get Your Tailscale Auth Key

1. Go to https://login.tailscale.com/admin/settings/keys
2. Click "Create auth key..."
3. Enable "Ephemeral" (optional, auto-removes unused nodes)
4. Copy the key: `tskey-xxxxx...`
5. Paste into `.env` as `TAILSCALE_AUTH_KEY`

## Step 5: Deploy Services

### 5.1 Start All Containers

```bash
# Navigate back to repo root
cd ..

# Start services in background
docker-compose -f docker/docker-compose.yml up -d

# Verify containers are running
docker ps
```

Expected output:
```
CONTAINER ID   IMAGE                    STATUS
xxxxxxxx       ghcr.io/immich-app/...  Up 2 minutes
xxxxxxxx       dperson/samba:latest     Up 2 minutes
xxxxxxxx       tailscale/tailscale:...  Up 2 minutes
```

### 5.2 Watch Startup Logs

```bash
# View logs as services start
docker-compose -f docker/docker-compose.yml logs -f

# Press Ctrl+C to exit
```

Look for messages like:
```
immich    | INFO: Server started successfully
samba     | Starting Samba...
tailscale | Logged in
```

### 5.3 Wait for Services to Initialize

Services take 30-60 seconds to fully start. Wait for:

```bash
# Check if all services are running
./scripts/health-check.sh
```

(We'll create this script in the next step.)

## Step 6: Set Up Automation Scripts

Your scripts enable health monitoring and backups. Make them executable:

### 6.1 Make Scripts Executable

```bash
# Grant execute permission
chmod +x scripts/*.sh

# Verify
ls -la scripts/
```

You should see `x` permissions:
```
-rwxr-xr-x  scripts/health-check.sh
-rwxr-xr-x  scripts/backup.sh
```

### 6.2 Test Health Check Script

```bash
# Run the health check
./scripts/health-check.sh
```

Expected output:
```
✓ Immich is running
✓ Samba is running
✓ Tailscale is running
✓ All services operational
```

### 6.3 Test Backup Script

```bash
# Run a test backup
./scripts/backup.sh
```

Expected output:
```
Starting backup...
Backing up Immich data...
Backing up Samba shares...
Backup completed at /mnt/backups/...
```

## Step 7: Verify Services Locally

Now that services are running, test them:

### 7.1 Test Immich (Web Interface)

```bash
# From the server, test locally
curl http://localhost:2283

# Or from another machine on your LAN
# Open browser: http://192.168.xx.xxx:2283
```

You should see Immich web interface loading.

### 7.2 Test Samba (File Sharing)

```bash
# Test locally from server
smbclient -L localhost -U shareuser%password

# Or from another machine on LAN
# Windows: \\192.168.xx.xxx\photos
# Mac/Linux: smb://192.168.xx.xxx/photos
```

You should see shares listed.

### 7.3 Test SSH

```bash
# From another machine on your LAN
ssh user@192.168.xx.xxx

# If it works, you'll get a shell prompt
```

## Step 8: Set Up Tailscale (Remote Access)

Tailscale allows secure remote access without port forwarding.

### 8.1 Authenticate Tailscale Container

```bash
# Log in with your Tailscale account
docker exec tailscale tailscale login

# This returns a URL - open it in your browser
# Log in with your Tailscale account
# Authorize the device
```

### 8.2 Get Your Tailscale IP

```bash
# Once authenticated, get your IP
docker exec tailscale tailscale ip -4

# Example output:
# 100.64.xx.xxx
```

Save this IP - you'll use it for remote access.

### 8.3 Test Remote Access

**From a remote network** (not your home network):

```bash
# Test SSH to Tailscale IP
ssh user@100.64.xx.xxx

# Test Immich
curl http://100.64.xx.xxx:2283

# Test Samba (from file manager)
smb://100.64.xx.xxx/photos
```

## Step 9: Schedule Automated Backups

Regular backups prevent data loss. Schedule them with cron:

### 9.1 Open Crontab Editor

```bash
# Edit your cron jobs
crontab -e

# If this is your first time, select an editor (nano is easiest)
```

### 9.2 Add Daily Backup Task

Add this line to run backups at 2 AM every day:

```cron
0 2 * * * /full/path/to/home-server-infrastructure/scripts/backup.sh >> /tmp/backup.log 2>&1
```

⚠️ **Important:** Use the full path (not relative `./scripts/`).

Find your full path:
```bash
pwd  # Shows current directory
# Output: /home/ayaan/infrastructure/home-server-infrastructure
# Use this: /home/ayaan/infrastructure/home-server-infrastructure/scripts/backup.sh
```

### 9.3 Verify Cron Job

```bash
# List your cron jobs
crontab -l

# You should see your backup job listed
```

### 9.4 Test the Backup Job

```bash
# Run manually to test
/full/path/to/scripts/backup.sh

# Check logs
tail -f /tmp/backup.log
```

## Step 10: (Optional) Configure SSH Hardening

For production use, harden SSH with stronger security:

### 10.1 Review SSH Config Template

```bash
# Look at the hardened SSH config
cat configs/ssh/sshd_config.example
```

### 10.2 Test Before Applying

⚠️ **IMPORTANT:** Test new SSH config before restarting, or you might lock yourself out!

```bash
# Test the hardened config (before using it)
sudo sshd -t -f configs/ssh/sshd_config.example

# If it says "OK", it's valid
# If it has errors, fix them before proceeding
```

### 10.3 Apply Hardened Config (Optional)

Only if you're confident:

```bash
# Backup current config
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup

# Copy hardened version
sudo cp configs/ssh/sshd_config.example /etc/ssh/sshd_config

# Review key changes
sudo cat /etc/ssh/sshd_config | grep -v "^#" | grep -v "^$"

# Restart SSH (be careful!)
sudo systemctl restart ssh

# Verify you can still connect!
# Open a new terminal and test SSH before closing this one
ssh user@localhost
```

## Step 11: Configure Firewall

Restrict network access to only what you need:

### 11.1 Check Firewall Status

```bash
sudo ufw status
```

### 11.2 Allow Required Ports

```bash
# Allow SSH (from anywhere, adjust as needed)
sudo ufw allow 22/tcp

# Allow Immich (local LAN only - change 192.168.0.0 to your subnet)
sudo ufw allow from 192.168.0.0/24 to any port 2283

# Allow Samba (local LAN only)
sudo ufw allow from 192.168.0.0/24 to any port 445

# Enable firewall
sudo ufw enable

# Verify rules
sudo ufw status numbered
```

## Step 12: Verify Everything Works

### 12.1 Run Complete Health Check

```bash
./scripts/health-check.sh
```

All checks should pass:
```
✓ Immich container running
✓ Samba container running
✓ Tailscale container running
✓ Firewall enabled
✓ SSH accessible
✓ All systems operational
```

### 12.2 Document Your Setup

Write down:
- [ ] Server IP address: `192.168.xx.xxx`
- [ ] Tailscale IP: `100.64.xx.xxx`
- [ ] Immich URL (local): `http://192.168.xx.xxx:2283`
- [ ] Samba path (local): `smb://192.168.xx.xxx/photos`
- [ ] Backup location: `/mnt/backups/`
- [ ] Last backup time: [run `ls -la /mnt/backups/`]

### 12.3 Test From Another Device

**From another computer on your network:**

```bash
# Test Immich in browser
http://192.168.xx.xxx:2283

# Test Samba in file manager
smb://192.168.xx.xxx/photos

# Test SSH
ssh user@192.168.xx.xxx
```

## Step 13: Push to GitHub (Final Step!)

Now that everything is set up, push your configuration to GitHub:

### 13.1 Initialize Git Repo (if not already done)

```bash
# Navigate to repo root
cd /home/$USER/infrastructure/home-server-infrastructure

# Initialize git (if needed)
git init

# Add all files
git add .

# Commit
git commit -m "Initial home server infrastructure setup - fully operational"

# Add GitHub remote
git remote add origin https://github.com/ayaanshakir17-lab/home-server-infrastructure.git

# Push to GitHub
git push -u origin main
```

### 13.2 Verify on GitHub

Go to https://github.com/ayaanshakir17-lab/home-server-infrastructure and verify:
- [ ] All files visible
- [ ] README.md renders correctly
- [ ] No `.env` file (should be in `.gitignore`)
- [ ] No secret keys committed
- [ ] Project description updated

---

## Troubleshooting During Setup

### Services Won't Start
See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md#docker-service-failures)

### Can't Access Services Locally
```bash
# Check containers are running
docker ps

# View logs
docker logs immich
docker logs samba

# Check firewall
sudo ufw status
```

### Can't Access Remotely via Tailscale
```bash
# Check Tailscale authentication
docker exec tailscale tailscale status

# Verify IP
docker exec tailscale tailscale ip -4
```

### Backup Script Won't Run
```bash
# Make sure it's executable
chmod +x scripts/backup.sh

# Test it manually
./scripts/backup.sh

# Check logs
cat /tmp/backup.log
```

---

## Next Steps After Setup

1. **Monitor your server** — Run health checks weekly
2. **Keep backups updated** — Verify backups run daily
3. **Document changes** — Update this repo as you modify configs
4. **Learn more** — Read [ARCHITECTURE.md](./ARCHITECTURE.md) to understand your system
5. **Expand** — Add more services via CasaOS as needed
6. **Share portfolio** — Link to this repo in your resume & LinkedIn

---

## Maintenance Checklist

**Weekly:**
- [ ] Run `./scripts/health-check.sh`
- [ ] Check `docker ps` — all containers running?
- [ ] Review any error logs

**Monthly:**
- [ ] Verify backups completed: `ls -la /mnt/backups/`
- [ ] Update Docker images: `docker-compose pull && docker-compose up -d`
- [ ] Check disk space: `df -h`

**Quarterly:**
- [ ] Review firewall rules: `sudo ufw status`
- [ ] Test remote access via Tailscale
- [ ] Check for Ubuntu updates: `apt update && apt list --upgradable`

---

**Congratulations!** Your home server is now running and documented.

**Next:** Read [ARCHITECTURE.md](./ARCHITECTURE.md) to understand your system, or check [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) if you hit issues.

For questions, see TROUBLESHOOTING.md or open an issue on GitHub.

---

**Setup Completed:** [Date]  
**Status:** Active & Running
