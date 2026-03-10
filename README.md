# Tamarack Grafana Dashboards

Grafana dashboards for monitoring your [Tamarack](https://tamarack.cloud) fleet via Prometheus.

## Prerequisites

- A Tamarack account with at least one controller
- Prometheus scraping the Tamarack metrics endpoint
- Grafana with a Prometheus datasource

Full setup guide: [Tamarack Prometheus metrics docs](https://tamarack.cloud/docs/metrics)

## Fleet Overview

**File:** [`dashboards/tamarack-fleet.json`](dashboards/tamarack-fleet.json)

Covers the whole fleet in four sections:

- **Fleet Summary** -- device counts, client counts, deployments
- **Controller Resources** -- CPU, RAM, disk usage
- **Wireless** -- clients per AP, channel utilization, satisfaction scores, channel assignments
- **Device Status** -- connected vs total over time, offline tracking

There's a `deployment` variable at the top to filter by controller.

## Install

### Import in Grafana

1. Go to **Dashboards > New > Import**
2. Upload the JSON file or paste its contents
3. Pick your Prometheus datasource
4. Click **Import**

### Provisioning

Drop the JSON into your Grafana provisioning directory and wire it up:

```yaml
# /etc/grafana/provisioning/dashboards/tamarack.yml
apiVersion: 1

providers:
  - name: Tamarack
    type: file
    options:
      path: /etc/grafana/provisioning/dashboards
```

## Prometheus config

Point a scrape job at your team's metrics endpoint:

```yaml
scrape_configs:
  - job_name: tamarack
    scrape_interval: 120s
    scheme: https
    static_configs:
      - targets: ['api.tamarack.cloud']
    metrics_path: /v1/teams/{team_id}/prometheus
    authorization:
      credentials: tmk_your-api-token
```

Replace `{team_id}` with your team ID (in **Team Settings > Organization**) and the credentials with your API token. You can create one from **Team Settings > API Tokens** -- the Prometheus preset has the right scopes pre-selected.

## License

MIT
