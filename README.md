# Enterprise Monitoring and Logging Platform

A containerized infrastructure monitoring platform built with Docker Compose, Prometheus, Grafana, Node Exporter, and cAdvisor.

## Project Overview

This project demonstrates how to deploy and configure an infrastructure monitoring stack for collecting, querying, and visualizing system and Docker container metrics.

The platform is designed to run locally using Docker Compose, with resource limits to reduce its impact on the host environment.

## Technology Stack

- **Docker & Docker Compose** – Containerization and service orchestration
- **Prometheus** – Metrics collection and monitoring
- **Node Exporter** – Linux system metrics
- **cAdvisor** – Docker container metrics
- **Grafana** – Metrics visualization and dashboards

## Architecture

```text
                 Grafana
              localhost:3000
                    |
                    v
                Prometheus
              localhost:9090
                    |
          +---------+---------+
          |         |         |
          v         v         v
      Prometheus  Node      cAdvisor
       Metrics   Exporter   Container
                  Metrics    Metrics
```

## Monitoring Capabilities

The Grafana dashboard, Enterprise Infrastructure Monitoring, includes:

- CPU utilization
- Memory utilization
- Disk utilization
- System uptime
- Network inbound traffic
- Network outbound traffic

Container monitoring is integrated through cAdvisor, with metrics available for additional Grafana visualizations.

## Project Structure

```text
monitoring-and-logging-platform/
├── prometheus/
│   └── prometheus.yml
├── grafana/
├── loki/
├── alloy/
├── docker-compose.yml
├── .gitignore
└── README.md
```

## Deployment

### Prerequisites

- Docker Engine
- Docker Compose
- Linux or WSL2 environment

### Start the monitoring stack

```bash
docker compose up -d
```

### Verify running containers

```bash
docker compose ps
```

### Validate Prometheus configuration

```bash
docker exec monitoring-prometheus \
  promtool check config /etc/prometheus/prometheus.yml
```

## Accessing the Services

| Service | Local URL |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Node Exporter | http://localhost:9100 |
| cAdvisor | http://localhost:8080 |

## Resource Management

Container memory and CPU limits are configured in Docker Compose to help control resource consumption in a constrained development environment.

Prometheus data retention is configured for three days.

## Security Considerations

- Monitoring service ports are bound to localhost.
- Grafana credentials are not hardcoded in the published Compose file.
- Prometheus and Grafana data are stored in Docker named volumes.
- cAdvisor uses privileged access and host filesystem mounts; this configuration is intended for a trusted local lab environment, not direct production deployment.

## Future Enhancements

- Centralized log collection with Grafana Alloy and Loki
- Docker container CPU and memory dashboards
- Alerting and notification configuration
- Automated deployment and validation through GitHub Actions

## Author

Yakubu Idris

GitHub: https://github.com/Yakid-del
