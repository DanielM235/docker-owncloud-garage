# Garage S3 Backend

Garage is a fully open-source, distributed, S3-compatible object storage system designed for self-hosting.

## Overview

This directory contains the Docker Compose configuration for the Garage S3 storage backend used by OCIS and potentially other applications.

## Features

- 🪣 **S3-compatible API** — Works with any S3-compatible application
- 🔄 **Distributed architecture** — Scale across multiple nodes
- 🔐 **Encrypted storage at rest** — Optional encryption support
- 📦 **Lightweight** — Written in Rust, minimal resource usage
- 🚀 **Production-ready** — Battle-tested in real deployments

## Quick Start

### 1. Configure Environment

```bash
cp .env.example .env
nano .env
```

Required environment variables:

```bash
# Garage Configuration
GARAGE_RPC_SECRET=your-secure-random-string-min-32-chars
GARAGE_ADMIN_TOKEN=your-admin-api-token
GARAGE_REGION=garage

# Storage
GARAGE_DATA_DIR=./data
GARAGE_META_DIR=./metadata

# Network
GARAGE_NETWORK=garage-network
```

### 2. Start Garage

```bash
docker compose up -d
```

### 3. Initialize Garage (First Time Only)

Run the initialization script to set up the first node:

```bash
./scripts/init-garage.sh
```

This script will:
- Connect to the Garage container
- Create the initial cluster layout
- Configure replication settings
- Create default buckets and keys

### 4. Verify Installation

```bash
# Check container status
docker compose ps

# View logs
docker compose logs -f

# Access Garage CLI
docker compose exec garage garage status
```

## Configuration

### Garage TOML Configuration

The main configuration file is `garage.toml`. Key sections:

```toml
[metadata_dir]
# Path where Garage stores metadata
data_dir = "/var/lib/garage/meta"

[data_dir]
# Path where Garage stores actual data
data_dir = "/var/lib/garage/data"
capacity = "100GB"

[replication]
# Replication settings
replication_mode = "3"  # 3 copies across nodes

[rpc]
# Cluster communication
rpc_secret = "your-rpc-secret"
bind_addr = "[::]:3901"

[s3_api]
# S3 API endpoint
api_bind_addr = "[::]:3900"
region = "garage"

[admin]
# Admin API
api_bind_addr = "[::]:3903"
admin_token = "your-admin-token"
```

### Docker Compose Structure

```yaml
services:
  garage:
    image: dxflrs/garage:latest
    container_name: garage-s3
    restart: unless-stopped
    networks:
      - garage-network
    ports:
      - "3900:3900"  # S3 API
      - "3902:3902"  # K2V API
      - "3903:3903"  # Admin API
    volumes:
      - ./data:/var/lib/garage/data
      - ./metadata:/var/lib/garage/meta
      - ./garage.toml:/etc/garage.toml:ro
    environment:
      RUST_LOG: garage=info

networks:
  garage-network:
    name: ${GARAGE_NETWORK}
    driver: bridge
```

## Usage

### Creating S3 Buckets

```bash
# Create a bucket
docker compose exec garage garage bucket create my-bucket

# Allow a key to access the bucket
docker compose exec garage garage bucket allow \
  --read --write my-bucket --key my-key-id
```

### Creating S3 Access Keys

```bash
# Create a new key
docker compose exec garage garage key create my-application

# This will output:
# Key ID: GKxxxx...
# Secret Key: xxxxxx...

# Import an existing key (optional)
docker compose exec garage garage key import \
  --access-key-id "ACCESS_KEY" \
  --secret-access-key "SECRET_KEY" \
  my-key-name
```

### Managing Cluster

```bash
# View cluster status
docker compose exec garage garage status

# View node information
docker compose exec garage garage node info

# View bucket list
docker compose exec garage garage bucket list

# View key list
docker compose exec garage garage key list
```

### Configuring OCIS to Use Garage

In your OCIS `.env` file, configure:

```bash
STORAGE_USERS_DRIVER=s3ng
STORAGE_USERS_S3NG_ENDPOINT=http://garage:3900
STORAGE_USERS_S3NG_REGION=garage
STORAGE_USERS_S3NG_ACCESS_KEY=your-access-key
STORAGE_USERS_S3NG_SECRET_KEY=your-secret-key
STORAGE_USERS_S3NG_BUCKET=ocis-data
```

## Multi-Node Setup

To run Garage in a distributed configuration:

### 1. Deploy Additional Nodes

Copy the `docker-compose.yml` to other servers and adjust:

```yaml
environment:
  GARAGE_NODE_ID: node2  # Unique per node
  GARAGE_BOOTSTRAP_PEERS: "node1-ip:3901"
```

### 2. Connect Nodes

