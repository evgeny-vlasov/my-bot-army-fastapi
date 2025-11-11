# FastAPI Deployment Guide

Complete deployment workflow for My Bot Army FastAPI application.

## Overview

This guide covers deploying the FastAPI-based multi-bot platform from development to production, including database setup, systemd configuration, and scaling considerations.

## Prerequisites

- Ubuntu 20.04+ or Debian 11+ server
- PostgreSQL 15+ with pgvector extension
- Python 3.11+
- Domain name (optional, for HTTPS)
- Anthropic API key

## Phase 1: Server Preparation

### Step 1: System Updates

```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install required system packages
sudo apt install -y python3 python3-pip python3-venv git postgresql postgresql-contrib build-essential
```

### Step 2: Install pgvector Extension

```bash
# Install pgvector
sudo apt install -y postgresql-15-pgvector

# Or build from source if not available
git clone --branch v0.5.0 https://github.com/pgvector/pgvector.git
cd pgvector
make
sudo make install
```

### Step 3: PostgreSQL Setup

```bash
# Switch to postgres user
sudo -u postgres psql

# In PostgreSQL prompt:
CREATE DATABASE my_bot_army;
CREATE USER botfarm WITH PASSWORD 'your_secure_password_here';
GRANT ALL PRIVILEGES ON DATABASE my_bot_army TO botfarm;
\c my_bot_army
CREATE EXTENSION vector;
\q
```

### Step 4: Create Application User

```bash
# Create dedicated user for running the application
sudo useradd -r -m -s /bin/bash botfarm
sudo mkdir -p /opt/my-bot-army-fastapi
sudo chown -R botfarm:botfarm /opt/my-bot-army-fastapi
```

## Phase 2: Application Deployment

### Step 1: Clone Repository

```bash
# Switch to botfarm user
sudo -u botfarm bash

# Clone the repository
cd /opt/my-bot-army-fastapi
git clone https://github.com/yourusername/my-bot-army-fastapi.git .
```

### Step 2: Python Environment Setup

```bash
# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

### Step 3: Environment Configuration

```bash
# Create .env file
cp .env.example .env
nano .env
```

Configure the following variables:

```bash
# Database
DATABASE_URL=postgresql+asyncpg://botfarm:your_secure_password_here@localhost/my_bot_army
DATABASE_POOL_SIZE=20
DATABASE_MAX_OVERFLOW=10

# API Keys
ANTHROPIC_API_KEY=sk-ant-your-api-key-here

# Security (generate with: openssl rand -hex 32)
SECRET_KEY=your-secret-key-here

# Application
APP_NAME="My Bot Army"
APP_VERSION="1.0.0"
DEBUG=False
LOG_LEVEL=INFO
```

Save and secure the file:

```bash
chmod 600 .env
exit  # Exit botfarm user
```

### Step 4: Initialize Database

```bash
sudo -u botfarm bash
cd /opt/my-bot-army-fastapi
source venv/bin/activate

# Run the database setup script
python test_setup.py
```

This will create all necessary tables and indexes.

## Phase 3: Production Setup

### Step 1: Create systemd Service

Create service file:

```bash
sudo nano /etc/systemd/system/my-bot-army.service
```

Add the following configuration:

```ini
[Unit]
Description=My Bot Army FastAPI Application
After=network.target postgresql.service
Requires=postgresql.service

[Service]
Type=notify
User=botfarm
Group=botfarm
WorkingDirectory=/opt/my-bot-army-fastapi
Environment="PATH=/opt/my-bot-army-fastapi/venv/bin"
Environment="PYTHONUNBUFFERED=1"
ExecStart=/opt/my-bot-army-fastapi/venv/bin/uvicorn app.main:app \
  --host 0.0.0.0 \
  --port 8000 \
  --workers 4 \
  --log-level info \
  --access-log
Restart=always
RestartSec=3

# Security settings
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/opt/my-bot-army-fastapi

# Logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=my-bot-army

[Install]
WantedBy=multi-user.target
```

### Step 2: Enable and Start Service

```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable service to start on boot
sudo systemctl enable my-bot-army

# Start the service
sudo systemctl start my-bot-army

# Check status
sudo systemctl status my-bot-army
```

Should show "active (running)" in green.

### Step 3: Verify Deployment

```bash
# Test health endpoint
curl http://localhost:8000/health

# Should return:
# {"status":"healthy","database":"connected","pgvector":"0.5.0"}

# Test API docs
curl http://localhost:8000/docs
```

## Phase 4: Reverse Proxy Setup (nginx)

### Step 1: Install nginx

```bash
sudo apt install -y nginx
```

### Step 2: Configure nginx

Create site configuration:

```bash
sudo nano /etc/nginx/sites-available/my-bot-army
```

Add configuration:

```nginx
server {
    listen 80;
    server_name api.yourdomain.com;  # Replace with your domain

    # Increase timeouts for long-running requests
    proxy_connect_timeout 600s;
    proxy_send_timeout 600s;
    proxy_read_timeout 600s;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (for future streaming)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    # Health check endpoint
    location /health {
        proxy_pass http://127.0.0.1:8000/health;
        access_log off;
    }
}
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/my-bot-army /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Step 3: Configure Firewall

```bash
# Allow SSH, HTTP, HTTPS
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### Step 4: SSL Certificate (Let's Encrypt)

```bash
# Install certbot
sudo apt install -y certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d api.yourdomain.com

# Auto-renewal is configured automatically
sudo certbot renew --dry-run
```

## Phase 5: Monitoring & Maintenance

### View Logs

```bash
# Real-time logs
sudo journalctl -u my-bot-army -f

# Last 100 lines
sudo journalctl -u my-bot-army -n 100

# Errors only
sudo journalctl -u my-bot-army -p err

