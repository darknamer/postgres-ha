# PostgreSQL Helm Charts (Air-Gap Ready)

This repository contains two Bitnami Helm charts for deploying PostgreSQL on Kubernetes, along with pre-pulled container images and chart archives for air-gapped environments.

## Repository Structure

```
.
├── postgresql-ha/          # HA chart: Pgpool-II + Repmgr (v16.3.2, PostgreSQL 17.6.0)
├── postgresql/             # Standalone chart: primary/replica (v18.5.14, PostgreSQL 18.3.0)
└── compressions/
    ├── helm/               # Packaged .tgz chart archives
    └── images/             # docker save tarballs for air-gapped installs
```

## Chart Comparison

| Feature            | `postgresql-ha`            | `postgresql`                    |
| ------------------ | -------------------------- | ------------------------------- |
| PostgreSQL version | 17.6.0                     | 18.3.0                          |
| Chart version      | 16.3.2                     | 18.5.14                         |
| Connection proxy   | Pgpool-II                  | None                            |
| Automatic failover | Repmgr                     | No                              |
| Default replicas   | 3 PostgreSQL + 1 Pgpool-II | 1 primary + 1 read replica      |
| Default PVC size   | 8Gi per node               | 8Gi                             |
| FIPS mode          | No                         | Yes (`defaultFips: restricted`) |

## postgresql-ha

Deploys a high-availability PostgreSQL cluster using:
- **Repmgr** — monitors the cluster and promotes a replica to primary on failure
- **Pgpool-II** — connection proxy that load-balances reads across replicas and handles failover transparently to clients

### Key values

```yaml
postgresql:
  replicaCount: 3        # minimum 3 for quorum
  username: ""
  password: ""
  database: ""
  repmgrUsername: ""
  repmgrPassword: ""

pgpool:
  replicaCount: 1
  adminUsername: ""
  adminPassword: ""

persistence:
  size: 8Gi
```

### Install

```bash
# From local chart
helm install my-release postgresql-ha/ --namespace pg --create-namespace

# From archive (air-gapped)
helm install my-release compressions/helm/postgresql-ha-16.3.2.tgz --namespace pg --create-namespace

# With custom values
helm install my-release postgresql-ha/ -f my-values.yaml --namespace pg --create-namespace
```

## postgresql

Deploys a simpler PostgreSQL cluster with a primary StatefulSet and optional read replicas. Includes FIPS-restricted mode by default.

### Key values

```yaml
auth:
  postgresPassword: ""
  username: ""
  password: ""
  database: ""

readReplicas:
  replicaCount: 1

primary:
  persistence:
    size: 8Gi
```

### Install

```bash
# From local chart
helm install my-release postgresql/ --namespace pg --create-namespace

# From archive (air-gapped)
helm install my-release compressions/helm/postgresql-18.5.14.tgz --namespace pg --create-namespace

# With custom values
helm install my-release postgresql/ -f my-values.yaml --namespace pg --create-namespace
```

## Air-Gapped Deployment

Pre-saved images are in `compressions/images/`. Load them into your local Docker daemon or push to a private registry before installing the chart.

```bash
# Load images
docker load -i compressions/images/postgresql-repmgr.tar   # for postgresql-ha
docker load -i compressions/images/pgpool.tar               # for postgresql-ha
docker load -i compressions/images/postgresql.tar           # for postgresql
docker load -i compressions/images/postgres-exporter.tar   # both charts (metrics)
docker load -i compressions/images/os-shell.tar             # both charts (init)

# Override registry in values
helm install my-release postgresql-ha/ \
  --set global.imageRegistry=my-registry.example.com \
  --namespace pg --create-namespace
```

## Common Helm Operations

```bash
# Lint
helm lint postgresql-ha/
helm lint postgresql/

# Dry-run / template rendering
helm template my-release postgresql-ha/ --values postgresql-ha/values.yaml
helm template my-release postgresql/ --values postgresql/values.yaml

# Upgrade
helm upgrade my-release postgresql-ha/ -f my-values.yaml --namespace pg

# Uninstall
helm uninstall my-release --namespace pg
```

## Images

| Image                       | Used by       | Tag                               |
| --------------------------- | ------------- | --------------------------------- |
| `bitnami/postgresql-repmgr` | postgresql-ha | `17.6.0-debian-12-r2`             |
| `bitnami/pgpool`            | postgresql-ha | `4.6.3-debian-12-r0`              |
| `bitnami/postgresql`        | postgresql    | `latest`                          |
| `bitnami/postgres-exporter` | both          | `0.17.1-debian-12-r16` / `latest` |
| `bitnami/os-shell`          | both          | `12-debian-12-r51` / `latest`     |
