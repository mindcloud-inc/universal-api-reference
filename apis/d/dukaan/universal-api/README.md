# <img src="https://images.mindcloud.co/apps/icons/png-clipart-dukaan-logo-tech-companies-thumbnail_1776268417531.png" alt="Dukaan logo" width="28" height="28"> Dukaan: Universal API

Dukaan Public APIs for building custom apps, plugins, workflows, and store operations across products, orders, customers, discounts, and inventory.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dukaan/latest
- **Category:** Commerce
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mydukaan.io
- **Vendor API docs:** https://documenter.getpostman.com/view/25389466/2s9Yynk3f7

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dukaan/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storeUuid": "your-store-uuid"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (29)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Category](actions/create-product-category.md) | create | Creates a new product category in Dukaan. |
| [List Product Categories](actions/list-product-categories.md) | read | Retrieves product categories from Dukaan. |
| [Search Product Categories](actions/search-product-categories.md) | read | Finds product categories in Dukaan by search query. |
| [Update Product Category](actions/update-product-category.md) | update | Updates an existing product category in Dukaan. |

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [Create Discount](actions/create-discount.md) | create | Creates a new discount in Dukaan. |
| [List Discounts](actions/list-discounts.md) | read | Retrieves discounts from Dukaan. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Dukaan. |
| [Get Customer Details](actions/get-customer-details.md) | read | Retrieves customer details from Dukaan. |
| [List Store Audience](actions/list-store-audience.md) | read | Retrieves store audience records from Dukaan. |
| [Update Customer Notes](actions/update-customer-notes.md) | update | Updates customer notes in Dukaan. |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Products](actions/list-inventory-products.md) | read | Retrieves inventory products from Dukaan. |
| [Update Inventory](actions/update-inventory.md) | update | Updates inventory quantities in Dukaan. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in Dukaan. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Dukaan. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Dukaan. |
| [Search Orders](actions/search-orders.md) | read | Finds orders in Dukaan by search query. |
| [Update Order Status](actions/update-order-status.md) | update | Updates an order status in Dukaan. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Dukaan. |
| [Create Product With Variants](actions/create-product-with-variants.md) | create | Creates a new product with variants in Dukaan. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from a Dukaan store. |
| [List Products](actions/list-products.md) | read | Retrieves products from a Dukaan store. |
| [List Products By Category](actions/list-products-by-category.md) | read | Retrieves products in a Dukaan category. |
| [Search Products](actions/search-products.md) | read | Finds products in Dukaan by search query. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Dukaan. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Add Customer Tag](actions/add-customer-tag.md) | create | Adds a tag to a customer in Dukaan. |
| [Create Customer Tag Definition](actions/create-customer-tag-definition.md) | create | Creates a new customer tag definition in Dukaan. |

### Warehouses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Warehouse](actions/create-warehouse.md) | create | Creates a new warehouse in Dukaan. |
| [List Warehouses](actions/list-warehouses.md) | read | Retrieves warehouses from Dukaan. |
| [Update Warehouse](actions/update-warehouse.md) | update | Updates an existing warehouse in Dukaan. |

