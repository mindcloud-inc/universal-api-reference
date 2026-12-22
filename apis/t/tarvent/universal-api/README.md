# <img src="https://images.mindcloud.co/apps/icons/6272d6e8457db09c4dd24f50-favicon-32x32_1776093363134.png" alt="Tarvent logo" width="28" height="28"> Tarvent: Universal API

Manage audiences, campaigns, journeys, and transactional email in Tarvent

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tarvent/latest
- **Category:** Communication / Email Communications
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tarvent.com
- **Vendor API docs:** https://developer.tarvent.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tarvent/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Tarvent. |

### Account Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account API Key](actions/get-account-api-key.md) | read | Retrieves an account API key from Tarvent by ID. |
| [List Account API Keys](actions/list-account-api-keys.md) | read | Retrieves account API keys from Tarvent. |

### Account Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Search Account Entities](actions/search-account-entities.md) | read | Finds account entities in Tarvent by search text. |

### Account Export

| Action | Operation | Description |
| --- | --- | --- |
| [List Exports](actions/list-exports.md) | read | Retrieves exports from Tarvent. |

### Account Growth Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monthly Growth Stats](actions/get-monthly-growth-stats.md) | read | Retrieves monthly growth stats from Tarvent. |

### Account Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Invoice](actions/get-account-invoice.md) | read | Retrieves an account invoice from Tarvent by ID. |
| [List Account Invoices](actions/list-account-invoices.md) | read | Retrieves account invoices from Tarvent. |

### Account Plan Stat

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Plan Stats](actions/list-account-plan-stats.md) | read | Retrieves account plan stats from Tarvent. |

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from Tarvent. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Tarvent. |

### Custom Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Reports](actions/list-custom-reports.md) | read | Retrieves custom reports from Tarvent. |

### Integration Partner

| Action | Operation | Description |
| --- | --- | --- |
| [List Integration Partners](actions/list-integration-partners.md) | read | Retrieves integration partners from Tarvent. |

### Journey

| Action | Operation | Description |
| --- | --- | --- |
| [List Journeys](actions/list-journeys.md) | read | Retrieves journeys from Tarvent. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from Tarvent. |

### Suppression Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List Suppression Filters](actions/list-suppression-filters.md) | read | Retrieves suppression filters from Tarvent. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Tarvent. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from Tarvent. |

### User Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List User Notifications](actions/list-user-notifications.md) | read | Retrieves user notifications from Tarvent. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Tarvent. |

