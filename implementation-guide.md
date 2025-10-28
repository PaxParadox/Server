# Step-by-Step Infrastructure Implementation Guide

## Prerequisites
- 2x Proxmox servers configured and clustered
- TrueNAS server with shared storage configured
- Network infrastructure (switches, cables)
- Basic understanding of LXC, Docker, and Linux administration

## Phase 1: Foundation Setup

### Step 1.1: Proxmox Cluster Configuration
```bash
# On Proxmox Server 1 (Primary)
# Ensure cluster is properly configured
pvecm status

# Verify storage pools are accessible
pvesm status

# Check network configuration
ip addr show
```

### Step 1.2: TrueNAS Storage Setup
```bash
# On TrueNAS server
# Create datasets for different purposes
zfs create tank/infrastructure
zfs create tank/infrastructure/databases
zfs create tank/infrastructure/applications
zfs create tank/infrastructure/backups
zfs create tank/infrastructure/monitoring

# Set up NFS shares
# In TrueNAS Web UI:
# - Services > NFS > Enable
# - Create NFS shares for each dataset
# - Set appropriate permissions
```

### Step 1.3: Network Configuration
```bash
# Create VLANs and networks in Proxmox
# Go to Datacenter > Networks
# Create the following networks:
# - vmbr1: 10.0.1.0/24 (Management)
# - vmbr2: 10.0.2.0/24 (Services)
# - vmbr3: 10.0.3.0/24 (Database)
# - vmbr4: 10.0.4.0/24 (Monitoring)
```

## Phase 2: Core Services Implementation

### Step 2.1: Create Database LXC (db-01)

#### 2.1.1: Create LXC Container
```bash
# Create LXC container template
pct create 101 \
  --hostname db-01 \
  --memory 8192 \
  --cores 4 \
  --rootfs local-lvm:50 \
  --net0 name=eth0,bridge=vmbr2,ip=10.0.2.10/24,gw=10.0.2.1 \
  --net1 name=eth1,bridge=vmbr3,ip=10.0.3.10/24 \
  --unprivileged 1 \
  --features nesting=1 \
  --start 1 \
  ubuntu-22.04-standard_22.04-1_amd64.tar.zst
```

#### 2.1.2: Configure Database LXC
```bash
# Enter the container
pct enter 101

# Update system
apt update && apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Add user to docker group
usermod -aG docker root

# Create directory structure
mkdir -p /opt/databases/{postgresql,redis,mongodb,influxdb}
mkdir -p /opt/backups
mkdir -p /opt/scripts

# Create docker-compose.yml for databases
cat > /opt/databases/docker-compose.yml << 'EOF'
version: '3.8'

services:
  postgresql:
    image: postgres:15
    container_name: postgresql
    environment:
      POSTGRES_DB: maindb
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - /opt/backups:/backups
    ports:
      - "5432:5432"
    networks:
      - database_network
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    container_name: redis
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis_data:/data
    ports:
      - "6379:6379"
    networks:
      - database_network
    restart: unless-stopped

  mongodb:
    image: mongo:6
    container_name: mongodb
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_PASSWORD}
    volumes:
      - mongodb_data:/data/db
    ports:
      - "27017:27017"
    networks:
      - database_network
    restart: unless-stopped

  influxdb:
    image: influxdb:2.7
    container_name: influxdb
    environment:
      DOCKER_INFLUXDB_INIT_MODE: setup
      DOCKER_INFLUXDB_INIT_USERNAME: admin
      DOCKER_INFLUXDB_INIT_PASSWORD: ${INFLUX_PASSWORD}
      DOCKER_INFLUXDB_INIT_ORG: infrastructure
      DOCKER_INFLUXDB_INIT_BUCKET: metrics
    volumes:
      - influxdb_data:/var/lib/influxdb2
    ports:
      - "8086:8086"
    networks:
      - database_network
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:
  mongodb_data:
  influxdb_data:

networks:
  database_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
EOF

# Create environment file
cat > /opt/databases/.env << 'EOF'
POSTGRES_PASSWORD=your_secure_postgres_password
REDIS_PASSWORD=your_secure_redis_password
MONGO_PASSWORD=your_secure_mongo_password
INFLUX_PASSWORD=your_secure_influx_password
EOF

# Start databases
cd /opt/databases
docker-compose up -d

# Create backup script
cat > /opt/scripts/backup_databases.sh << 'EOF'
#!/bin/bash
BACKUP_DIR="/opt/backups"
DATE=$(date +%Y%m%d_%H%M%S)

# PostgreSQL backup
docker exec postgresql pg_dump -U admin maindb > $BACKUP_DIR/postgres_$DATE.sql

# MongoDB backup
docker exec mongodb mongodump --username admin --password $MONGO_PASSWORD --out $BACKUP_DIR/mongodb_$DATE

# Redis backup (copy RDB file)
docker cp redis:/data/dump.rdb $BACKUP_DIR/redis_$DATE.rdb

# InfluxDB backup
docker exec influxdb influx backup $BACKUP_DIR/influxdb_$DATE

# Cleanup old backups (keep 7 days)
find $BACKUP_DIR -name "*.sql" -mtime +7 -delete
find $BACKUP_DIR -name "mongodb_*" -mtime +7 -exec rm -rf {} \;
find $BACKUP_DIR -name "redis_*.rdb" -mtime +7 -delete
find $BACKUP_DIR -name "influxdb_*" -mtime +7 -exec rm -rf {} \;
EOF

chmod +x /opt/scripts/backup_databases.sh

# Add to crontab for daily backups
echo "0 2 * * * /opt/scripts/backup_databases.sh" | crontab -
```

