# <img src="https://images.mindcloud.co/apps/icons/goody_1774282011079.png" alt="Goody logo" width="28" height="28"> Goody: Universal API

Goody Commerce API wrapper for catalog, pricing, order batch, order, payment method, and webhook operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goody/latest
- **Category:** Commerce
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ongoody.com
- **Vendor API docs:** https://developer.ongoody.com/commerce-api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goody/actions/get-current-user/run" \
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
| [List Cards](actions/list-cards.md) | read | Retrieves active cards from Goody. |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Goody. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | update | Cancels an order in Goody. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Goody. |
| [List Order Batch Orders](actions/list-order-batch-orders.md) | read | Retrieves orders for an order batch in Goody. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Goody. |
| [Update Order Expiration](actions/update-order-expiration.md) | update | Updates an order's expiration in Goody. |

### Order Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Activities](actions/list-order-activities.md) | read | Retrieves order activities from Goody. |

### Order Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Batch](actions/create-order-batch.md) | create | Creates a new order batch in Goody. |
| [Get Order Batch](actions/get-order-batch.md) | read | Retrieves an order batch from Goody. |
| [List Order Batches](actions/list-order-batches.md) | read | Retrieves order batches from Goody. |

### Order Batch Price

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Order Batch Price](actions/calculate-order-batch-price.md) | read | Calculates an order batch price in Goody. |

### Order Batch Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Batch Recipients](actions/list-order-batch-recipients.md) | read | Retrieves recipients for an order batch in Goody. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Create Commerce User Payment Method](actions/create-commerce-user-payment-method.md) | create | Creates a commerce user payment method in Goody. |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from Goody. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a specific product from Goody. |
| [List Products](actions/list-products.md) | read | Retrieves active products from Goody. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook endpoint in Goody. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook endpoint from Goody. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Goody. |

