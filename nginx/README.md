# Nginx Reverse Proxy

Nginx acts as the unified entrypoint for the entire stack, routing traffic to OCIS and potentially other services.

## Overview

This directory contains the Nginx reverse proxy configuration that:

- Routes traffic to OCIS
- Routes traffic to Garage S3 (if needed)
- Handles SSL/TLS termination
- Provides a single unified domain for all services
- Supports additional applications using the same S3 backend

## Features

- 🌐 **Unified entrypoint** — Single domain for all services
- 🔐 **SSL/TLS termination** — Let's Encrypt support
- 🚀 **Performance** — Caching and compression
- 📝 **Access logs** — Request logging and monitoring
- 🔄 **Load balancing** — Support for multiple backends
- 🛡️ **Security headers** — HSTS, CSP, and more

## Quick Start

### 1. Configure Environment

```bash
cp .env.example .env
nano .env
```

Required environment variables:

```bash
# Domain Configuration
NGINX_DOMAIN=cloud.example.com

# SSL Configuration
SSL_CERT_PATH=./certs/cert.pem
SSL_KEY_PATH=./certs/key.pem

# Upstream Services
OCIS_UPSTREAM=ocis:9200
GARAGE_UPSTREAM=garage:3900

# Network
NGINX_NETWORK=proxy-network
OCIS_NETWORK=ocis-network
GARAGE_NETWORK=garage-network
```

### 2. Setup SSL Certificates

#### Option A: Let's Encrypt (Recommended for Production)

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot certonly --standalone -d cloud.example.com

