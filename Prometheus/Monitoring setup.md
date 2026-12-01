# Monitoring Setup (Prometheus) - L1

## Concept Task: Pull vs Push Monitoring

**Push model:** The application or server sends its metrics to a central monitoring system by itself, on its own schedule. The monitoring server just listens and stores whatever arrives.

**Pull model (Prometheus):** The monitoring server goes out to each target on a fixed schedule (for example every 15 seconds) and collects ("scrapes") the metrics from an HTTP endpoint, usually `/metrics`.

| | Push | Pull (Prometheus) |
|---|---|---|
| Who starts the transfer? | The target | The Prometheus server |
| Is a target down? | Hard to tell: silence could mean "down" or "nothing to report" | Easy: a failed scrape sets `up == 0` |
| Config location | On every target | In one place (`prometheus.yml`) |
| Easy to test by hand? | Harder | Yes, just open `/metrics` in a browser or use `curl` |

**Why pull works well:** Prometheus always knows which targets it expects. If a scrape fails, it knows the target is unhealthy. This gives a free health check through the built-in `up` metric.

## Hands-on Task: Run Prometheus with Docker

### 1. Create the config file `prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```

This tells Prometheus to scrape itself every 15 seconds.

### 2. Run the container

```bash
docker run -d \
  --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```

Important: create `prometheus.yml` **before** running this command. If the file does not exist, Docker creates a folder with that name instead, and Prometheus fails to start.

### 3. Verify

```bash
docker ps
```

- Open `http://localhost:9090` in the browser. The Prometheus UI loads.
- Go to **Status → Targets**. The `prometheus` job shows state **UP**.

## Screenshots
- `screenshots/prometheus-ui.png` - Prometheus web UI at `localhost:9090`
- `screenshots/targets-up.png` - Targets page showing the `prometheus` job as UP
