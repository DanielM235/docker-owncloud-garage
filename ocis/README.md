# ownCloud Infinite Scale (OCIS)

ownCloud Infinite Scale is a modern, Go-based cloud storage platform designed for scalability and performance.

## Overview

This directory contains the Docker Compose configuration for ownCloud Infinite Scale (OCIS) using Garage as the S3 storage backend.

## Features

- 🚀 **Modern architecture** — Written in Go, lightweight and fast
- 🔐 **Built-in security** — OAuth2, OpenID Connect support
- 📱 **Mobile apps** — iOS and Android clients available
- 🌐 **Web interface** — Modern, responsive UI
- 🔄 **File sync** — Desktop sync clients for all platforms
- 📂 **Collaborative editing** — Integration with office suites
- 🪣 **S3 storage backend** — Uses Garage for object storage

## Quick Start

### 1. Configure Environment

```bash
cp .env.example .env
nano .env
```

Required environment variables:

```bash
# Domain Configuration
OCIS_DOMAIN=cloud.example.com
OCIS_URL=https://cloud.example.com

# Admin Account
OCIS_ADMIN_USER=admin
OCIS_ADMIN_PASSWORD=change-me-secure-password

# S3 Storage Backend (Garage)
STORAGE_USERS_DRIVER=s3ng
STORAGE_USERS_S3NG_ENDPOINT=http://garage:3900
STORAGE_USERS_S3NG_REGION=garage
STORAGE_USERS_S3NG_ACCESS_KEY=your-garage-access-key
STORAGE_USERS_S3NG_SECRET_KEY=your-garage-secret-key
STORAGE_USERS_S3NG_BUCKET=ocis-data

# Network
OCIS_NETWORK=ocis-network
GARAGE_NETWORK=garage-network
```

### 2. Create S3 Bucket in Garage

Before starting OCIS, create the required bucket in Garage:

```bash
# Create bucket
docker compose -f ../garage/docker-compose.yml exec garage \
  garage bucket create ocis-data

# Create access key
docker compose -f ../garage/docker-compose.yml exec garage \
  garage key create ocis

# Grant permissions
docker compose -f ../garage/docker-compose.yml exec garage \
  garage bucket allow --read --write ocis-data --key <key-id>
```

### 3. Start OCIS

```bash
docker compose up -d
```

### 4. Access OCIS

Open your browser and navigate to:
- URL: `https://your-domain.com`
- Username: `admin` (or your configured admin user)
- Password: Your configured admin password

### 5. Initial Setup

After first login:

1. **Change admin password** immediately
2. **Create users** via the admin interface
3. **Configure apps** and integrations as needed
4. **Set up desktop/mobile clients**

## Configuration

### Docker Compose Structure

```yaml
services:
  ocis:
    image: owncloud/ocis:latest
    container_name: ocis-server
    restart: unless-stopped
    networks:
      - ocis-network
      - garage-network
    ports:
      - "9200:9200"
    volumes:
      - ocis-config:/etc/ocis
      - ocis-data:/var/lib/ocis
    environment:
      # Core configuration
      OCIS_URL: ${OCIS_URL}
      OCIS_INSECURE: false
      
      # Admin user
      IDM_ADMIN_PASSWORD: ${OCIS_ADMIN_PASSWORD}
      
      # S3 storage
      STORAGE_USERS_DRIVER: s3ng
      STORAGE_USERS_S3NG_ENDPOINT: ${STORAGE_USERS_S3NG_ENDPOINT}
      STORAGE_USERS_S3NG_REGION: ${STORAGE_USERS_S3NG_REGION}
      STORAGE_USERS_S3NG_ACCESS_KEY: ${STORAGE_USERS_S3NG_ACCESS_KEY}
      STORAGE_USERS_S3NG_SECRET_KEY: ${STORAGE_USERS_S3NG_SECRET_KEY}
      STORAGE_USERS_S3NG_BUCKET: ${STORAGE_USERS_S3NG_BUCKET}

networks:
  ocis-network:
    name: ${OCIS_NETWORK}
    driver: bridge
  garage-network:
    name: ${GARAGE_NETWORK}
    external: true

volumes:
  ocis-config:
  ocis-data:
```

### Environment Variables Reference

#### Core Settings

| Variable | Description | Default |
|----------|-------------|---------|
| `OCIS_URL` | Public URL for OCIS | Required |
| `OCIS_DOMAIN` | Domain name | Required |
| `OCIS_INSECURE` | Allow insecure connections | `false` |
| `OCIS_LOG_LEVEL` | Logging level | `info` |

#### Authentication

