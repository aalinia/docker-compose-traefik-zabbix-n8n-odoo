# Docker Compose Stack Documentation

A production-ready Docker Compose stack that runs multiple services behind Traefik v2:
- Traefik (reverse proxy with Let's Encrypt)
- Zabbix (server, web UI, agent) with PostgreSQL
- n8n with PostgreSQL
- Odoo with PostgreSQL

## Table of contents
- Quick start
- Prerequisites
- Architecture
- Services
- Adding new services
- Volumes
- Maintenance
- Troubleshooting
- Environment variables

## Quick start
1. Copy and edit environment file:
```shell
cp .env.example .env
# Edit .env with your DOMAIN, email, passwords and hostnames
```

2. Start the stack:
```shell
docker compose pull
docker compose up -d
```

3. Verify Traefik and service startup:
```shell
docker compose logs -f traefik
docker compose ps
docker compose logs -f zabbix-server
```

## Prerequisites
- Docker (>= 20.10) and Docker Compose (v2 recommended)
- A DNS A record for your DOMAIN pointing to the host running the stack
- Optional: firewall rules allowing HTTPS (443) and HTTP (80) to Traefik

Tip: keep .env.example in the repo as the canonical list of environment variables. Ensure TRAEFIK_DASH_USER and TRAEFIK_DASH_PASS_HASH are set before first start.

## Architecture
- Two isolated networks:
  - `proxy`: External-facing network where Traefik handles inbound connections
  - `backend`: Internal network for services and databases
- No services except Traefik expose host ports — all external access goes through Traefik and TLS via Let's Encrypt
- Named Docker volumes are used for persistence

## Services
- Traefik: entry point, automatic TLS, dashboard at `traefik.{DOMAIN}` (protected by basic auth)
- Zabbix: PostgreSQL, server, web UI (Nginx/PHP), agent — available at `{ZABBIX_HOST}`
- n8n: workflow automation backed by PostgreSQL — available at `{N8N_HOST}`
- Odoo: ERP backed by PostgreSQL — available at `{ODOO_HOST}`

## Adding New Services
- Add the service to the `services` section of docker-compose
- Connect it to the `backend` network
- Add Traefik labels to expose it, for example:
```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.<name>.rule=Host(`<subdomain.${DOMAIN}>`)"
  - "traefik.http.routers.<name>.entrypoints=websecure"
  - "traefik.http.routers.<name>.tls=true"
  - "traefik.http.services.<name>.loadbalancer.server.port=<internal-port>"
  - "traefik.docker.network=backend"
```

## Volumes
- `traefik_acme`: Let's Encrypt certificates
- `zabbix_pgdata`, `zabbix_server_data`, `zabbix_web_data`: Zabbix data
- `n8n_pgdata`, `n8n_data`: n8n data
- `odoo_pgdata`, `odoo_data`: Odoo data

## Maintenance
- Update images and restart:
```shell
docker compose pull
docker compose up -d
```
- Check logs:
```shell
docker compose logs -f [service]
```
- Access service shell:
```shell
docker compose exec [service] /bin/bash
```

## Troubleshooting
- Traefik certificates not issued: check DNS for DOMAIN, and Traefik logs for ACME errors.
- A service is unhealthy: `docker compose ps` then `docker compose logs [service]`.
- Database connection issues: verify credentials in `.env` and that services are on the `backend` network.

## Environment Variables
- Required:
  - `DOMAIN`, `TZ`
  - Traefik dashboard: `TRAEFIK_DASH_USER`, `TRAEFIK_DASH_PASS_HASH`
- Service-specific (examples):
  - Zabbix: `ZBX_DB_NAME`, `ZBX_DB_USER`, `ZBX_DB_PASS`, `ZABBIX_HOST`
  - n8n: `N8N_DB_NAME`, `N8N_DB_USER`, `N8N_DB_PASS`, `N8N_HOST`
  - Odoo: `ODOO_DB_NAME`, `ODOO_DB_USER`, `ODOO_DB_PASS`, `ODOO_HOST`

## Notes
- The stack is designed to be idempotent — restarting should not cause data loss if volumes and envs are preserved.
- For first-time setup, ensure Traefik credentials and email for Let's Encrypt are correctly configured.