# Copy certificates
sudo cp /etc/letsencrypt/live/cloud.example.com/fullchain.pem ./certs/cert.pem
sudo cp /etc/letsencrypt/live/cloud.example.com/privkey.pem ./certs/key.pem
sudo chown $USER:$USER ./certs/*.pem
```

#### Option B: Self-Signed (Development Only)

```bash
mkdir -p certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/key.pem \
  -out certs/cert.pem \
  -subj "/CN=cloud.example.com"
```

### 3. Start Nginx

```bash
docker compose up -d
```

### 4. Verify Configuration

```bash
# Test configuration
docker compose exec nginx nginx -t

# View logs
docker compose logs -f

# Check service
curl -I https://your-domain.com
```

## Configuration

### Docker Compose Structure

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: nginx-proxy
    restart: unless-stopped
    networks:
      - proxy-network
      - ocis-network
      - garage-network
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./conf.d:/etc/nginx/conf.d:ro
      - ./certs:/etc/nginx/certs:ro
      - nginx-logs:/var/log/nginx

networks:
  proxy-network:
    name: ${NGINX_NETWORK}
    driver: bridge
  ocis-network:
    name: ${OCIS_NETWORK}
    external: true
  garage-network:
    name: ${GARAGE_NETWORK}
    external: true

volumes:
  nginx-logs:
```

### Nginx Configuration

The main configuration file `nginx.conf` handles:

1. **HTTP to HTTPS redirect**
2. **OCIS proxy** — Main cloud interface
3. **Garage S3 API** — Optional S3 endpoint
4. **Security headers** — HSTS, CSP, etc.
5. **Performance** — Caching, compression

Example routing:

```nginx
# OCIS (main interface)
location / {
    proxy_pass http://ocis:9200;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    
    # WebSocket support
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    
    # Timeouts for large uploads
    proxy_read_timeout 300;
    proxy_connect_timeout 300;
    proxy_send_timeout 300;
}

# Garage S3 API (optional)
location /s3/ {
    proxy_pass http://garage:3900/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

## Advanced Configuration

### Multiple Domains

To serve multiple applications:

```nginx
# cloud.example.com → OCIS
server {
    server_name cloud.example.com;
    location / {
        proxy_pass http://ocis:9200;
    }
}

# photos.example.com → Immich
server {
    server_name photos.example.com;
    location / {
        proxy_pass http://immich:3001;
    }
}
```

### Load Balancing

For multiple OCIS instances:

```nginx
upstream ocis_backend {
    least_conn;
    server ocis1:9200;
    server ocis2:9200;
    server ocis3:9200;
}

server {
    location / {
        proxy_pass http://ocis_backend;
    }
}
```

### Rate Limiting

Protect against abuse:

```nginx
# Define rate limit zone
limit_req_zone $binary_remote_addr zone=general:10m rate=10r/s;

server {
    location / {
        limit_req zone=general burst=20 nodelay;
        proxy_pass http://ocis:9200;
    }
}
```

### Custom Headers

```nginx
# Security headers
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;

# Custom headers
add_header X-Powered-By "Coffee" always;
```

### File Upload Limits

```nginx
http {
    client_max_body_size 10G;  # Maximum file upload size
    client_body_timeout 300s;
    client_header_timeout 300s;
}
```

### Caching

```nginx
# Cache zone definition
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m max_size=1g inactive=60m;

# Use in location
location /static/ {
    proxy_cache my_cache;
    proxy_cache_valid 200 60m;
    proxy_pass http://ocis:9200;
}
```

### Compression

```nginx
http {
    gzip on;
    gzip_vary on;
    gzip_min_length 1000;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
}
```

## SSL/TLS Configuration

### Let's Encrypt Auto-Renewal

Create a renewal script:

```bash
#!/bin/bash
# renew-cert.sh

certbot renew --quiet

# Copy new certificates
cp /etc/letsencrypt/live/cloud.example.com/fullchain.pem ./certs/cert.pem
cp /etc/letsencrypt/live/cloud.example.com/privkey.pem ./certs/key.pem

# Reload Nginx
docker compose exec nginx nginx -s reload
```

Add to crontab:
```bash
0 0 * * * /path/to/renew-cert.sh
```

### Strong SSL Configuration

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers off;
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:50m;
ssl_stapling on;
ssl_stapling_verify on;
```

## Monitoring

### Access Logs

```bash
# View access logs
docker compose logs -f nginx

# Access log file
docker compose exec nginx tail -f /var/log/nginx/access.log

# Error log
docker compose exec nginx tail -f /var/log/nginx/error.log
```

### Log Format

Custom log format with timing:

```nginx
log_format detailed '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent" '
                    'rt=$request_time uct="$upstream_connect_time" '
                    'uht="$upstream_header_time" urt="$upstream_response_time"';

access_log /var/log/nginx/access.log detailed;
```

### Health Checks

```bash
# Check if Nginx is responding
curl -I http://localhost/health

# Check SSL certificate
echo | openssl s_client -servername cloud.example.com -connect cloud.example.com:443 2>/dev/null | openssl x509 -noout -dates
```

## Troubleshooting

### 502 Bad Gateway

1. Verify backend services are running:
   ```bash
   docker compose -f ../ocis/docker-compose.yml ps
   ```

2. Check network connectivity:
   ```bash
   docker network inspect ocis-network
   ```

3. Test backend directly:
   ```bash
   docker compose exec nginx curl http://ocis:9200/healthz
   ```

4. Review Nginx error logs:
   ```bash
   docker compose logs nginx
   ```

### SSL Certificate Errors

```bash
# Verify certificate files exist
ls -la certs/

# Check certificate validity
openssl x509 -in certs/cert.pem -text -noout

# Test SSL configuration
docker compose exec nginx nginx -t
```

### Configuration Errors

```bash
# Test Nginx configuration
docker compose exec nginx nginx -t

# Reload configuration without restart
docker compose exec nginx nginx -s reload
```

### Performance Issues

1. Check Nginx resource usage:
   ```bash
   docker stats nginx
   ```

2. Review upstream response times in logs

3. Consider enabling caching

4. Adjust worker processes:
   ```nginx
   worker_processes auto;
   worker_connections 1024;
   ```

## Security

### Best Practices

1. **Always use HTTPS** in production
2. **Strong SSL configuration** (TLS 1.2+ only)
3. **Security headers** — HSTS, CSP, etc.
4. **Rate limiting** to prevent abuse
5. **Regular updates** of Nginx image
6. **Restrict admin endpoints** to internal networks
7. **Monitor access logs** for suspicious activity

### Firewall Configuration

```bash
# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Block direct access to backend services
sudo ufw deny 9200/tcp  # OCIS
sudo ufw deny 3900/tcp  # Garage
```

### IP Whitelisting

Restrict admin access:

```nginx
location /admin {
    allow 192.168.1.0/24;  # Local network
    allow 10.0.0.0/8;      # VPN
    deny all;
    
    proxy_pass http://ocis:9200;
}
```

### DDoS Protection

```nginx
# Connection limits
limit_conn_zone $binary_remote_addr zone=addr:10m;
limit_conn addr 10;

# Request rate limits
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
limit_req zone=api burst=20 nodelay;
```

## Backup

### Configuration Backup

```bash
# Backup Nginx configuration
tar -czf nginx-config-$(date +%Y%m%d).tar.gz nginx.conf conf.d/ certs/

# Backup logs
tar -czf nginx-logs-$(date +%Y%m%d).tar.gz logs/
```

## Adding New Services

To add a new application to the proxy:

1. Update `docker-compose.yml` to connect to the app's network
2. Add a new location block in `nginx.conf`:

```nginx
location /newapp {
    proxy_pass http://newapp:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

3. Reload Nginx:
```bash
docker compose exec nginx nginx -s reload
```

## Performance Tuning

### Worker Configuration

```nginx
worker_processes auto;  # One per CPU core
worker_rlimit_nofile 65535;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}
```

### Buffer Tuning

```nginx
http {
    client_body_buffer_size 128k;
    client_max_body_size 10G;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 16k;
}
```

### Keepalive Optimization

```nginx
http {
    keepalive_timeout 65;
    keepalive_requests 100;
    
    upstream ocis_backend {
        server ocis:9200;
        keepalive 32;
    }
}
```

## Resources

- [Nginx Documentation](https://nginx.org/en/docs/)
- [Nginx SSL Configuration](https://ssl-config.mozilla.org/)
- [Let's Encrypt](https://letsencrypt.org/)
- [SSL Labs Test](https://www.ssllabs.com/ssltest/)

## Updates

### Updating Nginx

```bash
# Pull latest image
docker compose pull

# Recreate container
docker compose up -d

# Verify version
docker compose exec nginx nginx -v
```

## Support

- **Documentation**: Check the [main docs](../docs/)
- **Issues**: [GitHub Issues](https://github.com/yourusername/docker-owncloud-garage/issues)
- **Nginx Docs**: [nginx.org](https://nginx.org/en/docs/)
