# <img src="https://images.mindcloud.co/apps/icons/bs_1777485988145.png" alt="Better Stack Telemetry logo" width="28" height="28"> Better Stack Telemetry: Universal API

Manage telemetry sources, source groups, metrics, dashboards, and connections.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/betterStackTelemetry/latest
- **Category:** IT Operations / Observability
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://betterstack.com/log-management
- **Vendor API docs:** https://betterstack.com/docs/logs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Export Dashboard](actions/export-dashboard.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackTelemetry/actions/export-dashboard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "164807"
  }
}'
```

## Actions (27)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Create Exploration Alert](actions/create-exploration-alert.md) | create | Creates a new exploration alert in Better Stack Telemetry. |
| [List Alerts In Exploration](actions/list-alerts-in-exploration.md) | read | Retrieves alerts in an exploration from Better Stack Telemetry. |
| [Remove Exploration Alert](actions/remove-exploration-alert.md) | delete | Deletes an existing exploration alert from Better Stack Telemetry. |
| [Update Exploration Alert](actions/update-exploration-alert.md) | update | Updates an existing exploration alert in Better Stack Telemetry. |

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Export Dashboard](actions/export-dashboard.md) | read | Exports a dashboard from Better Stack Telemetry. |
| [Get Dashboard](actions/get-dashboard.md) | read | Retrieves a dashboard from Better Stack Telemetry. |
| [Import Dashboard](actions/import-dashboard.md) | create | Imports a dashboard into Better Stack Telemetry. |
| [List Dashboards](actions/list-dashboards.md) | read | Retrieves dashboards from Better Stack Telemetry. |
| [Remove Dashboard](actions/remove-dashboard.md) | delete | Deletes an existing dashboard from Better Stack Telemetry. |

### Dashboard Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Dashboard Templates](actions/list-dashboard-templates.md) | read | Retrieves dashboard templates from Better Stack Telemetry. |

### Exploration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exploration](actions/get-exploration.md) | read | Retrieves an exploration from Better Stack Telemetry. |
| [List Explorations](actions/list-explorations.md) | read | Retrieves explorations from Better Stack Telemetry. |
| [Update Exploration](actions/update-exploration.md) | update | Updates an existing exploration in Better Stack Telemetry. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Create Metric](actions/create-metric.md) | create | Creates a new metric in Better Stack Telemetry. |
| [List Metrics](actions/list-metrics.md) | read | Retrieves metrics for a source from Better Stack Telemetry. |
| [Remove Metric](actions/remove-metric.md) | delete | Deletes an existing metric from Better Stack Telemetry. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source](actions/create-source.md) | create | Creates a new telemetry source in Better Stack Telemetry. |
| [Get Source](actions/get-source.md) | read | Retrieves a telemetry source from Better Stack Telemetry. |
| [List Sources](actions/list-sources.md) | read | Retrieves telemetry sources from Better Stack Telemetry. |
| [List Sources In Source Group](actions/list-sources-in-source-group.md) | read | Retrieves sources in a source group from Better Stack Telemetry. |
| [Remove Source](actions/remove-source.md) | delete | Deletes an existing telemetry source from Better Stack Telemetry. |
| [Update Source](actions/update-source.md) | update | Updates an existing telemetry source in Better Stack Telemetry. |

### Source Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source Group](actions/create-source-group.md) | create | Creates a new source group in Better Stack Telemetry. |
| [Get Source Group](actions/get-source-group.md) | read | Retrieves a source group from Better Stack Telemetry. |
| [List Source Groups](actions/list-source-groups.md) | read | Retrieves source groups from Better Stack Telemetry. |
| [Remove Source Group](actions/remove-source-group.md) | delete | Deletes an existing source group from Better Stack Telemetry. |
| [Update Source Group](actions/update-source-group.md) | update | Updates an existing source group in Better Stack Telemetry. |

