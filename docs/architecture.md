# System Architecture

This document provides a detailed overview of the system architecture for the ownCloud Infinite Scale + Garage deployment.

## High-Level Architecture

```
                 ┌──────────────────────────┐
                 │        Internet          │
                 └─────────────┬────────────┘
                               │
                        ┌──────▼──────┐
                        │    Nginx     │
                        │ (Port 80/443)│
                        └──────┬──────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
┌───────▼───────┐     ┌───────▼───────┐      ┌───────▼───────┐
│   OCIS Stack   │     │  Garage S3    │      │   Other Apps   │
│  (Port 9200)   │     │  (Port 3900)  │      │   (optional)   │
│ docker-compose │     │ docker-compose│      │ docker-compose │
└────────┬───────┘     └────────┬──────┘      └────────────────┘
         │                      │
         │     S3 API Calls     │
         └──────────────────────┘
```

## Component Overview

### 1. Nginx Reverse Proxy

**Purpose**: Unified entrypoint for all services

**Responsibilities**:
- SSL/TLS termination
- HTTP to HTTPS redirection
- Request routing to backend services
- Security headers injection
- Rate limiting and DDoS protection
- Static content caching

**Technology**: Nginx Alpine
**Ports**: 80 (HTTP), 443 (HTTPS)
**Networks**: proxy-network, ocis-network, garage-network

### 2. ownCloud Infinite Scale (OCIS)

**Purpose**: Cloud storage platform and user interface

**Responsibilities**:
- User authentication and authorization
- File management API
- WebDAV protocol support
- Web UI for file access
- Desktop/mobile client sync
- Metadata management
- Sharing and collaboration features

**Technology**: Go-based microservices architecture
**Port**: 9200
**Networks**: ocis-network, garage-network

**Key Services**:
- **Gateway**: API gateway and routing
- **IDM**: Identity management
- **Graph API**: Microsoft Graph API compatible
- **Storage**: File storage coordination
- **Frontend**: Web interface
- **WebDAV**: WebDAV protocol handler

### 3. Garage S3 Storage

**Purpose**: Distributed object storage backend

**Responsibilities**:
- S3-compatible object storage
- Data replication across nodes
- Data integrity verification
- Bucket management
- Access key management
- Metadata storage

**Technology**: Rust-based distributed storage
**Ports**: 
- 3900: S3 API
- 3902: K2V API (optional)
- 3903: Admin API
- 3901: RPC (inter-node communication)

**Networks**: garage-network

## Data Flow

### File Upload Flow

```
User Browser
    │
    ▼
Nginx (HTTPS)
    │
    ▼
OCIS (WebDAV/API)
    │
    ├─ Authenticate user
    ├─ Validate permissions
    ├─ Generate metadata
    │
    ▼
OCIS Storage Service
    │
    ▼
Garage S3 (S3 PUT)
    │
    ├─ Store object
    ├─ Generate ETag
    └─ Replicate (if multi-node)
```

### File Download Flow

```
User Browser
    │
    ▼
Nginx (HTTPS)
    │
    ▼
OCIS (WebDAV/API)
    │
    ├─ Authenticate user
    ├─ Verify permissions
    │
    ▼
OCIS Storage Service
    │
    ▼
Garage S3 (S3 GET)
    │
    ├─ Retrieve object
    └─ Stream to client
```

### Authentication Flow

```
User Login
    │
    ▼
OCIS Web Frontend
    │
    ▼
OCIS IDM Service
    │
    ├─ Verify credentials
    ├─ Generate JWT token
    └─ Return session
    │
    ▼
User Session Established
```

## Network Architecture

### Docker Networks

#### proxy-network
- **Purpose**: Nginx entry point
- **Connected Services**: nginx
- **Type**: Bridge network
- **Isolation**: Public-facing

#### ocis-network
- **Purpose**: OCIS internal communication
- **Connected Services**: nginx, ocis
- **Type**: Bridge network
- **Isolation**: Internal

#### garage-network
- **Purpose**: S3 storage communication
- **Connected Services**: nginx, ocis, garage, (other apps)
- **Type**: Bridge network
- **Isolation**: Internal

### Network Diagram