| Variable | Description | Default |
|----------|-------------|---------|
| `IDM_ADMIN_PASSWORD` | Admin password | Required |
| `OCIS_ADMIN_USER` | Admin username | `admin` |

#### S3 Storage

| Variable | Description | Default |
|----------|-------------|---------|
| `STORAGE_USERS_DRIVER` | Storage driver | `s3ng` |
| `STORAGE_USERS_S3NG_ENDPOINT` | S3 endpoint URL | Required |
| `STORAGE_USERS_S3NG_REGION` | S3 region | `garage` |
| `STORAGE_USERS_S3NG_ACCESS_KEY` | S3 access key | Required |
| `STORAGE_USERS_S3NG_SECRET_KEY` | S3 secret key | Required |
| `STORAGE_USERS_S3NG_BUCKET` | S3 bucket name | Required |

## Usage

### User Management

Access the admin interface at `https://your-domain.com/settings/accounts`:

```bash
# Via CLI (alternative)
docker compose exec ocis ocis accounts list
docker compose exec ocis ocis accounts add --username newuser --email user@example.com
docker compose exec ocis ocis accounts remove --username olduser
```

### Groups and Permissions

```bash
# Create group
docker compose exec ocis ocis groups add --displayname "Team A" team-a

# Add user to group
docker compose exec ocis ocis groups add-member team-a newuser
```

### Storage Management

```bash
# Check storage usage
docker compose exec ocis ocis storage-users list

# Storage statistics
docker compose exec ocis ocis storage-users inspect
```

## Desktop and Mobile Clients

### Desktop Clients

Download from: https://owncloud.com/desktop-app/

Configuration:
- Server URL: `https://your-domain.com`
- Username: Your OCIS username
- Password: Your OCIS password

Supported platforms:
- Windows 10/11
- macOS 10.15+
- Linux (AppImage, deb, rpm)

### Mobile Clients

