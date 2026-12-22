# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-05-08-as-12_1778255631391.png" alt="Coralogix logo" width="28" height="28"> Coralogix: Universal API

Observability API wrapper for Coralogix alerts, dashboards, incidents, data usage, integrations, notifications, parsing rules, SLOs, and platform configuration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/coralogix/latest
- **Category:** IT Operations / Observability
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://coralogix.com
- **Vendor API docs:** https://docs.coralogix.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List System Roles](actions/list-system-roles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coralogix/actions/list-system-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Filter Option Counts](actions/get-alert-filter-option-counts.md) | read |  |
| [List Alert Definitions](actions/list-alert-definitions.md) | read |  |
| [List Alert Scheduler Rules](actions/list-alert-scheduler-rules.md) | read |  |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [List Send Data API Keys](actions/list-send-data-api-keys.md) | read |  |

### Archive

| Action | Operation | Description |
| --- | --- | --- |
| [Get Logs Archive Target](actions/get-logs-archive-target.md) | read |  |

### Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Default Case Team Config](actions/get-system-default-case-team-config.md) | read |  |

### Connector

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connector Type Summaries](actions/get-connector-type-summaries.md) | read |  |
| [List Connector Summaries](actions/list-connector-summaries.md) | read |  |
| [List Notification Connectors](actions/list-notification-connectors.md) | read |  |

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard Catalog](actions/get-dashboard-catalog.md) | read |  |

### Enrichment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Enrichment Settings](actions/get-company-enrichment-settings.md) | read |  |
| [Get Enrichment Limit](actions/get-enrichment-limit.md) | read |  |
| [List Custom Enrichments](actions/list-custom-enrichments.md) | read |  |
| [List Enrichments](actions/list-enrichments.md) | read |  |

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [List Notification Entity Types](actions/list-notification-entity-types.md) | read |  |

### Extension

| Action | Operation | Description |
| --- | --- | --- |
| [List Deployed Extensions](actions/list-deployed-extensions.md) | read |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Dashboard Folders](actions/list-dashboard-folders.md) | read |  |
| [List View Folders](actions/list-view-folders.md) | read |  |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [List Incident Aggregations](actions/list-incident-aggregations.md) | read |  |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [List Contextual Data Integrations](actions/list-contextual-data-integrations.md) | read |  |
| [List Integrations](actions/list-integrations.md) | read |  |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Events To Metrics Limits](actions/get-events-to-metrics-limits.md) | read |  |
| [List Events To Metrics](actions/list-events-to-metrics.md) | read |  |

### Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Policies](actions/get-company-policies.md) | read |  |
| [Get Policy Priority Settings](actions/get-policy-priority-settings.md) | read |  |

### Retention Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Retentions](actions/get-retentions.md) | read |  |
| [Get Retentions Enabled](actions/get-retentions-enabled.md) | read |  |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Roles](actions/list-custom-roles.md) | read |  |
| [List System Roles](actions/list-system-roles.md) | read |  |

### Router

| Action | Operation | Description |
| --- | --- | --- |
| [List Global Routers](actions/list-global-routers.md) | read |  |

### Rule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quota Allocation Rule Set](actions/get-quota-allocation-rule-set.md) | read |  |
| [List Parsing Rule Groups](actions/list-parsing-rule-groups.md) | read |  |
| [List Recording Rules](actions/list-recording-rules.md) | read |  |

### Scope

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Scopes](actions/list-team-scopes.md) | read |  |

### Security Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company IP Access Settings](actions/get-company-ip-access-settings.md) | read |  |

### Slo

| Action | Operation | Description |
| --- | --- | --- |
| [List SLOs](actions/list-sl-os.md) | read |  |

### Usage Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Usage Export Status](actions/get-data-usage-export-status.md) | read |  |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Views](actions/list-views.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Outgoing Webhooks](actions/list-outgoing-webhooks.md) | read |  |