### Step 2.2: Create Monitoring LXC (monitoring-01)

#### 2.2.1: Create LXC Container
```bash
# Create monitoring LXC
pct create 102 \
  --hostname monitoring-01 \
  --memory 8192 \
  --cores 4 \
  --rootfs local-lvm:100 \
  --net0 name=eth0,bridge=vmbr2,ip=10.0.2.20/24,gw=10.0.2.1 \
  --net1 name=eth1,bridge=vmbr4,ip=10.0.4.20/24 \
  --unprivileged 1 \
  --features nesting=1 \
  --start 1 \
  ubuntu-22.04-standard_22.04-1_amd64.tar.zst
```

#### 2.2.2: Configure Monitoring Stack
```bash
# Enter the container
pct enter 102

# Update system and install Docker
apt update && apt upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Create monitoring directory structure
mkdir -p /opt/monitoring/{prometheus,grafana,alertmanager,node_exporter}
mkdir -p /opt/monitoring/data/{prometheus,grafana}

# Create Prometheus configuration
cat > /opt/monitoring/prometheus/prometheus.yml << 'EOF'
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node_exporter:9100']

  - job_name: 'docker'
    static_configs:
      - targets: ['host.docker.internal:9323']

  - job_name: 'database-lxc'
    static_configs:
      - targets: ['10.0.2.10:9100']

  - job_name: 'ai-infra-lxc'
    static_configs:
      - targets: ['10.0.2.30:9100']

  - job_name: 'data-lxc'
    static_configs:
      - targets: ['10.0.2.40:9100']
EOF

# Create alert rules
cat > /opt/monitoring/prometheus/alert_rules.yml << 'EOF'
groups:
- name: infrastructure
  rules:
  - alert: HighCPUUsage
    expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage detected"
      description: "CPU usage is above 80% for more than 5 minutes"

  - alert: HighMemoryUsage
    expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High memory usage detected"
      description: "Memory usage is above 85% for more than 5 minutes"

  - alert: DiskSpaceLow
    expr: (1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)) * 100 > 90
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Disk space low"
      description: "Disk space is above 90% for more than 5 minutes"
EOF

# Create docker-compose.yml for monitoring
cat > /opt/monitoring/docker-compose.yml << 'EOF'
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'
    networks:
      - monitoring_network
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
      - GF_USERS_ALLOW_SIGN_UP=false
    networks:
      - monitoring_network
    restart: unless-stopped

  alertmanager:
    image: prom/alertmanager:latest
    container_name: alertmanager
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager:/etc/alertmanager
      - alertmanager_data:/alertmanager
    command:
      - '--config.file=/etc/alertmanager/alertmanager.yml'
      - '--storage.path=/alertmanager'
    networks:
      - monitoring_network
    restart: unless-stopped

  node_exporter:
    image: prom/node-exporter:latest
    container_name: node_exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    networks:
      - monitoring_network
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
  alertmanager_data:

networks:
  monitoring_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.21.0.0/16
EOF

# Create environment file
cat > /opt/monitoring/.env << 'EOF'
GRAFANA_PASSWORD=your_secure_grafana_password
EOF

# Start monitoring stack
cd /opt/monitoring
docker-compose up -d
```

### Step 2.3: Create Tailscale Entrypoint LXC (tailscale-01)

