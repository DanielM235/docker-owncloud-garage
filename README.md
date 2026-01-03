# ownCloud Infinite Scale + Garage (S3) — Modular Docker Deployment

A clean, modular, and production-ready Docker setup for deploying ownCloud Infinite Scale with Garage S3 storage backend.

## Overview

This repository provides a fully containerized deployment of:

- **[ownCloud Infinite Scale (OCIS)](https://owncloud.com/infinite-scale/)** — Modern, fast, Go-based cloud storage platform (Community Edition)
- **[Garage](https://garagehq.deuxfleurs.fr/)** — Fully open-source, distributed, S3-compatible object storage system
- **Nginx** — Reverse proxy entrypoint for unified access

## ✨ Key Features

- 🧩 **Modular architecture**: OCIS and Garage run independently in separate Docker Compose stacks
- 🪣 **Garage S3 backend**: Resilient, distributed, open-source object storage
- 🔐 **Encrypted storage at rest** (via Garage)
- 🚀 **OCIS**: Modern, fast, and lightweight cloud platform
- 🌐 **Nginx reverse proxy** with clean routing
- 🐳 **Fully containerized** and easy to deploy
- 📦 **Reusable S3 backend** for other apps (Immich, Paperless, Nextcloud, etc.)

## 🎯 Goals

- Provide a **robust and sovereign alternative** to proprietary cloud storage and MinIO
- Offer a **clean and maintainable deployment model**
- Make **self-hosting cloud storage simple and future-proof**

## 📁 Repository Structure

```
.
├── garage/              # Garage S3 backend (docker-compose + config)
├── ocis/                # ownCloud Infinite Scale (docker-compose + config)
├── nginx/               # Reverse proxy configuration
├── docs/                # Architecture, networking, troubleshooting, security
└── README.md            # This file
```

## 🏗️ Architecture

```
                 ┌──────────────────────────┐
                 │        Internet          │
                 └─────────────┬────────────┘
                               │
                        ┌──────▼──────┐
                        │    Nginx     │
                        └──────┬──────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
┌───────▼───────┐     ┌───────▼───────┐      ┌───────▼───────┐
│   OCIS Stack   │     │  Garage S3    │      │   Other apps   │
│ (docker-compose)│     │ (docker-compose)│    │  (optional)    │
└────────────────┘     └────────────────┘      └────────────────┘
```

The architecture is intentionally **decoupled**:
- Garage and OCIS run in separate Docker Compose stacks
- Each service can be maintained, upgraded, and scaled independently
- Services communicate through shared Docker networks
- The Garage S3 backend can serve multiple applications simultaneously

## 🚀 Quick Start

### Prerequisites

- Docker Engine 20.10+ with Compose plugin v2.x
- At least 4GB RAM available
- 20GB+ disk space for data storage

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/docker-owncloud-garage.git
cd docker-owncloud-garage
```

### 2. Configure Environment Variables

Copy the example environment files and customize them:

```bash
# Garage configuration
cp garage/.env.example garage/.env
nano garage/.env

# OCIS configuration
cp ocis/.env.example ocis/.env
nano ocis/.env

# Nginx configuration
cp nginx/.env.example nginx/.env
nano nginx/.env
```

### 3. Start the Services

Start services in the following order:

```bash
# 1. Start Garage S3 backend
cd garage
docker compose up -d

# 2. Initialize Garage (first time only)
./scripts/init-garage.sh

# 3. Start OCIS
cd ../ocis
docker compose up -d

# 4. Start Nginx reverse proxy
cd ../nginx
docker compose up -d
```

### 4. Access Your Cloud

Open your browser and navigate to:
- **ownCloud**: `https://your-domain.com`
- **Garage Admin**: `https://your-domain.com/garage` (if configured)

Default OCIS credentials (change immediately):
- Username: `admin`
- Password: `admin`

## 📚 Documentation

- **[Architecture](docs/architecture.md)** — Detailed system design and component interaction
- **[Networking](docs/networking.md)** — Network configuration and Docker networking
- **[Security](docs/security.md)** — Security best practices and hardening
- **[Troubleshooting](docs/troubleshooting.md)** — Common issues and solutions

### Component Documentation

- **[Garage Setup](garage/README.md)** — Garage S3 backend configuration and management
- **[OCIS Setup](ocis/README.md)** — ownCloud Infinite Scale configuration
- **[Nginx Setup](nginx/README.md)** — Reverse proxy configuration

## 🔧 Common Operations

### View Logs

```bash
# Garage logs
cd garage && docker compose logs -f

# OCIS logs
cd ocis && docker compose logs -f

# Nginx logs
cd nginx && docker compose logs -f
```

### Update Services

```bash
# Update a specific service
cd <service-directory>
docker compose pull
docker compose up -d

# Check for updates
docker compose images
```

### Backup Data

```bash
# Backup Garage data
docker compose -f garage/docker-compose.yml exec garage-s3 garage bucket info

# Backup OCIS data
tar -czf ocis-backup-$(date +%Y%m%d).tar.gz ocis/data/

# Backup configuration
tar -czf config-backup-$(date +%Y%m%d).tar.gz */.env */config/
```

### Stop Services

```bash
# Stop all services
cd nginx && docker compose down
cd ../ocis && docker compose down
cd ../garage && docker compose down

# Stop and remove volumes (⚠️ deletes data)
docker compose down -v
```

## 🛠️ Advanced Configuration

### Scaling Garage Nodes

Garage supports distributed deployment across multiple nodes. See [garage/README.md](garage/README.md) for details.

### Adding S3-Compatible Applications

The Garage S3 backend can be used by other applications:

1. Create S3 credentials in Garage
2. Configure the application to use the Garage S3 endpoint
3. Connect the application to the `garage-network` Docker network

Examples: Immich, Paperless-ngx, Nextcloud, Mastodon, etc.

### Custom Domains and SSL

See [nginx/README.md](nginx/README.md) for configuring:
- Custom domain names
- Let's Encrypt SSL certificates
- Advanced routing rules

## 🐛 Troubleshooting

### OCIS Can't Connect to Garage

1. Verify Garage is running: `docker compose -f garage/docker-compose.yml ps`
2. Check network connectivity: `docker network inspect garage-network`
3. Verify S3 credentials in OCIS configuration
4. Check Garage logs: `docker compose -f garage/docker-compose.yml logs`

### Nginx Returns 502 Bad Gateway

1. Verify backend services are running
2. Check network configuration in Nginx
3. Review Nginx logs: `docker compose -f nginx/docker-compose.yml logs`
4. Ensure service names match in compose files

### Cannot Access Services Externally

1. Verify firewall rules allow ports 80/443
2. Check Nginx is listening on correct ports
3. Verify DNS records point to your server
4. Review SSL certificate configuration

For more issues, see [docs/troubleshooting.md](docs/troubleshooting.md).

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Write clear commit messages in English
4. Test your changes thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- [ownCloud](https://owncloud.com/) for Infinite Scale
- [Garage](https://garagehq.deuxfleurs.fr/) project by Deuxfleurs
- The open-source community

## 📞 Support

- **Issues**: Open an issue on GitHub
- **Discussions**: Use GitHub Discussions for questions
- **Documentation**: Check the [docs/](docs/) directory

## 🔗 Related Projects

- [OCIS Documentation](https://doc.owncloud.com/ocis/)
- [Garage Documentation](https://garagehq.deuxfleurs.fr/documentation/)
- [Docker Compose Docs](https://docs.docker.com/compose/)

---

**Note**: This is a community project and is not officially supported by ownCloud GmbH or the Garage team.
