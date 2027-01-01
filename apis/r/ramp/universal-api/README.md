# <img src="https://images.mindcloud.co/apps/icons/ramp-com-logo-1-vectorized-1_1791207720054.png" alt="Ramp logo" width="28" height="28"> Ramp: Universal API

Ramp through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ramp/latest
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://docs.ramp.com/developer-api/v1/overview/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Vendors](actions/list-vendors.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/list-vendors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [List Bills](actions/list-bills.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendors](actions/list-vendors.md) | read |  |

### Purchase Order Lines

| Action | Operation | Description |
| --- | --- | --- |
| [Add Purchase Order Line Items](actions/add-purchase-order-line-items.md) | create |  |
| [Delete Purchase Order Line Item](actions/delete-purchase-order-line-item.md) | delete |  |
| [Update Purchase Order Line Item](actions/update-purchase-order-line-item.md) | update |  |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Purchase Order](actions/archive-purchase-order.md) | update |  |
| [Create Purchase Order](actions/create-purchase-order.md) | create |  |
| [Fetch Purchase Order](actions/fetch-purchase-order.md) | read |  |
| [List Purchase Orders](actions/list-purchase-orders.md) | read |  |
| [Update Purchase Order](actions/update-purchase-order.md) | update |  |

### Receipts

| Action | Operation | Description |
| --- | --- | --- |
| [List Receipts](actions/list-receipts.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read |  |
| [List Transactions](actions/list-transactions.md) | read |  |
| [Upload a new memo for a transaction](actions/upload-transaction-memo.md) | update |  |

### Webhook Events

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete |  |
| [Subscribe To Events](actions/subscribe-to-events.md) | create | This actions is used in conjunction with the Verify Webhook Endpoint action to register a webhook event in Ramp |
| [Verify Webhook Endpoint](actions/verify-webhook-endpoint.md) | create |  |

