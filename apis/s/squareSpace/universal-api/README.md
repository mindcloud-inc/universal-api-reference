# <img src="https://images.mindcloud.co/apps/icons/square-space_1773072178168.png" alt="SquareSpace logo" width="28" height="28"> SquareSpace: Universal API

Squarespace Commerce API integration for reading and managing commerce data (orders, products, inventory, transactions) via the official Squarespace Commerce endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/squareSpace/latest
- **Category:** Commerce
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.squarespace.com
- **Vendor API docs:** https://developers.squarespace.com/commerce-apis/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Basic Site Information](actions/retrieve-basic-site-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/squareSpace/actions/retrieve-basic-site-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Product Image](actions/delete-product-image.md) | delete | Deletes a product image from Squarespace. |
| [Get Image Processing Status](actions/get-image-processing-status.md) | read | Retrieves product image processing status from Squarespace. |
| [Reorder Product Image](actions/reorder-product-image.md) | update | Updates product image order in Squarespace. |
| [Update Product Image](actions/update-product-image.md) | update | Updates a product image in Squarespace. |
| [Upload Product Image](actions/upload-product-image.md) | create | Uploads a product image to Squarespace. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [List Store Pages](actions/list-store-pages.md) | read | Retrieves store pages from Squarespace. |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Basic Site Information](actions/retrieve-basic-site-information.md) | read | Retrieves basic site information from Squarespace. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profiles](actions/get-profiles.md) | read | Retrieves customer profiles from Squarespace by ID. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves customer profiles from Squarespace. |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Adjust Stock Quantities](actions/adjust-stock-quantities.md) | update | Updates stock quantities in Squarespace. |
| [Get Inventory](actions/get-inventory.md) | read | Retrieves inventory from Squarespace by ID. |
| [List Inventory](actions/list-inventory.md) | read | Retrieves inventory from Squarespace. |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Product Image to Variant](actions/assign-product-image-to-variant.md) | update | Updates a product variant image in Squarespace. |
| [Create Product Variant](actions/create-product-variant.md) | create | Creates a product variant in Squarespace. |
| [Delete Product Variant](actions/delete-product-variant.md) | delete | Deletes a product variant from Squarespace. |
| [Update Product Variant](actions/update-product-variant.md) | update | Updates a product variant in Squarespace. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a product in Squarespace. |
| [Delete Product](actions/delete-product.md) | delete | Deletes a product from Squarespace. |
| [Get Products](actions/get-products.md) | read | Retrieves products from Squarespace by ID. |
| [List Products](actions/list-products.md) | read | Retrieves products from Squarespace. |
| [Update Product](actions/update-product.md) | update | Updates a product in Squarespace. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates an order in Squarespace. |
| [Fulfill Order](actions/fulfill-order.md) | update | Updates order fulfillments in Squarespace. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Squarespace. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Squarespace. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transactions](actions/get-transactions.md) | read | Retrieves transactions from Squarespace by ID. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from Squarespace. |

