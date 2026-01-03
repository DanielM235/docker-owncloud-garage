# Troubleshooting Guide

This guide helps you diagnose and resolve common issues with the ownCloud Infinite Scale + Garage deployment.

## Table of Contents

- [General Troubleshooting](#general-troubleshooting)
- [Nginx Issues](#nginx-issues)
- [OCIS Issues](#ocis-issues)
- [Garage Issues](#garage-issues)
- [Network Issues](#network-issues)
- [Storage Issues](#storage-issues)
- [Performance Issues](#performance-issues)
- [SSL/TLS Issues](#ssltls-issues)

## General Troubleshooting

### Check Service Status

```bash
# Check all services
docker compose -f garage/docker-compose.yml ps
docker compose -f ocis/docker-compose.yml ps
docker compose -f nginx/docker-compose.yml ps

# Check specific service
docker compose -f ocis/docker-compose.yml ps ocis
```

### View Logs

```bash
# Follow logs in real-time
docker compose -f <service>/docker-compose.yml logs -f

# View last 100 lines
docker compose -f <service>/docker-compose.yml logs --tail 100

# View logs for specific service
docker compose -f ocis/docker-compose.yml logs ocis

# Search logs for errors
docker compose -f ocis/docker-compose.yml logs | grep -i error
```

### Restart Services

```bash
# Restart specific service
docker compose -f <service>/docker-compose.yml restart

# Restart with clean start
docker compose -f <service>/docker-compose.yml down
docker compose -f <service>/docker-compose.yml up -d
```

### Check Resource Usage

```bash
# View resource usage
docker stats

# Check disk space
df -h

# Check memory
free -h

# Check Docker disk usage
docker system df
```

## Nginx Issues

### 502 Bad Gateway

**Symptoms**: Nginx returns HTTP 502 error

**Causes**:
- Backend service is down
- Network connectivity issues
- Backend service is overloaded

**Solutions**:

1. **Check if backend services are running**:
   ```bash
   docker compose -f ocis/docker-compose.yml ps
   docker compose -f garage/docker-compose.yml ps
   ```

2. **Test backend connectivity from Nginx**:
   ```bash
   docker compose -f nginx/docker-compose.yml exec nginx wget -O- http://ocis:9200/healthz
   ```

3. **Check network connectivity**:
   ```bash
   docker network inspect ocis-network
   docker network inspect garage-network
   ```

4. **Review Nginx error logs**:
   ```bash
   docker compose -f nginx/docker-compose.yml logs nginx | grep -i error
   ```

5. **Verify Nginx configuration**:
   ```bash
   docker compose -f nginx/docker-compose.yml exec nginx nginx -t
   ```

### 504 Gateway Timeout

**Symptoms**: Request times out after 60 seconds

**Solutions**:

1. **Increase timeout in nginx.conf**:
   ```nginx
   location / {
       proxy_read_timeout 300;
       proxy_connect_timeout 300;
       proxy_send_timeout 300;
   }
   ```

2. **Reload Nginx**:
   ```bash
   docker compose -f nginx/docker-compose.yml exec nginx nginx -s reload
   ```

### SSL Certificate Errors

**Symptoms**: Browser shows SSL warning

**Solutions**:

1. **Check certificate files exist**:
   ```bash
   ls -la nginx/certs/
   ```

2. **Verify certificate validity**:
   ```bash
   openssl x509 -in nginx/certs/cert.pem -text -noout -dates
   ```

3. **Check certificate matches key**:
   ```bash
   openssl x509 -in nginx/certs/cert.pem -noout -modulus | openssl md5
   openssl rsa -in nginx/certs/key.pem -noout -modulus | openssl md5
   ```

4. **Renew Let's Encrypt certificate**:
   ```bash
   sudo certbot renew --force-renewal
   ```

### Cannot Access Website

**Symptoms**: Can't reach https://cloud.example.com

**Solutions**:

1. **Check if Nginx is running**:
   ```bash
   docker compose -f nginx/docker-compose.yml ps
   ```

2. **Check port bindings**:
   ```bash
   docker ps | grep nginx
   netstat -tlnp | grep :443
   ```

3. **Test locally**:
   ```bash
   curl -I http://localhost
   curl -k -I https://localhost
   ```

4. **Check firewall**:
   ```bash
   sudo ufw status
   sudo iptables -L -n | grep -E "80|443"
   ```

5. **Verify DNS resolution**:
   ```bash
   nslookup cloud.example.com
   dig cloud.example.com
   ```

## OCIS Issues

### Cannot Login

**Symptoms**: Login fails with incorrect credentials

**Solutions**:

1. **Verify admin password**:
   ```bash
   cat ocis/.env | grep OCIS_ADMIN_PASSWORD
   ```

2. **Reset admin password**:
   ```bash
   # Stop OCIS
   docker compose -f ocis/docker-compose.yml down
   
   # Update .env file
   nano ocis/.env
   
   # Start OCIS
   docker compose -f ocis/docker-compose.yml up -d
   ```

3. **Check IDM service**:
   ```bash
   docker compose -f ocis/docker-compose.yml logs ocis | grep -i idm
   ```

4. **Verify JWT secret is set**:
   ```bash
   cat ocis/.env | grep OCIS_JWT_SECRET
   ```

### Files Won't Upload

**Symptoms**: File upload fails or times out

**Solutions**:

1. **Check Garage connectivity**:
   ```bash
   docker compose -f ocis/docker-compose.yml exec ocis sh -c \
     'wget -O- http://garage:3900'
   ```

2. **Verify S3 credentials**:
   ```bash
   cat ocis/.env | grep STORAGE_USERS_S3NG
   ```

3. **Test S3 connection**:
   ```bash
   docker compose -f ocis/docker-compose.yml exec ocis sh -c \
     'apk add aws-cli && aws s3 ls --endpoint-url http://garage:3900'
   ```

4. **Check file size limits** in Nginx:
   ```nginx
   client_max_body_size 10G;
   ```

5. **Review OCIS logs**:
   ```bash
   docker compose -f ocis/docker-compose.yml logs ocis | grep -i "storage"
   ```

### OCIS Won't Start

**Symptoms**: Container exits immediately or restarts continuously

**Solutions**:

1. **Check logs for errors**:
   ```bash
   docker compose -f ocis/docker-compose.yml logs ocis
   ```

2. **Common errors**:
   - **Missing environment variables**: Check `.env` file
   - **Port conflicts**: Change port in docker-compose.yml
   - **Volume permissions**: Fix with `sudo chown -R $USER:$USER ocis/`

3. **Verify configuration**:
   ```bash
   docker compose -f ocis/docker-compose.yml config
   ```

4. **Start in foreground** for debugging:
   ```bash
   docker compose -f ocis/docker-compose.yml up
   ```

### Sync Client Issues

**Symptoms**: Desktop client won't sync

**Solutions**:

1. **Verify OCIS URL**:
   ```bash
   curl https://cloud.example.com/status.php
   ```

2. **Check WebDAV endpoint**:
   ```bash
   curl -u admin:password https://cloud.example.com/remote.php/dav/files/admin/
   ```

3. **Review client logs**:
   - Windows: `%LOCALAPPDATA%\ownCloud\logs`
   - macOS: `~/Library/Application Support/ownCloud/logs`
   - Linux: `~/.local/share/ownCloud/logs`

## Garage Issues

### Garage Won't Start

**Symptoms**: Container exits immediately

**Solutions**:

1. **Check RPC secret length**:
   ```bash
   cat garage/.env | grep GARAGE_RPC_SECRET
   ```
   Must be at least 32 characters.

2. **Verify garage.toml**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage -c /etc/garage.toml status
   ```

3. **Check logs**:
   ```bash
   docker compose -f garage/docker-compose.yml logs garage
   ```

4. **Verify volume permissions**:
   ```bash
   ls -la garage/data garage/metadata
   ```

### S3 Connection Errors

**Symptoms**: "Unable to connect to S3 endpoint"

**Solutions**:

1. **Verify Garage is running**:
   ```bash
   docker compose -f garage/docker-compose.yml ps
   ```

2. **Test S3 API**:
   ```bash
   curl http://localhost:3900
   ```

3. **Check network**:
   ```bash
   docker network inspect garage-network
   ```

4. **Verify access keys**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage key list
   ```

5. **Test with AWS CLI**:
   ```bash
   aws s3 ls --endpoint-url http://localhost:3900 \
     --access-key-id GKxxx --secret-access-key xxx
   ```

### Cluster Synchronization Issues

**Symptoms**: Nodes can't communicate in multi-node setup

**Solutions**:

1. **Check cluster status**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage status
   ```

2. **Verify RPC connectivity**:
   ```bash
   telnet <node-ip> 3901
   ```

3. **Check RPC secret matches** across all nodes

4. **Rebuild cluster layout**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage layout show
   
   docker compose -f garage/docker-compose.yml exec garage \
     garage layout apply
   ```

### Storage Space Issues

**Symptoms**: "No space left on device"

**Solutions**:

1. **Check disk usage**:
   ```bash
   df -h
   docker system df
   ```

2. **Clean Docker volumes**:
   ```bash
   docker volume ls
   docker volume prune
   ```

3. **Check Garage capacity**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage node info
   ```

4. **Increase capacity** in garage.toml:
   ```toml
   [data_dir]
   capacity = "500GB"  # Increase this
   ```

## Network Issues

### Services Can't Reach Each Other

**Symptoms**: "Connection refused" or "Name resolution failed"

**Solutions**:

1. **Verify networks exist**:
   ```bash
   docker network ls
   ```

2. **Check network connections**:
   ```bash
   docker network inspect ocis-network
   docker network inspect garage-network
   ```

3. **Test DNS resolution**:
   ```bash
   docker compose -f ocis/docker-compose.yml exec ocis nslookup garage
   docker compose -f ocis/docker-compose.yml exec ocis ping -c 3 garage
   ```

4. **Recreate networks**:
   ```bash
   docker compose down
   docker network prune
   docker compose up -d
   ```

### Port Conflicts

**Symptoms**: "Port is already allocated"

**Solutions**:

1. **Find what's using the port**:
   ```bash
   sudo netstat -tlnp | grep :9200
   sudo lsof -i :9200
   ```

2. **Stop conflicting service**:
   ```bash
   sudo systemctl stop <service>
   ```

3. **Change port** in docker-compose.yml:
   ```yaml
   ports:
     - "9201:9200"  # Use different host port
   ```

## Storage Issues

### Bucket Not Found

**Symptoms**: "The specified bucket does not exist"

**Solutions**:

1. **List buckets**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage bucket list
   ```

2. **Create bucket**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage bucket create ocis-data
   ```

3. **Grant permissions**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage bucket allow --read --write ocis-data --key <key-id>
   ```

### File Corruption

**Symptoms**: Files are corrupted or unreadable

**Solutions**:

1. **Check Garage data integrity**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage repair --all
   ```

2. **Verify checksums**:
   ```bash
   docker compose -f garage/docker-compose.yml exec garage \
     garage bucket info ocis-data
   ```

3. **Restore from backup**:
   ```bash
   # Stop services
   docker compose -f garage/docker-compose.yml down
   
   # Restore data
   tar xzf garage-backup.tar.gz
   
   # Restart
   docker compose -f garage/docker-compose.yml up -d
   ```

## Performance Issues

### Slow Upload/Download

**Solutions**:

1. **Check network throughput**:
   ```bash
   docker stats
   ```

2. **Optimize Nginx buffering**:
   ```nginx
   proxy_buffering off;
   proxy_request_buffering off;
   ```

3. **Increase worker connections**:
   ```nginx
   worker_processes auto;
   worker_connections 4096;
   ```

4. **Check disk I/O**:
   ```bash
   iostat -x 1
   ```

5. **Use SSD** for Garage metadata

### High CPU Usage

**Solutions**:

1. **Identify resource hog**:
   ```bash
   docker stats
   top
   ```

2. **Limit container resources**:
   ```yaml
   services:
     ocis:
       deploy:
         resources:
           limits:
             cpus: '2'
             memory: 4G
   ```

3. **Scale horizontally** if needed

### High Memory Usage

**Solutions**:

1. **Check memory usage**:
   ```bash
   docker stats
   free -h
   ```

2. **Limit container memory**:
   ```yaml
   services:
     ocis:
       deploy:
         resources:
           limits:
             memory: 2G
   ```

3. **Adjust Garage settings** in garage.toml:
   ```toml
   [db_engine]
   lmdb_map_size = "1GB"  # Reduce if needed
   ```

## SSL/TLS Issues

### Mixed Content Warnings

**Symptoms**: Browser shows mixed content warning

**Solutions**:

1. **Ensure OCIS knows it's behind HTTPS**:
   ```bash
   OCIS_URL=https://cloud.example.com
   OCIS_INSECURE=false
   ```

2. **Check X-Forwarded-Proto header**:
   ```nginx
   proxy_set_header X-Forwarded-Proto $scheme;
   ```

### Certificate Expired

**Solutions**:

1. **Check expiry**:
   ```bash
   openssl x509 -in nginx/certs/cert.pem -noout -dates
   ```

2. **Renew Let's Encrypt**:
   ```bash
   sudo certbot renew
   ```

3. **Restart Nginx**:
   ```bash
   docker compose -f nginx/docker-compose.yml restart
   ```

## Diagnostic Commands

### Quick Health Check

```bash
#!/bin/bash
# health-check.sh

echo "=== Checking Services ==="
docker compose -f garage/docker-compose.yml ps
docker compose -f ocis/docker-compose.yml ps
docker compose -f nginx/docker-compose.yml ps

echo -e "\n=== Checking Networks ==="
docker network ls | grep -E "garage|ocis|proxy"

echo -e "\n=== Checking Disk Space ==="
df -h | grep -E "/$|/var/lib/docker"

echo -e "\n=== Checking Ports ==="
netstat -tlnp | grep -E ":80|:443|:9200|:3900"

echo -e "\n=== Recent Errors ==="
docker compose -f ocis/docker-compose.yml logs --tail 20 | grep -i error
docker compose -f garage/docker-compose.yml logs --tail 20 | grep -i error
docker compose -f nginx/docker-compose.yml logs --tail 20 | grep -i error
```

### Network Connectivity Test

```bash
#!/bin/bash
# network-test.sh

echo "=== Testing OCIS → Garage ==="
docker compose -f ocis/docker-compose.yml exec ocis \
  wget -qO- http://garage:3900

echo -e "\n=== Testing Nginx → OCIS ==="
docker compose -f nginx/docker-compose.yml exec nginx \
  wget -qO- http://ocis:9200/healthz

echo -e "\n=== Testing Nginx → Garage ==="
docker compose -f nginx/docker-compose.yml exec nginx \
  wget -qO- http://garage:3900
```

## Getting Help

If you can't resolve the issue:

1. **Gather information**:
   ```bash
   # Export logs
   docker compose -f ocis/docker-compose.yml logs > ocis-logs.txt
   docker compose -f garage/docker-compose.yml logs > garage-logs.txt
   docker compose -f nginx/docker-compose.yml logs > nginx-logs.txt
   
   # System info
   docker version > system-info.txt
   docker compose version >> system-info.txt
   uname -a >> system-info.txt
   ```

2. **Check documentation**:
   - [OCIS Docs](https://doc.owncloud.com/ocis/)
   - [Garage Docs](https://garagehq.deuxfleurs.fr/documentation/)
   - [This project's docs](../README.md)

3. **Search for similar issues**:
   - GitHub Issues
   - Community Forums
   - Stack Overflow

4. **Ask for help**:
   - Open a GitHub issue with logs
   - Join community chat
   - Post on forums with details

## Maintenance Commands

### Regular Maintenance

```bash
# Weekly: Update images
docker compose pull
docker compose up -d

# Monthly: Clean unused resources
docker system prune -a

# Daily: Check logs for errors
docker compose logs | grep -i error

# Weekly: Verify backups
ls -lh backups/
```

---

**Note**: Always backup before making significant changes!