```
┌─────────────────────────────────────────────────┐
│          Host Network (ports 80, 443)           │
└───────────────────┬─────────────────────────────┘
                    │
        ┌───────────▼────────────┐
        │    proxy-network       │
        │                        │
        │  ┌──────────────────┐  │
        │  │      nginx       │  │
        │  └────┬───────┬─────┘  │
        └───────┼───────┼────────┘
                │       │
     ┌──────────┘       └──────────┐
     │                              │
┌────▼──────────┐          ┌───────▼─────────┐
│ ocis-network  │          │ garage-network  │
│               │          │                 │
│  ┌─────────┐  │          │  ┌───────────┐  │
│  │  ocis   ├──┼──────────┼─►│  garage   │  │
│  └─────────┘  │          │  └───────────┘  │
└───────────────┘          └─────────────────┘
```

## Storage Architecture

### Garage Storage Model

```
┌──────────────────────────────────────────┐
│           Garage Cluster                 │
│                                          │
│  ┌────────────┐      ┌────────────┐     │
│  │   Node 1   │◄────►│   Node 2   │     │
│  │            │      │            │     │
│  │  Metadata  │      │  Metadata  │     │
│  │  + Data    │      │  + Data    │     │
│  └────────────┘      └────────────┘     │
│                                          │
│  Replication Factor: 3                  │
│  Consistency: Eventually consistent     │
└──────────────────────────────────────────┘
```

### OCIS Storage Integration

```
OCIS Storage Service
    │
    ├─ Decomposed FS Layout
    │  (tree structure in S3)
    │
    ├─ Blob Storage
    │  (actual file content)
    │
    └─ Metadata
       (file attributes, versions)
```

### S3 Bucket Structure

```
ocis-data (bucket)
├── spaces/
│   ├── <space-id>/
│   │   ├── nodes/
│   │   │   └── <node-id>  (file metadata)
│   │   └── blobs/
│   │       └── <blob-id>  (file content)
│   └── ...
└── thumbnails/
    └── <thumb-id>
```

## Security Architecture

### Security Layers

```
┌─────────────────────────────────────┐
│  1. Network Layer (Firewall)        │
│     - Only 80/443 exposed           │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│  2. TLS/SSL Layer (Nginx)           │
│     - Certificate validation        │
│     - Encryption in transit         │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│  3. Application Layer (OCIS)        │
│     - Authentication (OAuth2/OIDC)  │
│     - Authorization (permissions)   │
│     - Session management            │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│  4. Storage Layer (Garage)          │
│     - Access key verification       │
│     - Bucket policies               │
│     - Encryption at rest (optional) │
└─────────────────────────────────────┘
```

### Authentication Flow

```
Client Request
    │
    ▼
Nginx (TLS termination)
    │
    ▼
OCIS Proxy Service
    │
    ├─ Check JWT token
    │  │
    │  ├─ Valid? ────► Allow
    │  │
    │  └─ Invalid? ──► Redirect to IDM
    │                      │
    │                      ▼
    │                 IDM Service
    │                      │
    │                      ├─ Verify credentials
    │                      ├─ Generate JWT
    │                      └─ Return token
    │
    ▼
Backend Service
```

## Scalability Considerations

### Horizontal Scaling

#### Garage Nodes
```
Single Node          Multi-Node Cluster
┌─────────┐         ┌─────────┬─────────┬─────────┐
│ Garage  │    →    │ Node 1  │ Node 2  │ Node 3  │
└─────────┘         └─────────┴─────────┴─────────┘
  1 copy               Replication Factor: 3
```

#### OCIS Instances
```
Single Instance      Load Balanced
┌─────────┐         ┌─────────┬─────────┬─────────┐
│  OCIS   │    →    │ OCIS 1  │ OCIS 2  │ OCIS 3  │
└─────────┘         └────┬────┴────┬────┴────┬────┘
                         │         │         │
                    ┌────▼─────────▼─────────▼────┐
                    │    Nginx Load Balancer      │
                    └─────────────────────────────┘
```

### Vertical Scaling

Resource allocation can be adjusted in docker-compose:

```yaml
services:
  ocis:
    deploy:
      resources:
        limits:
          cpus: '4'
          memory: 8G
        reservations:
          cpus: '2'
          memory: 4G
```

## High Availability Architecture

### Multi-Node Deployment

```
                    ┌─────────────┐
                    │  Load       │
                    │  Balancer   │
                    └──────┬──────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   ┌────▼────┐       ┌─────▼────┐      ┌─────▼────┐
   │ Nginx 1 │       │ Nginx 2  │      │ Nginx 3  │
   └────┬────┘       └─────┬────┘      └─────┬────┘
        │                  │                  │
   ┌────▼────┐       ┌─────▼────┐      ┌─────▼────┐
   │ OCIS 1  │       │ OCIS 2   │      │ OCIS 3   │
   └────┬────┘       └─────┬────┘      └─────┬────┘
        │                  │                  │
        └──────────┬───────┴──────┬───────────┘
                   │              │
              ┌────▼────┐    ┌────▼────┐
              │Garage 1 │◄──►│Garage 2 │
              └─────────┘    └─────────┘
```

