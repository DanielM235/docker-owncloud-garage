# Security Guide

This document outlines security best practices and hardening measures for the ownCloud Infinite Scale + Garage deployment.

## Security Overview

The deployment implements defense-in-depth with multiple security layers:

1. **Network Security**: Firewall, network isolation
2. **Transport Security**: TLS/SSL encryption
3. **Application Security**: Authentication, authorization
4. **Data Security**: Encryption at rest and in transit
5. **Operational Security**: Secrets management, updates

## Network Security

### Firewall Configuration

#### Host Firewall (UFW)

```bash
# Enable firewall
sudo ufw enable

# Allow only necessary ports
sudo ufw allow 80/tcp   # HTTP (redirect to HTTPS)
sudo ufw allow 443/tcp  # HTTPS

# Block direct access to backend services
sudo ufw deny 9200/tcp  # OCIS
sudo ufw deny 3900/tcp  # Garage S3 API
sudo ufw deny 3903/tcp  # Garage Admin API

# Allow SSH (adjust port if needed)
sudo ufw allow 22/tcp

# View rules
sudo ufw status
```

#### Docker Network Isolation

```yaml
# Minimal port exposure
services:
  ocis:
    ports: []  # No direct host ports
    networks:
      - ocis-network  # Internal only
  
  garage:
    ports: []  # No direct host ports
    networks:
      - garage-network  # Internal only
```

### Network Segmentation

```
Internet (untrusted)
    │
    ▼
Nginx (DMZ - ports 80/443 only)
    │
    ▼
Internal Networks (trusted)
├── ocis-network
└── garage-network
```

## Transport Security (TLS/SSL)

### SSL Certificate Setup

#### Production: Let's Encrypt

```bash
# Install certbot
sudo apt update
sudo apt install certbot

# Obtain certificate
sudo certbot certonly --standalone \
  -d cloud.example.com \
  --email admin@example.com \
  --agree-tos

# Copy certificates
sudo cp /etc/letsencrypt/live/cloud.example.com/fullchain.pem \
  nginx/certs/cert.pem
sudo cp /etc/letsencrypt/live/cloud.example.com/privkey.pem \
  nginx/certs/key.pem

# Set permissions
sudo chown $USER:$USER nginx/certs/*.pem
chmod 600 nginx/certs/*.pem
```

#### Auto-Renewal

Create `/etc/cron.d/certbot-renewal`:

```bash
0 0,12 * * * root certbot renew --quiet --deploy-hook "/path/to/deploy-hook.sh"
```

Deploy hook script:

```bash
#!/bin/bash
# deploy-hook.sh

cp /etc/letsencrypt/live/cloud.example.com/fullchain.pem \
  /path/to/nginx/certs/cert.pem
cp /etc/letsencrypt/live/cloud.example.com/privkey.pem \
  /path/to/nginx/certs/key.pem

docker compose -f /path/to/nginx/docker-compose.yml exec nginx nginx -s reload
```

### Strong SSL Configuration

In `nginx.conf`:

```nginx
# SSL Protocols - only TLS 1.2 and 1.3
ssl_protocols TLSv1.2 TLSv1.3;

# Strong cipher suites
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305';
ssl_prefer_server_ciphers off;

# SSL session settings
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:50m;
ssl_session_tickets off;

# OCSP Stapling
ssl_stapling on;
ssl_stapling_verify on;
ssl_trusted_certificate /etc/nginx/certs/chain.pem;

# DNS resolver for OCSP
resolver 8.8.8.8 8.8.4.4 valid=300s;
resolver_timeout 5s;
```

### SSL Testing

```bash
# Test SSL configuration
openssl s_client -connect cloud.example.com:443 -tls1_2

# Check certificate expiry
echo | openssl s_client -servername cloud.example.com \
  -connect cloud.example.com:443 2>/dev/null | \
  openssl x509 -noout -dates

# SSL Labs test
# Visit: https://www.ssllabs.com/ssltest/
```

