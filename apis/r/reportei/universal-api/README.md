# <img src="https://images.mindcloud.co/apps/icons/reportei_1774885696716.png" alt="Reportei logo" width="28" height="28"> Reportei: Universal API

Create marketing reports and dashboards, manage projects, integrations, webhooks, and metrics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reportei/latest
- **Category:** Marketing
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://reportei.com
- **Vendor API docs:** https://developers.reportei.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Settings](actions/get-company-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reportei/actions/get-company-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Company Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Settings](actions/get-company-settings.md) | read | Retrieves company settings from Reportei. |

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dashboard](actions/create-dashboard.md) | create | Creates a new dashboard in Reportei. |
| [Get Dashboard](actions/get-dashboard.md) | read | Retrieves a dashboard from Reportei. |
| [List Dashboards](actions/list-dashboards.md) | read | Retrieves dashboards from Reportei. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration](actions/get-integration.md) | read | Retrieves an integration from Reportei. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations from Reportei. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [List Metrics](actions/list-metrics.md) | read | Retrieves metrics from Reportei. |

### Metric Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Metric Data](actions/get-metric-data.md) | read | Retrieves metric data from Reportei. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Reportei. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Reportei. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Create Report](actions/create-report.md) | create | Creates a new report in Reportei. |
| [Get Report](actions/get-report.md) | read | Retrieves a report from Reportei. |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from Reportei. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Reportei. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Reportei. |

### Timeline Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Timeline Event](actions/create-timeline-event.md) | create | Creates a new timeline event in Reportei. |
| [Delete Timeline Event](actions/delete-timeline-event.md) | delete | Deletes an existing timeline event from Reportei. |
| [Get Timeline Event](actions/get-timeline-event.md) | read | Retrieves a timeline event from Reportei. |
| [List Timeline Events](actions/list-timeline-events.md) | read | Retrieves timeline events from Reportei. |
| [Update Timeline Event](actions/update-timeline-event.md) | update | Updates an existing timeline event in Reportei. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Reportei. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Reportei. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Reportei. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Reportei. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Reportei. |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Events](actions/list-webhook-events.md) | read | Retrieves webhook event types from Reportei. |

