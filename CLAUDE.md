# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repo contains two Bitnami Helm charts for deploying PostgreSQL on Kubernetes, plus pre-pulled container images and chart archives for air-gapped deployments:

- **`postgresql-ha/`** — PostgreSQL HA chart (v16.3.2, PostgreSQL 17.6.0): uses Pgpool-II as connection proxy/load balancer and Repmgr for automatic failover. Deploys 4 nodes by default (1 Pgpool-II + 3 PostgreSQL+Repmgr).
- **`postgresql/`** — Standalone PostgreSQL chart (v18.5.14, PostgreSQL 18.3.0): simpler primary/replica topology without Pgpool-II or Repmgr. 2 nodes by default.
- **`compressions/images/`** — Pre-saved Docker images (`docker save` tarballs) for air-gapped installs.
- **`compressions/helm/`** — Packaged `.tgz` chart archives for air-gapped installs.

## Key Architectural Differences

| Feature | `postgresql-ha` | `postgresql` |
|---|---|---|
| Connection proxy | Pgpool-II | None |
| Failover | Repmgr (automatic) | Manual |
| Default node count | 4 | 2 |
| Image | `postgresql-repmgr` | `postgresql` |

## Common Helm Commands

```bash
# Lint a chart
helm lint postgresql-ha/
helm lint postgresql/

# Template rendering (dry-run)
helm template my-release postgresql-ha/ --values postgresql-ha/values.yaml
helm template my-release postgresql/ --values postgresql/values.yaml

# Install from local chart
helm install my-release postgresql-ha/ --namespace <ns> --create-namespace
helm install my-release postgresql/ --namespace <ns> --create-namespace

# Install from compressed archive (air-gapped)
helm install my-release compressions/helm/postgresql-ha-16.3.2.tgz
helm install my-release compressions/helm/postgresql-18.5.14.tgz

# Load pre-saved images into a local registry (air-gapped)
docker load -i compressions/images/postgresql-repmgr.tar
docker load -i compressions/images/pgpool.tar
docker load -i compressions/images/postgres-exporter.tar
docker load -i compressions/images/os-shell.tar
docker load -i compressions/images/postgresql.tar
```

## Chart Structure

Both charts follow the same Helm layout. The `postgresql-ha` chart has subdirectories under `templates/` for each component:

- `templates/pgpool/` — Pgpool-II Deployment, Service, ConfigMap, Secrets, NetworkPolicy, PDB
- `templates/postgresql/` — PostgreSQL StatefulSet (primary+replicas via Repmgr), headless Service, metrics Service, witness StatefulSet
- `templates/backup/` — CronJob and PVC for scheduled backups
- `templates/_helpers.tpl` — All named template helpers

The `postgresql` chart separates:
- `templates/primary/` — Primary StatefulSet, Services, ConfigMaps
- `templates/read/` — Read-replica StatefulSet and Services
- `templates/backup/` — Backup CronJob and PVC

Both charts depend on `charts/common/` (Bitnami common library) for shared helper templates.
