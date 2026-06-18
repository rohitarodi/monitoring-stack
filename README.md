# Monitoring Stack

A self-contained monitoring stack using Prometheus, Grafana, and Alertmanager — runs entirely in Docker.

## Stack

| Service | Port | Purpose |
|---|---|---|
| Prometheus | 9090 | Metrics collection and alerting rules |
| Grafana | 3000 | Dashboards and visualization |
| Alertmanager | 9093 | Alert routing and notifications |
| Node Exporter | 9100 | Host system metrics (CPU, memory, disk) |
| Sample App | 8080 | Nginx instance used as a scrape target |

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Docker Compose](https://docs.docker.com/compose/)

## Quick Start

```bash
# Clone the repo
git clone https://github.com/rohitarodi/monitoring-stack.git
cd monitoring-stack

# Start all services
docker-compose up -d

# Check everything is running
docker-compose ps
```

## Project Structure

```
monitoring-stack/
├── docker-compose.yml                        # All service definitions
├── prometheus.yml                            # Prometheus scrape config and alertmanager connection
├── alert_rules.yml                           # Alerting rules (CPU, memory, disk)
├── alertmanager.yml                          # Alert routing and receiver config
├── nginx.conf                                # Nginx main config (sample app)
├── nginx_status.conf                         # Nginx stub_status endpoint for scraping
├── stress-test.sh                            # Stress test script to trigger alerts
└── grafana/
    ├── dashboards/
    │   └── system-overview.json              # Pre-built system dashboard
    └── provisioning/
        ├── datasources/
        │   └── prometheus.yml                # Auto-configures Prometheus datasource
        └── dashboards/
            └── dashboard.yml                 # Auto-loads dashboards from file
```

## Accessing the Services

| Service | URL | Credentials |
|---|---|---|
| Grafana | http://localhost:3000 | admin / admin123 |
| Prometheus | http://localhost:9090 | — |
| Alertmanager | http://localhost:9093 | — |
| Node Exporter | http://localhost:9100/metrics | — |
| Sample App | http://localhost:8080 | — |

## Alert Rules

Three rules are configured in `alert_rules.yml`:

| Alert | Condition | Severity | For |
|---|---|---|---|
| HighCPUUsage | CPU > 80% | warning | 2 min |
| HighMemoryUsage | Memory > 85% | critical | 5 min |
| DiskSpaceLow | Disk < 10% free | critical | 1 min |

Check active alerts at: `http://localhost:9090/alerts`

## Stress Testing

Trigger alerts manually using the included script. Requires Git Bash or WSL, with `jq` installed and Docker running.

```bash
# Install jq (Git Bash)
curl -L -o /usr/local/bin/jq https://github.com/jqlang/jq/releases/latest/download/jq-windows-amd64.exe
chmod +x /usr/local/bin/jq

# Run the stress test
bash stress-test.sh
```

The script stresses CPU and memory for ~5 minutes, polls Prometheus every 30 seconds for firing alerts, then cleans up.

## Grafana Dashboard

A System Overview dashboard is pre-provisioned automatically on startup. It shows CPU and memory usage panels powered by node-exporter metrics.

To import it manually via the API:

```bash
curl -X POST -H "Content-Type: application/json" \
  -d @grafana/dashboards/system-overview.json \
  -u admin:admin123 \
  http://localhost:3000/api/dashboards/db
```

## Stopping the Stack

```bash
# Stop all containers
docker-compose down

# Stop and remove all data volumes
docker-compose down -v
```
