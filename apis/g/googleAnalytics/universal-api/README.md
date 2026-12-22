# <img src="https://images.mindcloud.co/apps/icons/como-criar-uma-propriedade-do-google-analytics-4_1758304207339.png" alt="Google Analytics logo" width="28" height="28"> Google Analytics: Universal API

Read Google Analytics 4 account, property, traffic, engagement, event, conversion, and ecommerce reporting data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleAnalytics/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://analytics.google.com/
- **Vendor API docs:** https://developers.google.com/analytics

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Account Summaries](actions/list-account-summaries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleAnalytics/actions/list-account-summaries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (15)

### Analytics Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Lists all Google Analytics accounts accessible to the connection. |

### Analytics Account Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Summaries](actions/list-account-summaries.md) | read |  |

### Analytics Property

| Action | Operation | Description |
| --- | --- | --- |
| [List Properties](actions/list-properties.md) | read | Lists Google Analytics properties for an account. |

### Analytics Property Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Property Metadata](actions/get-property-metadata.md) | read |  |

### Analytics Report

| Action | Operation | Description |
| --- | --- | --- |
| [Run Custom Report](actions/run-custom-report.md) | read |  |

### Conversions Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Conversions Report](actions/get-conversions-report.md) | read |  |

### Device And Geography Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Device and Geography Report](actions/get-device-geography-report.md) | read |  |

### Ecommerce Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ecommerce Report](actions/get-ecommerce-report.md) | read |  |

### Engagement Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Engagement Report](actions/get-engagement-report.md) | read |  |

### Events Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Events and Key Events Report](actions/get-events-key-events-report.md) | read |  |

### Funnel Report

| Action | Operation | Description |
| --- | --- | --- |
| [Run Funnel Report](actions/run-funnel-report.md) | read |  |

### Landing Pages Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Landing Pages Report](actions/get-landing-pages-report.md) | read |  |

### Pages Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pages Report](actions/get-pages-report.md) | read |  |

### Realtime Analytics Report

| Action | Operation | Description |
| --- | --- | --- |
| [Run Realtime Report](actions/run-realtime-report.md) | read |  |

### Traffic Acquisition Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Traffic Acquisition Report](actions/get-traffic-acquisition-report.md) | read |  |

