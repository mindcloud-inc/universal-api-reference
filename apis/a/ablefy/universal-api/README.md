# <img src="https://images.mindcloud.co/apps/icons/ablefy_1773257749589.png" alt="Ablefy logo" width="28" height="28"> Ablefy: Universal API

Sell digital products, courses, memberships, coaching, and community access

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ablefy/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ablefy.io/
- **Vendor API docs:** https://api.myablefy.com/api/swagger_doc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ablefy/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves your account details from Ablefy. |

### Funnel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Funnel](actions/create-funnel.md) | create | Creates a new funnel in Ablefy. |
| [Delete Funnel](actions/delete-funnel.md) | delete | Deletes an existing funnel from Ablefy. |
| [Get Funnel](actions/get-funnel.md) | read | Retrieves a funnel from Ablefy. |
| [List Funnels](actions/list-funnels.md) | read | Retrieves funnels from Ablefy. |
| [Update Funnel](actions/update-funnel.md) | update | Updates an existing funnel in Ablefy. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Ablefy. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | update | Updates an order in Ablefy by canceling it. |
| [Create Order](actions/create-order.md) | create | Creates a new order in Ablefy. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Ablefy. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment from Ablefy. |
| [Refund Payment](actions/refund-payment.md) | update | Updates a payment in Ablefy by refunding it. |

### Pricing Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Pricing Plan](actions/delete-pricing-plan.md) | delete | Deletes an existing pricing plan from Ablefy. |
| [Get Pricing Plan](actions/get-pricing-plan.md) | read | Retrieves a pricing plan from Ablefy. |
| [List Pricing Plans](actions/list-pricing-plans.md) | read | Retrieves pricing plans from Ablefy. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Ablefy. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Ablefy. |
| [List Products](actions/list-products.md) | read | Retrieves products from Ablefy. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Ablefy. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Endpoint](actions/create-webhook-endpoint.md) | create | Creates a new webhook endpoint in Ablefy. |
| [Delete Webhook Endpoint](actions/delete-webhook-endpoint.md) | delete | Deletes an existing webhook endpoint from Ablefy. |
| [Get Webhook Endpoint](actions/get-webhook-endpoint.md) | read | Retrieves a webhook endpoint from Ablefy. |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves webhook endpoints from Ablefy. |
| [Update Webhook Endpoint](actions/update-webhook-endpoint.md) | update | Updates an existing webhook endpoint in Ablefy. |