## Monitoring and Observability

### Metrics Collection

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  Nginx   │────►│Prometheu │────►│ Grafana  │
│ (metrics)│     │   s      │     │(dashboar)│
└──────────┘     └────┬─────┘     └──────────┘
┌──────────┐          │
│  OCIS    │──────────┤
│ (metrics)│          │
└──────────┘          │
┌──────────┐          │
│  Garage  │──────────┘
│ (metrics)│
└──────────┘
```

### Logging Architecture

```
┌──────────┐
│  Nginx   │────┐
└──────────┘    │
                ├──►┌──────────┐     ┌──────────┐
┌──────────┐    │   │   Loki   │────►│ Grafana  │
│  OCIS    │────┤   │(log aggr)│     │(query UI)│
└──────────┘    │   └──────────┘     └──────────┘
                │
┌──────────┐    │
│  Garage  │────┘
└──────────┘
```

## Deployment Models

### Development

```
Single Server
├── Nginx (lightweight)
├── OCIS (minimal config)
└── Garage (single node, no replication)
```

### Production (Small)

```
Single Server
├── Nginx (SSL, caching)
├── OCIS (full features)
└── Garage (single node, encryption)
```

### Production (Large)

```
Multiple Servers
├── Load Balancer (external)
├── Nginx Cluster (3+ nodes)
├── OCIS Cluster (3+ nodes)
└── Garage Cluster (3+ nodes, multi-region)
```

## Backup Strategy

### Component Backup

```
┌─────────────┐
│   OCIS      │
│   Config    │──── Volume backup (tar/rsync)
└─────────────┘

┌─────────────┐
│   Garage    │
│   Metadata  │──── Volume backup (tar/rsync)
└─────────────┘

┌─────────────┐
│   Garage    │
│   Data      │──── S3 sync to backup storage
└─────────────┘

┌─────────────┐
│   Nginx     │
│   Config    │──── File backup
└─────────────┘
```

## Disaster Recovery

### Recovery Time Objectives (RTO)

- **Nginx**: < 5 minutes (quick restart)
- **OCIS**: < 15 minutes (config restore + restart)
- **Garage**: < 30 minutes (metadata restore + cluster rebuild)

### Recovery Point Objectives (RPO)

- **Daily full backups**: RPO = 24 hours
- **Continuous S3 sync**: RPO = minutes
- **Database backups**: RPO = 1 hour

## Integration Points

### External Services

```
┌───────────────┐
│   OCIS        │
├───────────────┤
│ • LDAP/AD     │◄──── External Auth
│ • OIDC        │◄──── SSO Provider
│ • SMTP        │◄──── Email Server
│ • Collabora   │◄──── Office Suite
│ • OnlyOffice  │◄──── Office Suite
└───────────────┘
```

### Multiple Applications on Garage

```
┌──────────┐
│  OCIS    │──┐
└──────────┘  │
              ├──►┌────────────┐
┌──────────┐  │   │   Garage   │
│  Immich  │──┤   │  S3 API    │
└──────────┘  │   └────────────┘
              │
┌──────────┐  │
│Paperless │──┘
└──────────┘

Each app uses:
- Separate bucket
- Separate access key
- Same storage backend
```

## Performance Considerations

### Bottleneck Analysis

1. **Network I/O**: Usually the first bottleneck
2. **Disk I/O**: Important for Garage metadata
3. **CPU**: Minimal for Nginx/OCIS, moderate for Garage
4. **Memory**: Important for caching

### Optimization Strategies

- Use SSD for Garage metadata
- Enable Nginx caching for static content
- Tune Docker resource limits
- Use connection pooling
- Enable compression

## Technology Stack Summary

| Component | Technology | Language | License |
|-----------|-----------|----------|---------|
| OCIS | ownCloud Infinite Scale | Go | Apache 2.0 |
| Garage | Garage Storage | Rust | AGPL-3.0 |
| Nginx | Nginx | C | BSD-like |
| Docker | Docker Engine | Go | Apache 2.0 |

## References

- [OCIS Architecture](https://doc.owncloud.com/ocis/next/architecture/)
- [Garage Architecture](https://garagehq.deuxfleurs.fr/documentation/design/)
- [Docker Networking](https://docs.docker.com/network/)
- [Nginx Architecture](https://www.nginx.com/blog/inside-nginx-how-we-designed-for-performance-scale/)