#### 2.3.1: Create LXC Container
```bash
# Create Tailscale LXC
pct create 103 \
  --hostname tailscale-01 \
  --memory 2048 \
  --cores 2 \
  --rootfs local-lvm:20 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --unprivileged 1 \
  --start 1 \
  ubuntu-22.04-standard_22.04-1_amd64.tar.zst
```

#### 2.3.2: Configure Tailscale
```bash
# Enter the container
pct enter 103

# Update system
apt update && apt upgrade -y

# Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

# Start Tailscale
tailscale up

# Configure as subnet router
echo 'net.ipv4.ip_forward = 1' >> /etc/sysctl.conf
echo 'net.ipv6.conf.all.forwarding = 1' >> /etc/sysctl.conf
sysctl -p

# Enable subnet routing
tailscale up --advertise-routes=10.0.0.0/8

# Create startup script
cat > /opt/startup.sh << 'EOF'
#!/bin/bash
# Enable IP forwarding
echo 1 > /proc/sys/net/ipv4/ip_forward
echo 1 > /proc/sys/net/ipv6/conf/all/forwarding

# Start Tailscale
tailscale up --advertise-routes=10.0.0.0/8
EOF

chmod +x /opt/startup.sh

# Add to systemd for auto-start
cat > /etc/systemd/system/tailscale-startup.service << 'EOF'
[Unit]
Description=Tailscale Startup
After=network.target

[Service]
Type=oneshot
ExecStart=/opt/startup.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF

systemctl enable tailscale-startup.service
```

## Phase 3: AI Infrastructure Implementation

### Step 3.1: Create Ollama LXC (ollama-01)

#### 3.1.1: Create LXC Container
```bash
# Create Ollama LXC
pct create 104 \
  --hostname ollama-01 \
  --memory 8192 \
  --cores 4 \
  --rootfs local-lvm:50 \
  --net0 name=eth0,bridge=vmbr2,ip=10.0.2.5/24,gw=10.0.2.1 \
  --unprivileged 1 \
  --features nesting=1 \
  --start 1 \
  ubuntu-22.04-standard_22.04-1_amd64.tar.zst
```

#### 3.1.2: Configure Ollama with Git Management
```bash
# Enter the container
pct enter 104

# Update system
apt update && apt upgrade -y

# Install Git and other dependencies
apt install -y git curl wget

# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Create configuration directory
mkdir -p /opt/ollama/{config,models,scripts}

# Clone your configuration repository
cd /opt/ollama
git clone https://github.com/yourusername/ollama-config.git config

# Create model management script
cat > /opt/ollama/scripts/manage_models.sh << 'EOF'
#!/bin/bash
CONFIG_DIR="/opt/ollama/config"
MODELS_DIR="/opt/ollama/models"

# Pull latest configuration
cd $CONFIG_DIR
git pull origin main

# Install/update models based on config
if [ -f "$CONFIG_DIR/models.txt" ]; then
    while IFS= read -r model; do
        echo "Installing model: $model"
        ollama pull "$model"
    done < "$CONFIG_DIR/models.txt"
fi

# Update model configurations
if [ -f "$CONFIG_DIR/ollama-config.json" ]; then
    cp "$CONFIG_DIR/ollama-config.json" /etc/ollama/
fi
EOF

chmod +x /opt/ollama/scripts/manage_models.sh

# Create systemd service for Ollama
cat > /etc/systemd/system/ollama.service << 'EOF'
[Unit]
Description=Ollama Service
After=network.target

[Service]
Type=simple
User=ollama
Group=ollama
ExecStart=/usr/local/bin/ollama serve
Restart=always
RestartSec=3
Environment="OLLAMA_HOST=0.0.0.0"
Environment="OLLAMA_ORIGINS=*"

[Install]
WantedBy=multi-user.target
EOF

# Create ollama user
useradd -r -s /bin/false ollama
mkdir -p /home/ollama/.ollama
chown -R ollama:ollama /home/ollama

# Start Ollama service
systemctl enable ollama
systemctl start ollama

# Set up automated model updates
echo "0 3 * * * /opt/ollama/scripts/manage_models.sh" | crontab -
```

### Step 3.2: Create AI Infrastructure LXC (ai-infra-01)

#### 3.2.1: Create LXC Container
```bash
# Create AI Infrastructure LXC
pct create 105 \
  --hostname ai-infra-01 \
  --memory 16384 \
  --cores 8 \
  --rootfs local-lvm:100 \
  --net0 name=eth0,bridge=vmbr2,ip=10.0.2.30/24,gw=10.0.2.1 \
  --unprivileged 1 \
  --features nesting=1 \
  --start 1 \
  ubuntu-22.04-standard_22.04-1_amd64.tar.zst
```

