# <img src="https://images.mindcloud.co/apps/icons/fourthwall_1773779492048.png" alt="Fourthwall logo" width="28" height="28"> Fourthwall: Universal API

Manage Fourthwall products, orders, promotions, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fourthwall/latest
- **Category:** Commerce
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fourthwall.com
- **Vendor API docs:** https://docs.fourthwall.com/guides/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Shop](actions/get-current-shop.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/get-current-shop/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Collections](actions/list-collections.md) | read | Retrieves a paginated list of collections from Fourthwall. |

### External Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get External Order](actions/get-external-order.md) | read | Retrieves an external order from Fourthwall by source and ID. |
| [List External Orders](actions/list-external-orders.md) | read | Retrieves external orders from Fourthwall with optional filters. |
| [Validate External Order](actions/validate-external-order.md) | create | Validates an external order in Fourthwall before creation. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Fourthwall by ID. |
| [Get Order By Friendly ID](actions/get-order-by-friendly-id.md) | read | Retrieves an order from Fourthwall by friendly ID. |
| [List Orders](actions/list-orders.md) | read | Retrieves a paginated list of orders from Fourthwall. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Fourthwall by ID. |
| [List Products](actions/list-products.md) | read | Retrieves a paginated list of products from Fourthwall. |
| [Update Product Availability](actions/update-product-availability.md) | update | Updates a product's storefront availability in Fourthwall. |

### Product Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Inventory](actions/get-product-inventory.md) | read | Retrieves product inventory from Fourthwall by product ID. |

### Promotion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Promotion](actions/create-promotion.md) | create | Creates a new promotion in Fourthwall. |
| [Get Promotion](actions/get-promotion.md) | read | Retrieves a promotion from Fourthwall by ID. |
| [List Promotions](actions/list-promotions.md) | read | Retrieves a list of promotions from Fourthwall. |

### Shop

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Shop](actions/get-current-shop.md) | read | Retrieves the current shop from Fourthwall. |

### Shop Contact Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shop Contact Info](actions/get-shop-contact-info.md) | read | Retrieves current shop contact info from Fourthwall. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Fourthwall. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Fourthwall. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from Fourthwall. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Fourthwall. |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Events](actions/list-webhook-events.md) | read | Retrieves webhook events from Fourthwall with optional type filtering. |