## Application Security

### OCIS Security Configuration

#### Strong Password Policy

In `ocis/.env`:

```bash
# Password requirements
OCIS_PASSWORD_POLICY_MIN_LENGTH=12
OCIS_PASSWORD_POLICY_MIN_LOWERCASE_CHARACTERS=1
OCIS_PASSWORD_POLICY_MIN_UPPERCASE_CHARACTERS=1
OCIS_PASSWORD_POLICY_MIN_DIGITS=1
OCIS_PASSWORD_POLICY_MIN_SPECIAL_CHARACTERS=1

# Password banned list (common passwords)
OCIS_PASSWORD_POLICY_BANNED_PASSWORDS_LIST=/etc/ocis/banned-passwords.txt
```

#### Session Management

```bash
# JWT token settings
OCIS_JWT_SECRET=<strong-random-secret>  # Min 32 characters

# Session timeout (in seconds)
PROXY_OIDC_ACCESS_TOKEN_EXPIRATION=3600  # 1 hour
PROXY_OIDC_REFRESH_TOKEN_EXPIRATION=86400  # 24 hours
```

#### Admin Account Security

```bash
# Change default admin password immediately
IDM_ADMIN_PASSWORD=<strong-unique-password>

# Disable admin user if not needed
IDM_CREATE_DEMO_USERS=false
```

### Security Headers

In `nginx.conf`:

```nginx
# HSTS (HTTP Strict Transport Security)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

# Prevent MIME type sniffing
add_header X-Content-Type-Options "nosniff" always;

# Clickjacking protection
add_header X-Frame-Options "SAMEORIGIN" always;

# XSS protection
add_header X-XSS-Protection "1; mode=block" always;

# Referrer policy
add_header Referrer-Policy "no-referrer-when-downgrade" always;

# Content Security Policy
add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';" always;

# Permissions policy
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
```

## Data Security

### Garage Encryption at Rest

Configure encryption in `garage/garage.toml`:

```toml
# Enable encryption
[encryption]
enabled = true
algorithm = "aes-256-gcm"

# Key management (use external KMS in production)
[encryption.keys]
default = "your-encryption-key-base64-encoded"
```

### Encryption Key Management

**Best Practices**:

1. **Never commit keys to git**
2. **Use environment variables**
3. **Rotate keys regularly**
4. **Use external KMS** (AWS KMS, HashiCorp Vault)

Example with Vault:

```bash
# Store in Vault
vault kv put secret/garage encryption_key="<key>"

# Retrieve in script
ENCRYPTION_KEY=$(vault kv get -field=encryption_key secret/garage)
```

### Backup Encryption

Encrypt backups before storing:

```bash
# Encrypt backup with GPG
tar czf - ocis/data/ | gpg --encrypt --recipient admin@example.com \
  > ocis-backup-$(date +%Y%m%d).tar.gz.gpg

# Decrypt backup
gpg --decrypt ocis-backup-20260103.tar.gz.gpg | tar xzf -
```

## Secrets Management

### Environment Variables

**Never commit `.env` files to git!**

Update `.gitignore`:

```
.env
*.pem
*.key
secrets/
```

### Generating Strong Secrets

```bash
# RPC secret (32+ characters)
openssl rand -base64 48

# Admin token
openssl rand -hex 32

# JWT secret
openssl rand -base64 64

# Encryption key
openssl rand -base64 32
```

### Docker Secrets (Swarm Mode)

For production with Docker Swarm:

```bash
# Create secrets
echo "my-secure-password" | docker secret create ocis_admin_password -
echo "my-garage-rpc-secret" | docker secret create garage_rpc_secret -

# Use in docker-compose.yml
services:
  ocis:
    secrets:
      - ocis_admin_password
    environment:
      IDM_ADMIN_PASSWORD_FILE: /run/secrets/ocis_admin_password

secrets:
  ocis_admin_password:
    external: true
```

