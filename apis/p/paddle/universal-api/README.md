# <img src="https://images.mindcloud.co/apps/icons/paddle_1775768292725.png" alt="Paddle logo" width="28" height="28"> Paddle: Universal API

Manage payments, subscriptions, and billing data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/paddle/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.paddle.com/
- **Vendor API docs:** https://developer.paddle.com/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Event Types](actions/list-event-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paddle/actions/list-event-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Paddle. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Paddle. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from Paddle. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Paddle. |

### Discounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Discount](actions/create-discount.md) | create | Creates a new discount in Paddle. |
| [Get Discount](actions/get-discount.md) | read | Retrieves a discount from Paddle. |
| [List Discounts](actions/list-discounts.md) | read | Retrieves a list of discounts from Paddle. |
| [Update Discount](actions/update-discount.md) | update | Updates an existing discount in Paddle. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Types](actions/list-event-types.md) | read | Retrieves a list of event types from Paddle. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notification Setting](actions/create-notification-setting.md) | create | Creates a notification setting in Paddle. |
| [List Notification Settings](actions/list-notification-settings.md) | read | Retrieves a list of notification settings from Paddle. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves a list of notifications from Paddle. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Price](actions/create-price.md) | create | Creates a new price in Paddle. |
| [Get Price](actions/get-price.md) | read | Retrieves a price from Paddle. |
| [List Prices](actions/list-prices.md) | read | Retrieves a list of prices from Paddle. |
| [Preview Prices](actions/preview-prices.md) | read | Retrieves a pricing preview from Paddle. |
| [Update Price](actions/update-price.md) | update | Updates an existing price in Paddle. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Paddle. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Paddle. |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from Paddle. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Paddle. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Portal Session](actions/create-customer-portal-session.md) | create | Creates a customer portal session in Paddle. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update | Cancels an existing subscription in Paddle. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Paddle. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves a list of subscriptions from Paddle. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in Paddle. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create | Creates a new transaction in Paddle. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Paddle. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves a list of transactions from Paddle. |
| [Update Transaction](actions/update-transaction.md) | update | Updates an existing transaction in Paddle. |