- **iOS**: [App Store](https://apps.apple.com/app/owncloud/id543672169)
- **Android**: [Google Play](https://play.google.com/store/apps/details?id=com.owncloud.android)

## Integration

### Office Suite Integration

OCIS can integrate with:

- **Collabora Online** — Full-featured office suite
- **OnlyOffice** — Alternative office suite
- **Microsoft Office Online** — Via Wopi bridge

Configure in OCIS settings under "Office Applications".

### External Authentication

#### LDAP/Active Directory

```yaml
environment:
  OCIS_LDAP_URI: ldap://ldap.example.com:389
  OCIS_LDAP_BIND_DN: cn=admin,dc=example,dc=com
  OCIS_LDAP_BIND_PASSWORD: ldap-password
  OCIS_LDAP_BASE_DN: dc=example,dc=com
```

#### OAuth2/OpenID Connect

```yaml
environment:
  PROXY_OIDC_ISSUER: https://auth.example.com
  PROXY_OIDC_CLIENT_ID: ocis-client
  PROXY_OIDC_CLIENT_SECRET: client-secret
```

### Antivirus Scanning

Integrate with ClamAV:

```yaml
environment:
  ANTIVIRUS_INFECTED_FILE_HANDLING: delete
  ANTIVIRUS_CLAMAV_SOCKET: /var/run/clamav/clamd.sock
```

## Monitoring

### Health Check

```bash
# Check service health
curl http://localhost:9200/healthz

# Via Docker
docker compose exec ocis ocis health
```

### Logs

```bash
# Follow logs
docker compose logs -f

# View specific service logs
docker compose logs -f ocis

# Last 100 lines
docker compose logs --tail 100
```

### Metrics

OCIS exposes Prometheus metrics:

```bash
curl http://localhost:9200/metrics
```

## Backup and Recovery

### Backup OCIS Data

```bash
# Stop OCIS
docker compose down

# Backup volumes
docker run --rm \
  -v ocis-config:/config \
  -v ocis-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/ocis-backup-$(date +%Y%m%d).tar.gz /config /data

# Restart OCIS
docker compose up -d
```

### Backup Configuration Only

```bash
docker run --rm \
  -v ocis-config:/config \
  -v $(pwd):/backup \
  alpine tar czf /backup/ocis-config-$(date +%Y%m%d).tar.gz /config
```

### Restore from Backup

```bash
# Stop OCIS
docker compose down

# Restore data
docker run --rm \
  -v ocis-config:/config \
  -v ocis-data:/data \
  -v $(pwd):/backup \
  alpine sh -c "cd / && tar xzf /backup/ocis-backup-YYYYMMDD.tar.gz"

# Restart OCIS
docker compose up -d
```

## Troubleshooting

### OCIS Won't Start

Check logs:
```bash
docker compose logs ocis
```

Common issues:
- S3 credentials incorrect
- Garage not accessible
- Port 9200 already in use
- Missing required environment variables

### Cannot Connect to Garage

Verify:
1. Garage is running: `docker compose -f ../garage/docker-compose.yml ps`
2. Network connectivity: `docker network inspect garage-network`
3. S3 credentials are correct
4. Bucket exists and has proper permissions

Test S3 connection:
```bash
docker compose exec ocis sh -c 'apk add aws-cli && \
  aws s3 ls --endpoint-url $STORAGE_USERS_S3NG_ENDPOINT'
```

### Login Issues

- Verify admin password is set correctly
- Check IDM service logs: `docker compose logs ocis | grep idm`
- Reset admin password:
  ```bash
  docker compose down
  docker compose up -d
  ```

### File Upload Failures

- Check Garage storage capacity
- Verify S3 bucket permissions
- Review upload size limits in configuration
- Check network connectivity between OCIS and Garage

### Performance Issues

- Check resource usage: `docker stats ocis`
- Review S3 operation latency
- Consider increasing container resources:
  ```yaml
  deploy:
    resources:
      limits:
        cpus: '2'
        memory: 4G
  ```

## Security

### Best Practices

1. **Strong passwords**: Use complex admin password
2. **HTTPS only**: Always use SSL/TLS in production
3. **Regular updates**: Keep OCIS image updated
4. **Network isolation**: Use Docker networks properly
5. **Backup encryption**: Encrypt backups at rest
6. **Access logs**: Monitor access logs regularly

### Hardening

```yaml
environment:
  # Enforce HTTPS
  OCIS_INSECURE: false
  
  # Strong password policy
  OCIS_PASSWORD_POLICY_MIN_LENGTH: 12
  OCIS_PASSWORD_POLICY_MIN_LOWERCASE_CHARACTERS: 1
  OCIS_PASSWORD_POLICY_MIN_UPPERCASE_CHARACTERS: 1
  OCIS_PASSWORD_POLICY_MIN_DIGITS: 1
  OCIS_PASSWORD_POLICY_MIN_SPECIAL_CHARACTERS: 1
  
  # Session timeout
  PROXY_OIDC_ACCESS_TOKEN_EXPIRATION: 3600
```

### Security Headers

Configure via reverse proxy (Nginx):
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
```

## Advanced Configuration

### Custom Branding

Mount custom assets:
```yaml
volumes:
  - ./branding/logo.png:/etc/ocis/logo.png:ro
  - ./branding/styles.css:/etc/ocis/custom.css:ro
```

### Email Configuration

```yaml
environment:
  NOTIFICATIONS_SMTP_HOST: smtp.example.com
  NOTIFICATIONS_SMTP_PORT: 587
  NOTIFICATIONS_SMTP_SENDER: noreply@example.com
  NOTIFICATIONS_SMTP_USERNAME: smtp-user
  NOTIFICATIONS_SMTP_PASSWORD: smtp-password
```

### Custom Apps

Add custom applications:
```yaml
volumes:
  - ./apps:/var/lib/ocis/apps:ro
```

## Migration from ownCloud 10

See the [official migration guide](https://doc.owncloud.com/ocis/next/deployment/migration.html).

## Resources

- [Official OCIS Documentation](https://doc.owncloud.com/ocis/)
- [OCIS GitHub Repository](https://github.com/owncloud/ocis)
- [Community Forum](https://central.owncloud.org/)
- [Admin Manual](https://doc.owncloud.com/ocis/next/deployment/)

## Performance Tuning

### Recommended Specs

- **Small (1-10 users)**: 2 CPU cores, 2GB RAM
- **Medium (10-100 users)**: 4 CPU cores, 4GB RAM
- **Large (100+ users)**: 8+ CPU cores, 8GB+ RAM

### Optimization Tips

1. Use SSD storage for Docker volumes
2. Increase file upload limits if needed
3. Configure proper resource limits
4. Enable caching mechanisms
5. Use CDN for static assets

## Updates

### Updating OCIS

```bash
# Pull latest image
docker compose pull

# Recreate container
docker compose up -d

# Verify version
docker compose exec ocis ocis version
```

### Version Pinning

For production, pin to specific versions:
```yaml
services:
  ocis:
    image: owncloud/ocis:5.0.0  # Pin to specific version
```

## Support

- **Documentation**: [doc.owncloud.com](https://doc.owncloud.com/ocis/)
- **Community**: [central.owncloud.org](https://central.owncloud.org/)
- **Issues**: [GitHub Issues](https://github.com/yourusername/docker-owncloud-garage/issues)
- **Commercial**: [ownCloud GmbH](https://owncloud.com/contact/)
