# <img src="https://images.mindcloud.co/apps/icons/images-2_1773684456651.png" alt="Dealfront logo" width="28" height="28"> Dealfront: Universal API

Identify website visitors, accounts, custom feeds, leads, and visit activity from Dealfront's Leadfeeder API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dealfront/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dealfront.com/
- **Vendor API docs:** https://docs.leadfeeder.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Dealfront. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Dealfront. |

### Custom Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Feed](actions/get-custom-feed.md) | read | Retrieves a custom feed from Dealfront. |
| [List Custom Feeds](actions/list-custom-feeds.md) | read | Retrieves custom feeds from Dealfront. |

### Feed Export

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed Export Status](actions/get-feed-export-status.md) | read | Retrieves feed export status from Dealfront. |
| [Request Feed Export](actions/request-feed-export.md) | create | Creates a new feed export request in Dealfront. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Dealfront. |
| [List Custom Feed Leads](actions/list-custom-feed-leads.md) | read | Retrieves leads for a custom feed in Dealfront. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Dealfront. |

### Timeline Row

| Action | Operation | Description |
| --- | --- | --- |
| [Download Feed Report](actions/download-feed-report.md) | read | Retrieves a feed report from Dealfront. |

### Tracking Script

| Action | Operation | Description |
| --- | --- | --- |
| [Get Website Tracking Script](actions/get-website-tracking-script.md) | read | Retrieves a website tracking script from Dealfront. |

### Visit

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Visits](actions/list-lead-visits.md) | read | Retrieves visits for a lead in Dealfront. |
| [List Visits](actions/list-visits.md) | read | Retrieves visits from Dealfront. |

