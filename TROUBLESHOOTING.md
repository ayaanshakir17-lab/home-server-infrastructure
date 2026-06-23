# Troubleshooting & Lessons Learned

A documented log of issues encountered during home server setup and operation. This demonstrates real problem-solving, debugging methodology, and system maturity.

---

## SSH Connectivity Issues (Resolved)

### The Problem

SSH connection to home server would fail intermittently with:
```
ssh: connect to host 192.168.xx.xxx port 22: Connection timed out
```

Even though:
- The server was clearly running
- The SSH daemon was active
- The firewall rules looked correct
- SSH keys were properly configured

Connections would sometimes work, sometimes fail—completely unreliable. This was frustrating during LFCS studies because I couldn't consistently access my home lab.

### Initial Assumptions (Wrong!)

I initially suspected:
1. ❌ SSH daemon crashed
2. ❌ SSH port blocked by firewall
3. ❌ SSH key permission issues
4. ❌ SSH config syntax errors

These were reasonable guesses, but they were **all wrong**. None of them were the actual problem.

### Diagnosis Process (What Actually Worked)

I followed the **OSI Model from bottom to top**, testing each layer:

**Layer 1-2: Physical & Data Link**
```bash
# Check if the device is reachable at all
ping 192.168.xx.xxx
# Result: Intermittent timeouts (gateway timeouts)

# Check network interface
ip addr show
# Result: Correct IP assigned, no obvious issues

# Check Ethernet cable
# Result: Cable looked fine, but...
```

**Layer 3: Network Layer**
```bash
# Trace the route to the server
mtr 192.168.xx.xxx
# Result: Packet loss at the gateway level!

# Trace more specifically
traceroute 192.168.xx.xxx
# Result: Couldn't reach consistently

# Check network switch/router
# Restarted networking hardware
sudo systemctl restart networking
# Result: Temporary improvement, then failures returned
```

**Layer 4-5: Transport/Application (SSH)**
```bash
# Check if SSH daemon is running
sudo systemctl status ssh
# Result: ✓ Running normally

# Check if port 22 is listening
sudo ss -tlnp | grep :22
# Result: ✓ Listening on 0.0.0.0:22

# Check SSH config syntax
sudo sshd -t
# Result: ✓ Config OK
```

**Back to Layer 1: Physical**
```bash
# After repeated failures, I finally looked at the actual cable
# Physical inspection: Ethernet cable looked slightly damaged
# The connector was slightly bent and the outer sheath was frayed

# Tried a different Ethernet cable
# Connection immediately became stable!
```

### Root Cause

**The Ethernet cable was physically degraded.**

The bad cable was causing:
- Packet loss at the physical layer (not SSH layer!)
- Intermittent connection drops
- Timeouts at the network layer
- Symptoms that *looked* like SSH or firewall issues

But it was actually a **Layer 1 problem all along**.

### The Solution

1. ✅ Replaced the Ethernet cable with a known-good cable
2. ✅ Connection became stable and reliable
3. ✅ All SSH operations now work consistently
4. ✅ Confirmed by testing multiple times over several days

### Key Lesson: OSI Model Troubleshooting

**Don't assume the problem is at the layer you're trying to use.**

Always troubleshoot bottom-up:

```
Layer 1 (Physical):     Cables, hardware, connectors
        ↓
Layer 2 (Data Link):    Switches, MAC addresses
        ↓
Layer 3 (Network):      IP routing, ping, traceroute
        ↓
Layer 4 (Transport):    TCP/UDP, ports, netstat
        ↓
Layer 5+ (Application): SSH, HTTP, DNS
```

**Symptoms to tests mapping:**
- "Can't connect to SSH" → Start with `ping` (Layer 3), not SSH config (Layer 5)
- "Connection timed out" → Check physical layer first, then work up
- "Connection refused" → Likely Layer 4-5 (port/service)
- "Intermittent failures" → Suspect physical layer or routing

### Impact on Portfolio

