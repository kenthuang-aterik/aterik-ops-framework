# Rebuild Runbook: web-01

Use this runbook to rebuild web-01 from scratch in a disaster recovery scenario.

## Prerequisites
- OCI account access with compute provisioning permissions
- SSH key pair (stored securely, not in this repository)
- DNS access (Cloudflare)
- Last known-good configuration backup (see backups/)

## Steps

### 1. Provision new OCI instance
- Shape: VM.Standard.A1.Flex (4 OCPU, 24 GB RAM)
- OS: Ubuntu 24.04 LTS (aarch64)
- VCN: production-vcn, subnet: web-subnet
- Assign reserved public IP

### 2. Initial hardening
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Configure swap
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Install fail2ban
sudo apt install -y fail2ban
sudo systemctl enable fail2ban

# SSH hardening
sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart sshd
```

### 3. Install application stack
```bash
# nginx
sudo apt install -y nginx
# Restore nginx config from backup

# Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
# Deploy application from git

# Cloudflare Tunnel
# Follow CF Tunnel setup — configure with email OTP access policy
```

### 4. Restore data
- Application data: restore from last backup
- nginx config: restore from `backups/web-01/nginx/`
- TLS certificates: regenerate (self-signed origin)

### 5. Verify
```bash
# Check services
systemctl status nginx nodejs-app

# Check TLS
curl -vk https://localhost:443

# Check CF Tunnel connectivity
cloudflared tunnel info

# Create admin_audit.md for dual-log
touch ~/admin_audit.md
```

### 6. Update inventory
- Update `inventory/hosts.toml` with new IP if changed
- Update `servers/web-01/profile.md` with rebuild date
- Log rebuild in `servers/web-01/log.md`

### 7. Post-rebuild audit
- Request Auditor to verify the rebuilt server
- Auditor produces verification report
- PM reviews and closes the rebuild xtask

## Last tested
- Runbook last tested: 2025-10-01 (dry run)
- Last actual rebuild: never (server has been stable since provisioning)