#### 3.2.2: Configure AI Infrastructure with Docker
```bash
# Enter the container
pct enter 105

# Update system
apt update && apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Install additional tools
apt install -y python3-pip git vim htop

# Create directory structure
mkdir -p /opt/ai/{jupyter,mlflow,apps,data,models}

# Create docker-compose.yml for AI services
cat > /opt/ai/docker-compose.yml << 'EOF'
version: '3.8'

services:
  jupyter:
    image: jupyter/datascience-notebook:latest
    container_name: jupyter
    ports:
      - "8888:8888"
    volumes:
      - ./jupyter:/home/jovyan/work
      - ./data:/home/jovyan/data
      - ./models:/home/jovyan/models
    environment:
      - JUPYTER_ENABLE_LAB=yes
      - JUPYTER_TOKEN=your_jupyter_token
    networks:
      - ai_network
    restart: unless-stopped

  mlflow:
    image: python:3.9-slim
    container_name: mlflow
    ports:
      - "5000:5000"
    volumes:
      - ./mlflow:/mlflow
    command: >
      bash -c "
        pip install mlflow psycopg2-binary &&
        mlflow server 
          --backend-store-uri postgresql://admin:password@10.0.2.10:5432/mlflow 
          --default-artifact-root /mlflow/artifacts 
          --host 0.0.0.0
      "
    networks:
      - ai_network
    restart: unless-stopped

  tensorboard:
    image: tensorflow/tensorflow:latest
    container_name: tensorboard
    ports:
      - "6006:6006"
    volumes:
      - ./logs:/logs
    command: tensorboard --logdir=/logs --host=0.0.0.0
    networks:
      - ai_network
    restart: unless-stopped

  airflow:
    image: apache/airflow:2.7.0
    container_name: airflow
    ports:
      - "8080:8080"
    environment:
      - AIRFLOW__CORE__EXECUTOR=LocalExecutor
      - AIRFLOW__DATABASE__SQL_ALCHEMY_CONN=postgresql://admin:password@10.0.2.10:5432/airflow
      - AIRFLOW__CORE__DAGS_ARE_PAUSED_AT_CREATION=true
      - AIRFLOW__CORE__LOAD_EXAMPLES=false
    volumes:
      - ./airflow/dags:/opt/airflow/dags
      - ./airflow/logs:/opt/airflow/logs
      - ./airflow/plugins:/opt/airflow/plugins
    networks:
      - ai_network
    restart: unless-stopped

networks:
  ai_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.22.0.0/16
EOF

# Start AI services
cd /opt/ai
docker-compose up -d

# Create sample Jupyter notebooks
mkdir -p /opt/ai/jupyter/{notebooks,scripts}
cat > /opt/ai/jupyter/notebooks/ai_workflow.ipynb << 'EOF'
{
 "cells": [
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# AI Workflow Example",
    "This notebook demonstrates basic AI workflows with Ollama integration."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "import requests\n",
    "import json\n",
    "\n",
    "# Connect to Ollama API\n",
    "ollama_url = \"http://10.0.2.5:11434/api/generate\"\n",
    "\n",
    "def query_ollama(prompt, model=\"llama2\"):\n",
    "    response = requests.post(ollama_url, json={\n",
    "        \"model\": model,\n",
    "        \"prompt\": prompt\n",
    "    })\n",
    "    return response.json()\n",
    "\n",
    "# Example usage\n",
    "result = query_ollama(\"Hello, how are you?\")\n",
    "print(result)"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 4
}
EOF
```

## Phase 4: Data Management Implementation

### Step 4.1: Create Data/Knowledge LXC (data-01)

#### 4.1.1: Create LXC Container
```bash
# Create Data/Knowledge LXC
pct create 106 \
  --hostname data-01 \
  --memory 12288 \
  --cores 6 \
  --rootfs local-lvm:100 \
  --net0 name=eth0,bridge=vmbr2,ip=10.0.2.40/24,gw=10.0.2.1 \
  --unprivileged 1 \
  --features nesting=1 \
  --start 1 \
  ubuntu-22.04-standard_22.04-1_amd64.tar.zst
```

