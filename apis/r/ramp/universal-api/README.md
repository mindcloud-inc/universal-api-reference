# <img src="https://images.mindcloud.co/apps/icons/ramp-com-logo-1-vectorized-1_1791207720054.png" alt="Ramp logo" width="28" height="28"> Ramp: Universal API

Ramp through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ramp/latest
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://docs.ramp.com/developer-api/v1/overview/introduction

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Vendors](actions/list-vendors.md):

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/ramp/latest/actions/list-vendors?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (9)

### Other

| Action | Method | Description |
| --- | --- | --- |
| [List Purchase Orders](actions/list-purchase-orders.md) | GET |  |
| [List Vendors](actions/list-vendors.md) | GET |  |

### Receipts

| Action | Method | Description |
| --- | --- | --- |
| [List Receipts](actions/list-receipts.md) | GET |  |

### Transactions

| Action | Method | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | GET |  |
| [List Transactions](actions/list-transactions.md) | GET |  |
| [Upload a new memo for a transaction](actions/upload-transaction-memo.md) | PUT |  |

### Webhook Events

| Action | Method | Description |
| --- | --- | --- |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | DELETE |  |
| [Subscribe To Events](actions/subscribe-to-events.md) | POST | This actions is used in conjunction with the Verify Webhook Endpoint action to register a webhook event in Ramp |
| [Verify Webhook Endpoint](actions/verify-webhook-endpoint.md) | POST |  |

