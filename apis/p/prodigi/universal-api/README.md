# <img src="https://images.mindcloud.co/apps/icons/prodigi_1776713180663.png" alt="Prodigi logo" width="28" height="28"> Prodigi: Universal API

Prodigi is a print-on-demand fulfillment platform for creating orders, checking order status, quoting product and shipping costs, and looking up product details through the Prodigi Print API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/prodigi/latest
- **Category:** Commerce
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.prodigi.com/
- **Vendor API docs:** https://www.prodigi.com/print-api/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders](actions/list-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prodigi/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Actions](actions/get-order-actions.md) | read | Retrieves available actions for a Prodigi order. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | update | Cancels a specific order in Prodigi. |
| [Create Order](actions/create-order.md) | create | Creates and submits a new order in Prodigi. |
| [Get Order](actions/get-order.md) | read | Retrieves details for a specific Prodigi order. |
| [List Orders](actions/list-orders.md) | read | Retrieves a list of orders from Prodigi. |
| [Update Order Metadata](actions/update-order-metadata.md) | update | Updates metadata for a Prodigi order. |
| [Update Order Recipient](actions/update-order-recipient.md) | update | Updates recipient details for a Prodigi order. |
| [Update Order Shipping Method](actions/update-order-shipping-method.md) | update | Updates the shipping method for a Prodigi order. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Photobook Spine Details](actions/get-photobook-spine-details.md) | read | Retrieves the required spine width for a Prodigi photobook. |
| [Get Product Details](actions/get-product-details.md) | read | Retrieves details for a specific Prodigi product SKU. |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | read | Retrieves Prodigi quotes for product and shipping costs. |

