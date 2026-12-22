# <img src="https://images.mindcloud.co/apps/icons/linkila_1778007091264.png" alt="Linkila logo" width="28" height="28"> Linkila: Universal API

Create, manage, and analyze Linkila short links, domains, filters, redirection sessions, and access logs through the Linkila Public API v1.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linkila/latest
- **Category:** Marketing
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://linkila.com/
- **Vendor API docs:** https://app.linkila.com/integrations/api/v1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Filters](actions/list-filters.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkila/actions/list-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Access Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Log](actions/get-access-log.md) | read | Retrieves access log entries from Linkila. |

### Analytics Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Analytics By Interval](actions/count-analytics-by-interval.md) | read | Retrieves Linkila analytics counts by time interval. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [List Domains](actions/list-domains.md) | read | Retrieves configured link domains from Linkila. |

### Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List Filters](actions/list-filters.md) | read | Retrieves saved filters from Linkila. |

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Edit Link](actions/edit-link.md) | update | Updates an existing link in Linkila. |
| [List Links](actions/list-links.md) | read | Retrieves saved links from Linkila. |
| [Quick Generate Link](actions/quick-generate-link.md) | create | Creates a new link and short URL in Linkila. |

### Redirection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Redirection](actions/get-redirection.md) | read | Retrieves a destination URL from Linkila and logs access. |

### Redirection Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Redirection Session](actions/create-redirection-session.md) | create | Creates a redirection session in Linkila. |

