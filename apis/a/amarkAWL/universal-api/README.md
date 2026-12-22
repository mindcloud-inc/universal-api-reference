# <img src="https://images.mindcloud.co/apps/icons/favicon-150x150_1788214513694.png" alt="Amark logo" width="28" height="28"> Amark: Universal API

Manage logistics orders, products, receipts, and suppliers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/amarkAWL/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Order Info](actions/get-order-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amarkAWL/actions/get-order-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderNumber": "string",
    "orderId": 1
  }
}'
```

## Actions (14)

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | delete |  |
| [Create Order](actions/create-order.md) | create |  |
| [Get Order Info](actions/get-order-info.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create Products](actions/bulk-create-products.md) | create |  |
| [Bulk Update Products](actions/bulk-update-products.md) | update |  |
| [Create Product](actions/create-product.md) | create |  |
| [Get Product Info](actions/get-product-info.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Receipt](actions/create-receipt.md) | create |  |
| [Get Receipt Info](actions/get-receipt-info.md) | read |  |
| [Update Receipt](actions/update-receipt.md) | update |  |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier](actions/create-supplier.md) | create |  |
| [Get Supplier Info](actions/get-supplier-info.md) | read |  |
| [Update Supplier](actions/update-supplier.md) | update |  |