### HashiCorp Vault Integration

```bash
# Install Vault
wget https://releases.hashicorp.com/vault/1.15.0/vault_1.15.0_linux_amd64.zip
unzip vault_1.15.0_linux_amd64.zip
sudo mv vault /usr/local/bin/

# Start Vault server (dev mode for testing)
vault server -dev

# Store secrets
vault kv put secret/ocis admin_password="secure-password"
vault kv put secret/garage rpc_secret="secure-rpc-secret"

# Retrieve in startup script
export OCIS_ADMIN_PASSWORD=$(vault kv get -field=admin_password secret/ocis)
```

## Access Control

### Rate Limiting

In `nginx.conf`:

```nginx
# Define rate limit zones
limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;
limit_req_zone $binary_remote_addr zone=api:10m rate=100r/m;

server {
    # General rate limit
    location / {
        limit_req zone=general burst=20 nodelay;
    }
    
    # Strict limit for login
    location /signin {
        limit_req zone=login burst=2 nodelay;
    }
    
    # API rate limit
    location /api/ {
        limit_req zone=api burst=50 nodelay;
    }
}
```

### Connection Limits

```nginx
# Limit concurrent connections per IP
limit_conn_zone $binary_remote_addr zone=addr:10m;

server {
    limit_conn addr 10;  # Max 10 concurrent connections per IP
}
```

### IP Whitelisting

Restrict admin access:

```nginx
# Admin interface - only from trusted IPs
location /settings {
    allow 192.168.1.0/24;   # Local network
    allow 10.0.0.0/8;       # VPN range
    deny all;
    
    proxy_pass http://ocis:9200;
}
```

### Garage Access Control

Create separate keys with minimal permissions:

```bash
# Read-only key for backups
docker compose -f garage/docker-compose.yml exec garage \
  garage key create backup-readonly

docker compose -f garage/docker-compose.yml exec garage \
  garage bucket allow --read ocis-data --key backup-readonly

# Full access for OCIS
docker compose -f garage/docker-compose.yml exec garage \
  garage key create ocis-app

docker compose -f garage/docker-compose.yml exec garage \
  garage bucket allow --read --write ocis-data --key ocis-app
```

## Monitoring and Auditing

### Access Logging

Enable detailed logging in `nginx.conf`:

```nginx
log_format detailed '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    'rt=$request_time uct="$upstream_connect_time" '
                    'uht="$upstream_header_time" urt="$upstream_response_time"';

access_log /var/log/nginx/access.log detailed;
error_log /var/log/nginx/error.log warn;
```

### OCIS Audit Logging

In `ocis/.env`:

```bash
# Enable audit logging
OCIS_LOG_LEVEL=info
OCIS_LOG_COLOR=false
OCIS_LOG_PRETTY=false

# Log to file
PROXY_DEBUG_ADDR=0.0.0.0:9205
```

View logs:

```bash
docker compose -f ocis/docker-compose.yml logs -f ocis
```

### Security Monitoring

Monitor for suspicious activity:

```bash
# Failed login attempts
docker compose -f ocis/docker-compose.yml logs ocis | grep -i "authentication failed"

# Unusual access patterns
docker compose -f nginx/docker-compose.yml logs nginx | \
  awk '{print $1}' | sort | uniq -c | sort -rn | head -20

# Large file uploads
docker compose -f nginx/docker-compose.yml logs nginx | \
  grep "POST" | awk '{if($10>1000000000) print $0}'
```

### Intrusion Detection

Install Fail2Ban for automated blocking:

```bash
# Install Fail2Ban
sudo apt install fail2ban

# Create filter for OCIS
cat > /etc/fail2ban/filter.d/ocis.conf << EOF
[Definition]
failregex = .*authentication failed.*<HOST>
ignoreregex =
EOF

# Create jail
cat > /etc/fail2ban/jail.d/ocis.conf << EOF
[ocis]
enabled = true
port = http,https
logpath = /path/to/ocis/logs/ocis.log
maxretry = 5
bantime = 3600
findtime = 600
EOF

# Restart Fail2Ban
sudo systemctl restart fail2ban
```

