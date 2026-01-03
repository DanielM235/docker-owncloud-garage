# Docker Networking Guide

This document explains the Docker networking configuration for the ownCloud Infinite Scale + Garage deployment.

## Network Overview

The deployment uses three separate Docker bridge networks to isolate and connect services appropriately:

1. **proxy-network**: Public-facing network for Nginx
2. **ocis-network**: Internal network for OCIS
3. **garage-network**: Internal network for Garage S3

## Network Topology

```
Host Network
    │
    └─► proxy-network
            │
            └─► nginx ◄─┬─► ocis-network ─► ocis ◄─┐
                        │                           │
                        └─► garage-network ─────────┴─► garage
```

## Network Definitions

### proxy-network

**Purpose**: Entry point from the host to the container stack

```yaml
networks:
  proxy-network:
    name: proxy-network
    driver: bridge
```

**Connected Services**:
- nginx (entry point)

**Exposed Ports**:
- 80:80 (HTTP)
- 443:443 (HTTPS)

**Isolation**: Minimal - connects to host

### ocis-network

**Purpose**: Internal communication for OCIS

```yaml
networks:
  ocis-network:
    name: ocis-network
    driver: bridge
```

**Connected Services**:
- nginx (for routing)
- ocis (backend)

**Exposed Ports**: None (internal only)

**Isolation**: High - not directly accessible from host

### garage-network

**Purpose**: S3 storage backend communication

```yaml
networks:
  garage-network:
    name: garage-network
    driver: bridge
    external: false
```

**Connected Services**:
- nginx (optional - for direct S3 access)
- ocis (for storage operations)
- garage (storage backend)
- other-apps (optional - Immich, Paperless, etc.)

**Exposed Ports**: 
- 3900:3900 (S3 API - optional)
- 3903:3903 (Admin API - internal only)

**Isolation**: High - selective access only

## Network Communication Patterns

### User Request Flow

```
Internet
    │
    ▼
Host Network (port 443)
    │
    ▼
proxy-network
    │
    ▼
nginx container
    │
    ├─► ocis-network ─► ocis:9200
    │
    └─► garage-network ─► garage:3900 (optional direct access)
```

### OCIS Storage Flow

```
ocis container
    │
    ▼
garage-network
    │
    ▼
garage container (port 3900)
```

## Creating Networks

### Manual Creation

```bash
# Create proxy network
docker network create proxy-network

# Create OCIS network
docker network create ocis-network

# Create Garage network
docker network create garage-network
```

### Automatic Creation

Networks are automatically created when you run:

```bash
docker compose up -d
```

Docker Compose creates networks marked as `external: false` or not marked at all.

### Using External Networks

For networks that already exist:

```yaml
networks:
  garage-network:
    name: garage-network
    external: true  # Don't create, expect it to exist
```

## Network Inspection

### List All Networks

```bash
docker network ls
```

Expected output:
```
NETWORK ID     NAME              DRIVER    SCOPE
abc123...      proxy-network     bridge    local
def456...      ocis-network      bridge    local
ghi789...      garage-network    bridge    local
```

### Inspect a Network

```bash
# View network details
docker network inspect garage-network
```

Output shows:
- Connected containers
- IP address ranges
- Gateway configuration
- Driver options

### Check Container Connectivity

```bash
# See which networks a container is connected to
docker inspect ocis | grep -A 10 "Networks"
```

## Service Discovery

### DNS Resolution

Docker provides automatic DNS resolution for services:

```bash
# Inside the ocis container, you can reach garage by name
curl http://garage:3900

# Inside the nginx container, you can reach ocis by name
curl http://ocis:9200
```

### Service Names

Services are accessible by:
1. **Service name** from docker-compose.yml: `garage`, `ocis`, `nginx`
2. **Container name**: `garage-s3`, `ocis-server`, `nginx-proxy`
3. **IP address**: Automatically assigned by Docker

## Multi-Stack Networking

### Connecting Separate Compose Stacks

Since Garage, OCIS, and Nginx run in separate compose files, we need to connect them:

#### Step 1: Create Shared Networks

In the first stack (Garage):
```yaml
# garage/docker-compose.yml
networks:
  garage-network:
    name: garage-network
    driver: bridge
```

#### Step 2: Reference as External

In subsequent stacks (OCIS, Nginx):
```yaml
# ocis/docker-compose.yml
networks:
  garage-network:
    name: garage-network
    external: true  # Don't create, use existing
```

#### Step 3: Connect Services

```yaml
services:
  ocis:
    networks:
      - ocis-network
      - garage-network  # Connect to external network
```

## Network Security

### Isolation Best Practices

1. **Minimize exposed ports**: Only expose what's necessary
2. **Use internal networks**: Don't expose backend services to the host
3. **Separate concerns**: Different networks for different purposes
4. **Limit cross-network access**: Only connect services that need to communicate

### Firewall Configuration

On the host:

```bash
# Allow only HTTP and HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Block direct access to backend ports
sudo ufw deny 9200/tcp  # OCIS
sudo ufw deny 3900/tcp  # Garage S3
sudo ufw deny 3903/tcp  # Garage Admin
```

### Network Policies

While Docker doesn't have native network policies like Kubernetes, you can:

1. Use custom iptables rules
2. Deploy a service mesh (advanced)
3. Use Docker's built-in firewall features

## Troubleshooting Network Issues

### Can't Reach a Service

1. **Check if services are running**:
   ```bash
   docker compose ps
   ```

2. **Verify network connections**:
   ```bash
   docker network inspect garage-network
   ```

3. **Test DNS resolution**:
   ```bash
   docker compose exec ocis nslookup garage
   ```

4. **Test connectivity**:
   ```bash
   docker compose exec ocis curl http://garage:3900/health
   ```

### Network Already Exists Error

If you get "network already exists":

```bash
# Remove the network
docker network rm garage-network

# Or mark it as external in docker-compose.yml
networks:
  garage-network:
    external: true
```

### Container Can't Connect

Check firewall and network configuration:

```bash
# View iptables rules
sudo iptables -L -n

# Check Docker network driver
docker network inspect garage-network | grep Driver
```

### DNS Resolution Fails

```bash
# Check Docker DNS settings
docker compose exec ocis cat /etc/resolv.conf

# Test name resolution
docker compose exec ocis getent hosts garage
```

## Advanced Network Configuration

### Custom Subnet

Define a specific IP range:

```yaml
networks:
  garage-network:
    name: garage-network
    driver: bridge
    ipam:
      config:
        - subnet: 172.28.0.0/16
          gateway: 172.28.0.1
```

### Static IP Addresses

Assign fixed IPs to services:

```yaml
services:
  garage:
    networks:
      garage-network:
        ipv4_address: 172.28.0.10

networks:
  garage-network:
    ipam:
      config:
        - subnet: 172.28.0.0/16
```

### Network Aliases

Add alternative names for a service:

```yaml
services:
  garage:
    networks:
      garage-network:
        aliases:
          - s3.local
          - storage.local
```

Now accessible as:
- `http://garage:3900`
- `http://s3.local:3900`
- `http://storage.local:3900`

### MTU Configuration

For networks with specific MTU requirements:

```yaml
networks:
  garage-network:
    driver: bridge
    driver_opts:
      com.docker.network.driver.mtu: 1450
```

## Network Modes

### Bridge Mode (Default)

Used by all services in this deployment:

```yaml
services:
  ocis:
    networks:
      - ocis-network  # Bridge mode
```

**Pros**:
- Isolated from host
- Service discovery works
- Port mapping available

**Cons**:
- Small network overhead
- Requires explicit port exposure

### Host Mode (Not Recommended)

Directly use host network:

```yaml
services:
  ocis:
    network_mode: host
```

**Pros**:
- No network overhead
- Direct port access

**Cons**:
- No isolation
- Port conflicts possible
- No service discovery

### None Mode

No networking:

```yaml
services:
  utility:
    network_mode: none
```

## Multi-Host Networking

For distributed deployments, consider:

### Overlay Networks

Used with Docker Swarm:

```yaml
networks:
  garage-network:
    driver: overlay
    attachable: true
```

### External Network Solutions

- **Consul**: Service discovery
- **Weave Net**: Multi-host networking
- **Calico**: Network policies
- **Flannel**: Simple overlay network

## Performance Tuning

### Network Performance

```bash
# Check network throughput
docker run --rm --network garage-network alpine \
  sh -c 'apk add iperf3 && iperf3 -s'
```

### Reduce Latency

- Use SSD for Docker volumes
- Optimize Docker daemon settings
- Use host network for latency-sensitive services (carefully)

### Monitor Network Traffic

```bash
# Install monitoring
docker run -d --name netdata --network host netdata/netdata

# View real-time stats
docker stats
```

## Network Cleanup

### Remove Unused Networks

```bash
# Remove all unused networks
docker network prune

# Remove specific network
docker network rm garage-network
```

### Full Cleanup

```bash
# Stop all containers
docker compose down

# Remove networks
docker network prune -f

# Recreate from scratch
docker compose up -d
```

## Network Diagram with IPs

```
proxy-network (172.20.0.0/16)
├── nginx: 172.20.0.2

ocis-network (172.21.0.0/16)
├── nginx: 172.21.0.2
└── ocis: 172.21.0.3

garage-network (172.22.0.0/16)
├── nginx: 172.22.0.2 (optional)
├── ocis: 172.22.0.3
└── garage: 172.22.0.4
```

## Best Practices

1. **Use descriptive network names**: `garage-network` instead of `app-net`
2. **Document network purposes**: Add comments to docker-compose.yml
3. **Minimize network connections**: Only connect what needs to communicate
4. **Use external for shared networks**: Mark shared networks as external
5. **Test connectivity**: Always verify services can reach each other
6. **Monitor network health**: Use tools like `docker stats` and `netdata`
7. **Plan IP ranges**: Use different subnets for each network
8. **Secure exposed ports**: Only expose what's absolutely necessary

## References

- [Docker Networking Overview](https://docs.docker.com/network/)
- [Docker Compose Networking](https://docs.docker.com/compose/networking/)
- [Bridge Network Driver](https://docs.docker.com/network/bridge/)
- [Network Plugins](https://docs.docker.com/engine/extend/plugins_network/)
