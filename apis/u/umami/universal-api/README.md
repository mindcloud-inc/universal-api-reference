# <img src="https://images.mindcloud.co/apps/icons/umami_1777055953919.png" alt="Umami logo" width="28" height="28"> Umami: Universal API

Manage websites and analyze traffic, events, and visitor sessions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/umami/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://umami.is
- **Vendor API docs:** https://docs.umami.is/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Websites](actions/list-websites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umami/actions/list-websites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Active Visitor Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Visitors](actions/get-active-visitors.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read |  |

### Event Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Data](actions/get-event-data.md) | read |  |
| [List Event Data](actions/list-event-data.md) | read |  |

### Event Data Breakdown

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Data Events](actions/get-event-data-events.md) | read |  |

### Event Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Series](actions/get-event-series.md) | read |  |

### Event Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Stats](actions/get-event-stats.md) | read |  |

### Pageview Series

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Pageviews](actions/get-website-pageviews.md) | read |  |

### Realtime Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Get Realtime](actions/get-realtime.md) | read |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session](actions/get-session.md) | read |  |
| [List Sessions](actions/list-sessions.md) | read |  |

### Session Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session Activity](actions/get-session-activity.md) | read |  |

### Session Property

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Properties](actions/list-session-properties.md) | read |  |

### Session Property Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Property Values](actions/list-session-property-values.md) | read |  |

### Session Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Session Stats](actions/get-session-stats.md) | read |  |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [Create Website](actions/create-website.md) | create |  |
| [Get Website](actions/get-website.md) | read |  |
| [List Websites](actions/list-websites.md) | read |  |
| [Update Website](actions/update-website.md) | update |  |

### Website Date Range

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Date Range](actions/get-website-date-range.md) | read |  |

### Website Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Expanded Website Metrics](actions/get-expanded-website-metrics.md) | read |  |
| [Get Website Metrics](actions/get-website-metrics.md) | read |  |

### Website Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Stats](actions/get-website-stats.md) | read |  |

### Weekly Session Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Weekly Sessions](actions/get-weekly-sessions.md) | read |  |

