# Quick Start Guide

Get your ownCloud Infinite Scale + Garage deployment running in minutes!

## Prerequisites

- Docker Engine 20.10+ with Compose plugin v2.x
- At least 4GB RAM
- 20GB+ disk space
- Domain name (for production) or localhost (for testing)

## Installation Steps

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/docker-owncloud-garage.git
cd docker-owncloud-garage
```

### 2. Configure Garage

```bash
cd garage
cp .env.example .env
nano .env
```

Update these variables:
```bash
GARAGE_RPC_SECRET=<generate with: openssl rand -base64 48>
GARAGE_ADMIN_TOKEN=<generate with: openssl rand -hex 32>
```

Update `garage.toml`:
```toml
rpc_secret = "your-rpc-secret-from-env"
admin_token = "your-admin-token-from-env"
```

### 3. Start Garage

```bash
docker compose up -d
```

### 4. Initialize Garage

```bash
# Get node ID
docker compose exec garage garage node id

# Connect node (first time)
docker compose exec garage garage layout assign -z dc1 -c 100G <node-id>

# Apply layout
docker compose exec garage garage layout apply --version 1

# Create bucket
docker compose exec garage garage bucket create ocis-data

# Create access key for OCIS
docker compose exec garage garage key create ocis-app

# Note the Access Key ID and Secret Key shown!

# Grant permissions
docker compose exec garage garage bucket allow --read --write ocis-data --key <key-id>
```

### 5. Configure OCIS

```bash
cd ../ocis
cp .env.example .env
nano .env
```

Update these variables:
```bash
OCIS_URL=https://cloud.example.com  # or http://localhost:9200 for testing
OCIS_DOMAIN=cloud.example.com       # or localhost

OCIS_ADMIN_PASSWORD=<strong-secure-password>
OCIS_JWT_SECRET=<generate with: openssl rand -base64 32>

# S3 Configuration (from Garage setup above)
STORAGE_USERS_S3NG_ENDPOINT=http://garage:3900
STORAGE_USERS_S3NG_ACCESS_KEY=<from garage key create>
STORAGE_USERS_S3NG_SECRET_KEY=<from garage key create>
STORAGE_USERS_S3NG_BUCKET=ocis-data
```

### 6. Start OCIS

```bash
docker compose up -d
```

### 7. Setup Nginx (Production)

#### Generate SSL Certificates

**Option A: Let's Encrypt** (Production)
```bash
# Install certbot
sudo apt install certbot

# Get certificate
sudo certbot certonly --standalone -d cloud.example.com

# Copy certificates
cd ../nginx
mkdir -p certs
sudo cp /etc/letsencrypt/live/cloud.example.com/fullchain.pem certs/cert.pem
sudo cp /etc/letsencrypt/live/cloud.example.com/privkey.pem certs/key.pem
sudo chown $USER:$USER certs/*.pem
chmod 600 certs/*.pem
```

**Option B: Self-Signed** (Testing)
```bash
cd ../nginx
mkdir -p certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/key.pem \
  -out certs/cert.pem \
  -subj "/CN=localhost"
```

#### Configure Nginx

```bash
cp .env.example .env
nano .env
```

Update:
```bash
NGINX_DOMAIN=cloud.example.com  # or localhost
```

### 8. Start Nginx

```bash
docker compose up -d
```

### 9. Access Your Cloud

Open your browser:
- **Production**: `https://cloud.example.com`
- **Testing**: `http://localhost` (or `https://localhost` if using self-signed cert)

Login:
- Username: `admin`
- Password: `<your OCIS_ADMIN_PASSWORD>`

## Verification

### Check Services

```bash
# Check Garage
docker compose -f garage/docker-compose.yml ps
docker compose -f garage/docker-compose.yml logs

# Check OCIS
docker compose -f ocis/docker-compose.yml ps
docker compose -f ocis/docker-compose.yml logs

# Check Nginx
docker compose -f nginx/docker-compose.yml ps
docker compose -f nginx/docker-compose.yml logs
```

### Test Connectivity

```bash
# Test Garage S3
curl http://localhost:3900

# Test OCIS (internal)
docker compose -f ocis/docker-compose.yml exec ocis wget -qO- http://localhost:9200/healthz

# Test Nginx
curl -I https://cloud.example.com
```

## Quick Commands

### View Logs

```bash
# All services
docker compose -f garage/docker-compose.yml logs -f
docker compose -f ocis/docker-compose.yml logs -f
docker compose -f nginx/docker-compose.yml logs -f

# Specific service
docker compose -f ocis/docker-compose.yml logs -f ocis
```

### Restart Services

```bash
# Restart all
docker compose -f <service>/docker-compose.yml restart

# Restart specific
docker compose -f ocis/docker-compose.yml restart ocis
```

### Stop Services

```bash
# Stop all (in reverse order)
cd nginx && docker compose down
cd ../ocis && docker compose down
cd ../garage && docker compose down
```

### Update Services

```bash
cd <service>
docker compose pull
docker compose up -d
```

## Post-Installation

### Change Admin Password

1. Login to OCIS web interface
2. Go to Settings → Profile
3. Change password

### Create Users

1. Go to Settings → Accounts
2. Click "Add User"
3. Fill in details and save

### Setup Desktop Client

1. Download from: https://owncloud.com/desktop-app/
2. Install and launch
3. Enter server URL: `https://cloud.example.com`
4. Login with your credentials
5. Choose sync folder

## Troubleshooting

### Can't Login

```bash
# Verify admin password in .env
cat ocis/.env | grep OCIS_ADMIN_PASSWORD

# Check OCIS logs
docker compose -f ocis/docker-compose.yml logs ocis | grep -i error
```

### 502 Bad Gateway

```bash
# Check if OCIS is running
docker compose -f ocis/docker-compose.yml ps

# Test connectivity
docker compose -f nginx/docker-compose.yml exec nginx \
  wget -qO- http://ocis:9200/healthz
```

### Files Won't Upload

```bash
# Check Garage connection
docker compose -f ocis/docker-compose.yml exec ocis \
  wget -qO- http://garage:3900

# Verify S3 credentials
cat ocis/.env | grep STORAGE_USERS_S3NG
```

For more help, see [docs/troubleshooting.md](docs/troubleshooting.md)

## Next Steps

- [ ] Configure SSL auto-renewal
- [ ] Set up regular backups
- [ ] Configure email notifications
- [ ] Add additional users
- [ ] Install desktop/mobile clients
- [ ] Review security settings
- [ ] Set up monitoring

## Resources

- [Full Documentation](README.md)
- [Architecture Guide](docs/architecture.md)
- [Security Guide](docs/security.md)
- [Troubleshooting](docs/troubleshooting.md)
- [OCIS Documentation](https://doc.owncloud.com/ocis/)
- [Garage Documentation](https://garagehq.deuxfleurs.fr/)

---

**Need Help?** Open an issue on GitHub or check the [troubleshooting guide](docs/troubleshooting.md).
