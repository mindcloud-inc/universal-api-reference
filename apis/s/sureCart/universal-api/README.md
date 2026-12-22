# <img src="https://images.mindcloud.co/apps/icons/id43j8vly-x-logos_1774890183617.png" alt="SureCart logo" width="28" height="28"> SureCart: Universal API

Sell products, manage subscriptions, process orders, and operate a commerce storefront in SureCart.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sureCart/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://surecart.com
- **Vendor API docs:** https://developer.surecart.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Account](actions/retrieve-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/retrieve-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Account](actions/retrieve-account.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Checkout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checkout](actions/create-checkout.md) | create |  |
| [List Checkouts](actions/list-checkouts.md) | read |  |
| [Retrieve Checkout](actions/retrieve-checkout.md) | read |  |
| [Update Checkout](actions/update-checkout.md) | update |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Delete Customer](actions/delete-customer.md) | delete |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Retrieve Customer](actions/retrieve-customer.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read |  |
| [Retrieve Order](actions/retrieve-order.md) | read |  |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [Create Price](actions/create-price.md) | create |  |
| [Delete Price](actions/delete-price.md) | delete |  |
| [List Prices](actions/list-prices.md) | read |  |
| [Retrieve Price](actions/retrieve-price.md) | read |  |
| [Update Price](actions/update-price.md) | update |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Delete Product](actions/delete-product.md) | delete |  |
| [List Products](actions/list-products.md) | read |  |
| [Retrieve Product](actions/retrieve-product.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [List Purchases](actions/list-purchases.md) | read |  |
| [Retrieve Purchase](actions/retrieve-purchase.md) | read |  |
| [Revoke Purchase](actions/revoke-purchase.md) | update |  |
| [Update Purchase](actions/update-purchase.md) | update |  |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create |  |
| [List Refunds](actions/list-refunds.md) | read |  |
| [Retrieve Refund](actions/retrieve-refund.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel/Pause Subscription](actions/cancel-pause-subscription.md) | update |  |
| [Create Subscription](actions/create-subscription.md) | create |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [Retrieve Subscription](actions/retrieve-subscription.md) | read |  |
| [Update Subscription](actions/update-subscription.md) | update |  |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Endpoint](actions/create-webhook-endpoint.md) | create |  |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read |  |
| [Retrieve Webhook Endpoint](actions/retrieve-webhook-endpoint.md) | read |  |
| [Test Webhook Endpoint](actions/test-webhook-endpoint.md) | update |  |
| [Update Webhook Endpoint](actions/update-webhook-endpoint.md) | update |  |

