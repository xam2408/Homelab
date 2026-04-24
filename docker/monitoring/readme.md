# Docker composes for monitoring stack

## List of composes

- `docker-compose.yml`: main compose for monitoring stack
- `exporter-compose.yml`: compose for Nginx exporter

## Node exporters

- All node exporters should be running on all of your designated servers
- FOR NGINX EXPORTER, YOU NEED TO ADD TARGET NGINX IP ADDRESS TO `exporter-compose.yml` FILE

## How to use

- `docker compose -f docker-compose.yml up -d`: start monitoring stack
- `docker compose -f exporter-compose.yml up -d`: start exporters

## WARNING

- Make sure to add grafana_data and prometheus_data directories, and ensure to give them proper permissions by executing commands below:
  - `mkdir -p grafana_data prometheus_data`
  - `chmod -R 777 grafana_data prometheus_data`

- Also provide necessary config for prometheus as well, which is in `prometheus/prometheus.yml` file.
  - `mkdir -p prometheus`
  - `touch prometheus/prometheus.yml`
  - `cp <path_to_your_prometheus_yml>/prometheus.yml prometheus/prometheus.yml`
  - `chmod -R 777 prometheus/prometheus.yml`

## Check if working

- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000
- Node Exporter: http://localhost:9100
