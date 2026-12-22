# <img src="https://images.mindcloud.co/apps/icons/leadfeeder-logo_1776095903195.jpeg" alt="Leadfeeder logo" width="28" height="28"> Leadfeeder: Universal API

Leadfeeder Web Visitors API for reading accounts, tracking setup, feeds, leads, visits, and export jobs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadfeeder/latest
- **Category:** Marketing
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.leadfeeder.com/
- **Vendor API docs:** https://docs.leadfeeder.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Accounts](actions/get-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadfeeder/actions/get-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead Visits](actions/get-lead-visits.md) | read | Retrieves visits for a lead in Leadfeeder by date range. |
| [Get Visits](actions/get-visits.md) | read | Retrieves visits for an account in Leadfeeder by date range. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Feed Report](actions/download-feed-report.md) | read | Retrieves a feed export report from Leadfeeder. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Get Leads For Custom Feed](actions/get-custom-feed-leads.md) | read | Retrieves leads for a custom feed in Leadfeeder by date range. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a specific lead from Leadfeeder. |
| [Get Leads](actions/get-leads.md) | read | Retrieves leads for an account in Leadfeeder by date range. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed Export Status](actions/get-feed-export-status.md) | read | Retrieves the status of a feed export in Leadfeeder. |
| [Get Tracking Script](actions/get-tracking-script.md) | read | Retrieves an account tracking script from Leadfeeder. |
| [Request Feed Export](actions/request-feed-export.md) | create | Creates a custom feed export request in Leadfeeder. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Feed](actions/get-custom-feed.md) | read | Retrieves a specific custom feed from Leadfeeder. |
| [Get Custom Feeds](actions/get-custom-feeds.md) | read | Retrieves custom feeds for an account in Leadfeeder. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves a specific account from Leadfeeder. |
| [Get Accounts](actions/get-accounts.md) | read | Retrieves accounts the user can access in Leadfeeder. |

