# prometheus-grafana-stack — container monitoring in one `docker compose up`

A self-contained observability stack for a Docker host, built during my DevOps
training (DataScientest):

```
cAdvisor (per-container metrics) ─┐
                                  ├─► Prometheus ─► Alertmanager (alert routing)
node-exporter (host metrics) ─────┘        │
                                           ▼
                                 Grafana (auto-provisioned dashboards)
```

- **Prometheus** scrapes cAdvisor and node-exporter every 15s; alert rules in
  [`prometheus/alert.rules`](prometheus/alert.rules) fire on service-down conditions
- **Alertmanager** receives and routes the alerts ([`alertmanager/config.yml`](alertmanager/config.yml))
- **Grafana** starts pre-wired: the Prometheus datasource and three dashboards
  (Docker monitoring, system monitoring) are provisioned as code — no clicking
  around after boot ([`grafana/provisioning/`](grafana/provisioning/))

## Run it

```bash
# Set the Grafana admin password first (CHANGE_ME placeholder ships in the repo)
$EDITOR grafana/config.monitoring

docker compose up -d
```

| Service | URL |
|---|---|
| Grafana | http://localhost:3000 (admin / your password) |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| cAdvisor | http://localhost:8080 |

## Why dashboards-as-code matters

Everything Grafana shows is committed JSON under
`grafana/provisioning/dashboards/` — destroy the stack, `up` it again on any
machine, and the dashboards are identical. The same principle as IaC, applied
to observability.

> Comments in the config files are in French (training language); the configs
> themselves are standard Prometheus/Grafana syntax.