On the first node, get the node ID:

```bash
docker compose exec garage garage node id
```

On additional nodes, connect to the cluster:

```bash
docker compose exec garage garage node connect <node1-id>@<node1-ip>:3901
```

### 3. Update Cluster Layout

After adding nodes, update the layout:

```bash
# Assign capacity to new node
docker compose exec garage garage layout assign \
  -c 100GB <node-id>

# Apply the layout
docker compose exec garage garage layout apply
```

## Monitoring

### Health Check

```bash
# Via Docker
docker compose exec garage garage health

# Via HTTP
curl http://localhost:3900/health
```

### Metrics

Garage exposes Prometheus metrics:

```bash
curl http://localhost:3903/metrics
```

### Logs

```bash
# Follow logs
docker compose logs -f

# View last 100 lines
docker compose logs --tail 100
```

## Backup and Recovery

### Backup Garage Data

```bash
# Stop Garage
docker compose down

# Backup data and metadata
tar -czf garage-backup-$(date +%Y%m%d).tar.gz data/ metadata/ garage.toml

# Restart Garage
docker compose up -d
```

### Restore from Backup

```bash
# Stop Garage
docker compose down

# Extract backup
tar -xzf garage-backup-YYYYMMDD.tar.gz

# Restart Garage
docker compose up -d
```

### Live Backup (Without Downtime)

```bash
# Sync data to backup location
rsync -av --progress data/ /backup/garage/data/
rsync -av --progress metadata/ /backup/garage/metadata/
```

## Troubleshooting

### Container Won't Start

Check logs:
```bash
docker compose logs garage
```

Common issues:
- RPC secret not set or too short (minimum 32 characters)
- Port conflicts (3900, 3902, 3903 already in use)
- Permission issues with data directories

### S3 Connection Errors

Verify:
1. Container is running: `docker compose ps`
2. Network connectivity: `docker network inspect garage-network`
3. Access keys are correct
4. Bucket permissions are set

### Performance Issues

- Check disk I/O: `docker stats garage`
- Review replication settings in `garage.toml`
- Ensure adequate disk space: `df -h`
- Monitor with Prometheus metrics

### Cluster Sync Issues

```bash
# Force resync
docker compose exec garage garage repair --all --yes
```

## Security

### Best Practices

1. **Change default secrets**: Generate strong RPC secret and admin token
2. **Network isolation**: Use Docker networks to isolate Garage
3. **Access control**: Create separate keys for each application
4. **Regular updates**: Keep Garage image updated
5. **Backup encryption**: Encrypt backups at rest

### Generating Secure Secrets

```bash
# RPC Secret (minimum 32 characters)
openssl rand -base64 32

# Admin Token
openssl rand -hex 32
```

### Firewall Configuration

If exposing Garage externally:

```bash
# Allow S3 API (if needed)
sudo ufw allow 3900/tcp

# Block admin API from external access
sudo ufw deny 3903/tcp
```

## Advanced Configuration

### Custom Storage Classes

Configure different storage tiers in `garage.toml`:

```toml
[[data_dir]]
path = "/var/lib/garage/ssd"
capacity = "50GB"

[[data_dir]]
path = "/mnt/hdd/garage"
capacity = "1TB"
```

### TLS/SSL for S3 API

Use Nginx or Traefik as a reverse proxy with SSL termination. See [../nginx/README.md](../nginx/README.md).

### Integration with Other Apps

Garage can serve multiple applications:

- **Immich**: Photo management
- **Paperless-ngx**: Document management
- **Nextcloud**: File sync and share
- **Mastodon**: Media storage

Each requires:
1. Separate bucket
2. Dedicated access key
3. Network connectivity

## Resources

- [Official Garage Documentation](https://garagehq.deuxfleurs.fr/documentation/)
- [Garage GitHub Repository](https://git.deuxfleurs.fr/Deuxfleurs/garage)
- [S3 API Compatibility](https://garagehq.deuxfleurs.fr/documentation/reference-manual/s3-compatibility/)

## Performance Tuning

### Recommended Specs

- **Single Node**: 2 CPU cores, 2GB RAM, SSD storage
- **Multi-Node**: 2+ CPU cores per node, 4GB+ RAM
- **Storage**: SSD recommended for metadata, HDD acceptable for data

### Optimization Tips

1. Use SSD for metadata directory
2. Enable compression for data at rest
3. Tune replication factor based on reliability needs
4. Use multiple data directories for parallel I/O
5. Monitor and adjust block sizes

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history and updates.

## Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/docker-owncloud-garage/issues)
- **Garage Community**: [Matrix Chat](https://matrix.to/#/#garage:deuxfleurs.fr)
- **Documentation**: Check the [main docs](../docs/)