# Logs from specific time
sudo journalctl -u my-bot-army --since "1 hour ago"
```

### Service Management

```bash
# Restart service
sudo systemctl restart my-bot-army

# Stop service
sudo systemctl stop my-bot-army

# Start service
sudo systemctl start my-bot-army

# Reload systemd after config changes
sudo systemctl daemon-reload
```

### Update Application

```bash
# Switch to botfarm user
sudo -u botfarm bash
cd /opt/my-bot-army-fastapi

# Pull latest changes
git pull origin main

# Update dependencies if needed
source venv/bin/activate
pip install -r requirements.txt

# Exit and restart service
exit
sudo systemctl restart my-bot-army
```

### Database Backups

```bash
# Create backup script
sudo nano /opt/my-bot-army-fastapi/backup.sh
```

Add:

```bash
#!/bin/bash
BACKUP_DIR="/opt/my-bot-army-fastapi/backups"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
pg_dump -U botfarm -h localhost my_bot_army | gzip > "$BACKUP_DIR/my_bot_army_$DATE.sql.gz"

# Keep only last 7 days
find "$BACKUP_DIR" -name "*.sql.gz" -mtime +7 -delete
```

Make executable and add to cron:

```bash
sudo chmod +x /opt/my-bot-army-fastapi/backup.sh
sudo crontab -e -u botfarm
```

Add line:

```
0 2 * * * /opt/my-bot-army-fastapi/backup.sh
```

## Phase 6: Performance Tuning

### Optimize PostgreSQL

Edit `/etc/postgresql/15/main/postgresql.conf`:

```bash
# Adjust based on your server RAM
shared_buffers = 256MB              # 25% of RAM
effective_cache_size = 1GB          # 50-75% of RAM
maintenance_work_mem = 128MB
work_mem = 16MB

# Connection pooling
max_connections = 100

# Logging
log_min_duration_statement = 1000   # Log slow queries (>1s)
```

Restart PostgreSQL:

```bash
sudo systemctl restart postgresql
```

### Adjust Worker Count

Edit systemd service to adjust workers based on CPU cores:

```bash
# Formula: (2 x $num_cores) + 1
# For 4 CPU cores:
--workers 9
```

### Enable Connection Pooling

Consider using PgBouncer for connection pooling:

```bash
sudo apt install -y pgbouncer
```

## Phase 7: Scaling Considerations

### Horizontal Scaling

To run multiple instances behind a load balancer:

1. Deploy to multiple servers using this guide
2. Use shared PostgreSQL database
3. Configure load balancer (nginx, HAProxy, or cloud LB)
4. Ensure session affinity if needed

### Database Scaling

For high traffic:

1. Enable PostgreSQL replication
2. Use read replicas for read-heavy operations
3. Consider managed PostgreSQL (AWS RDS, DigitalOcean, etc.)

### Monitoring Setup

Recommended tools:

- **Logs**: Centralized logging (ELK stack, Loki)
- **Metrics**: Prometheus + Grafana
- **Uptime**: UptimeRobot, Pingdom
- **APM**: Sentry for error tracking

## Troubleshooting

### Service Won't Start

```bash
# Check logs
sudo journalctl -u my-bot-army -n 50

# Common issues:
# - Wrong DATABASE_URL in .env
# - Missing API key
# - Port 8000 already in use
# - PostgreSQL not running
```

### Database Connection Errors

```bash
# Test PostgreSQL
sudo -u postgres psql -d my_bot_army -c "SELECT 1;"

# Check pgvector extension
sudo -u postgres psql -d my_bot_army -c "SELECT * FROM pg_extension WHERE extname='vector';"

# Verify user permissions
sudo -u postgres psql -d my_bot_army -c "\du botfarm"
```

### High Memory Usage

```bash
# Monitor resource usage
htop

# Reduce worker count in systemd service
# Adjust DATABASE_POOL_SIZE in .env
```

### API Errors

```bash
# Test endpoints directly
curl -X GET http://localhost:8000/health
curl -X GET http://localhost:8000/docs

# Check FastAPI validation errors in logs
sudo journalctl -u my-bot-army -f | grep ERROR
```

## Security Checklist

- [ ] Strong database password
- [ ] SECRET_KEY is randomly generated
- [ ] .env file has restricted permissions (600)
- [ ] Firewall configured (ufw)
- [ ] HTTPS enabled with valid certificate
- [ ] API rate limiting implemented (optional)
- [ ] Regular security updates: `sudo apt update && sudo apt upgrade`
- [ ] Backups automated and tested
- [ ] Non-root user (botfarm) runs application
- [ ] systemd security settings enabled

## Success Criteria

✅ Service starts without errors
✅ Health endpoint returns 200 OK
✅ API documentation accessible at /docs
✅ Database connections working
✅ pgvector extension enabled
✅ Chat endpoint responds with Claude messages
✅ Service restarts automatically on failure
✅ Service starts on boot
✅ HTTPS working (if configured)
✅ Logs accessible via journalctl

## Production URLs

After deployment:

- **API Base**: `https://api.yourdomain.com`
- **API Docs**: `https://api.yourdomain.com/docs`
- **Health Check**: `https://api.yourdomain.com/health`
- **Chat Widget**: `https://api.yourdomain.com/api/v1/widget/chat-widget/{bot_id}`

## Next Steps

1. **Authentication** - Implement JWT or API key authentication
2. **Rate Limiting** - Add slowapi or similar
3. **Caching** - Implement Redis for frequently accessed data
4. **CI/CD** - Automate deployments with GitHub Actions
5. **Monitoring** - Set up comprehensive monitoring
6. **Documentation** - Create client onboarding docs
7. **Testing** - Add automated tests and CI

---

**Deployment complete!** 🚀 Your FastAPI bot platform is production-ready.
