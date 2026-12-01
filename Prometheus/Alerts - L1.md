# Alerts - L1

## Concept Task: What Alertmanager Does

**Prometheus** *evaluates* alerting rules (PromQL expressions that describe a problem) and fires an alert when the condition stays true for the set time.

**Alertmanager** is a separate component that takes over after an alert fires. It:
- **Deduplicates and groups:** many alerts about one problem become one message instead of many.
- **Routes:** sends alerts to different places by label (for example `severity: critical` to a phone call, `severity: warning` to Slack).
- **Silences:** mutes alerts during planned maintenance.
- **Inhibits:** hides lower-priority alerts when a bigger related alert is already firing (for example, do not alert for each service if "whole node down" is already active).
- **Delivers:** sends the message to email, Slack, PagerDuty, webhooks and more.

In short: **Prometheus decides *when* something is wrong. Alertmanager decides *who* is told, *how*, and *how often*.**

## Hands-on Task: Alert When an Instance is Down for More Than 1 Minute

### `alert.rules.yml`

```yaml
groups:
  - name: instance_alerts
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} is down"
          description: "{{ $labels.instance }} (job {{ $labels.job }}) has been unreachable for more than 1 minute."
```

**How it works**
- `up` is a built-in metric: `1` if the last scrape worked, `0` if it failed.
- `expr: up == 0` matches any target that is not responding.
- `for: 1m` means the condition must stay true for 1 full minute before the alert fires. This avoids false alarms from one missed scrape. During this time the alert is **Pending**. After 1 minute it becomes **Firing**.
- `annotations` use template variables (`{{ $labels.instance }}`, `{{ $labels.job }}`) so the message names the exact target that is down.

### `prometheus.yml` (loads the rule file)

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert.rules.yml"

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node_exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

`rule_files` tells Prometheus to load `alert.rules.yml` and keep checking it, along with its normal scraping.

### Run (if you want to see it in the UI)

```bash
docker run -d --name prometheus --network monitoring -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v $(pwd)/alert.rules.yml:/etc/prometheus/alert.rules.yml \
  prom/prometheus
```

Open `http://localhost:9090/alerts` to see the `InstanceDown` rule.

## Screenshots
- `screenshots/alert-rule.png` - the `InstanceDown` rule shown at `/alerts` (or `/rules`)