This issue taught me valuable debugging skills:
- 🎯 Systematic problem diagnosis
- 🎯 Understanding the OSI model *practically* (not just theoretically)
- 🎯 Patience and elimination testing
- 🎯 Real-world troubleshooting vs. textbook answers

**This is exactly the kind of problem sysadmins solve daily.** Having encountered it and documented my solution shows maturity and practical experience.

---

## Docker Service Failures

### Immich Container Crashes on Startup

**Error in logs:**
```
ERROR: for immich  Cannot start service immich: OCI runtime create failed...
```

### Diagnosis Steps

```bash
# Check container logs
docker logs immich

# Run in foreground to see real-time output
docker-compose -f docker/docker-compose.yml up immich

# Check system resources
df -h                  # Disk space
free -h                # Memory
docker stats           # Container stats
```

### Common Causes & Solutions

#### 1. Volume Mount Path Doesn't Exist
```bash
# Error: No such file or directory

# Solution:
mkdir -p /mnt/immich-data
docker-compose restart immich
```

#### 2. Port Already in Use
```bash
# Error: Address already in use

# Find what's using the port
lsof -i :2283
sudo netstat -tlnp | grep 2283

# Kill if necessary
sudo kill -9 <PID>

# Change port in docker-compose.yml if needed
```

#### 3. Permission Denied on Volume
```bash
# Error: Permission denied (inside container)

# Check ownership
ls -la /mnt/immich-data

# Fix permissions
sudo chown 1000:1000 /mnt/immich-data
sudo chmod 755 /mnt/immich-data

# Verify inside container
docker exec immich ls -la /data
```

#### 4. Insufficient Disk Space
```bash
# Check available space
df -h

# Clean up Docker
docker system prune -a

# Or check what's taking space
du -sh /mnt/*
```

---

## Docker Container Communication Issues

### Symptom: Services Can't Reach Each Other

Example: Immich can't connect to its database, Samba can't connect to authentication service.

### Root Cause

Docker containers are on the same network bridge, but:
- Service names need to resolve correctly
- Network is misconfigured
- Firewall rules blocking inter-container traffic

### Diagnosis

```bash
# List Docker networks
docker network ls

# Inspect the compose network
docker network inspect home-server-infrastructure_default

# Check container IPs
docker inspect immich | grep -A 5 "Networks"

# Test connectivity between containers
docker exec immich ping samba
docker exec samba ping immich
```

### Solution

Ensure `docker-compose.yml` has all services on the same network:

```yaml
services:
  immich:
    networks:
      - default
  samba:
    networks:
      - default
  # They auto-share the 'default' network
```

Service-to-service communication uses service names:
```yaml
# Correct
environment:
  DATABASE_HOST: immich-db

# Wrong
environment:
  DATABASE_HOST: 127.0.0.1  # This won't work in Docker
```

---

## Samba File Sharing Issues

### Can't Access Samba Shares from Windows/Mac

**Symptom:** "Cannot connect to network drive" or "Connection refused"

### Diagnosis

```bash
# Check Samba is listening
sudo netstat -tlnp | grep smbd
sudo ss -tlnp | grep 445

# Test locally from server
smbclient -L //localhost -U guest

# Test from another machine on LAN
smbclient -L //192.168.xx.xxx -U guest

# Check Samba status
docker exec samba smbclient -L localhost -U guest
```

### Common Fixes

#### 1. Firewall Blocking Port 445
```bash
# Allow Samba on local network only
sudo ufw allow from 192.168.0.0/24 to any port 445

# Verify
sudo ufw status
```

#### 2. Samba Not Running
```bash
# Restart
docker-compose restart samba

# Check logs
docker logs samba
```

#### 3. Share Path Doesn't Exist
```bash
# Create missing directory
mkdir -p /mnt/samba-shares/sharename

# Set permissions
sudo chown nobody:nogroup /mnt/samba-shares/sharename
sudo chmod 777 /mnt/samba-shares/sharename
```

#### 4. Windows Discovery Disabled
In Windows "Network" tab:
- Settings → Network & Internet → Advanced network settings → Network discovery
- Enable it
- Then try again

