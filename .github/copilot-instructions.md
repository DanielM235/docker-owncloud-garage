# Copilot Instructions for ownCloud Infinite Scale + Garage (S3) Deployment

## Project Overview

This repository provides a modular, production-ready Docker deployment for:
- **ownCloud Infinite Scale (OCIS)** - Modern Go-based cloud storage platform (Community Edition)
- **Garage** - Fully open-source, distributed, S3-compatible object storage system
- **Nginx** - Reverse proxy entrypoint for unified access

## Architecture Principles

### Modular Design
- OCIS and Garage run in **separate Docker Compose stacks**
- Each service is independently maintainable and upgradeable
- Garage S3 backend is reusable by other applications (Immich, Paperless, Nextcloud, etc.)
- Services communicate through a shared Docker network

### Network Architecture
```
Internet
   │
   ▼
Nginx (Reverse Proxy)
   │
   ├─→ OCIS Stack (docker-compose)
   ├─→ Garage S3 (docker-compose)
   └─→ Other apps (optional)
```

## Development Guidelines

### Language and Documentation
- **All code, comments, documentation, and commit messages MUST be in English**
- Use clear, descriptive variable and service names
- Document non-obvious configuration choices

### Docker Compose Standards
- **ALWAYS use the modern Docker Compose plugin format**
- **NEVER include a `version:` field in docker-compose.yml files**
- The `version:` field is deprecated in Docker Compose v2.x+
- Use the latest Compose specification features

### File Structure
```
.
├── garage/              # Garage S3 backend
│   ├── docker-compose.yml
│   ├── garage.toml      # Garage configuration
│   └── README.md
├── ocis/                # ownCloud Infinite Scale
│   ├── docker-compose.yml
│   ├── config/          # OCIS configuration
│   └── README.md
├── nginx/               # Reverse proxy
│   ├── docker-compose.yml
│   ├── nginx.conf
│   └── README.md
├── docs/                # Documentation
│   ├── architecture.md
│   ├── networking.md
│   ├── troubleshooting.md
│   └── security.md
└── README.md            # Main project documentation
```

## Key Features to Maintain

1. **Modularity**: Each service stack is independent
2. **Security**: Encrypted storage at rest (via Garage)
3. **Scalability**: Garage's distributed architecture
4. **Reusability**: S3 backend can serve multiple applications
5. **Simplicity**: Clean deployment and maintenance

## Docker Compose Best Practices

### Network Configuration
- Use external networks to connect separate compose stacks
- Name networks descriptively: `ocis-network`, `garage-network`, `proxy-network`
- Document which services connect to which networks

### Volume Management
- Use named volumes for persistent data
- Document volume purposes and backup requirements
- Prefer bind mounts only for configuration files

### Environment Variables
- Store sensitive data in `.env` files (gitignored)
- Provide `.env.example` files with documented placeholders
- Use clear variable names: `OCIS_DOMAIN`, `GARAGE_S3_ENDPOINT`, etc.

### Service Naming
- Use descriptive service names: `garage-s3`, `ocis-server`, `nginx-proxy`
- Prefix services with their stack name for clarity
- Keep container names consistent with service names

## Configuration Guidelines

### Garage S3
- Configure replication factor based on node count
- Set appropriate capacity for each storage node
- Use separate regions if deploying multi-site
- Document S3 access patterns and bucket policies

### ownCloud Infinite Scale
- Configure S3 backend to use Garage endpoint
- Set appropriate memory and CPU limits
- Document required environment variables
- Test all authentication methods

### Nginx
- Use meaningful upstream names
- Configure proper SSL/TLS settings
- Set appropriate timeouts for large file uploads
- Document routing rules and URL patterns

## Security Considerations

- Never commit secrets, passwords, or API keys
- Use strong passwords for all services
- Configure firewall rules appropriately
- Enable encryption for data at rest and in transit
- Regularly update base images and dependencies
- Document security assumptions and threat model

## Testing Approach

When modifying configurations:
1. Test each stack independently first
2. Verify network connectivity between stacks
3. Test reverse proxy routing
4. Validate S3 operations (PUT, GET, DELETE)
5. Verify OCIS can access Garage storage
6. Test with realistic file sizes and operations

## Common Development Tasks

### Adding a New Service
1. Create a new directory in the project root
2. Add docker-compose.yml (without `version:` field)
3. Configure network connectivity
4. Update Nginx routing if needed
5. Create comprehensive README.md
6. Update main documentation

### Modifying Compose Files
- Test changes in isolation before deploying
- Document breaking changes clearly
- Update README files accordingly
- Verify environment variable changes

### Updating Dependencies
- Check release notes for breaking changes
- Update one service at a time
- Test thoroughly after each update
- Document version compatibility

## Goals and Philosophy

This project aims to:
- Provide a **sovereign alternative to proprietary cloud storage** (and MinIO)
- Offer a **clean and maintainable deployment model**
- Make **self-hosting cloud storage simple and future-proof**
- Demonstrate **best practices for modular Docker deployments**

## Code Style

### Docker Compose YAML
- Use 2-space indentation
- Order keys logically: services, networks, volumes
- Group related environment variables
- Add comments for non-obvious configurations

### Configuration Files
- Use consistent formatting (TOML for Garage, YAML for OCIS)
- Document all non-default values
- Provide examples for common use cases

### Documentation
- Use clear headings and structure
- Include practical examples
- Add troubleshooting sections
- Keep README files concise and actionable

## Important Reminders

- 🚫 **DO NOT** use `version:` in docker-compose.yml files
- 📝 **DO** write everything in English
- 🔐 **DO** use environment variables for sensitive data
- 📚 **DO** document architectural decisions
- 🧩 **DO** maintain modular separation between stacks
- ✅ **DO** test changes thoroughly before committing
- 🌐 **DO** consider the project's reusability for other applications

## Resources

- [Docker Compose Specification](https://docs.docker.com/compose/compose-file/)
- [Garage Documentation](https://garagehq.deuxfleurs.fr/)
- [ownCloud Infinite Scale Docs](https://doc.owncloud.com/ocis/)
- [Nginx Reverse Proxy Guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
