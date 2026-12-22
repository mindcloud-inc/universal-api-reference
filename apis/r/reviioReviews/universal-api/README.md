# <img src="https://images.mindcloud.co/apps/icons/reviio-reviews_1776968073800.png" alt="Revi.io Reviews logo" width="28" height="28"> Revi.io Reviews: Universal API

Revi.io API wrapper for syncing ecommerce orders and products, linking order line items, and retrieving shop and review data from Revi.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reviioReviews/latest
- **Category:** Support / Customer Success
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://revi.io
- **Vendor API docs:** https://docs.revi7.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Hello World](actions/hello-world.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/hello-world/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "test": "string"
  }
}'
```

## Actions (10)

### Connection Test

| Action | Operation | Description |
| --- | --- | --- |
| [Hello World](actions/hello-world.md) | read | Tests the Revi.io Reviews API connection. |

### Order Deletion

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Orders](actions/delete-orders.md) | delete | Deletes orders from Revi.io Reviews. |

### Order Product Full Link

| Action | Operation | Description |
| --- | --- | --- |
| [Link Full Products to Orders](actions/link-full-products-to-orders.md) | update | Links full products to orders in Revi.io Reviews. |

### Order Product Link

| Action | Operation | Description |
| --- | --- | --- |
| [Link Products to Orders](actions/link-products-to-orders.md) | update | Links products to orders in Revi.io Reviews. |

### Order Status

| Action | Operation | Description |
| --- | --- | --- |
| [Update Order Statuses](actions/update-order-statuses.md) | update | Updates order statuses in Revi.io Reviews. |

### Order Sync

| Action | Operation | Description |
| --- | --- | --- |
| [Create Orders](actions/create-orders.md) | create | Creates orders in Revi.io Reviews. |

### Product Review Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Review Info](actions/get-product-review-info.md) | read | Retrieves product review info from Revi.io Reviews. |

### Product Sync

| Action | Operation | Description |
| --- | --- | --- |
| [Create Products](actions/create-products.md) | create | Creates products in Revi.io Reviews. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reviews](actions/get-reviews.md) | read | Retrieves reviews from Revi.io Reviews. |

### Shop Rating

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shop Rating Info](actions/get-shop-rating-info.md) | read | Retrieves shop rating info from Revi.io Reviews. |