---

## Tailscale Remote Access Issues

### Can't Access Server from Remote

**Symptom:** Tailscale IP shows in `tailscale status` but can't ping or SSH into it.

### Diagnosis

```bash
# Check Tailscale status
docker exec tailscale tailscale status

# Get your IP
docker exec tailscale tailscale ip -4

# Check if you're logged in
docker exec tailscale tailscale whoami

# Test connectivity
ping [tailscale-ip]
ssh user@[tailscale-ip]
```

### Solutions

#### 1. Not Logged Into Tailscale
```bash
# Log in
docker exec tailscale tailscale login

# Follow the URL provided
# Authenticate in browser
```

#### 2. Tailscale Process Crashed
```bash
# Restart
docker-compose restart tailscale

# Or force reconnect
docker exec tailscale tailscale down
docker exec tailscale tailscale up
```

#### 3. Check Tailscale Admin Console
Go to https://login.tailscale.com/admin/machines and:
- Verify your device is listed
- Check if it's marked as "Online"
- Verify auth status

#### 4. Firewall Blocking Tailscale
```bash
# Allow Tailscale (usually not needed, but check)
sudo ufw allow from 100.64.0.0/10
```

---

## Performance Issues

### Slow File Transfers Over Samba

**Typical speeds:**
- Good: 50-100 MB/s (Ethernet + SSD)
- Poor: <5 MB/s (WiFi or HDD)

### Diagnosis

```bash
# Monitor disk I/O
iotop -o

# Monitor network bandwidth
iftop -n

# Check system load
top
htop

# Test disk performance
dd if=/dev/zero of=/tmp/test bs=1M count=1000
```

### Solutions by Bottleneck

**Disk I/O is the problem:**
- Upgrade from HDD to SSD (biggest improvement)
- Check for other disk-heavy processes
- Close other services temporarily

**Network is the problem:**
- Use Ethernet instead of WiFi
- Check for interference (run `iwconfig`)
- Move router closer or reduce distance

**CPU is the problem (rare):**
- Most services use minimal CPU
- Could be a runaway process
- Check: `ps aux | sort -k3 -rn` (top by CPU)

**Memory is the problem:**
- Check available RAM: `free -h`
- Reduce container limits
- Add more RAM if possible

---

## Permission & Ownership Issues

### Docker Container Can't Write to Mounted Volume

**Error:** `Permission denied` when container tries to write to `/data`

### Diagnosis

```bash
# Check file ownership and permissions
ls -la /mnt/immich-data

# Check user inside container
docker exec immich id

# Check if directory is writable
docker exec immich touch /data/test.txt
```

### Solution

Match UID/GID between host and container:

```bash
# Most Docker containers run as UID 1000
# Fix ownership to match
sudo chown 1000:1000 /mnt/immich-data
sudo chmod 755 /mnt/immich-data

# Or make world-writable (less secure)
sudo chmod 777 /mnt/immich-data
```

In `docker-compose.yml`, you can specify user:
```yaml
immich:
  user: "1000:1000"  # Run as UID:GID
  volumes:
    - /mnt/immich-data:/data
```

---

## Backup & Data Loss Prevention

### Issue: Accidentally Deleted Important Data

**Lesson Learned the Hard Way:** Regular backups save you.

**What happened:**
- Accidentally deleted important files from Samba share
- Realized no recent backup existed
- Had to accept data loss

**Solution Implemented:**
Created automated `backup.sh` script that:
- Runs daily at 2 AM (via cron)
- Backs up `/mnt/immich-data` and `/mnt/samba-shares`
- Logs results for verification
- Can be restored with a restore script

```bash
# Make it executable
chmod +x scripts/backup.sh

# Test it
./scripts/backup.sh

# Schedule with cron
crontab -e
# Add: 0 2 * * * /path/to/scripts/backup.sh
```

See [docs/BACKUP_STRATEGY.md](../docs/BACKUP_STRATEGY.md) for full strategy.

