# <img src="https://images.mindcloud.co/apps/icons/datadog_1773857735984.png" alt="Datadog logo" width="28" height="28"> Datadog: Universal API

Observability API wrapper for Datadog monitors, dashboards, downtimes, metrics, events, SLOs, and notebooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/datadog/latest
- **Category:** IT Operations / Observability
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.datadoghq.com
- **Vendor API docs:** https://docs.datadoghq.com/api/latest/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Monitors](actions/list-monitors.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-monitors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dashboard](actions/create-dashboard.md) | create | Creates a new dashboard in Datadog. |
| [Delete Dashboard](actions/delete-dashboard.md) | delete | Deletes an existing dashboard from Datadog. |
| [Get Dashboard](actions/get-dashboard.md) | read | Retrieves a dashboard from Datadog. |
| [List Dashboards](actions/list-dashboards.md) | read | Retrieves dashboards from Datadog. |
| [Update Dashboard](actions/update-dashboard.md) | update | Updates an existing dashboard in Datadog. |

### Downtime

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Downtime](actions/cancel-downtime.md) | delete | Cancels an existing downtime in Datadog. |
| [Get Downtime](actions/get-downtime.md) | read | Retrieves a downtime from Datadog. |
| [List Downtimes](actions/list-downtimes.md) | read | Retrieves downtimes from Datadog. |
| [Schedule Downtime](actions/schedule-downtime.md) | create | Creates a new downtime in Datadog. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from Datadog. |
| [Post Event](actions/post-event.md) | create | Creates a new event in Datadog. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Metrics](actions/list-active-metrics.md) | read | Retrieves active metrics from Datadog. |
| [Query Timeseries Points](actions/query-timeseries-points.md) | read | Retrieves timeseries points from Datadog. |

### Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Monitor](actions/create-monitor.md) | create | Creates a new monitor in Datadog. |
| [Delete Monitor](actions/delete-monitor.md) | delete | Deletes an existing monitor from Datadog. |
| [Get Monitor Details](actions/get-monitor-details.md) | read | Retrieves monitor details from Datadog. |
| [List Monitors](actions/list-monitors.md) | read | Retrieves monitors from Datadog. |
| [Search Monitors](actions/search-monitors.md) | read | Finds monitors in Datadog by query. |
| [Update Monitor](actions/update-monitor.md) | update | Updates an existing monitor in Datadog. |
| [Validate Monitor](actions/validate-monitor.md) | read | Validates a monitor configuration in Datadog. |

### Notebook

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notebook](actions/get-notebook.md) | read | Retrieves a notebook from Datadog. |
| [List Notebooks](actions/list-notebooks.md) | read | Retrieves notebooks from Datadog. |

### Service Level Objective

| Action | Operation | Description |
| --- | --- | --- |
| [Get SLO History](actions/get-slo-history.md) | read | Retrieves service level objective history from Datadog. |
| [List SLOs](actions/list-sl-os.md) | read | Retrieves service level objectives from Datadog. |

