# Alert Configuration - L2: RCA Report

**Pipeline:** Prometheus → Alertmanager → Slack (`#alert`)
**Monitored target:** `web-server-a` (EC2 instance running Node Exporter)
**Alert:** `InstanceDown`

## 1. Objective
Set up alerting so that when a server goes down, the team gets a Slack message automatically. Prove it works by stopping a server on purpose and checking that the alert fires and reaches Slack.

## 2. Architecture

```
Node Exporter (EC2, port 9100)
        |  scraped every 15s
        v
Prometheus (checks alert.rules.yml every 15s)
        |  alert fires after being true for 1m
        v
Alertmanager (groups alerts, waits 10s)
        |  Slack webhook
        v
Slack #alert channel
```

## 3. Setup

### 3.1 Slack Incoming Webhook
1. Create a Slack app and open **App Settings → Incoming Webhooks**.
2. Turn **Activate Incoming Webhooks** on, then reinstall the app to the workspace when asked (this grants the new permission).
3. Click **Add New Webhook to Workspace** and choose the `#alert` channel. Copy the webhook URL.
4. Test it by hand before using it in Alertmanager:

```bash
curl -X POST -H 'Content-type: application/json' \
  --data '{"text":"Test alert from Prometheus setup"}' \
  https://hooks.slack.com/services/XXX/YYY/ZZZ
```

The message appeared in `#alert`.

### 3.2 EC2 target with Node Exporter
- Launched a free-tier `t2.micro`.
- Security group: SSH (22) and custom TCP **9100**, both limited to my own public IP (found with `curl ifconfig.me`).
- Installed and started Node Exporter:

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xvf node_exporter-1.8.2.linux-amd64.tar.gz
cd node_exporter-1.8.2.linux-amd64
nohup ./node_exporter > node_exporter.log 2>&1 & disown
curl localhost:9100/metrics | head
```

### 3.3 Config files

**`prometheus.yml`**
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert.rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - "alertmanager:9093"

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "web-server-a"
    static_configs:
      - targets: ["<EC2-PUBLIC-IP>:9100"]
```

**`alert.rules.yml`**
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

**`alertmanager.yml`** (webhook URL hidden, replace with your own)
```yaml
global:
  resolve_timeout: 5m

route:
  receiver: "slack-notifications"
  group_wait: 10s
  group_interval: 1m
  repeat_interval: 1h

receivers:
  - name: "slack-notifications"
    slack_configs:
      - api_url: "https://hooks.slack.com/services/REPLACE/WITH/YOUR_WEBHOOK"
        channel: "#alert"
        send_resolved: true
        title: "{{ .Status | toUpper }}: {{ .CommonAnnotations.summary }}"
        text: "{{ .CommonAnnotations.description }}"
```

### 3.4 Run Prometheus and Alertmanager

```bash
docker network create monitoring

docker run -d --name alertmanager --network monitoring -p 9093:9093 \
  -v $(pwd)/alertmanager.yml:/etc/alertmanager/alertmanager.yml \
  prom/alertmanager

docker run -d --name prometheus --network monitoring -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v $(pwd)/alert.rules.yml:/etc/prometheus/alert.rules.yml \
  prom/prometheus
```

Check: `docker ps` shows both containers, and `http://localhost:9090/targets` shows `web-server-a` as **UP**.

## 4. Sabotage Test
1. Confirmed `web-server-a` was **UP** on the Targets page.
2. Stopped the EC2 instance from the AWS Console.
3. On `http://localhost:9090/alerts` the `InstanceDown` alert went **Pending** (orange), then **Firing** (red) after the 1 minute window.
4. Alertmanager sent the alert to Slack and the message arrived in `#alert`.
5. Started the EC2 instance again to restore the service.

## 5. Time-to-Fire

I did not record the exact stopwatch time during the test. So the value below is **calculated from the configured timings**, not measured.

| Stage | Delay | Source |
|---|---|---|
| First failed scrape is checked | 0 to 15s (about 7.5s on average) | `scrape_interval` / `evaluation_interval` = 15s |
| Pending to Firing | 60s | `for: 1m` |
| Alertmanager wait before sending | 10s | `group_wait: 10s` |

**Expected time-to-fire: about 70 to 85 seconds, around 1 min 18 sec on average.** The Slack message arrived a little over a minute after the instance was stopped, which matches this.

## 6. Problems Faced and Fixes

| Problem | Cause | Fix |
|---|---|---|
| Docker created a folder instead of a file for `prometheus.yml` | Ran `-v $(pwd)/prometheus.yml:...` before the file existed | Removed the folder, created the real file, ran again |
| `network monitoring not found` | Network was not created yet | `docker network create monitoring` |
| No Incoming Webhooks option in Slack | App was created from a CLI flow that skipped the features screen | Opened App Settings → Incoming Webhooks, turned it on, reinstalled the app |
| Alert showed a target named `<EC2-PUBLIC-IP>:9100` | Placeholder was still in `prometheus.yml` at first | Replaced with the real IP. The old alert cleared by itself |
| Alert stayed Pending, no Slack message | `for: 1m` was still counting. Also, the webhook URL in `alertmanager.yml` was still the placeholder at that time | Waited for Firing. Put the real webhook URL in `alertmanager.yml` |
| `connection refused` on `:9100` after restarting EC2 | A stop/start gives a **new public IP**. Node Exporter was also started with plain `&`, so it died with the instance | Updated the IP in `prometheus.yml`. Restarted Node Exporter with `nohup ... & disown` (a systemd service is the best long-term fix) |

## 7. Conclusion
A real outage (EC2 instance stopped) was found by Prometheus, moved from Pending to Firing as set by `for: 1m`, and was sent through Alertmanager to Slack with no manual step. This meets the goal of automatic and timely downtime alerts.

## Screenshots
- `screenshots/slack-alert.png` - the alert message received in `#alert`
- `screenshots/alert-firing.png` - `InstanceDown` in Firing state on `/alerts`

