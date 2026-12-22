# <img src="https://images.mindcloud.co/apps/icons/6656011d855a8cb0b8f6e6ae-chargeback-favicon_1776821231995.png" alt="Chargback logo" width="28" height="28"> Chargback: Universal API

Chargeback helps merchants monitor chargeback alerts, invoices, business accounts, and webhook subscriptions through its public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chargback/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.chargeback.io
- **Vendor API docs:** https://api.chargeback.io/api/public/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Business Accounts](actions/list-business-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargback/actions/list-business-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Change Alert Status](actions/change-alert-status.md) | update | Updates an existing alert status in Chargback. |
| [Get Alert](actions/get-alert.md) | read | Retrieves detailed alert records from Chargback. |
| [List Alerts](actions/list-alerts.md) | read | Retrieves chargeback alert records from Chargback. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create | Creates a new API key in Chargback. |
| [Delete API Key](actions/delete-api-key.md) | delete | Deletes an existing API key from Chargback. |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API key records from Chargback. |
| [Regenerate API Key](actions/regenerate-api-key.md) | update | Regenerates an existing API key in Chargback. |

### Business Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business Account](actions/get-business-account.md) | read |  |
| [List Business Accounts](actions/list-business-accounts.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves billing invoice records from Chargback. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a new webhook subscription in Chargback. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes an existing webhook subscription from Chargback. |
| [Get Webhook Subscription](actions/get-webhook-subscription.md) | read | Retrieves webhook subscription details from Chargback. |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscription records from Chargback. |