## Vulnerability Management

### Regular Updates

```bash
# Update Docker images weekly
docker compose pull
docker compose up -d

# Update host system
sudo apt update && sudo apt upgrade -y

# Check for security updates
sudo apt list --upgradable
```

### Security Scanning

Scan Docker images for vulnerabilities:

```bash
# Install Trivy
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo "deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | \
  sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt update && sudo apt install trivy

# Scan images
trivy image owncloud/ocis:latest
trivy image dxflrs/garage:latest
trivy image nginx:alpine
```

### Dependency Auditing

For custom configurations:

```bash
# Audit npm dependencies (if using Node.js tools)
npm audit

# Audit Python dependencies (if using Python scripts)
pip-audit
```

## Incident Response

### Incident Response Plan

1. **Detection**: Monitor logs and alerts
2. **Containment**: Isolate affected services
3. **Eradication**: Remove threat
4. **Recovery**: Restore from backups
5. **Lessons Learned**: Document and improve

### Emergency Procedures

#### Compromised Container

```bash
# Stop compromised container
docker compose -f <service>/docker-compose.yml stop

# Investigate
docker compose -f <service>/docker-compose.yml logs

# Remove and recreate
docker compose -f <service>/docker-compose.yml down
docker compose -f <service>/docker-compose.yml pull
docker compose -f <service>/docker-compose.yml up -d
```

#### Compromised Host

```bash
# Disconnect from network
sudo ip link set eth0 down

# Stop all services
docker stop $(docker ps -q)

# Investigate and restore from clean backup
```

## Compliance

### GDPR Considerations

- **Data encryption**: At rest and in transit
- **Access control**: Role-based access
- **Audit logging**: Track all data access
- **Data portability**: Export user data
- **Right to deletion**: Purge user data

### Data Retention

Configure in OCIS:

```bash
# Trash retention (days)
STORAGE_USERS_PURGE_TRASH_BIN_RETENTION_DAYS=30

# Version retention
STORAGE_USERS_VERSIONING_MAX_VERSIONS=10
```

## Security Checklist

### Pre-Deployment

- [ ] Generate strong secrets (32+ characters)
- [ ] Configure firewall rules
- [ ] Obtain valid SSL certificate
- [ ] Review and harden configurations
- [ ] Disable unnecessary services
- [ ] Set up backup procedures

### Post-Deployment

- [ ] Change default passwords
- [ ] Enable audit logging
- [ ] Configure rate limiting
- [ ] Test backup and recovery
- [ ] Set up monitoring and alerts
- [ ] Document security procedures

### Ongoing

- [ ] Review access logs weekly
- [ ] Update images monthly
- [ ] Rotate secrets quarterly
- [ ] Test backups monthly
- [ ] Review and update firewall rules
- [ ] Conduct security audits

## Security Tools

### Recommended Tools

- **Fail2Ban**: Intrusion prevention
- **Trivy**: Container vulnerability scanning
- **OSSEC**: Host-based intrusion detection
- **Lynis**: Security auditing
- **ClamAV**: Antivirus scanning
- **ModSecurity**: Web application firewall

### Installation Example (Lynis)

```bash
# Install Lynis
sudo apt install lynis

# Run security audit
sudo lynis audit system

# Review report
cat /var/log/lynis.log
```

## Additional Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [Docker Security Best Practices](https://docs.docker.com/engine/security/)
- [OCIS Security](https://doc.owncloud.com/ocis/next/deployment/security/)

## Contact and Reporting

### Security Issues

Report security vulnerabilities to:
- Email: security@example.com
- GitHub Security Advisory (private)

Do not disclose publicly until patched.

---

**Note**: Security is an ongoing process. Regularly review and update these practices.