#### 4.1.2: Configure Data Management Services
```bash
# Enter the container
pct enter 106

# Update system and install Docker
apt update && apt upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh

# Create directory structure
mkdir -p /opt/data/{nextcloud,obsidian,wiki,calibre,backups}

# Create docker-compose.yml for data services
cat > /opt/data/docker-compose.yml << 'EOF'
version: '3.8'

services:
  nextcloud:
    image: nextcloud:latest
    container_name: nextcloud
    ports:
      - "8080:80"
    volumes:
      - nextcloud_data:/var/www/html
      - /opt/data/nextcloud/config:/var/www/html/config
      - /opt/data/nextcloud/data:/var/www/html/data
    environment:
      - MYSQL_HOST=10.0.2.10
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - MYSQL_PASSWORD=${NEXTCLOUD_DB_PASSWORD}
      - NEXTCLOUD_ADMIN_USER=admin
      - NEXTCLOUD_ADMIN_PASSWORD=${NEXTCLOUD_ADMIN_PASSWORD}
    networks:
      - data_network
    restart: unless-stopped

  obsidian:
    image: ghcr.io/sytone/obsidian-remote:latest
    container_name: obsidian
    ports:
      - "8081:8080"
    volumes:
      - obsidian_data:/vault
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=UTC
    networks:
      - data_network
    restart: unless-stopped

  wiki:
    image: requarks/wiki:latest
    container_name: wiki
    ports:
      - "8082:3000"
    volumes:
      - wiki_data:/wiki/data
    environment:
      - DB_TYPE=postgres
      - DB_HOST=10.0.2.10
      - DB_PORT=5432
      - DB_USER=wiki
      - DB_PASS=${WIKI_DB_PASSWORD}
      - DB_NAME=wiki
    networks:
      - data_network
    restart: unless-stopped

  calibre:
    image: linuxserver/calibre:latest
    container_name: calibre
    ports:
      - "8083:8080"
      - "8084:8081"
    volumes:
      - calibre_data:/config
      - /opt/data/calibre/books:/books
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=UTC
    networks:
      - data_network
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    container_name: data_nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/ssl:/etc/nginx/ssl
    networks:
      - data_network
    restart: unless-stopped

volumes:
  nextcloud_data:
  obsidian_data:
  wiki_data:
  calibre_data:

networks:
  data_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.23.0.0/16
EOF

# Create environment file
cat > /opt/data/.env << 'EOF'
NEXTCLOUD_DB_PASSWORD=your_secure_nextcloud_db_password
NEXTCLOUD_ADMIN_PASSWORD=your_secure_nextcloud_admin_password
WIKI_DB_PASSWORD=your_secure_wiki_db_password
EOF

# Create Nginx configuration
mkdir -p /opt/data/nginx/ssl
cat > /opt/data/nginx/nginx.conf << 'EOF'
events {
    worker_connections 1024;
}

http {
    upstream nextcloud {
        server nextcloud:80;
    }
    
    upstream obsidian {
        server obsidian:8080;
    }
    
    upstream wiki {
        server wiki:3000;
    }
    
    upstream calibre {
        server calibre:8080;
    }

    server {
        listen 80;
        server_name data.yourdomain.com;
        
        location /nextcloud/ {
            proxy_pass http://nextcloud/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
        
        location /obsidian/ {
            proxy_pass http://obsidian/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
        
        location /wiki/ {
            proxy_pass http://wiki/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
        
        location /calibre/ {
            proxy_pass http://calibre/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
EOF

# Start data services
cd /opt/data
docker-compose up -d
```

## Phase 5: Integration and Testing

### Step 5.1: Configure Reverse Proxy
```bash
# Create a central reverse proxy LXC
pct create 107 \
  --hostname proxy-01 \
  --memory 2048 \
  --cores 2 \
  --rootfs local-lvm:20 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --net1 name=eth1,bridge=vmbr2,ip=10.0.2.1/24 \
  --unprivileged 1 \
  --start 1 \
  ubuntu-22.04-standard_22.04-1_amd64.tar.zst

# Enter the container
pct enter 107

# Install Nginx
apt update && apt upgrade -y
apt install -y nginx certbot python3-certbot-nginx

# Create main Nginx configuration
cat > /etc/nginx/sites-available/default << 'EOF'
server {
    listen 80;
    server_name yourdomain.com;
    
    # Redirect to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    
    # Monitoring
    location /grafana/ {
        proxy_pass http://10.0.2.20:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # AI Infrastructure
    location /jupyter/ {
        proxy_pass http://10.0.2.30:8888/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    location /mlflow/ {
        proxy_pass http://10.0.2.30:5000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # Data Services
    location /nextcloud/ {
        proxy_pass http://10.0.2.40:8080/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    location /obsidian/ {
        proxy_pass http://10.0.2.40:8081/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

# Enable site
ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/
nginx -t
systemctl restart nginx

# Get SSL certificate
certbot --nginx -d yourdomain.com
```

