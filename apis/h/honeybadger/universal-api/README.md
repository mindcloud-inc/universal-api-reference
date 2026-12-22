# <img src="https://images.mindcloud.co/apps/icons/honeybadger_1776300875933.png" alt="Honeybadger logo" width="28" height="28"> Honeybadger: Universal API

Honeybadger lets teams report errors, deployments, check-ins, source maps, and custom events to the Honeybadger reporting endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/honeybadger/latest
- **Category:** IT Operations / Observability
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.honeybadger.io/
- **Vendor API docs:** https://docs.honeybadger.io/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping Check-in](actions/ping-check-in.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeybadger/actions/ping-check-in/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "checkInId": "string"
  }
}'
```

## Actions (7)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Report Error](actions/report-error.md) | create | Reports an application error to Honeybadger. |

### Deployments

| Action | Operation | Description |
| --- | --- | --- |
| [Report Deployment](actions/report-deployment.md) | create | Reports an application deployment to Honeybadger. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Report Event](actions/report-event.md) | create | Reports monitoring events to Honeybadger Insights. |

### File Versions

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Source Map](actions/upload-source-map.md) | create | Uploads a source map to Honeybadger. |

### Monitors

| Action | Operation | Description |
| --- | --- | --- |
| [Ping Check-in](actions/ping-check-in.md) | create | Reports a check-in to Honeybadger by ID. |
| [Ping Check-in by Slug](actions/ping-check-in-by-slug.md) | create | Reports a check-in to Honeybadger by slug. |
| [Report Check-in Details](actions/report-check-in-details.md) | create | Reports check-in details to Honeybadger by ID. |

