# Contributing Guide

Thank you for considering contributing to this project! We welcome contributions of all kinds.

## Code of Conduct

Be respectful, inclusive, and professional in all interactions.

## How to Contribute

### Reporting Issues

1. **Search existing issues** first to avoid duplicates
2. **Use the issue template** (if available)
3. **Provide details**:
   - Clear description of the problem
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details (OS, Docker version, etc.)
   - Relevant logs

### Suggesting Features

1. **Open an issue** with the "enhancement" label
2. **Describe the use case** clearly
3. **Explain the benefits**
4. **Consider implementation** if possible

### Submitting Changes

#### 1. Fork and Clone

```bash
git clone https://github.com/yourusername/docker-owncloud-garage.git
cd docker-owncloud-garage
```

#### 2. Create a Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/issue-description
```

Branch naming:
- `feature/` for new features
- `fix/` for bug fixes
- `docs/` for documentation
- `refactor/` for code improvements

#### 3. Make Changes

- Follow the coding standards (see below)
- Write clear commit messages in English
- Test your changes thoroughly
- Update documentation if needed

#### 4. Commit Changes

```bash
git add .
git commit -m "Add clear description of changes"
```

**Commit message format**:
```
<type>: <short summary>

<optional detailed description>

<optional footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

Examples:
```
feat: add support for multi-node Garage setup

Add configuration and documentation for running Garage
in a distributed multi-node cluster.

Closes #42
```

```
fix: correct Nginx SSL configuration

Update nginx.conf to use stronger TLS settings
and fix certificate path issues.
```

#### 5. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Then open a Pull Request on GitHub.

**Pull Request Guidelines**:
- Use a clear, descriptive title
- Reference related issues (e.g., "Fixes #123")
- Describe what changed and why
- Include testing steps
- Add screenshots if relevant
- Update documentation

## Development Guidelines

### Language

- **All code, comments, and documentation MUST be in English**
- Use clear, descriptive names
- Comment non-obvious logic

### Docker Compose

- **NEVER use `version:` field** (deprecated in Compose v2+)
- Use 2-space indentation
- Order keys logically: services, networks, volumes
- Add comments for complex configurations
- Use environment variables for configuration

Good example:
```yaml
services:
  ocis:
    image: owncloud/ocis:latest
    container_name: ocis-server
    restart: unless-stopped
    networks:
      - ocis-network
    environment:
      OCIS_URL: ${OCIS_URL}
```

Bad example:
```yaml
version: '3.8'  # ❌ Don't use this
services:
  ocis:
      image: owncloud/ocis:latest  # ❌ Wrong indentation
```

### Configuration Files

- Provide `.env.example` for all services
- Document all variables
- Use secure defaults
- Never commit secrets

### Documentation

- Update README files when changing features
- Keep documentation in sync with code
- Add examples where helpful
- Use markdown formatting
- Include troubleshooting tips

### Testing

Before submitting:

1. **Test locally**:
   ```bash
   # Start services
   docker compose up -d
   
   # Check logs
   docker compose logs
   
   # Verify functionality
   curl http://localhost
   ```

2. **Test configuration**:
   ```bash
   # Nginx
   docker compose exec nginx nginx -t
   
   # Docker Compose
   docker compose config
   ```

3. **Check for errors**:
   ```bash
   docker compose logs | grep -i error
   ```

### Code Style

#### Shell Scripts
- Use `#!/bin/bash` shebang
- Include error handling (`set -e`)
- Add comments
- Quote variables: `"$var"`

Good:
```bash
#!/bin/bash
set -e

BACKUP_DIR="./backups"
DATE=$(date +%Y%m%d)

echo "Creating backup in $BACKUP_DIR..."
tar czf "$BACKUP_DIR/backup-$DATE.tar.gz" data/
```

#### YAML
- 2-space indentation
- No tabs
- Consistent formatting

#### Markdown
- Use headings hierarchy correctly
- Add blank lines between sections
- Use code blocks with language tags
- Keep lines reasonably short

## Project Structure

```
.
├── .github/
│   └── copilot-instructions.md  # AI development guide
├── docs/                         # Documentation
│   ├── architecture.md
│   ├── networking.md
│   ├── security.md
│   └── troubleshooting.md
├── garage/                       # Garage S3 service
│   ├── docker-compose.yml
│   ├── .env.example
│   ├── garage.toml
│   └── README.md
├── nginx/                        # Reverse proxy
│   ├── docker-compose.yml
│   ├── .env.example
│   ├── nginx.conf
│   └── README.md
├── ocis/                         # ownCloud Infinite Scale
│   ├── docker-compose.yml
│   ├── .env.example
│   └── README.md
├── .gitignore
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```

## Common Tasks

### Adding a New Service

1. Create directory: `mkdir newservice/`
2. Add `docker-compose.yml` (no `version:` field!)
3. Add `.env.example` with documented variables
4. Add `README.md` with setup instructions
5. Update main README.md
6. Update architecture documentation
7. Test integration

### Updating Dependencies

1. Update version in docker-compose.yml
2. Check release notes for breaking changes
3. Update documentation
4. Test thoroughly
5. Document in PR

### Improving Documentation

1. Keep language clear and concise
2. Add practical examples
3. Include troubleshooting tips
4. Update related docs
5. Check for broken links

## Review Process

1. **Maintainer reviews** PR
2. **CI checks** pass (if configured)
3. **Discussion** and feedback
4. **Changes requested** if needed
5. **Approval** and merge

## Questions?

- Open a **Discussion** for general questions
- Open an **Issue** for bugs or feature requests
- Check **existing documentation** first

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing! 🎉