### Step 5.2: Create Backup and Maintenance Scripts
```bash
# Create backup script for all LXC containers
cat > /opt/backup_all.sh << 'EOF'
#!/bin/bash
BACKUP_DIR="/opt/backups"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup directory
mkdir -p $BACKUP_DIR/$DATE

# Backup all LXC containers
for container in 101 102 103 104 105 106 107; do
    echo "Backing up LXC $container..."
    pct stop $container
    pct backup $container $BACKUP_DIR/$DATE/lxc_${container}_${DATE}.tar.gz
    pct start $container
done

# Backup Proxmox configuration
cp /etc/pve/storage.cfg $BACKUP_DIR/$DATE/
cp /etc/pve/datacenter.cfg $BACKUP_DIR/$DATE/

# Cleanup old backups (keep 30 days)
find $BACKUP_DIR -name "lxc_*" -mtime +30 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete
EOF

chmod +x /opt/backup_all.sh

# Add to crontab for weekly backups
echo "0 1 * * 0 /opt/backup_all.sh" | crontab -
```

## Phase 6: Security and Hardening

### Step 6.1: Firewall Configuration
```bash
# Configure firewall rules for each LXC
# Example for database LXC (101)
pct exec 101 -- ufw enable
pct exec 101 -- ufw allow from 10.0.2.0/24 to any port 5432
pct exec 101 -- ufw allow from 10.0.2.0/24 to any port 6379
pct exec 101 -- ufw allow from 10.0.2.0/24 to any port 27017
pct exec 101 -- ufw allow from 10.0.2.0/24 to any port 8086
```

### Step 6.2: SSL/TLS Configuration
```bash
# Install certbot on each LXC that needs SSL
# Configure automatic certificate renewal
echo "0 12 * * * /usr/bin/certbot renew --quiet" | crontab -
```

## Monitoring and Maintenance

### Step 7.1: Set up Monitoring Dashboards
1. Access Grafana at `https://yourdomain.com/grafana/`
2. Default credentials: admin / your_secure_grafana_password
3. Import dashboard templates for:
   - LXC container monitoring
   - Docker container monitoring
   - Database performance
   - Network traffic

### Step 7.2: Create Maintenance Procedures
```bash
# Create maintenance script
cat > /opt/maintenance.sh << 'EOF'
#!/bin/bash
echo "Starting maintenance tasks..."

# Update all LXC containers
for container in 101 102 103 104 105 106 107; do
    echo "Updating LXC $container..."
    pct exec $container -- apt update && apt upgrade -y
done

# Restart services
pct exec 101 -- systemctl restart postgresql redis mongodb influxdb
pct exec 102 -- docker-compose restart
pct exec 103 -- systemctl restart tailscale
pct exec 104 -- systemctl restart ollama
pct exec 105 -- docker-compose restart
pct exec 106 -- docker-compose restart
pct exec 107 -- systemctl restart nginx

echo "Maintenance completed."
EOF

chmod +x /opt/maintenance.sh
```

## Troubleshooting Guide

### Common Issues and Solutions

1. **LXC Container Won't Start**
   - Check logs: `pct logs <container_id>`
   - Verify resource allocation
   - Check network configuration

2. **Docker Services Not Accessible**
   - Verify firewall rules
   - Check network connectivity
   - Review Docker logs: `docker logs <container_name>`

3. **Database Connection Issues**
   - Verify database is running
   - Check network connectivity
   - Review connection strings

4. **SSL Certificate Issues**
   - Verify domain DNS settings
   - Check certbot logs
   - Ensure ports 80/443 are accessible

## Performance Optimization

### Resource Monitoring
- Use Grafana dashboards to monitor resource usage
- Adjust LXC resource allocations based on actual usage
- Implement resource limits to prevent resource exhaustion

### Storage Optimization
- Use TrueNAS compression and deduplication
- Implement tiered storage strategy
- Regular cleanup of old logs and temporary files

### Network Optimization
- Use dedicated network interfaces for different traffic types
- Implement QoS rules for critical services
- Monitor network bandwidth usage

This comprehensive guide provides a solid foundation for your infrastructure setup. Each step is commented and explained to help you understand the purpose and implementation details.