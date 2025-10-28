# Infrastructure Design: Proxmox + TrueNAS Setup

## Overview
This document outlines a comprehensive infrastructure setup using Proxmox for virtualization and TrueNAS for storage, designed for AI workloads, data management, and monitoring.

## Architecture Principles

### 1. Container Strategy
- **LXC Containers**: Lightweight, fast startup, lower resource overhead
- **Docker-in-LXC**: Best of both worlds - LXC isolation + Docker ecosystem
- **Dedicated Services**: Each major service gets its own LXC for better isolation and management

### 2. Network Architecture
- **Tailscale**: Secure mesh networking for remote access
- **Internal Networks**: Isolated networks for different service tiers
- **Reverse Proxy**: Centralized SSL termination and routing

### 3. Storage Strategy
- **TrueNAS**: Centralized storage for all persistent data
- **NFS/iSCSI**: Shared storage for containers and VMs
- **Backup Strategy**: Automated backups to TrueNAS

## Proposed Infrastructure Layout

### Core Infrastructure LXC Containers

#### 1. Ollama LXC (ollama-01)
- **Purpose**: AI model serving and management
- **Configuration**: Git-managed configs for easy deployment
- **Resources**: 8GB RAM, 4 CPU cores, 50GB storage
- **Features**: 
  - Model management via Git
  - API access for other services
  - GPU passthrough if available

#### 2. AI Infrastructure LXC (ai-infra-01)
- **Purpose**: AI/ML workloads and applications
- **Configuration**: Docker-in-LXC setup
- **Resources**: 16GB RAM, 8 CPU cores, 100GB storage
- **Services**:
  - Jupyter notebooks
  - MLflow for experiment tracking
  - Custom AI applications
  - Model training environments

#### 3. Database LXC (db-01)
- **Purpose**: Centralized database services
- **Configuration**: Docker-in-LXC with persistent volumes
- **Resources**: 8GB RAM, 4 CPU cores, 200GB storage
- **Services**:
  - PostgreSQL (primary)
  - Redis (caching)
  - MongoDB (document storage)
  - InfluxDB (time-series data)

#### 4. Data/Knowledge LXC (data-01)
- **Purpose**: Data management and knowledge base
- **Configuration**: Docker-in-LXC with TrueNAS storage mounts
- **Resources**: 12GB RAM, 6 CPU cores, 500GB storage
- **Services**:
  - Nextcloud (file sharing)
  - Obsidian (knowledge management)
  - Wiki.js (documentation)
  - Calibre (ebook management)

#### 5. Tailscale Entrypoint LXC (tailscale-01)
- **Purpose**: Secure remote access and networking
- **Configuration**: Minimal LXC with Tailscale
- **Resources**: 2GB RAM, 2 CPU cores, 20GB storage
- **Features**:
  - Tailscale subnet router
  - VPN termination
  - Network monitoring

#### 6. Monitoring LXC (monitoring-01)
- **Purpose**: System and application monitoring
- **Configuration**: Docker-in-LXC with persistent metrics storage
- **Resources**: 8GB RAM, 4 CPU cores, 300GB storage
- **Services**:
  - Prometheus (metrics collection)
  - Grafana (visualization)
  - AlertManager (alerting)
  - Node Exporter (system metrics)

## Alternative Approaches & Best Practices

### 1. Storage Considerations
**Current Approach**: TrueNAS as central storage
**Alternative**: 
- Use TrueNAS for bulk storage only
- Local SSD storage for databases and high-IO workloads
- Implement tiered storage strategy

### 2. Container Orchestration
**Current Approach**: Individual LXC containers
**Alternative**: 
- Kubernetes cluster for better orchestration
- Docker Swarm for simpler container management
- Consider if you need auto-scaling and service discovery

### 3. Database Strategy
**Current Approach**: Single database LXC
**Alternative**:
- Separate LXC for each database type
- Database clustering for high availability
- Consider managed database services

### 4. Backup Strategy
**Recommended**:
- Automated LXC snapshots
- Database dumps to TrueNAS
- 3-2-1 backup rule implementation
- Offsite backup to cloud storage

## Network Design

### Internal Networks
1. **Management Network**: 10.0.1.0/24 (Proxmox management)
2. **Services Network**: 10.0.2.0/24 (Internal services)
3. **Database Network**: 10.0.3.0/24 (Database traffic)
4. **Monitoring Network**: 10.0.4.0/24 (Monitoring services)

### Security Considerations
- Firewall rules between networks
- VPN access via Tailscale
- SSL/TLS termination
- Regular security updates

## Resource Allocation

### Proxmox Server 1 (Primary)
- **CPU**: 32 cores
- **RAM**: 128GB
- **Storage**: 2TB NVMe (OS + containers)

### Proxmox Server 2 (Secondary)
- **CPU**: 32 cores  
- **RAM**: 128GB
- **Storage**: 2TB NVMe (OS + containers)

### TrueNAS Server
- **Storage**: 20TB+ (RAID configuration)
- **Network**: 10Gbps connection to Proxmox
- **Backup**: Automated snapshots and replication

## Implementation Phases

### Phase 1: Foundation
1. Proxmox cluster setup
2. TrueNAS configuration
3. Network setup and security

### Phase 2: Core Services
1. Database LXC
2. Monitoring LXC
3. Tailscale entrypoint

### Phase 3: AI Infrastructure
1. Ollama LXC
2. AI Infrastructure LXC
3. Integration testing

### Phase 4: Data Management
1. Data/Knowledge LXC
2. Backup implementation
3. Performance optimization

## Monitoring and Maintenance

### Key Metrics
- Container resource usage
- Storage utilization
- Network performance
- Service availability

### Maintenance Tasks
- Weekly security updates
- Monthly backup verification
- Quarterly capacity planning
- Annual disaster recovery testing

## Cost Optimization

### Resource Efficiency
- Right-size containers based on actual usage
- Implement resource limits and monitoring
- Use TrueNAS compression and deduplication

### Energy Management
- Power management for idle containers
- Scheduled maintenance windows
- Efficient cooling strategies