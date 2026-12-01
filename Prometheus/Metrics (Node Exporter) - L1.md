# Metrics (Node Exporter) - L1

## Concept Task: What is Node Exporter?

**Node Exporter** is a small program that runs on a machine, collects host-level metrics (CPU, memory, disk, filesystem, network) and shows them on an HTTP endpoint (`/metrics`, default port **9100**) in the text format Prometheus understands.

Prometheus can only scrape things that already expose metrics in its format. The Linux kernel does not do this by itself. Node Exporter reads from `/proc` and `/sys` and turns the raw OS data into Prometheus metrics. This lets Prometheus answer questions like "is this server running out of disk?" or "is CPU spiking?" with no custom application code.

## Hands-on Task: Run Node Exporter and Scrape It

Both Prometheus and Node Exporter run as Docker containers on one shared network (`monitoring`). This lets Prometheus reach Node Exporter by container name.

### 1. Create the network and run the containers

```bash
docker network create monitoring

docker run -d \
  --name node-exporter \
  --network monitoring \
  -p 9100:9100 \
  prom/node-exporter

docker run -d \
  --name prometheus \
  --network monitoring \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```

### 2. `prometheus.yml`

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

The new `node_exporter` job points to `node-exporter:9100`. The name works because Docker's internal DNS resolves container names on the same network.

### 3. Verify

```bash
curl http://localhost:9100/metrics | head
```

This prints a long list of host metrics, so Node Exporter is working.

Open `http://localhost:9090` → **Status → Targets**. Both `prometheus` and `node_exporter` show **UP**.

## Screenshots
- `screenshots/node-exporter-target-up.png` - Targets page showing `node_exporter` as UP

