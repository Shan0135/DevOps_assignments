# Grafana Dashboards - L1

## Concept Task: Why Grafana is Paired with Prometheus

Prometheus is very good at **collecting and storing** time-series metrics and lets you query them with PromQL. But its built-in web UI is basic. It is meant for testing queries, not for building clean, shareable dashboards.

Grafana is a **visualization layer** that sits on top of data sources like Prometheus. It adds:
- Graphs, gauges and tables built from PromQL queries
- Dashboards that put many panels on one screen
- Sharing, user access control and variables (for example a drop-down to switch between servers)
- Support for many data sources at the same time

In short: **Prometheus answers "what is the data". Grafana answers "how do I see and understand the data".**

## Hands-on Task

### 1. Run the stack on one Docker network

```bash
docker network create monitoring

docker run -d --name node-exporter --network monitoring -p 9100:9100 prom/node-exporter

docker run -d --name prometheus --network monitoring -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus

docker run -d --name grafana --network monitoring -p 3000:3000 grafana/grafana
```

`prometheus.yml` used:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node_exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

### 2. Add Prometheus as a data source

1. Open `http://localhost:3000` (default login: `admin` / `admin`).
2. **Connections → Add new connection → Prometheus**.
3. URL: `http://prometheus:9090`
4. Click **Save & test**. A green "Successfully queried the Prometheus API" message appears.

Why not `localhost:9090`? Grafana runs inside its own container. Inside a container, `localhost` means the container itself, not the host. So Grafana reaches Prometheus by its container name on the shared network.

### 3. Build the memory usage panel

1. **New Dashboard → Add visualization** → choose the Prometheus data source.
2. Enter this PromQL query:

```promql
100 * (1 - ((node_memory_MemFree_bytes + node_memory_Cached_bytes + node_memory_Buffers_bytes) / node_memory_MemTotal_bytes))
```

This gives memory **in use** as a percentage: total memory minus free, cached and buffer memory (which can be reclaimed), divided by total memory.

3. Set the panel title to **System Memory Usage (%)**.
4. Save the dashboard as **System Monitoring**.

## Screenshots
- `screenshots/prometheus-datasource.png` - data source with successful "Save & test"
- `screenshots/memory-usage-panel.png` - dashboard panel showing live memory usage