---

## Configuration & Secrets Management

### Issue: Accidentally Committed Secrets

**Problem:** SSH keys or database passwords in Git repo

**Solution Implemented:**

1. `.gitignore` prevents committing secrets:
```
.env              # Environment variables
*.key, *.pem      # SSH/SSL keys
secrets/          # Sensitive configs
```

2. Use `.env.example` for templates:
```bash
# Bad (don't do this)
IMMICH_DB_PASSWORD=MySecretPassword123

# Good
IMMICH_DB_PASSWORD=change_me_in_env
```

3. Reload: `git rm --cached .env` (if you accidentally committed)

---

## Lessons & Best Practices Gained

### 1. **Start Troubleshooting from the Bottom of the Stack**

Network issues aren't always DNS or firewall.
- Check cables, hardware, physical connectivity first
- Use OSI model: Physical → Data Link → Network → Transport → Application
- Real-world example: My Ethernet cable issue

### 2. **Logs Are Your Best Friend**

Always check:
```bash
docker logs <container>
journalctl -u docker -f
tail -f /var/log/auth.log
cat /var/log/syslog
```

Before asking for help, have the relevant logs ready.

### 3. **Understand What You're Running**

Know the difference between:
- Native systemd services (SSH, fail2ban)
- Docker containers (Immich, Samba, Tailscale)
- Management tools (CasaOS)

Each requires different troubleshooting approaches.

### 4. **Test Before You Deploy**

```bash
# Test SSH config before restarting
sudo sshd -t -f /etc/ssh/sshd_config

# Test Docker Compose syntax
docker-compose config

# Test basic connectivity
ping before ssh
traceroute before assuming firewall
```

### 5. **Monitor Proactively**

- Run health checks regularly: `./scripts/health-check.sh`
- Watch resource usage: `top`, `iotop`, `nethogs`
- Check service logs periodically
- Set up alerts (future enhancement)

### 6. **Backup Everything Important**

Learned this one the hard way. Automated backups prevent panic and data loss.

### 7. **Document Issues As You Go**

This troubleshooting file was created by documenting problems as I encountered them. Now future you (or someone else) can:
- Learn from your mistakes
- Solve similar problems faster
- Understand the system better

### 8. **Use Systematic Elimination**

Don't guess. Test methodically:
1. Isolate the failing component
2. Test basic connectivity
3. Check logs
4. Verify config
5. Restart service
6. Check dependencies
7. Research (search error messages)
8. Ask for help with evidence

---

## Common Error Messages & What They Mean

| Error | Layer | Likely Cause | First Check |
|-------|-------|--------------|------------|
| `Connection timed out` | Network | Network unreachable, firewall, or physical | `ping` |
| `Connection refused` | Application | Service not running or wrong port | `docker ps`, `ss -tlnp` |
| `Permission denied` | OS | File permissions, user permissions | `ls -la`, `id` |
| `No such file or directory` | OS | Path doesn't exist | `ls`, `docker inspect` |
| `Address already in use` | Transport | Another process using the port | `lsof -i :PORT` |
| `OCI runtime error` | Container | Docker/container config issue | `docker logs` |
| `Name or service not known` | Network | DNS not resolving | `ping`, `nslookup` |

---

## Getting Help

When you're stuck:

1. **Check logs first:** `docker logs`, `journalctl`
2. **Isolate the problem:** Which layer? Which service?
3. **Search the error:** Often the exact error message has a solution
4. **Try systematically:** Don't random restart everything
5. **Document what you tried:** So you don't repeat failed attempts

### Resources

- Docker docs: https://docs.docker.com/
- Tailscale docs: https://tailscale.com/kb/
- Samba docs: https://www.samba.org/samba/docs/
- Ubuntu docs: https://ubuntu.com/server/docs
- This repo: ARCHITECTURE.md, SETUP.md, scripts/

---

**Last Updated:** June 2026  
**Status:** Actively maintained and updated as new issues are resolved  
**Philosophy:** Real problems teach real lessons. Document them.
