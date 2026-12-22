# <img src="https://images.mindcloud.co/apps/icons/blue-snap_1775151005583.png" alt="BlueSnap logo" width="28" height="28"> BlueSnap: Universal API

BlueSnap is a global payment platform for processing card and alternative payments through the BlueSnap Payment API and related merchant services.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blueSnap/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bluesnap.com/
- **Vendor API docs:** https://developers.bluesnap.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Plans](actions/list-plans.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/list-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Card Info](actions/retrieve-card-info.md) | read | Retrieves card information from BlueSnap. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Vaulted Shopper](actions/retrieve-vaulted-shopper.md) | read | Retrieves a vaulted shopper from BlueSnap. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vaulted Shopper](actions/create-vaulted-shopper.md) | create | Creates a vaulted shopper in BlueSnap. |
| [Delete Vaulted Shopper](actions/delete-vaulted-shopper.md) | delete | Deletes a vaulted shopper from BlueSnap. |
| [List Vaulted Shoppers](actions/list-vaulted-shoppers.md) | read | Retrieves vaulted shoppers from BlueSnap. |
| [Update Vaulted Shopper](actions/update-vaulted-shopper.md) | update | Updates a vaulted shopper in BlueSnap. |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [Refund Transaction](actions/refund-transaction.md) | create | Creates a refund for a BlueSnap transaction. |

### Subscription Plans

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create | Creates a plan in BlueSnap. |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from BlueSnap. |
| [Retrieve Plan](actions/retrieve-plan.md) | read | Retrieves a plan from BlueSnap. |
| [Update Plan](actions/update-plan.md) | update | Updates a plan in BlueSnap. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a subscription in BlueSnap. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from BlueSnap. |
| [Retrieve Subscription](actions/retrieve-subscription.md) | read | Retrieves a subscription from BlueSnap. |
| [Update Subscription](actions/update-subscription.md) | update | Updates a subscription in BlueSnap. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Authorized Transaction](actions/capture-authorized-transaction.md) | update | Captures an authorized BlueSnap transaction. |
| [Create Transaction](actions/create-transaction.md) | create | Creates a transaction in BlueSnap. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from BlueSnap. |
| [Retrieve Transaction](actions/retrieve-transaction.md) | read | Retrieves a transaction from BlueSnap. |
| [Reverse Authorized Transaction](actions/reverse-authorized-transaction.md) | update | Reverses an authorized BlueSnap transaction. |

